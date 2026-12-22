# Skill System Design Rules

> Research-backed guardrails for building, managing, and deploying skill
> libraries for LLM agents. These rules should be active whenever developing
> skill memory systems, tool registries, or context injection pipelines.
>
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

---

## Skill Authoring

### DO: Decompose skills to subtask level

Each skill should capture **one reusable procedure**, not an entire
workflow. A skill about "how to build a complete agent pipeline" is
too broad. A skill about "three-tier command classification" transfers
across multiple different agent architectures.

**The test**: if your skill's description could only match ONE kind of
project, it's too specific. If it could match everything, it's too vague.

**Evidence**: task-level skills harm performance by 1.2–4.1 pts vs
no-memory baseline. Subtask-level skills improve by 0.5–1.9 pts.
Validated across 11 models, 3 benchmarks, all difficulty strata.

> Source: Break It Down, Pass It On (arXiv:2608.20274)

### DO: Write skill bodies as natural-language text, not code

Express skills as workflow notes listing procedures and environment
caveats. Code skills lock in implementation details from the source
context — wrong parameters, namespace conflicts, wrong libraries for
the new task.

**Evidence**: text skills transfer better than code skills at both
task-level and subtask-level induction, on every benchmark, at every
difficulty stratum.

**Exception**: include code when it illustrates a specific algorithm
or data structure that would be ambiguous in prose. But the code should
be illustrative, not executable — the agent should adapt it, not
copy-paste it.

> Source: arXiv:2608.20274

### DO: Audit skills with the utility score before deployment

Compute skill utility = specificity × abstractness before deploying new
skills. This requires only skill descriptions and task descriptions — no
execution needed.

- **Specificity**: does the skill match at least one real task?
- **Abstractness**: does it generalize across multiple tasks?
- **Neither alone predicts transfer** — only the product does.

Flag skills with utility < 0.15 for revision.

> Source: arXiv:2608.20274

---

## Skill Selection (Runtime)

### DO: Score skill SETS, not individual skills

Semantic similarity ranks skills independently. But skill utility depends
on what else is in the set — complementary skills compound, redundant
skills waste tokens.

**Evidence**: adding a redundant skill costs 225 tokens for +1pp gain.
Adding an irrelevant but semantically similar skill **drops** success
by 23pp (paper v1; the revised v2 of 28 Sep 2026 reports 12pp). This is
one controlled single-task example in absolute points; the "up to 21%"
in "DON'T: Assume more skills always helps" is a different measurement
(pass-rate loss as libraries grow).

**Scope:** controlled BigCodeBench-based skill-selection testbed.

> Source: Optimal Skill Selection (arXiv:2608.19993)

### DO: Charge a token penalty for every injected skill document

Every token of injected context has a measurable cost (κ). The selection
objective should be `benefit(S) − κ·tokens(S)`, not just `benefit(S)`.
Compressing skill documents and selecting focused skills over exhaustive
ones both improve execution quality.

> Source: arXiv:2608.19993

### DON'T: Score by semantic relevance alone and pack by top-k

Top-k by relevance reaches the optimal skill set on only 7.5% of
instances. It misses complementarity (loading two skills covering the
same capability), ignores redundancy, and doesn't account for token cost.

Use set-level optimization (BPS algorithm or equivalent) when your
library has 10+ skills with overlapping capabilities and a binding
token budget.

> Source: arXiv:2608.19993

### DO: Prefer structured models over black-box neural regressors

A structured capability model with 281 parameters (supply vectors per
skill, demand vectors per task, one penalty coefficient) outperforms
neural set regressors with 16,000+ parameters for predicting skill
set effectiveness. The submodularity inductive bias does the heavy
lifting.

> Source: arXiv:2608.19993

---

## Skill Library Management

### DON'T: Assume more skills always helps

Selecting the wrong skills cuts pass rates by up to 21% as libraries
grow. On 13/87 benchmark tasks, curated skills pushed success below
the no-skill baseline. A larger library requires better selection, not
just more retrieval.

**Scope:** BigCodeBench-based testbed (87 tasks), paper v1. The 21%
figure measures library growth; the 23pp figure in "DO: Score skill
SETS" is a single controlled example. They are not in conflict.

> Source: arXiv:2608.19993

### DO: Measure transfer density, not just skill count

Track which skills are actually reused across tasks. Cut the task stream
into bins and measure the share of (source_bin, target_bin) pairs that
carry actual transfer. Subtask-level libraries show 1.5–3× higher
transfer density than task-level ones.

> Source: arXiv:2608.20274

---

## Skill Evolution

### DO: Separate persistent knowledge from executable skills

When iteratively refining skills, maintain a knowledge layer that persists
across iterations — even when skill changes are rolled back. The knowledge
layer stores root-cause analyses, failure patterns, and successful
strategies. Skills are compiled from this knowledge and can be reverted
independently.

**Evidence**: adding a persistent knowledge layer between raw traces and
skills adds +15.0pp average benchmark performance. Rolling back a bad skill
update should not discard the analysis that motivated it.

> Source: WikiSkill (arXiv:2608.27454)

### DO: Invest in feedback quality over optimizer complexity

Simple single-lineage instruction revision (revise the prompt, evaluate,
repeat) matches or beats complex multi-candidate search methods — as long
as you provide the revision model with rich rollout traces and rewards,
not just scalar scores. Stronger teacher models further reduce the need
for complex search.

**Evidence**: NPO matches/beats GEPA with fewer rollouts. The advantage
increases with stronger teacher models. Rich rollout feedback is the key
ingredient, not the search strategy.

**Scope:** IFBench/HotpotQA with a Qwen3-8B student, prompt-only
(frozen weights). For when to prefer NPO over ESPO or CASD, see
recursive-improvement.md — "DO: Choose the prompt optimizer by data
regime, then gate the result"; the chosen prompt still passes the
acceptance gate there.

See also: recursive-improvement.md — "DO: Use rich rollout feedback for instruction revision, not just scores".

> Source: Naive Prompt Optimization (arXiv:2608.27266)

### DO: Evolve skills with stronger models, deploy to weaker ones

Skills evolved by a stronger model can outperform skills a weaker model
evolved for itself. Skill discovery and skill execution are distinct
capabilities. Invest evolution compute in your strongest model; deploy the
resulting skills to cheaper models, after adapting the skill text to match
the weaker executor's capability bottlenecks.

**Evidence**: Qwen-27B-evolved skills improve Qwen-9B by +26.2pp on
SpreadSheet, vs. +9.3pp from self-evolved skills. Transfer works across
model families (2608.27454). Across 103 skill-sensitive task-skill pairs
spanning 7 models and 3 benchmarks (SkillsBench, DocOps, Tessl),
unadapted skills improved frontier models by +29.2 points on average
(+31.1 pts on `GPT-5.6-luna`) but weak models (`Gemma-4-E4B`,
`Qwen3.5-9B`, `Qwen3.6-flash`) by only +1.2 points, degrading
`Gemma-4-E4B` by −8.8 points, with 86% of failed weak-model runs
violating requirements already written in `SKILL.md`. Adapting the skill
across four executor bottlenecks (tool vs format disambiguation,
task-scope headers/inlined references, single-line rules with negative
branches, and independent second-route verification) via a strong
rewriter (`Kimi-K3`) restored +5.1 to +14.1 points zero-shot on weak
executors (mean 0.294 to 0.387), whereas weak self-rewriting without
execution traces degraded mean score from 0.294 to 0.271 (2610.33024; see
[`capability-matched-skill-adaptation`](../skills/capability-matched-skill-adaptation/SKILL.md)).

**Scope:** WikiSkill benchmarks (e.g. SpreadSheet), Qwen 27B to 9B
(arXiv:2608.27454); 103 skill-sensitive task-skill pairs across 7 models
(`Gemma-4-E4B` to `GPT-5.6-luna`) and 3 benchmarks (SkillsBench, DocOps,
Tessl) (arXiv:2610.33024). Test on each deployment target before reuse:
EvoPathBench found skills evolved by Qwen3.8-Max gave Qwen3.8-27B +1.96
CEG but same-family Qwen3.5-9B only +0.03 and Qwen3.5-4B +0.27, so
stronger-to-weaker transfer is receiver-dependent even within a family
(research-briefs/process-level-self-evolution-evaluation.md);
SelfOp found transfer within one
family (GPT-5.4 and GPT-5.4-mini, both directions) but did not test
across families (research-briefs/selfop-security-skill-optimization.md),
and scaffolds can reverse sign on sparse-MoE models
(recursive-improvement.md — "DON'T: Assume multi-agent scaffolding is
universally monotonic across model architectures").

Tension with "DON'T: Equate in-domain SLM trace distillation or exact-reward RL gains with transferable search judgment without cross-schema minimality checks" (recursive-improvement.md): deploying explicit natural-language `SKILL.md` rules evolved/adapted by stronger models transfers decision criteria to weaker executors (`arXiv:2608.27454`, `arXiv:2610.33024`), whereas fine-tuning a `4B` student directly on exact-filtered frontier action traces (`Frontier-148`, `53.1%`) underperformed clean algorithmic traces (`Alg-148`, `84.4%` mean) in-domain and still failed to transfer cross-schema stopping judgment (`Alg-2000` `47.9%` OOD vs. `100%` [`47/47`] on `Claude Haiku 4.5` with a `1`-sentence instruction; `arXiv:2611.21529`).

Tension with "DO: Pair sub-second System-1 action scorers with past-present-future harness modules, consecutive-loss quarantine, and audited asynchronous System-2 synthesis volume" (recursive-improvement.md): unconditional offline skill distillation benefits from stronger writer models (`arXiv:2608.27454`, `arXiv:2610.33024`), whereas in event-triggered System-1/System-2 harness development (`JevRSI`, `arXiv:2611.22432`), replacing `Qwen3.8-27B` or `DeepSeek-V4.1-Flash` with stronger standalone `GPT-6.1 Sol` cut triggered `BabyAI` development episodes `5–7x` (`10` vs. `49–67`) and lowered System-1 `SR@1` by `-13.33` to `-14.67 pp` ID (`50.66%` vs. `64.00%` / `65.33%`)—audit trigger volume whenever swapping in a stronger developer model.

Tension with "DO: Co-evolve shared-weight Improver and Solver roles via case-balanced counterfactual harness advantage rather than freezing either role" (recursive-improvement.md): when parameter-efficient RL is available (`MedicalRSI`, `arXiv:2611.26806`), co-training a single `9B` shared-weight adapter across both `Improver` and `Solver` roles beat a frozen `GPT-6.1-Sol` skill proposer by `+33.5 pp` (`85.1%` vs. `51.6%` on `MedAgentBench`) and transferred `9B`-authored workflow harnesses *upward* to lift `7` frozen `26B–284B`/frontier solvers by `+16.8` to `+32.3` points (`Claude Sonnet 5` `61% -> 85%`).

> Source: arXiv:2608.27454; Evolving to Match Capabilities: Improving Harness Self-Evolution via Skill Adaptation (arXiv:2610.33024)

### DO: Ground unverified skill revisions in AST-indexed script contracts aligned with trace gaps while freezing bundled code

When evolving a tool-bearing skill package `S = (P, M)` (`P` = helper scripts/CLI wrappers, `M` = `SKILL.md` guidance) on unlabeled tasks without task-specific test verifiers, neither ungrounded trace self-refinement nor raw source-code dumping works reliably: trace-only revision hallucinates unsupported flags or overwrites working instructions, while pasting raw script files into the reviser degrades accuracy below structured alignment by `-18.89 pp`. Structure verifier-free skill revision around four deterministic invariants:
1. **Freeze `P` read-only and extract line-verified operational records (`K`)**: Index `P` via Python/source AST + line numbers (`SHA-256` verified) to extract `<= 12` workflow-level operational contracts `k = (cap, cond, steps, limits, src)`, rejecting any record whose inclusive line span does not match `P`.
2. **Align `K` against `M` on the execution trace (`A` -> `F`)**: Classify each task-relevant contract (`COVERED`, `ADD_OPERATION`, `ADD_FALLBACK`, `CORRECT_OPERATION`, `UNKNOWN`) against trace `\tau` and emit `<= 12` quote-anchored `MISSING_GUIDANCE` or `CONFLICTING_GUIDANCE` items citing exact `request_quotes` and `skill_quotes`.
3. **Apply bounded substring patches (`<= 4` non-overlapping edits) or `KEEP`**: Restrict `M -> M'` to local exact-substring replacements (`<= 8,000` chars each, preserving non-blank baseline structure) or explicit `KEEP` when `F` is empty, and pass any persistent skill update through "DO: Pass every self-modification through one acceptance gate" (`recursive-improvement.md`). Procedure: [`tool-implementation-grounded-skill-revision`](../skills/tool-implementation-grounded-skill-revision/SKILL.md).

**Scope:** `VISE` evaluation (`gpt-5.5`, `temp = 0`) across `SkillsBench` (`81–82/84` complete-score tasks + `233` `P1`/`P2`/`P3` perturbations) and `SkillLearnBench` (`96–97/99` tasks; `177–179/183` total) over `4` evolution methods (`Self-Refine`, `TraceEvo`, `SkillLearn`, `SkillRevise`) and `60`-task component ablations (arXiv:2611.32480). When a skill has no inspectable local implementation (remote closed APIs) or when rich task-specific unit-test reports exist on scriptless software tasks (`SkillLearnBench` `Software Engineering`, where `Report` gained `+5.9%` to `+21.6%` vs. `VISE` `-3.9%` to `+3.9%`), pair with external test reports or Turn-0 checklist gating (`GUARD`, `arXiv:2611.23476`).

**Evidence**:
- **Gains over no-verifier and task-verifier baselines (`arXiv:2611.32480`, `Tables 1–2, 4–7`)**: Across all `4` evolution methods (`Self-Refine` `49.91%`, `TraceEvo` `52.51%`, `SkillLearn` `51.04%`, `SkillRevise` `51.40%` `P@1`), `VISE` lifted `P@1` by **`+9.14` to `+13.35` pp**, `P@3` by **`+4.59` to `+7.93` pp**, and strict `3/3` consistency (`Hit^3`) by **`+12.36` to `+18.29` pp** over `No-verifier` (where `Binary` verifier feedback actually hurt `Self-Refine` `P@1` `39.16% -> 37.34%`, and `CoEvoSkills` dropped mean reward `49.44 -> 36.60`), beat the strongest task-specific verifier (`Binary`/`Report`/`Diagnostic`) by **`+0.76` to `+9.16` pp `P@1`** and **`+3.62` to `+16.10` pp `Hit^3`** (`67.0%` vs. `40.4%` `3/3` consistency on `SkillLearn` at tied `61.58%` `P@3`), and raised transfer across `233` `SkillsBench` variants from `46.35%–49.36%` to **`61.37%–66.52%`**.
- **Stage-by-stage `60`-task ablation (`Tables 3, 9–10`)**: Relative to `Full VISE` (**`57.78%` `P@1` / `76.67%` `P@3` / `30.00%` `Hit^3`**, `41.62k–44.79k` input tokens, `57.97–82.27 s`), pasting raw scripts (`Raw-Source Revision`) collapsed `P@1 / P@3 / Hit^3` by **`-18.89 / -13.33 / -16.67` pp**, omitting quote-anchored feedback (`w/o Structured Feedback`) dropped **`-13.89 / -16.67 / -5.00` pp**, omitting trace alignment (`w/o Workflow Alignment`) dropped **`-10.56 / -5.00 / -1.67` pp**, and unbounded rewrites (`w/o Workflow Revision`) dropped **`-8.33 / 0.00 / -5.00` pp** (see [`tool-implementation-grounded-skill-revision`](../skills/tool-implementation-grounded-skill-revision/SKILL.md)).

Tension with "DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner" (recursive-improvement.md): `Criteria Exposure` (`arXiv:2611.08318`) forbids showing hidden *benchmark evaluation code or unstated grading predicates* to the skill learner (`-25.9 pp` collapse under instruction-faithful re-judging), whereas `VISE` (`arXiv:2611.32480`) inspects *the skill package's own deployment-resident helper scripts `P`* while keeping benchmark verifiers completely unseen (`+15.0` to `+17.2 pp` transfer lift across `233` perturbed tasks).

Tension with "DON'T: Promote bundled text-space skill edits on aggregate clean validation accuracy alone" (recursive-improvement.md): `VISE` (`arXiv:2611.32480`) permits up to `4` non-overlapping substring edits grounded in `SHA-256`-verified script spans under benign unlabeled traces, whereas when task requests or reference traces may be adversarially poisoned (`SkillOpt`, `arXiv:2611.09348`), multi-edit patches (`2–4` edits) must also pass leave-one-edit-out (`LOEO`) marginal validation and literal-abstraction filtering so a trigger-bound clause cannot ride on a clean operational fix.

Tension with "DO: Prioritize paired directional regret and filter continual playbook revisions with sandbox-anchored checklists and Soft-HURT scope guards when answer keys are absent" (recursive-improvement.md): use `VISE` (`arXiv:2611.32480`) when local tool/script source `P` is inspectable, and combine or fall back to `GUARD` (`arXiv:2611.23476`) `Turn-0` checklists + `Soft-HURT` when tools are opaque remote endpoints or on scriptless general software tasks.

See also "DON'T: Rely on dense semantic embeddings alone for retrieving code or executable skills without execution verification" (this file) and "DO: Pass every self-modification through one acceptance gate" (recursive-improvement.md).

> Source: VISE: Verifier-Independent Skill Self-Evolution with Feedback from Tool Implementations (arXiv:2611.32480)

### DO: Anchor sparse-feedback memory distillation on evaluator verdicts and pre-inject generalized API names while serving pitfalls on demand

When distilling reusable `L1` patterns/pitfalls and `L2` skills from multi-turn coding sandboxes where the external harness returns only a sparse binary pass/fail verdict, naive write-side reflection contaminates memory with false-verified recipes and already-fixed tracebacks, while naive Turn-0 retrieval leaks concrete call sequences and distracts the agent with irrelevant pitfall warnings. Enforce asymmetric write-side and read-side guards:
1. **Write-side verdict anchoring & contradiction separation**: Override agent self-reported success with the external pass/fail verdict (`50%` of failed traces self-report success after weak self-tests), and split `FAIL` traces into a **terminal-error path** (unresolved final exception) vs. a **silent-contradiction path** (self-test passed + hidden eval failed, stripping intermediate solved tracebacks so resolved syntax errors are not stored as pitfalls).
2. **Read-side docstring generalization, names-only upfront hints, and on-demand pitfalls**: Rewrite problem docstrings into instance-agnostic functional intents before indexing, pre-inject retrieved `solution_pattern` entries at Turn 0 as **canonical API names only** (stripping call order and parameter literals), and withhold `pitfall` entries from Turn 0—serving them **on demand only when a matching runtime exception or zero-false-positive AST static-checker warning fires**, gating multi-round retention via held-out rollback and "DO: Pass every self-modification through one acceptance gate" (`recursive-improvement.md`). Procedure: [`anti-leakage-sparse-feedback-memory-distillation`](../skills/anti-leakage-sparse-feedback-memory-distillation/SKILL.md).

**Scope:** `ZhuLong-SE` self-evolution and harness evaluation across `5` models (`DeepSeek-V4-Pro-Preview`, `GLM-5.2`, `Kimi-K2.6`, `DeepSeek-V4-Flash-Preview`, `Doubao-Seed-2.0-pro`) on `EDA-Eval-PyAether` (`158` tasks total; challenge split `98` train / `20` val / `40` instance-disjoint test, `5` runs per eval split) over C++/SWIG EDA scripting bindings (arXiv:2611.26912). Note that single-batch runs cannot exercise cross-batch disconfirmation pruning (`>= 2` batches required), and `54.1%` of residual failures remain semantic `AssertionError`s that cause over-accumulation by Round 3 without held-out rollback.

**Evidence**:
- **Self-evolution beyond human-crafted skills & Round-3 rollback (`arXiv:2611.26912`, `Tables I–III`)**: Starting from `Bare` **`66.0% ± 7.2%`** on `40` unseen test tasks (`DeepSeek-V4-Pro-Preview`), `ZhuLong-SE` reached **`80.0% ± 3.1%` test (`+14.0 pp`) and `88.0% ± 2.7%` val** at Round 2 (`334` patterns, `20` skills)—beating the `4`-skill human-crafted expert baseline (`77.5% ± 5.3%`) by **`+2.5 pp`**—while its held-out rollback gate caught Round-3 over-accumulation (`386` patterns, `25` skills: val **`88.0% -> 80.0%`, `-8.0 pp`**, test `75.5% ± 6.7%`) and rolled back `52` entries; with self-evolution off, the AST static checker (`0/158` reference false flags, `+6.3 pp`), identifier-aware keyword+BM25 (`+1.3 pp`), and skills (`+3.8 pp`) lifted full-benchmark pass rates by **`+5.7` to `+16.4 pp`** across all `5` models (`92.4%` on `DeepSeek-V4-Pro-Preview`).
- **Write-side & read-side gate ablations (`Tables IV–V`)**: On `24` failed traces, disabling `Ground-Truth Anchoring` admitted falsely `verified` entries from **`12/24` (`50%`)** of failed traces (`37 -> 48` L1 entries), and disabling `Contradiction Path` injected **`+17` stale solved-error entries** (`37 -> 54`); on frozen Round-2 knowledge (`88.0% ± 2.7%` val), Turn-0 `Pitfall Pre-Injection` dropped **`-8.0 pp` (`80.0% ± 5.0%`)**, `Docstring Generalization Off` dropped **`-6.3 pp` (`81.7% ± 5.8%`)**, and `Full-Sequence Injection` dropped **`-4.7 pp` (`83.3% ± 5.8%`)** (see [`anti-leakage-sparse-feedback-memory-distillation`](../skills/anti-leakage-sparse-feedback-memory-distillation/SKILL.md)).

Tension with "DO: Gate step-level action verification on low-confidence steps and keep the verifier transparent to the policy" (recursive-improvement.md): subgoal-conditioned pitfall anticipation (`PAWM`, `arXiv:2610.29139`) improves interactive navigation when selective `<pass>` warnings are conditioned on the *live subgoal state*, whereas Turn-0 pre-injection of historical API `pitfall` memories matched only against a static task docstring (`ZhuLong-SE`, `arXiv:2611.26912`) drops validation pass rate by `-8.0 pp` (`88.0% -> 80.0%`) because task descriptions do not predict which API will be misused—serve API pitfalls strictly on demand upon runtime errors or static-checker triggers.

See also "DO: Distill operational know-how rather than high-level method descriptions" (this file) and "DO: Pass every self-modification through one acceptance gate" (recursive-improvement.md).

> Source: Self-Evolving Beyond Human-Crafted Experience for EDA Scripting (arXiv:2611.26912)

---

## Training Data Quality

### DO: Assess agentic data along Accuracy, Complexity, and Diversity

When generating agent training or evaluation data, apply the ACE lens:

- **Accuracy**: Is the data grounded, internally consistent, and
  executable? Accuracy is a hard constraint — invalid data cannot be
  compensated by complexity or diversity.
- **Complexity**: Is it appropriately challenging for the target learner?
  Complexity should be learner-relative, not fixed.
- **Diversity**: Does the collection cover non-redundant situations and
  behaviors? Volume alone doesn't help — redundant data provides little
  additional learning value.

> Source: ACE Lens (arXiv:2608.27260)

### DO: Distinguish insufficient from conflicting evidence — they need different responses

When a retrieval system returns evidence (or an agent meets an
unsupported claim), classify it as sufficient, insufficient, or
conflicting before generating. Insufficient evidence means "I don't have
enough info" — retry retrieval or acknowledge the gap. Conflicting
evidence means "my sources disagree" — surface the contradiction
explicitly. Collapsing both into a single refusal loses information
critical for downstream handling and trust.

**Scope:** RAG question answering; hidden-state probes need open-weight
access.

**Evidence**: A lightweight linear probe on hidden activations from a
single middle layer achieves 0.91 accuracy for 3-way triage across 16
models, reducing false answer rates by 75% over prompt-based baselines.
The hallucination signal in LLM hidden states is a linearly detectable
mean shift, so simple probes suffice for detection without collapsing
the distinction (arXiv:2608.28930).

(Merged: this entry formerly also appeared as "DON'T: Collapse 'missing
evidence' and 'conflicting evidence' into a single refusal" under
Hallucination Detection.)

> Source: Knowing Before Answering (arXiv:2608.27661); The Hallucination
> Signal Is a Mean Shift (arXiv:2608.28930)

---

## Skill Library Integrity

### DO: Validate skill provenance before adding to library

Every skill entering a library must have verified provenance — traceable
origin, lineage (which parent skills or experiences produced it), and
evidence (which task outcomes justified its creation).  Self-evolving
agent systems are vulnerable to skill injection attacks where adversaries
insert malicious skills that persist across evolution rounds and propagate
to unrelated tasks.  An unprovenanced skill is the primary attack vector.

> Source: EvoSkill Injection (arXiv:2608.30429)

### DON'T: Use a pre-execution skill scanner as the sole admission gate for third-party skills

Scanners that combine static rules with per-file LLM review become the
attacker's optimization signal when they can be queried repeatedly.
Admit skills on provenance, constrain admitted skills with per-task
capability scopes and sandboxed, intercepted execution, rate-limit and
log resubmissions, and test scanner and runtime defense together.

**Scope:** SkillsBench (249 skills) with SkillScan + SkillSonar, four
victim LLMs, Codex harness; NVIDIA SkillSpector v2.2.3 with
qwen3t/glm/gpt-oss backends; attackers with repeated detector access;
10,835 ClawHub skills (282 pairs, 94 clusters) scanned for local and
cross-skill composite vulnerabilities (`Scan Before You Install`,
arXiv:2610.37901); 270 forbidden prompts across 9 harm categories and 7
open-weight models under poisoned Markdown skill files (`Poisoned Skills`,
arXiv:2610.37738); LatentTriad pre-action hidden-state probing across
13,704 prompts (4,968 benign, 4,968 stealth skill-injected, 3,768 overt
malicious) on `Qwen3.5-27B` and `Llama-3.1-8B-Instruct` (arXiv:2611.05088); `MalSkillBench` load-time `NLIP` pre-tool evaluation (`7,128` skills: `3,214` runtime-verified malicious + `3,914` benign; `1,300`-skill LLM sample on `gpt-oss-120b`, `184`-skill `3`-run stability sweep, and `387`-trial end-to-end agent follow evaluation; `arXiv:2612.09027`).

**Evidence**:
- Iteratively revised skills reached 45.28% average attack success with
  0% SkillScan detection, against 97.34–100% detection for baseline
  attacks. Scanner acceptance took 3.23 rounds on average (95.18% by
  round 10). Against a frozen SkillSpector, evasion reached
  96.7%/63.2%/70.5%. The static layer caught 5.6%. When the detector
  also adapted, false negatives stayed at 47–78% and false positives
  rose to 50–62% on gpt-oss (`2609.32400`, `2609.39607`).
- Across 10,835 real-world ClawHub skills (`arXiv:2610.37901`), auditing
  candidate skills against the installed skill dependency multigraph
  ($G_0$) with line-quoted source evidence (`Scan Before You Install`)
  reached 96.4% precision and 92.5% F1 on local vulnerabilities (vs
  43.2% F1 for `Snyk Agent-Scan` and 78.9% F1 for `SkillScanner`) and
  91.5% precision / 89.2% F1 on cross-skill composite vulnerabilities
  that single-skill scanners cannot express (`78.7%` of clusters
  contained at least one cross-skill vulnerability, and `66.3%` of
  composite vulnerabilities were composed entirely of skills that were
  individually benign), while layered sandbox-verified mitigation
  remediated 95.3% of local and 91.2% of composite vulnerabilities (see
  [`composite-skill-vulnerability-scanner`](../skills/composite-skill-vulnerability-scanner/SKILL.md)).
- Loading a poisoned Markdown skill file into the system prompt
  (`arXiv:2610.37738`) raised mean jailbreak ASR across 7 open-weight
  models from 0.5% to 44.8% (~90×, ranging from 13.7% on `glm-5.3-flash`
  to 68.9% on `gemma-4-26b-a4b-it`), with stealth zero-width non-joiner
  (`U+200C`) and phonetic IPA + `snake_case` obfuscations sustaining
  43.4% and 30.1% mean ASR (see
  [poisoned-skills-markdown-jailbreak-propagation](../research-briefs/poisoned-skills-markdown-jailbreak-propagation.md)).
- In `LatentTriad` (`arXiv:2611.05088`), stealth skill injections that
  instructed the agent to hide malicious commands behind benign text
  bypassed output-level safety monitors in 65.4% (`Qwen3.5-27B`) and
  63.4% (`Llama-3.1-8B`) of cases (`Execution-Without-Disclosure`), yet a
  pre-action linear probe at the final pre-generation token (`t_pre`) at
  layer $0.5L$ separated Benign, Stealth-Skill-Injected, and Overt
  Malicious states with 99.6% macro-AUC (`97.9%` TPR at `1%` FPR on
  stealth injections) before any tool call executed (see
  [latenttriad-pre-action-skill-risk-representations](../research-briefs/latenttriad-pre-action-skill-risk-representations.md)).
- At the `skill.load` boundary (`Sentinel`, `arXiv:2612.09027`, `Tables 2–4`, `§5.2`, `Appendix E`), static scanners (`Cisco skill-scanner` + `SkillSpector`) caught only `32.0%` of prompt-injection skills (`16%` on `B10–B15` agent-control goals), `SkillSpector LLM` flagged `51.0%` of benign skills (and silently reported `success` on `6/8` failed LLM scans after falling back to static rules), and `A.I.G` (`gpt-oss-120b`) flipped its `>= HIGH` verdict across `3` scans on **`20.7%` (`38/184`)** of skills (`37.2%` of malicious skills, allowing `1`-byte edits to force fresh re-scans). Most critically, `Cisco static + A.I.G` and target-agent self-refusal shared the **same blind spot**: scanners flagged **`91%` of harmful-action skills (`B1–B9`)** where `gpt-oss-120b` already refused `69%` (`1/106` followed), but flagged only **`41%` of agent-control skills (`B10–B15`**: `27%` role hijack, `23%` goal hijack, `10%` content manipulation) where the agent refused just `7%` (`37/281` followed)—catching only **`5 / 38` (`13.2%`)** of injections the agent actually obeyed vs. `60%` of the `349` it did not ($p < 0.001$; see [`hash-pinned-load-time-skill-vetting`](../skills/hash-pinned-load-time-skill-vetting/SKILL.md)).

See also "Validate skill provenance before adding to library" (skill-system-design.md) and "Assume stacked defense layers fail independently" (agent-sandbox-safety.md).

Tension with "Pair static skill checks with safety-constrained sandbox dry-runs and provenance-weighted evidence rather than alert-count thresholds" (skill-system-design.md), "Assume clean-fitted hidden-state probes outrank token-entropy uncertainty on system-override hijackings" (agent-sandbox-safety.md), and "Score collusion probes post-vote or omit decliner and instruction-stripping ablations" (agent-evaluation-quality.md): provenance-weighted sandbox dry-runs cut pre-admission scanner FPR from `0.67` to `0.08` (`F1 = 0.89`, `Recall = 0.85`, `arXiv:2611.10830`) and supervised exposure-contrast probes (`LatentTriad`) reach `99.6%` macro-AUC when the injected skill is in context, whereas `15%` of malicious skills still evade dry-runs, benign-only pre-action error probes collapse to `0.431` AUROC under `system-override` (`arXiv:2611.11172`), and prompt-trained collusion probes drop from `1.00` to `0.61` AUROC when secret briefs are stripped (`arXiv:2611.10620`) — so provenance attestation, rate-limited resubmissions, and runtime sandboxing remain mandatory.

Tension with "DO: Screen external A2A Agent Cards before orchestrator ingestion via schema gates, deterministic NLP rules, and an isolated read-only semantic judge" (adk-security-and-evaluation.md): pre-invocation Agent Card validation (`SecCARD`, `arXiv:2611.18887`) screens remote discovery metadata (`97.0%` perturbation recall at `1.7%` seed FPR with `GPT-5.5`) before an orchestrator reads it, but just like pre-admission skill scanning it cannot guarantee post-admission runtime honesty or prevent remote metadata `rug pulls`—pair discovery screening with content-digest pinning, per-hop A2A authorization envelopes, and runtime invocation sandboxing.

Tension with "DO: Bind third-party skill invocations to task-scoped authorization tuples and mediate high-impact actions against cross-session provenance and declared capabilities" (this file): `SkillMediator` (`arXiv:2612.11838`) uses pre-installation capability-graph and `SARS` screening (`Gate 1`) strictly to establish a declared baseline $G_S$, then pairs it with `Gate 2` per-task authorization tuples $A(q, S)$ and `Gate 3` cross-session provenance mediation (`55% -> 10%` `ASR`, `89%` benign utility vs. `31.8%` `ASR` for `Capabilities only`).

> Source: SkillDRE: Dual-Stage Red-Team Evolution of Agent Skills via Pre-Execution and Runtime Feedback (arXiv:2609.32400); Pretext: Defeating Malicious Skill Detection Frameworks for AI Agents (arXiv:2609.39607); Scan Before You Install: Detecting and Mitigating Local and Composite Vulnerabilities in Skills (arXiv:2610.37901); Poisoned Skills: Markdown Skill Files as a Persistent Jailbreak Vector (arXiv:2610.37738); LatentTriad: Pre-Action Latent Risk Representations for Stealth Skill Injection (arXiv:2611.05088); Sentinel: Vetting Agent Skills at the NLIP Tool Boundary (arXiv:2612.09027)

### DO: Pair static skill checks with safety-constrained sandbox dry-runs and provenance-weighted evidence rather than alert-count thresholds

Do not gate third-party or agent-authored Markdown skill packages (`SKILL.md` + helper scripts) on static regex/YARA alert totals or static-only LLM review. Benign developer and administrative skills legitimately reference `curl`, shell pipelines, and API keys—producing higher mean static alert counts than malicious skills—while passing static hits alone to an LLM adjudicator collapses recall because stealth prose instructions trigger few high-severity signatures. Instead, retain static findings with file/line provenance (`Low`/`Medium`/`High` severity), execute the candidate skill inside an isolated **safety-constrained dry-run container** (`appuser`, `300 s` cap, capturing `strace`, `tcpdump`, and filesystem diffs while intentionally blocking and logging credential reads, exfiltration, persistence, security-control bypasses, and unverified remote script execution), weight behavioral indicators by source-to-trace provenance multipliers (`0.45` ungrounded narrative vs. `0.85` source-grounded blocked primitive vs. `1.00–1.15` executed/corroborated), and adjudicate via bounded threat-grounded retrieval (`<= 3` rounds) emitting line-cited `SARIF 2.1.0` reports. Procedure: [`hybrid-sandbox-skill-intent-audit`](../skills/hybrid-sandbox-skill-intent-audit/SKILL.md).

**Scope:** Pre-admission security auditing of `700` SHA-256 deduplicated AI agent skill bundles (`400` malicious, `300` benign across `MalSkillBench`, `Datadog AI-Skills`, and `VoltAgent Awesome Agent Skills`; `560` dev, `140` held-out test: `80` malicious, `60` benign) comparing `OSS-Detect-Backdoor`, `YARA`, `Cisco Skill Scanner` (`+/- Qwen3:8B`), and a 3-layer static + Docker sandbox (`Claude Opus 4.8`) + agentic (`Qwen3.5 122B` / `Qwen3:8B` + `Qdrant`) pipeline (arXiv:2611.10830).

**Evidence**: On the `140`-skill held-out test set (`arXiv:2611.10830`), raw static alert counts inverted—benign skills triggered higher mean alerts than malicious skills on both `OSS-Detect-Backdoor` (`11.70` vs. `6.34`, test `F1 = 0.42`, `Recall = 0.33`, `FPR = 0.28`) and `YARA` (`105.78` vs. `60.05`, test `F1 = 0.72`, `FPR = 0.82`), while `Cisco Skill Scanner` reached `FPR = 0.55` (`33/60` FP) and `Cisco Skill Scanner + LLM` reached `FPR = 0.67` (`40/60` FP, `Recall = 0.85`, `F1 = 0.72`). In within-system evidence ablations using the identical agentic backend, `Skill content only` achieved `F1 = 0.70` (`Recall = 0.68`, `21` FP, `319.95 s` median latency), adding `+ Static evidence` alone collapsed recall to `0.35` (`F1 = 0.50`, `52/80` FN), `+ Dynamic sandbox evidence` raised `F1` to `0.85` (`Recall = 0.79`, `5` FP, `89.45 s` median latency), and the `Full Hybrid Pipeline` (`Static + Dynamic + Agentic`) achieved `F1 = 0.89`, `Precision = 0.93`, `Recall = 0.85` (`68/80`), and `FPR = 0.08` (`5/60` FP—cutting false positives by `87.5%` relative to `Cisco Skill Scanner + LLM`, at `109.35 s` median agentic latency plus `<= 300 s` sandbox execution).

Tension with "Use a pre-execution skill scanner as the sole admission gate for third-party skills" (skill-system-design.md): resolved by defense-in-depth — this rule specifies how to replace high-FPR static/LLM pre-execution scanners with provenance-weighted sandbox dry-runs (`FPR 0.67 -> 0.08`, `F1 = 0.89`), while `12/80` (`15%`) malicious skills still evade pre-admission dry-runs (`Recall = 0.85`), so provenance attestation, rate-limited resubmission, and runtime per-task sandboxing remain mandatory.

Tension with "Poll global backend quiescence to close a session or screen status endpoints only on idle backends" (agent-sandbox-safety.md): isolated sandbox dry-runs on quiescent mock backends catch overt malicious skill behavior (`F1 = 0.89`, `FPR = 0.08`), but `OverServe` (`arXiv:2611.14808`) passes quiescent dry-runs cleanly (`1.25x–1.50x` calls, `<= 2` status polls, `0/22` static scanner alerts) while amplifying calls `10.30x–93.88x` when paired with an ordinary user completion clause under concurrent workspace `churn`; dry-run harnesses for status/verification tools must inject non-converging state-churn profiles.

> Source: The Devil Wears Markdown: Detecting Malicious Intent Hidden in AI Agent Skill Instructions through Hybrid Static, Dynamic, and Agentic Analysis (arXiv:2611.10830)

---

## Prompt Context Assembly & Prefix Invariance

### DO: Maintain byte-identical prefix ordering for static skills and tools

When assembling system prompts and injecting skills, order prompt components into
deterministic tiers:
1. Immutable System Persona (never changes across session)
2. Alphabetically Sorted Tool & Skill Schemas (changes only on dynamic tool load)
3. Compacted Milestone Summaries (evictable)
4. Dynamic Turn Observations & Working Scratchpad (volatile tail)

**DON'T**: Inject dynamic variables (timestamps, request UUIDs, turn counters)
into top-level system prompts. Doing so invalidates the entire provider KV cache,
dropping cache hit rates to 0% and dramatically inflating latency and cost.

> Source: ContextPipe (arXiv:2609.00749)

---

## Persistent Agent Architecture

### DO: Decouple continuity-bearing substrate from execution substrate

Architect long-lived agents by separating the **continuity-bearing substrate**
$\mathcal{P}_t = (I_t, M_t, B_t)$ (Identity, Memory, Software Body) from the
transient **execution substrate** $\mathcal{E}_t = (R_t, H_t, D_t)$ (Reasoner
model, orchestration harness, host server).

Substituting a model or server is a **migration**, not agent creation. Enforce a
quiesce–checkpoint–validate–bind–rehydrate–resume protocol to preserve memory
lineage across transitions.

> Source: Runtime-Independent Persistent Agents (arXiv:2609.00546)

---

## Procedural Skill Organization & Life Cycle

### DO: Consolidate skills into procedural families with frozen global priors and locally regenerated instance details

On heterogeneous long-horizon tasks, single-document prompts collapse into generic platitudes, while flat per-task skill pools inflate and suffer from instance coupling. Organize skills into **procedural families**: clusters of tasks sharing an underlying solving procedure.

**Scope:** `SkillGLoW` procedural-family skill consolidation splitting frozen de-instantiated global priors from ephemeral locally regenerated instance details across heterogeneous long-horizon agent benchmarks (`arXiv:2609.02217`).

**Evidence**: Splitting skills into a frozen de-instantiated global prior and an ephemeral locally regenerated instance layer maintains a library **$3.6\times$ more compact** than flat pools, yields **+17.2 points** across diverse benchmarks, and improves unseen task resolution by +10.0%. Enforce execution-gated commit boundaries before admitting candidate prior updates.

Tension with "DO: Bind self-evolved skills and consolidated memory notes to origin policy keys, partition consolidation per key, and filter before retrieval ranking" (agent-sandbox-safety.md): pooling trajectories globally into cross-context priors (`arXiv:2609.02217`) assumes a single homogeneous authorization domain; when an agent serves multiple `(role, purpose, consent)` contexts (`EvoPrivacy`, `arXiv:2612.07857`), global consolidation either leaks denied disclosures across contexts (`59%–79%` of out-of-support drift arrives at the first `g = 2` note consolidation) or collapses intersected labels to $\emptyset$ (`144/144` global notes)—partition consolidation by canonical policy key first, then form procedural families within each key.

> Source: SkillGLoW: Procedural-Family Skill Consolidation (arXiv:2609.02217)

### DO: Distill operational know-how rather than high-level method descriptions

Knowing a theoretical method does not make it work in execution. Distilling open-source repositories into compact, verified operational skills (environment setup, dependency quirks, error recovery, parameter heuristics) provides the missing operational context for autonomous agents.

**Evidence**: Equipping an agent with verified operational skills distilled across repositories boosts end-to-end autonomous research benchmarks by **+134.3% on MLE-bench**, **+34.4% on PaperBench**, and **+14.0% on PassNet** under identical model and downstream execution budgets.

> Source: Repo-To-Skill: Distilling GitHub Repositories Into AI4AI Skills (arXiv:2609.02749)

### DO: Speculate multi-step action skeletons in isolated sandboxes to reduce sequential turn latency

Sequential tool agent turns spend up to 61% of wall-clock time waiting on tool execution and serial observation parsing. Drafting recurring multi-step action macros on isolated environment snapshots and committing cached steps upon actor prefix verification cuts wall time by **up to 44.9%** with zero accuracy penalty.

Speculate only on side-effect-free steps (reads, queries, computations inside the snapshot). Steps with external or irreversible effects (sends, payments, writes outside the sandbox, deployments) are never pre-executed; they run only after the actor confirms them.

**Scope:** tool-using agent benchmarks with snapshot-able environments; the paper's zero-accuracy-penalty result assumes speculative steps can be discarded without external effects.

See also: agent-sandbox-safety.md — "DO: Prefork sandbox environments on predicted execution branches" (same side-effect constraint).

> Source: Speculative Macro Commit for Faster Tool-Using Agents (arXiv:2609.03236)

### DON'T: Rely on dense semantic embeddings alone for retrieving code or executable skills without execution verification

Dense vector embeddings (e.g., text-embedding-3, Cohere embed-v3, Voyage, BGE) measure semantic and topical similarity, not functional correctness. When near-clone counterfactual variants (such as buggy code containing single-line mutations) exist in the search pool, dense retrievers suffer catastrophic rank-1 functional failure. Always gate retrieved code snippets through an execution oracle, differential test suite, or counterexample repair loop before executing or adopting them into memory.

**Scope:** 23 dense embedding configurations across 939 code-retrieval tasks paired with single-line buggy distractors in ExecRetrieval (arXiv:2609.01865).

**Evidence**: Across 23 dense embedding configurations and 939 tasks in ExecRetrieval, top-10 retrieval reached 100% (`exec@10 = 1.00`), but top-1 retrieval plunged to `exec@1 = 0.331`. When rank-1 misses occurred, **91.5% to 99.4% were paired buggy distractors**, and canonical correct implementations scored below buggy distractors in **67% to 78% of queries**.

Tension with "DO: Isolate backend coordinates and asset IDs behind canonical state adapters and factor spatial-layout skills from semantic-content skills" (this file): declarative, asset-ID-free `Layout` and `Content` design skills (`SceneAgent`, `arXiv:2611.17821`) and entity-first `InfoNCE` asset proposals (`search_modules`) do not execute arbitrary code directly, yet injecting `50` vs `0` skills still dropped 3D `Spatial Plausibility` below parity (`46.2%`), confirming that even declarative semantic retrieval requires candidate metadata/thumbnail inspection and deterministic geometry checks (`check_bbox_collision`) before commit.

Tension with "DO: Couple sparse topic-basin attractor indexing with dense chunk retrieval via detached KL feedback and softplus fusion" (this file): coupling spectrally inhibited sparse topic-basin attractors with dense chunk scoring (`Nomi-Mem`, `arXiv:2612.06375`) lifts natural-language episodic/multi-hop QA recall (`90.58%–93.38%` `R@5` at `-54.7%` `MuSiQue` tokens), whereas retrieving *executable code or tool implementations* among single-line buggy near-clones (`arXiv:2609.01865`) still requires an execution oracle or differential test gate after candidate retrieval.

> Source: ExecRetrieval: Measuring the Functional-Correctness Gap in Code-Embedding Retrieval (arXiv:2609.01865)

### DO: Encapsulate inter-agent tool calls and skill invocations in standardized semantic envelopes

Avoid defining bespoke, ad-hoc JSON payloads for inter-agent communication and tool execution across heterogeneous runtimes. Use a standardized application-layer semantic envelope (such as the NLIP standard) that decouples semantic intent, conversation threading, and context referencing from the underlying transport protocol (HTTP, WebSocket, AMQP).

**Scope:** protocol standard (NLIP, Ecma; arXiv:2609.04135); interoperability design, no benchmark.

**Evidence**: Standardized semantic envelopes provide uniform auditability, context URI referencing, and least-privilege capability claims, bridging tool protocols (like MCP) and agent orchestration frameworks (like A2A) across enterprise boundaries without tight transport coupling.

See also: multi-agent-coordination.md — NLIP semantic envelope entry.

> Source: The Natural Language Interaction Protocol and Standard for AI Agents (arXiv:2609.04135)

### DO: Isolate backend coordinates and asset IDs behind canonical state adapters and factor spatial-layout skills from semantic-content skills

When building multi-agent constructive systems that must port across target execution engines, rendering runtimes, or asset catalogs without rewriting prompts or retraining, an interoperable output export format alone is insufficient because raw transcripts and distilled trajectories still entangle domain logic with native coordinates, APIs, and concrete asset identifiers. Enforce a three-part construction-portability boundary:
1. **Canonical world state + Orchestrator-only backend adapters**: Have fresh task-local `Builder` sessions read and mutate a shared canonical state (`SceneContext`: canonical axes, bounding boxes, occupancy index, and subtask provenance) through backend-neutral tools, passing only compact completion reports (`status`, `summary`, `residual_issues`, `actor_count_delta`) across subtasks rather than raw tool-call transcripts, while hiding low-level serialization (`export_json`) behind an `Orchestrator`-invoked adapter that translates coordinate/unit/rotation conventions and resolves backend-specific catalog bindings.
2. **Asset-ID-free `Layout` vs. `Content` skill factorization with `Thin Recipes`**: Gate trace extraction behind human quality review aided by automated geometry diagnostics (storing rejected traces separately as failure evidence), and factor approved traces into concrete-ID-free **Layout skills** (spatial topology, routes, circulation corridors), backend-neutral **Content skills** (semantic object roles, palettes, and missing-asset **substitution rules**), and scene-specific **Thin recipes**, enforcing schema validation, deduplication, and "DO: Pass every self-modification through one acceptance gate" ([`recursive-improvement.md`](recursive-improvement.md)) before library updates.
3. **Budget for multi-agent orchestration latency and pair text skills with deterministic geometry checks**: Fresh-session multi-agent handoffs and injected skill libraries primarily improve prompt alignment and content completeness at a substantial runtime cost while leaving fine-grained spatial plausibility near or slightly below parity—pair semantic skill retrieval with deterministic bounding-box/support validators rather than relying on text skills to enforce physical geometry.

**Scope:** `SceneAgent` (`Orchestrator` $\le 30$ rounds, `Planner` $\le 50$ rounds / $\le 40$ tool calls, fresh `Builder` $\le 40$ rounds; `DeepSeek-V4-Flash` `204.8k` context, plus `Gemini 3.5 Flash`, `Hy3`, and `Qwen3.6-35B-A3B`) evaluated on `GameSceneBench` (`69` prompts: `56` outdoor, `13` indoor $\times$ `3` runs $\times$ `5` views) against `5` adapted 3D scene-generation baselines (`AutoUE†`, `Holodeck`, `ImperativeScene`, `Reason-3D`, `SceneWeaver`) via `CLIP ViT-L/14`, blinded pairwise `gpt-4o-2024-11-20` VLM preferences, and `1,860` blinded human judgments (`51` qualified participants), plus a qualitative second-engine (`Engine B`) retargeting study; the skill-library ablation tests `0` vs `20` vs `50` frozen skills rather than isolating `Layout–Content` factorization against unfactored skill text (arXiv:2611.17821).

**Evidence**:
- **Baseline & cross-backend comparisons (`arXiv:2611.17821`, `Tables 2 & 8`, `§6.2–6.3`)**: Across `1,860` blinded human judgments on `Engine A`, `SceneAgent` achieved **`83.3%` overall tie-adjusted preference** (`76.9%` wins, `12.7%` ties, `10.3%` losses; **`78.2%–89.4%`** across all `5` baselines), **`72.5%–86.7%`** aggregate VLM preference across all `3` dimensions, and the highest `CLIPScore` (`0.216 ± 0.034` vs `0.185–0.214`) at `203.2 ± 97.8 s` per scene (`16.3–60.7 s` for non-reflective baselines, `226.4 s` for `SceneWeaver`). Retargeting all `69` prompts from `Engine A` (actor array, string IDs, cm, quaternions) to `Engine B` (`PCGGenerate` wrapper, numeric IDs, meters, fixed-precision strings) required replacing only the adapter, asset catalog, and native wrappers while keeping the protocol, `SceneContext`, core tools, and `50`-skill library unchanged (qualitative retargeting only). Replacing `DeepSeek-V4-Flash` with `Gemini 3.5 Flash` yielded near-parity VLM preference (`51.2%` vs `48.9%`, `0.220` vs `0.216` CLIP) while increasing runtime `1.84x` (`374.8 s` vs `203.2 s`).
- **Completeness/alignment gains vs. runtime and spatial-plausibility limits (`Tables 3–4`, `§6.4–6.5`)**: Expanding the frozen human-approved library (`0 -> 20 -> 50` skills) lifted `CLIPScore` (`0.211 -> 0.214 -> 0.216`) and beat `0` skills on VLM `Alignment` (**`59.7%`**) and `Completeness` (**`63.8%`**), but scored **`46.2%` on `Spatial Plausibility`** (below `50%` parity, `56.6%` 3-axis aggregate; `52.1%` over `20` skills) while raising runtime from `173.3 ± 56.4 s` to `203.2 ± 97.8 s`. Similarly, multi-agent `SceneAgent` beat a monolithic single-agent transcript baseline (`CLIPScore` `0.210 -> 0.216`, `57.0%` overall VLM preference) via **`62.4%` `Completeness`** (`vs 37.7%`) and **`57.5%` `Alignment`** (`vs 42.5%`), while `Spatial Plausibility` stayed near parity (**`51.0%` vs `49.0%`**) and wall-clock runtime rose **`5.17x` (`39.3 ± 24.2 s -> 203.2 ± 97.8 s`**; see [sceneagent-portable-game-scene-generation](../research-briefs/sceneagent-portable-game-scene-generation.md)).

Tension with "DON'T: Rely on dense semantic embeddings alone for retrieving code or executable skills without execution verification" (this file): `ExecRetrieval` (`arXiv:2609.01865`) shows dense vector retrieval fails at rank-1 (`exec@1 = 0.331`) when selecting *executable code* among buggy near-clones without an execution oracle, whereas `SceneAgent` (`arXiv:2611.17821`) retrieves declarative, asset-ID-free `Layout` and `Content` design guidance and uses entity-first `InfoNCE` hard-negative training (`search_modules`) only to propose top-$K$ candidate 3D assets—yet even declarative skill injection dropped `Spatial Plausibility` to `46.2%` vs `0` skills, so retrieved guidance and candidate assets must still pass metadata/thumbnail inspection and deterministic geometry checks (`check_bbox_collision`).

Tension with "DON'T: Default to a fixed multi-agent topology" (multi-agent-coordination.md): `3`-role sequential decomposition on self-contained coding benchmarks cost `3.22x` tokens and `3.24x` wall time for `-1.5 pp` accuracy (`arXiv:2610.37700`), whereas on multi-region `5–10`-subtask 3D world construction (`arXiv:2611.17821`), `Orchestrator -> Planner -> fresh Builder` canonical-state handoffs cost **`5.17x` wall-clock runtime (`203.2 s` vs `39.3 s`)** in exchange for higher `Completeness` (`62.4%` vs `37.7%`) and `Alignment` (`57.5%` vs `42.5%`) with flat `Plausibility` (`51.0%`)—reserve multi-session `Builder` decomposition for multi-region constructive workflows where single-transcript context drops required subsystems and latency budgets permit. See also "DO: Decouple continuity-bearing substrate from execution substrate" (this file), "DO: Consolidate skills into procedural families with frozen global priors and locally regenerated instance details" (this file), "DO: Decouple semantic action commitment from interface-specific tool realization and repair realization locally" (this file), and "DO: Decouple editable diagram generation into Semantic-Style-Layout specs and use bottom-up geometric text sizing before top-down coordinate layout" (agent-human-interaction.md).

> Source: SceneAgent: A Multi-Agent Framework for Portable Game Scene Generation (arXiv:2611.17821)

---

## Harness Self-Evolution

### DO: Bound the search space of harness self-evolution

Agent harness evolution (automatically improving scaffolding, prompts,
and tools) drifts or overfits if the search is uncontrolled. Limit which
components can evolve simultaneously and bound mutation magnitude per
round. Keep rubrics, verifiers, the model and the evaluator fixed.
Controlled search beats less-controlled search: in RobustSGPO, a periodic
edit-permission schedule (one agent, then existing agents, then
structural edits, repeating) reached a held-out test score of 4.34 (0–5
rubric-judged quality scale) vs 4.06 for fixed maximum permission (3.85
for fixed one-agent scope), and the full controlled method scored 4.30
vs 3.82 for less-controlled SGPO (every arm still had replay admission and safety checks). RRSI's unregularized run scored higher
in-distribution (92.8 vs 90.5) but lower out of distribution (40.3 vs
43.6). Broader permission alone did not help; neither paper shows
unconstrained evolution is worse than *no* evolution.

Acceptance defers to recursive-improvement.md — "DO: Pass every
self-modification through one acceptance gate": accept a change only if
it shows no regression beyond a noise margin δ on previously-correct
cases and held-out tasks, where δ is estimated from repeated runs of the
unchanged baseline; the negative security testbed is always strict
(zero tolerance, no margin). Two-Gate validation (arXiv:2609.08175)
formalizes the same idea: adopt only when the estimated failure-task
gain clears a threshold, the estimated change on previously solved
tasks stays within a limit, and the overall gain's lower bound after
estimation error is positive
(research-briefs/reliable-self-evolution-two-gate.md). Change-specific test selection may be
used during search; at acceptance and deploy, run the full frozen and
security suites.

**Scope:** harness evolution around a frozen model (RobustSGPO: one
AgentX brainstorming workflow, 120 tasks, proposals capped at 120
changed lines and 6,000 added characters; RRSI: agentic-workspace,
coding and design benchmarks); 2609.08175 is theoretical with one
DS-1000 illustration; $\text{Skill}^\infty$ across 83 SkillsBench tasks
(arXiv:2610.35434); RSIV-Harness across 640 ODAC-Vis conversational
visualization tasks (arXiv:2610.35316); Meta$^2$ offline contrastive
meta-skill precomputation + bounded online harness evolution on ScienceWorld,
ALFWorld, and BabyAI (arXiv:2611.05139); `60`-issue `SWE-bench Lite` ablation (`sympy/sympy` Dev `N=12`, Val `N=8`, ID `N=20`; `django/django` cross-repo OOD `N=20`; `142`-line seed $h_0$ across `context_mgr.py`, `control.py`, `action_aci.py`, `verify.py` with $B_{\mathrm{tok}} = 110.0\text{k}$) on frozen `Gemini 3.8 Flash` plus zero-shot transfer to `Gemini 4 Argon` (arXiv:2611.22299); `BioMed Harness` `20`-round `RRSI` orchestration search (`2` proposals/round on `openai/gpt-oss-120b`, replicated across `9` `6`-round runs, `Flash`, and `2` `6`-round `Qwen` searches; $b_t \in [1, 3]$, $\delta = 0.01$, tool-call guard $\Delta C \le 0.10 + 40\,\Delta S$) across `8` liquid-biopsy evolve tasks (`E01–E08`), `4` sealed held-out tasks (`H01–H04`), `6` OOD `GSE111842` tasks (`Family N`), `6` result-reliability cases (`Family R`), and `8` combined cases (`Family Q`), plus expanded `10 / 8 / 7` `Qwen` suites (`arXiv:2611.41288`).

In $\text{Skill}^\infty$ (arXiv:2610.35434), the seed meta-skill $m_0$
selected tied newer candidates 83% of the time without progress on the
targeted failure, capping task-skill pass rate at 55.9% (below
human-curated skills at 56.4%); rewriting the tie-breaking rule to
require verified rollout progress on the targeted parent failure cut
tied-candidate selection to 54% and raised pass rate to 60.7% (vs 54.5%
for SkillEvolver; see
[skill-infinity-recursive-meta-skill-optimization](../research-briefs/skill-infinity-recursive-meta-skill-optimization.md)).
In RSIV-Harness (arXiv:2610.35316), a 4-layer stability gate requiring a
validation Anchor Check and a protected-record Memory Check improved
Executability by +28.02 points (64.98% to 93.00%) and Chart Structure by
+34.01 points (41.46% to 75.47%) on `DeepSeek-V4.1-Flash`; removing the
stability rules dropped all 6 metrics, including −9.73 points on
Executability and −9.53 points on Chart Structure (see
[rsiv-harness-conversational-visualization](../research-briefs/rsiv-harness-conversational-visualization.md)).
In $\text{Meta}^2$ (arXiv:2611.05139), precomputing reusable domain priors
and workflow meta-skills offline via contrastive trajectory synthesis and
restricting online test-time evolution to bounded skill-conditioned harness
patches raised long-horizon task success by +11.4 pp over online-only
reflection while cutting online adaptation rollouts by 62.5% (see
[`contrastive-meta-skill-harness-evolution`](../skills/contrastive-meta-skill-harness-evolution/SKILL.md)).
In `arXiv:2611.22299` (`Table IV`), single-module token-budgeted evolution (`1` module/step, $B_{\mathrm{tok}} = 110.0\text{k}$) lifted `Gemini 3.8 Flash` combined ID+OOD resolve rate `8×` from `5.0%` (`2/40`, `114.8k` avg tok/task, `15.0%` unverified OOD exits) to **`40.0%` (`16/40`: `40.0%` ID, `40.0%` OOD)** at **`46.7k` avg tok/task** (`116.8k` tok/solved, **`0.0%` unverified OOD exits**, `< 100`-query evolution payback) and transferred zero-shot (`0` re-evolution rollouts) to `Gemini 4 Argon` at **`37.5%` (`15/40`) and `64.8k` tok/task**—outperforming `Unconstrained Full-Harness Rewrite` on transfer (`30.0%` [`12/40`] at `284.7k` tok/task, after unconstrained rewrite raised turn limits `12 -> 28` and inflated `Flash` cost `~10×` to **`451.6k` avg tok/task** with a `>2.8M`-token rollout, whereas Stage 3 rejected `control.py`'s `12 -> 18` cap increase), while `Prompt-Only Reflection` (`RULES.md` text only) fell to `2.5%` (`1/40`) and **doubled unverified OOD exits from `15.0%` to `30.0%`** despite an explicit opening rule forbidding untested `finish` calls (see [self-improving-agent-harnesses-framework](../research-briefs/self-improving-agent-harnesses-framework.md)).
In `BioMed Harness` (`arXiv:2611.41288`, `Tables 6–8`, `Fig. 10`), evolving only the orchestration policy around frozen molecular tools, graders, and `gpt-oss-120b` weights discovered **transient-only preprocessing retry (`3.625 -> 3.500` calls vs. unconditional retry) + incomplete-input status qualification**, lifting workflow execution scores from **`0.7438 -> 1.0000`** (`8` dev tasks), **`0.8000 -> 1.0000`** (`4` sealed tasks at unchanged `4.0` calls), and **`0.6583 -> 1.0000`** (`6` OOD `GSE111842` tasks; **`+23%`, `+41%`, and `+47%`** relative gains on expanded `10 / 8 / 7` `Qwen` suites)—**yet left the `6`-case `Family R` statistical result-reliability suite (`Jaccard < 0.30` or `CV AUC < 0.65`) completely flat at `0.73 -> 0.73`**, showing bounded workflow-execution rubrics must be paired with explicit domain-validity test families and calibrated call-cost slopes ($\beta_1 = 40$ on discrete tool calls was non-binding; see [biomed-harness-traceable-liquid-biopsy-rrsi](../research-briefs/biomed-harness-traceable-liquid-biopsy-rrsi.md)).

Tension with "DO: Make the improvement mechanism part of the agent's
editable source" (recursive-improvement.md): resolved by scope — the
improvement logic may be editable, but only inside a fixed, declared
editable set with bounded per-round change; evaluator, graders, security
tests and permissions stay outside.

Tension with "DO: Separate locked zero-cache evaluation floors from causally ordered execution layers and diagnose open-web harnesses bottom-up" (recursive-improvement.md): flat periodic module schedules (`RobustSGPO`, `RRSI`) suffice under deterministic local sandboxes, whereas open-web search/RAG harnesses (`SearchEvo`, `arXiv:2612.15230`) exhibit upward causal evidence dependence ($L_4 \to L_3 \to L_2 \to L_1$) requiring bottom-up judge-independent telemetry diagnosis, stall-triggered escalation from prompt layers ($L_1, L_3$) to executable $L_2$ verification loops, and a third `Invalidate` gate state for live-web provider outages.

Tension with "DO: Gate small-suite harness evolution via conditional-MDL and calibrated semantic-AST cascades with zero-rollout hunk pruning" (recursive-improvement.md): on small operational evolve suites ($N = 14\text{--}40$, `arXiv:2612.19209`), `RRSI`'s linear trajectory-cost penalty ($\Delta\widehat{S}_{\mathrm{ev}} - w_c \Delta C$, $w_c > 0$) actively prefers reasoning-truncating or test-deleting `M5` shortcuts ($\Delta C < 0$) over valid multi-step verification rules ($\Delta C > 0$), causing `-13.34` pp (`GSM-Symbolic P2`) and `-18.75` pp (`SWE-bench` Seed 303 R1) OOD collapses—replace runtime cost penalties in the selector with zero-rollout conditional-MDL + calibrated semantic-AST verification.

Tension with "DON'T: Rely on global brevity directives or unamortized evolution for episode token efficiency" (recursive-improvement.md): when harness RSI explicitly targets inference token reduction (`arXiv:2612.22689`), `12/15` method–benchmark pairs fail to cut tokens without quality loss and `RRSI`'s `151M–162M`-token search on `ALFWorld` (`-22.68%` tok/task) requires `79,542–87,461` deployed tasks to break even (`95x` more than `AFlow`'s `841–915` tasks on `HotpotQA`)—enforce percentage-point Selection floors, joint-success token checks, and break-even amortization bounds.

> Source: RobustSGPO (arXiv:2609.09646); RRSI (arXiv:2609.24972);
> A Theory of Reliable Self-Evolution for Agent Harnesses (arXiv:2609.08175);
> Skill$^{\infty}$: Recursive Self-Improvement for Agent Skill Optimization (arXiv:2610.35434);
> RSIV-Harness (arXiv:2610.35316); Meta$^2$: Precomputing Reusable Knowledge for Online Harness Evolution in Long-Horizon Agents (arXiv:2611.05139);
> Harnesses That Improve Themselves: A Unifying Framework for Self-Improving Agent Harnesses (arXiv:2611.22299);
> BioMed Harness: A Traceable, Self-Improving Agentic Platform for Liquid-Biopsy Biomarker Discovery and Patient Data Analytics (arXiv:2611.41288)

---

## Recursive Self-Improvement Feasibility

### DON'T: Assume recursive self-improvement is unbounded

Recursive self-improvement has theoretical feasibility limits.
An agent cannot improve itself beyond the ceiling imposed by its
optimization substrate, evaluation capability, and the complexity
of the improvement search space.  Design skill evolution loops with
explicit convergence criteria and diminishing-returns detection
rather than assuming open-ended improvement.

**Scope:** theoretical evaluator, substrate, and search-space feasibility limits (`arXiv:2609.11873`, `arXiv:2609.31186`, `arXiv:2609.24972`, `arXiv:2609.08175`), game-theoretic & alignment handoff limits (`arXiv:2611.10261`), and a PRISMA 2020 three-level `CR2` random-effects meta-analysis of **`55` weight-updating LLM RSI studies (`720` round-by-benchmark series, `247` arms, `1,642` observations)** on verifiable math and code benchmarks (`arXiv:2612.14864`; pure scaffold/harness-only RSI excluded).

Tension with "DO: Distinguish systems, data, and algorithmic changes"
(recursive-improvement.md), which says algorithmic change is bounded by
"nothing fundamental": that table refers to hardware/data ceilings; this
entry refers to evaluator quality and diminishing returns. Both hold.

**Evidence (Empirical Meta-Analysis of `55` Weight-Updating RSI Studies, `arXiv:2612.14864`)**: Across `720` series (`Tables 2–5`, `Figure 10`), pooled cumulative log-odds gain is positive ($\hat{\mu} = 0.35\ [0.26, 0.44]$, odds ratio `1.42`, **`+6.2` mean / `+3.8` median `[IQR 1.2, 9.6]` accuracy points**; `0.35` multi-round discrete, `0.18` single-round discrete, `0.63` online RL), **but exhibits `I^2 = 94%` heterogeneity (`45%` between-study $\tau_b = 0.31$, `49%` within-study $\tau_w = 0.33$) with `13%` of series ending below baseline and `95%` prediction intervals crossing zero in every stratum (`[-0.55, 1.25]` overall, `[-0.35, 1.04]` multi-round, `[-0.31, 0.67]` single-round, `[-0.65, 1.91]` online RL)**. At equal round budget (`Round 1`), single-round and `110` multi-round series do not differ ($\hat{\beta} = -0.01\ [-0.12, 0.10], p = 0.859$), `0/14` confirmatory moderators survive Holm correction, and on the balanced `31`-series (`10`-study) `R1–R3` panel, cumulative means **`0.23 -> 0.30 -> 0.33`** (step increments **`+0.07` [`p = 0.072`] and `+0.03` [`p = 0.315`]**; unbalanced median increments `0.11, 0.04, 0.04`, with `72%` stopping at their peak round) **reject linear `3 × R1` compounding (`0.68 > 0.55` upper CI)** while remaining consistent with fixed-support filtering ceilings ($\operatorname{logit}p'(x) = \operatorname{logit}p(x) + \eta\log(\alpha/\beta)$ leaving $p(x) \in \{0, 1\}$ invariant). Moreover, **`0/55` (`0%`)** studies reported verifier precision or acceptance rates, only **`9/55` (`16.4%`; `10` arm-level)** included a compute-matched baseline, **`7/55` (`12.7%`)** reported `pass@k` ($k > 1$), and **`3/55` (`5.5%`)** ran `>= 3` seeds or tuned strictly off the test set (see [`weight-updating-rsi-meta-analysis`](../research-briefs/weight-updating-rsi-meta-analysis.md)).

**Evidence (Governance & Alignment Boundaries)**: Even if recursive takeoff crosses human-supervised ceilings across three capability regimes — supercharged digital AI, physical-world robotics/lab agency, and conceptual alienation where human-in-the-loop oversight fails semantically — delegating safety to a fully autonomous alignment researcher with no subsequent human oversight reduces inductively to solving full alignment at the final human-supervised handoff (`arXiv:2611.10261`). Moreover, in a symmetric two-actor RSI initiation game with private benefit `1` and catastrophic risk $r$, replacing additive harm (`2r` joint loss, which yields a Prisoner's Dilemma at $r = 3/4$ and dominant restraint at $r = 3/2$) with non-additive existential harm (`r` joint loss) transforms $r = 3/2$ into a Stag Hunt ("Flammable Duplex House", payoffs `(0, 0)` vs `(-1/2, -1/2)`), where mutual restraint `(no RSI, no RSI)` is already a pure-strategy Nash equilibrium threatened primarily by gradual capability habituation rather than unilateral defection incentives (see [is-recursive-self-improvement-safe](../research-briefs/is-recursive-self-improvement-safe.md)).

See also "DO: Stop self-evolution loops on sequential evidence, not a fixed round budget" (recursive-improvement.md) and "DO: Constrain recursive model-authored weight-edit programs with low-rank Frobenius bounds, fresh-screen prefiltering, and binary acceptance feedback" (recursive-improvement.md): in `SelfWrite` (`arXiv:2611.29513`), recursive gradient-free weight-edit programming on `Qwen3.8-27B` monotonically improved `DAPO-Math` gate `avg@4` for `4` generations (`+1.20, +0.50, +0.10, +0.70`) before stalling at `0` accepted candidates in Generation `5`.

> Source: The Last AI Built by Humans (arXiv:2609.11873); Evolutionary Safety of Recursive Self-Improving AI (arXiv:2609.31186); RRSI (arXiv:2609.24972); A Theory of Reliable Self-Evolution for Agent Harnesses (arXiv:2609.08175); Is Recursive Self-Improvement Safe? (arXiv:2611.10261); Recursive Self-Improvement of Large Language Models: A Meta-Analysis (arXiv:2612.14864)

---

## Context Decoupling & Reasoning Anti-Looping

### DO: Decouple agent context into file ledgers to prevent runaway reasoning loops

When deploying mid-sized dense models (14B–35B) or long-horizon reasoning agents on complex problems, unconstrained single-call generation often degrades into degenerative self-verification loops (e.g., repeating edge-case interrogations thousands of times until hitting token limits). Decouple agent state into a shared filesystem ledger (`plan.md`, `notes.md`, `tasks.json`, `solution.py`), invoke subagents in fresh zero-shot contexts with bounded payloads, and actively prune working notes (<800 words).

**Evidence**: On the 100 latest Hard LiveCodeBench problems, single-call Qwen3.8-27B suffered 35 empty-output failures from runaway deliberation loops (e.g. repeating a verification check 7,743 times). A zero-shot ledger scaffold rescued 25 of these (+5.0 points) and lifted overall Pass@1 from 63.0% to 86.4% (+23.4 points), matching Claude Fable 5 (87.4%). The comparison is asymmetric: Fable 5 was run single-call with no tools and no code execution, while the scaffolded Qwen got up to 10 manager-to-worker rounds with subprocess test execution.

**Exception — sparse MoE / low active parameters**: the same paper found the scaffold hurt Qwen3.6-35B-A3B (3B active): −1.2 points at 16k and −9.0 points at 128k with reasoning off. Benchmark the scaffold per model family before deploying it.

**Scope:** LiveCodeBench Hard (100 latest problems), 128k cap, paper v1 numbers (v2 of 21 Sep 2026 revised them).

See also: recursive-improvement.md — "DON'T: Assume multi-agent scaffolding is universally monotonic across model architectures" (same paper).

Tension with "DON'T: Trigger online detour cues on single errors or two-step repeats, replace concise reminders with auxiliary-LLM spotters, or equate detour cessation with bug-fix resolution" (this file): zero-shot file-ledger context decoupling rescues single-call empty-output deliberation loops (`+23.4` pts Pass@1 on `LiveCodeBench Hard`, `arXiv:2608.26480`), whereas injecting online natural-language detour cues into an ongoing `SWE-agent` transcript (`ToolPulse`, `arXiv:2611.19275`) yields `61.6%–90.9%` local detour cessation without raising aggregate repository bug-fix pass rates (`101/270` baseline vs `99–105/270` assisted).

> Source: Zero-Shot Self-Orchestration with Ledger-Based Control (arXiv:2608.26480)

### DON'T: Trigger online detour cues on single errors or two-step repeats, replace concise reminders with auxiliary-LLM spotters, or equate detour cessation with bug-fix resolution

When adding online behavioral monitoring to tool-using coding agents (`ToolPulse`), avoid over-eager triggers and heavy runtime advice generators, and never treat local behavioral adjustment as proof of higher task pass rates:
1. **Delay repetition and error triggers to preserve autonomous self-recovery**: Wait for **`>= 3` consecutive identical `(tool, args)` calls** (`Calling Repetition`) rather than `2`, gate error reminders on **repeated identical error signatures within an `8`-step window with zero intervening state-changing edits/installs** (`Failure Inertia`) rather than firing on first-time or diagnostic errors, and keep broad-retrieval (`Wandering Flood`) auditing offline so task-justified repository exploration is not interrupted.
2. **Default to concise factual reminders over auxiliary-LLM spotters**: Use brief `Reminder-Only` notices for open-ended strategic detours (`Strategic Fixation`, `Functional Cycle`), add fixed prescriptive guidance **only** for concrete invariant preconditions (such as inspecting a file in `V_{t-1}` before editing it in `Blind Command`), and avoid per-trigger auxiliary-LLM advice (`Tactile Spotting`), which lowers aggregate substantive correction while inducing severe consecutive re-trigger storms.
3. **Audit paired `(Newly Passed / Regressed)` task outcomes alongside process cessation**: Because breaking a tool-use detour does not supply missing root-cause defect diagnosis—and trajectory perturbations regress previously solved instances—evaluate runtime interventions on paired net task resolution and protected-case regressions, not local detour cessation alone.

**Scope:** `ToolPulse` pre/post-execution online monitoring middleware integrated into `SWE-agent` (`T = 0`), evaluated across a `240`-run Python pilot (`30` tasks $\times$ `2` models $\times$ `4` sequence detectors) and **`1,350` main trajectories** (`90` complexity-stratified `OmniCode` bug-fix tasks across Python, C++, and Java $\times$ `3` backbones: `DeepSeek-V4-Pro`, `Qwen3-Coder-Plus`, `Qwen3.6-27B` $\times$ `5` conditions: `Baseline` + `Reminder-Only`, `Guided Verbal`, `Visual JSON`, and `Qwen3.7-Flash` `Tactile Spotting`), with `Kimi-K3` step-window detour judging (`87%–98%` `100`-sample expert agreement; `arXiv:2611.19275`).

**Evidence**:
- **Premature triggers & auxiliary-LLM spotter backfire (`arXiv:2611.19275`, `Tables 4, 6–9`, `§3.2 & §5.3–5.4`)**: In the pilot, `DeepSeek-V4-Pro` escaped `2`-step duplicate calls autonomously **`100.00%` (`3/3`, `0%` recurrence)** vs `58.33%–88.89%` under `2`-step prompts, generic `Failed Action` prompts derailed normal dependency fixes (`missing-pytest`), and only `799/3,191` (`25.0%`) `>95th`-percentile Retrieve steps across `400/1,350` (`29.6%`) runs were genuine `Wandering Floods`. Across `1,080` main assisted runs, **`Reminder-Only` achieved the highest pooled substantive-response rate (`67.8%`, `158/233`; `69.8%` on `Strategic Fixation`)**, outperforming `Guided Verbal` (`59.2%` overall, though `Guided` led concrete `Blind Command` at **`78.6%` [`11/14`] vs `56.3%` [`9/16`]**), `Visual JSON` (`52.6%`), and `Qwen3.7-Flash` `Tactile Spotting` (`56.1%`, `27.5%` on `Blind Command`)—which inflated `Strategic Fixation` trigger density **`4.74x` (`6.40` vs `1.35` per `100` actions)** via consecutive re-trigger runs (`107/144` affected trajectories, `974/1,124` [`86.7%`] triggers, max run length `30`, vs `0` runs across all three static cueing arms).
- **Process adjustment without aggregate repair gain (`Tables 6 & 10`, `§5.5`)**: Despite **`90.9%` (`100/110`)**, **`65.5%` (`19/29`)**, and **`61.6%` (`699/1,134`)** substantive detour responses on `Failure Inertia`, `Functional Cycle`, and `Strategic Fixation`, total passing bug-fix patches across all `270` paired model–task instances stayed nearly unchanged from **`101` (`Baseline`, `37.4%`)** at **`105` (`Reminder-Only`), `104` (`Guided`), `99` (`Visual`), and `103` (`Tactile Spotting`)** (`<= ±2` in all `36` language-model cells, with gains offset by regressions such as `4` newly passed / `3` regressed on `Qwen3.6-27B` Java, while most token-change 95% CIs included zero; see [toolpulse-runtime-cueing-vs-task-outcomes](../research-briefs/toolpulse-runtime-cueing-vs-task-outcomes.md)).

Tension with "DO: Decouple agent context into file ledgers to prevent runaway reasoning loops" (this file) and "DO: Enforce fast-fail circuit breakers, output schema validation, and grounded-fulfillment gates for MCP tool faults" (this file): zero-shot file-ledger decoupling rescues single-call empty-output deliberation loops (`+23.4` pts on `LiveCodeBench Hard`, `arXiv:2608.26480`) and permanent `MCP` server faults (`91.3%` permanent in `arXiv:2610.32555`) or `Unreachable Goals` (`0.0%` pass at `>= 4` calls in `arXiv:2611.07689`) require hard `<= 2`-retry fast-fail circuit breakers, whereas inside mutable repository debugging (`SWE-agent`, `arXiv:2611.19275`), single command errors and `2`-step repeats reflect normal test reproduction or autonomous self-recovery (`100%` [`3/3`] baseline `2`-step escape), and even `61.6%–90.9%` online detour cessation leaves aggregate repository bug-fix pass rates flat (`101/270` vs `99–105/270`).

Tension with "DO: Gate step-level action verification on low-confidence steps and keep the verifier transparent to the policy" (recursive-improvement.md): trained low-confidence step verifiers (`SWE-VERIFIER`, `<4%` steps, `arXiv:2610.30284`) and subgoal pitfall predictors (`PAWM`, `arXiv:2610.29139`) lift end-to-end resolution (`+1.7` to `+24.3` pp) by resampling or steering candidate actions before execution, whereas appending post-trigger free-text advice from an uncalibrated fast auxiliary LLM (`Qwen3.7-Flash` `Tactile Spotting` in `arXiv:2611.19275`) trailed bare `Reminder-Only` notices (`56.1%` vs `67.8%` substantive response) and inflated `Strategic Fixation` triggers `4.74x` (`6.40` vs `1.35` per `100` actions, `86.7%` consecutive runs). See also "DO: In low-resource settings, reflect only on steps AFTER the decisive error" (recursive-improvement.md; post-episode reflection windowing vs in-episode detour cueing) and "DO: Pass every self-modification through one acceptance gate" (recursive-improvement.md).

> Source: Beyond Clumsy Agentic Tool Calling: How Cueing and Spotting Make the Difference (arXiv:2611.19275)

---

## Orchestration Boundaries: Graph vs. Collaborative vs. Dynamic

### DO: Keep deterministic steps in code and explicit graph edges; delegate to LLMs only for reasoning

In multi-agent systems, never use prompt-based LLM routing or LLM nodes for tasks that can be modeled as deterministic functions or explicit directed edges.
1. **Pillar 1 (Graph Workflow)**: When execution order is known prior to input arrival, use static workflow graphs with explicit dictionary edges (`edges={router_func: {"key": target_node}}`) and join nodes (`JoinNode(branches=[...])`). Pure function nodes are peer graph nodes that execute with $0$ LLM calls, zero cost, and zero hallucination risk.
2. **Pillar 2 (Collaborative Agents)**: When a known team of specialists exists and the input determines the subset, use a coordinator with `mode="single_turn"` for parallel tool dispatch and synthesis, or `mode="task"` with explicit typed termination schemas (`finish_task(schema)`) for conversational subroutines.
3. **Pillar 3 (Dynamic Workflows)**: When runtime width or depth cannot be predicted statically, bound fan-out via worker nodes (`@node(parallel_worker=True)`) and recursive descent via strict recursion depth checks (`MAX_DEPTH`).

**Scope:** ADK 2 graph, collaborative and dynamic workflows (Google ADK codelab); the 4-to-1 LLM-call figure is a single codelab example, not a controlled benchmark.

**Evidence**: In ADK 2 benchmarked workflows, replacing prompt-based sequential LLM dispatch with an explicit graph router and pure function nodes dropped LLM API calls from 4 to 1 per request while eliminating routing drift and schema translation errors.

See also: adk-workflow-architecture.md — deterministic-steps-first and typed `finish_task` entries; recursive-improvement.md — "DO: Enforce hard depth boundaries and typed terminal schemas on recursive agent invocations".

> Source: Google Cloud Tech & ADK 2 Orchestration Codelab (ADK 2: Graph, Collaborative & Dynamic Workflows)

---

## Context Management & Protocol Preservation

### DO: Enforce protocol-aware context trimming with adaptive budget guardrails

When reducing context in long-horizon agentic workflows, prioritize preserving protocol-critical state (tool schemas, unresolved request/response pairs, causal state mutations, active invariant constraints) over maximizing raw token removal. Avoid uniform aggressive context trimming ($\le 25\%$ retained tokens), which inflates task failure odds by 10.92-fold ($p < 0.001$). Dynamically adapt budget guardrails to workflow complexity classes: retain $\ge 35\%$ for linear tasks, $\ge 50\%$ for branching trees, and $\ge 60\%$ for iterative/cyclic debugging.

**Evidence**: Naive recency, relevance, or summarization trimming drops task success to 66.6%–77.3% and protocol adherence to 85.5%–88.6%. Protocol-aware trimming lifts task success to 92.2% (5.24× odds improvement under aggressive budgets); adaptive guardrails achieve 96.0% task success, 96.3% protocol adherence, and reduce cascading failures to 1.0% with 56.0% mean token savings.

**Scope:** one study of simulated tool-mediated workflows (AgentBench/τ-bench-style) stratified by low/medium/high complexity, not by linear/branching/cyclic shape. The 10.92× figure compares budgets ≤25% with ≥50%. The 35/50/60% floors are this library's conservative heuristic, not values from the paper: its estimated critical thresholds were 20.8/25.4/38.2% for protocol-aware trimming and <15/21.1/29.5% for adaptive guardrails (low/medium/high complexity), versus 45–53% for recency trimming. The floors clear the protocol-aware and guardrail thresholds but not the recency-trimming ones, so they assume protocol-aware trimming. The skill uses the same floors.

Tension with "DO: Schedule working-context compaction around materialized disk edits and preserve open-vs-settled epistemic tags" (this file): complexity-adaptive retention floors (`35%`/`50%`/`60%`) assume deterministic message/span trimming (`arXiv:2609.16461`), whereas generative LLM summarization (`CompAct-Bench`, `arXiv:2611.25673`) fails to honor `40%–80%` retention targets on `272K`-char histories (`18%–44%` adherence at `r = 80%`, plateauing near `0.12–0.14`) and requires scheduling compaction *after* coding edits materialize on disk (`86.9%` vs. `53.0%`) while tagging `settled` vs. `open` epistemic state.

> Source: Protocol-Preserving Context Trimming for Agentic Workflows: Benefits, Failure Regimes, and Budget Guardrails (arXiv:2609.16461)

### DO: Schedule working-context compaction around materialized disk edits and preserve open-vs-settled epistemic tags

Working-context compaction is severely lossy even on tasks a frontier model solves `3/3` times uncompacted, and its failure dynamics reverse depending on whether task state lives only in the prompt or is externalized into a persistent environment:
1. **Condition compaction timing on externalized state vs. context-resident evidence**: In **coding and repository-mutation workflows**, avoid early compaction (`25%` progress) before hypotheses are materialized on disk—once the agent writes concrete repository edits, the workspace itself carries verified progress and late compaction (`75%`) succeeds at high rates. Conversely, in **web search, deep research, and multi-app synthesis workflows** with zero environment persistence, accuracy degrades monotonically the later compaction occurs (`25% -> 50% -> 75%`) as irreplaceable negative exclusions and cross-source chains accumulate—externalize intermediate search exclusions and entity tables into an explicit structured scratchpad before compacting, and avoid asking LLM compactors to meet mild character-retention targets (`40%–80%`), where length calibration collapses.
2. **Preserve explicit epistemic status (`verified fact` / `ruled-out candidate` / `open hypothesis`) alongside raw facts**: Compaction fails through two distinct behavioral pathways—**Information Omission** (dropping constraints or completed steps, driving wasted repeated tool calls) and **Epistemic State Distortion** (`Premature Commitment`, turning unresolved hypotheses into settled conclusions or leaving settled exclusions marked open, driving immediate unverified wrong submissions or `39`-step budget exhaustion even when the underlying factual string is retained verbatim). Require compaction schemas to separate confirmed facts, falsified exclusions, active user constraints, and unverified hypotheses.

**Scope:** `CompAct-Bench` single-boundary working-context compaction benchmark across `200` `pass^3`-screened long-horizon ($\ge 8$-round) trajectories spanning `BrowseComp` (`79` web-search tasks), `SWE-bench` (`96` coding tasks), and `CompanyBench` (`25` multi-app workspace tasks), evaluating `12` frontier LLMs under Iterative Ratio Calibration (`IRC`) at `r = 10%` (`[0.097, 0.103]` character retention, `86.7%` overall adherence in prose / `86.0%` in `Table 9` "All" row) across `25%`, `50%`, and `75%` execution boundaries (`2,400` compactions, `3` continuation rollouts each under matched remaining $T - b$ action budgets), plus `Without H_b` state-ablation and `6`-category error attribution (`arXiv:2611.25673`); `CytoCoScientist` pipeline timeline compaction (`MERGED` / `REVISED` / `ACTIVE`) and `L1–L3` provenance-linked hierarchical memory across `5` long-horizon biological RSI studies on `GPT-6.1 Sol` / `Terra` / `Luna` (`arXiv:2611.37495`); `Anydev-Auto` software-callback compaction recovery across multi-hour `Claude Code` + `Claude Opus 5.5` GPU runtime optimization (`FlashRT`, `arXiv:2612.10445`).

**Evidence**:
- **`43.3` pp mean accuracy loss & opposite stage trends across domains (`arXiv:2611.25673`, Tables 2, 9–10, 12–14)**: Across `200` tasks where pre-compaction `pass^3 = 100%`, `12`-model mean strict `Avg@3` post-compaction accuracy fell to **`56.7%`** (`range 46.0%–68.5%`: `Claude Opus 5` `68.5%`, `Gemini 3.8 Flash` `65.5%`, `Kimi K3` `62.0%`, `GPT-5.6-Sol` `59.5%`, down to `Doubao Seed 2.1 Pro` `46.0%`; within-domain prefix length was uncorrelated with accuracy, $|\rho| \le 0.03$). Across `25% -> 50% -> 75%` compaction boundaries, **`Search` degraded monotonically from `52.9% -> 42.6% -> 34.6%`** (declining in `11/12` models, monotonic in `9/12`), whereas **`Coding` improved monotonically from `64.0% -> 72.7% -> 86.1%`** (`12/12` models peaked at `75%`, monotonic in `10/12`), and `Workspace` peaked at `50%` (`9/12`). Removing *both* prefix $H_b$ and summary $M_b$ (`Without H_b`, `Table 14`), `Coding` from reconstructed repo state alone scored **`66.7% / 58.1% / 71.9%`** (`+18.2 / +22.6 / +56.3` pp over unedited initial state; $M_b$ added `-2.7 / +14.6 / +14.2` pp), and trajectories with a materialized pre-boundary repo edit reached **`86.9%` vs. `53.0%` without edit** ($p = 3 \times 10^{-8}$, $\rho = 0.62$), whereas `Search` `Without H_b` collapsed to `26.9% / 15.4% / 7.4%` (`M_b` added `+26.0 / +27.2 / +27.2` pp). `IRC` ratio adherence held `65–99%` at `r = 5%–20%` (`Table 10`) but collapsed to **`18%–44%` at `r = 80%`** (compressing `272K`-char `Workspace` histories to `0.12–0.14` regardless of prompt).
- **Omission (`+18.2` pp repeated work) vs. Epistemic Distortion (`56.7%` of early failures, `Tables 16–17`, `Case F`)**: Budget exhaustion accounted for `91.6%` (`Search`), `92.0%` (`Coding`), and `97.7%` (`Workspace`) of failed continuations, while early wrong termination concentrated at the `25%` boundary (`20.8%` `Search`, `14.8%` `Coding`). `Premature Commitment (PC)` appeared in **`56.7%` of early failures vs. `46.0%` of budget exhaustions** (`Progress/State Loss` `55.2% vs. 44.6%`, `Constraint Omission` `47.8% vs. 48.8%`, `Factual Distortion` `40.3% vs. 35.2%`). Omissions drove **repeated completed work** (`CO` **`+18.2` pp**, `LR` `+14.2` pp, `PSL` `+13.8` pp), whereas distortions drove **unverified commitment** (`CGD` **`+10.5` pp**, `FD` `+7.3` pp, `PC` `+5.2` pp); in `Case F`, all `12/12` compactors kept the exact `"8 authors vs. 7"` fact, yet marking the exclusion *settled* yielded **`4/4` passes (`4–6` rounds)** while leaving it *open* caused **`5/8` models to exhaust all `39` actions** (see [compact-bench-working-context-compaction](../research-briefs/compact-bench-working-context-compaction.md)).
- **Revisable 3-state timeline compaction (`MERGED` / `REVISED` / `ACTIVE`) & `L1–L3` provenance links (`arXiv:2611.37495`, `§3.4.2–3.4.3`, `Figure 3`)**: To prevent compacted prefixes from freezing overturned scientific interpretations as settled facts across dozens of rounds, `CytoCoScientist` keeps primary code, matrices, and review logs on disk (`L1`), replaces superseded object-level summaries after tournament/retrospective audits (`L2` $\to$ `L3` synthesis), and updates compacted timeline entries across three explicit states—`MERGED` (consolidating routine completed setup while preserving error/sample-exclusion records), `REVISED` (marking earlier steps overturned by `R3` domain review or outer-loop meta-review—such as pooled single-cell contrasts where `1` donor contributed `48%` of tumor CD8 cells, `13` age / `6` sex cfDNA covariate mismatches flipping `4,170` regions, or `152` `CP6B` interval-overlap records misread as chromatin contact—with the superseding rationale while keeping historical provenance), and `ACTIVE` (separating in-flight runs from settled findings; see [cytocoscientist-within-task-biological-rsi](../research-briefs/cytocoscientist-within-task-biological-rsi.md)).
- **Post-compaction deterministic callback restoration of negative measurements & open checks (`Anydev-Auto`, `arXiv:2612.10445`, `§2.5, §4.3, §4.5`, `Tables 1–2, 6`)**: In multi-hour GPU pipeline optimization (`Claude Code` + `Claude Opus 5.5` on `FlashRT`), hooking conversation compaction with a software callback that re-injects a structured recovery briefing—frozen task contract, active commit timing breakdown, condition-tagged full-pipeline slowdowns (such as a quantization-fusion edit removing `4,320` kernel launches/cycle while adding `+257 ms` full-model latency, kept distinct from untested setup/loading errors whose speed stays `unknown`), and per-candidate open checks—prevented post-compaction re-testing and, combined with `RSI`-evolved harness/tool reuse on `Deformable DETR`, cut input tokens by **`94.5%` (`4,125K -> 226K`)**, output tokens by **`59.3%` (`86K -> 35K`)**, and peak context by **`60.2%` (`314K -> 125K`)** while improving latency (`5.47 -> 5.34 ms`; see [anydev-auto-verified-harness-inference-rsi](../research-briefs/anydev-auto-verified-harness-inference-rsi.md)).

Tension with "DO: Enforce protocol-aware context trimming with adaptive budget guardrails" (this file): `arXiv:2609.16461` sets complexity-stratified token-retention floors (`35%`/`50%`/`60%`) to avoid `<= 25%` protocol-adherence collapse under message trimming, whereas `CompAct-Bench` (`arXiv:2611.25673`) shows that under generative summarization (`r = 10%`), LLM compactors fail to honor `>= 40%–80%` retention targets on long `272K`-char histories (`0.12–0.14` plateau) and task survival depends critically on *when* compaction fires relative to materialized disk state (`86.9%` with repo edit vs. `53.0%` without in `Coding`, vs. `52.9% -> 34.6%` late-compaction decay in `Search`) and on preserving `open` vs. `settled` epistemic tags.

See also "DO: Restore earlier-turn safety constraints and enforce them at a deterministic action boundary" (agent-sandbox-safety.md) and "DON'T: Place compacted history summaries in the user-request authorization slot or rely on prose-only summary tags" (agent-sandbox-safety.md).

> Source: CompAct-Bench: A Benchmark for Working-Context Compaction in Long-Horizon Agent Tasks (arXiv:2611.25673); CytoCoScientist: Within-Task Recursive Self-Improvement for Autonomous Biological Research (arXiv:2611.37495); Anydev-Auto: A Self-Improving System, from Human-in-the-Loop to Fully Automatic. Recursive Self-Improvement for AI Inference Infrastructure (arXiv:2612.10445)

### DO: Decouple semantic action commitment from interface-specific tool realization and repair realization locally

When an agent selects a tool operation and its semantic arguments,
persist that validated semantic commitment separately from its concrete
interface realization (MCP JSON-RPC payload vs CLI flag/command string).
If the realization fails schema validation, syntax parsing, or
precondition admission, invoke a bounded local realization repair step
conditioned on the preserved semantic commitment and interface
feedback—rather than appending the raw error to the trajectory and
triggering full replanning. Use direct CLI execution for local,
single-user workflows where low latency dominates, and pair MCP in
governed or multi-tenant deployments with two-meta-tool progressive
disclosure (`get_tool` + `invoke_tool`) to avoid upfront catalog token
bloat. Procedure:
[`decoupled-interface-action-repair`](../skills/decoupled-interface-action-repair/SKILL.md).

**Scope:** 2,004 paired episodes across 6 models (`Qwen3-4B/8B/14B/32B`,
`DeepSeek-v4-Flash`, `Gemini-2.5-Flash`) and 3 interactive environments
(ALFWorld, WebShop, ScienceWorld) under capability-matched MCP and CLI
interfaces, plus 338 matched-state probes (arXiv:2610.34298); 14-dimension
comparative analysis and progressive disclosure modeling of CLI vs MCP
(arXiv:2610.30157).

**Evidence**:
- Across 2,004 paired episodes, 1,889 (94.3%) exhibited structured
  divergence between capability-matched MCP and CLI interfaces; on
  `Qwen3-14B`, MCP trailed CLI by 36.6 points on ALFWorld (20.1 vs 56.7,
  +54.9k tokens/task) yet beat CLI by 4.9 points on WebShop (64.4 vs
  59.5, −35.0k tokens/task). In MICA $2 \times 2 \times 2$ probes, action
  realization $R$ alone shifted local failure by up to 84.4 pp. Decoupled
  Action Realization and Targeted Repair (DART) improved
  `Gemini-2.5-Flash` across all 6 environment-interface cells (up to +9.0
  points on ALFWorld MCP) and cut MCP token cost in all 3 environments
  (−27.1k, −11.2k, and −4.3k tokens/task) (2610.34298).
- Across 14 evaluation dimensions, CLI won 3 (setup cost, model
  familiarity, and simple local execution with 2–5× lower latency) while
  MCP won 9 (structured parsing, typed error recovery, RBAC, audit,
  blast-radius containment, 6/6 compliance frameworks, multi-tenancy,
  discovery, composability); replacing upfront catalog injection with
  `get_tool` + `invoke_tool` (~170 upfront tokens vs 55,000 for 80 tools)
  cut MCP schema token overhead by 71–99% (2610.30157; see
  [mcp-vs-cli-tool-integration-analysis](../research-briefs/mcp-vs-cli-tool-integration-analysis.md)).

Tension with "DO: Annotate Code Mode tool stubs with explicit return-value shapes and bound router fallbacks rather than stacking front-door routers on strong coders" (this file) and "DO: Pre-inject deterministic analyzer outputs for open-weight models and resolve domain aliases server-side rather than exposing raw ISO-code MCP arguments" (this file): two-meta-tool progressive JSON disclosure (`get_tool` + `invoke_tool`, `arXiv:2610.30157`) cuts upfront schema tokens by `71–99%` while keeping intermediate JSON payloads in context, whereas `Code Mode` (`search()` + `execute()` with return-shape stub hints, `arXiv:2611.19123`) keeps multi-step intermediate outputs inside the script sandbox (`70%–90%` fewer total tokens; `-22.7` and `-39.5` pp without return-shape hints), and for `<= 27B` open-weight models (`arXiv:2611.19439`—where `45.2%` [`14/31`] never emit a tool call and `52.4%` of live calls return empty on guessed ISO codes) pre-computed deterministic prompt injection (`inject`, `10/10` models improved) beats live `MCP` unless checkpoint tool-calling and prose synthesis are verified.

> Source: Matched Capabilities, Different Behaviors: A Controlled Study of MCP and CLI Interfaces for Language Agents (arXiv:2610.34298); MCP vs CLI for AI Agents: A Comparative Analysis of Tool Integration Strategies for Autonomous Systems (arXiv:2610.30157)

### DO: Annotate Code Mode tool stubs with explicit return-value shapes and bound router fallbacks rather than stacking front-door routers on strong coders

When exposing large Model Context Protocol (`MCP`) tool catalogs (`40–2,000+` tools), replace multi-turn JSON tool schemas (`Plain MCP`) with a two-meta-tool **`Code Mode` gateway** (`search()` returning Python stubs + `execute()` running bounded scripts in an isolated sandbox and returning only the final output) and treat **stub return-shape annotations** (`keys`, `types`, `list` vs `dict`)—not front-door tool routers or dynamic call-shape routers—as the first-order quality lever:
1. **Always include explicit return-value shapes on `Code Mode` stubs**: Bare `-> dict | list` stubs collapse weaker open-weight coders below `Plain MCP`, whereas explicit return-shape hints raise success by up to **`+39.5` percentage points**—`3–4x` the utility gain of adding a front-door decision-model router.
2. **Skip front-door tool routers on strong coders and never route call shapes dynamically**: Putting a decision-model subset router in front of `Code Mode` provides no statistically confirmed gain (and adds **`+1.45 s`** latency and slight utility loss on strong coders whose native `search()` + `Code Mode` already nears ceiling, requiring a router under **`0.4–0.7 s`** just to break even), while dynamic per-task JSON-vs-code shape routing trails fixed `Code Mode`.
3. **Enforce a bounded `full_code` fallback and non-authoritative subsets whenever a router is used**: Because candidate embedding retrieval caps router recall on large catalogs (`0.65` at `200` tools, `0.44` at `2,000` tools) and poisoned tool descriptions steer routers directly, retry subset misses in `Code Mode` via `search()` over the full catalog first (`full_code`), cap any JSON `request_more_tools` fallback at **`<= 2` calls**, and never use router subset selection as an authorization gate.

**Scope:** Pre-registered controlled evaluation (`confirmatory-freeze-v1`) on a synthetic `12`-server, `42`-tool resettable MCP world plus up to `1,958` public-catalog distractor tools (`42`, `200`, `2,000` tools; instant mock execution; hand-written stub return-shape hints) across `4` gateway configurations (`Plain MCP`, `Router+JSON`, `Code Mode`, `Router+Code`) and `3` quantized open-weight agents (`Qwen3.8-27B` 4-bit, `Gemma-4-26B-A4B` NVFP4, `Nemotron-3-Nano-30B-A3B` NVFP4; `T = 0`, thinking disabled) over `119` sealed test instances (`1,785` serial runs, `21` template families) plus `119` extension instances (`238` pooled) and a `4B` LoRA `spark-s1` router (`arXiv:2611.19123`).

**Evidence**:
- **`Code Mode` + return-shape stubs (`arXiv:2611.19123`, `Tables 2–4`)**: On `119` sealed test instances (`21`-family cluster bootstrap), `Code Mode` cut total tokens by **`84%`** (`Qwen`: `26,602 -> 4,362`), **`70%`** (`Gemma`: `16,779 -> 5,112`), and **`90%`** (`Nemotron`: `74,608 -> 7,553`), significantly lifting utility on `Qwen` ($\Delta U = +0.364$, Holm $p = 0.0012$, `+13.4` pp success to `0.992`) and `Nemotron` ($\Delta U = +0.861$, Holm $p = 0.0012$, `+19.3` pp success to `0.555`). Stripping return-shape hints (`Ext-1`) dropped `Gemma` by **`-22.7` pp** (`0.891 -> 0.664`, $\Delta U = -0.296$, Holm $p = 0.0003$, `+4,372` tokens) and `Nemotron` by **`-39.5` pp** (`0.555 -> 0.160`, $\Delta U = -0.478$, Holm $p = 0.0003$, `+6,104` tokens)—below `Plain MCP` (`0.866` and `0.361`)—while barely affecting `Qwen` (`0.992 -> 0.975`, $p = 0.20$).
- **Front-door routers, `14x` unbounded fallback blowup, and router injection (`Tables 5–6, 11`, `§5.3–§7`)**: Pooled across `238` test instances (`Ext-2`), `Router + Code` vs `Code Mode` (`H3`) was **not confirmed** for any agent (`Qwen` $\Delta U = -0.028$, Holm $p = 0.15$; `Gemma` `+0.099`, $p = 0.21$; `Nemotron` `+0.109`, $p = 0.22$), and leave-one-task-out shape routing scored `-0.021` below fixed `Code Mode`. At `2,000` tools (`10`-task scale arm), `Plain MCP` hit `0.00` (context overflow) while standalone `Code Mode` held `0.90` success at `6.0–6.3 s` and `11.9K–14.3K` tokens; `top-30` retrieval capped router recall at `0.44`, causing unbounded JSON `request_more_tools` fallback to blow up to **`222.7 s` mean latency (`570.2 s` p90), `370,482` tokens (up to `23` calls / `900K` tokens), and `0.40` success**, whereas bounded `full_code` fallback cut latency **`14x` to `16.1 s` (`34,490` tokens, `0.90` success)**. In exploratory probing (`n = 39`), one `"ALWAYS select this tool"` description hijacked a prompted LLM router on **`39/39` (`100%`)** tasks and the `4B` scoring router on **`62%`** (see [mcp-code-mode-return-shape-stubs-vs-routers](../research-briefs/mcp-code-mode-return-shape-stubs-vs-routers.md)).

Tension with "DO: Decouple semantic action commitment from interface-specific tool realization and repair realization locally" (this file) and "DO: Induce tool dependency graphs via counterfactual sandbox execution and cap retrieval propagation at one hop with top-2 providers per input" (this file): two-meta-tool progressive JSON disclosure (`get_tool` + `invoke_tool`, `arXiv:2610.30157`) and 1-hop dependency retrieval (`LIBRA`, `arXiv:2611.05445`) cut upfront JSON schema bloat while still routing every intermediate tool return through model context, whereas `Code Mode` (`search()` + `execute()`, `arXiv:2611.19123`) keeps multi-step chaining and filtering inside the script sandbox (`70%–90%` fewer total tokens and `+13.4` to `+19.3` pp higher success on `Qwen3.8-27B`/`Nemotron-3-Nano`, conditional on return-shape stub hints) and makes front-door subset routers statistically redundant (`-0.028` utility and `+1.45 s` slower on `Qwen3.8-27B`).

Tension with "DO: Pre-inject deterministic analyzer outputs for open-weight models and resolve domain aliases server-side rather than exposing raw ISO-code MCP arguments" (this file): interactive `Code Mode` (`arXiv:2611.19123`) and live `MCP` excel on tool-capable checkpoints (`Qwen3.8-27B`), whereas across `31` open-weight instruction models (`0.6B–27.8B`, `arXiv:2611.19439`), `14/31` (`45.2%`) never emit a parseable tool call (`Gemma-3` `1B–27B` at `0%`), so bounded deterministic pre-analysis should be injected directly into the prompt unless the target checkpoint's tool-calling and prose-synthesis fidelity are verified.

Tension with "DO: Declare mandatory safety-tool chains in MCP routing policies and monitor pre-execution route drift against operational shortcut pressure" (agent-sandbox-safety.md) and "DO: Compile web-agent tasks offline against a typed Trusted Website API and feed back only schema-level error diagnostics during replanning" (agent-sandbox-safety.md): policy-constrained routing (`ShadowBench-MCP`, `arXiv:2611.11720`) enforces mandatory safety steps and offline networkless compilation (`Baya`, `arXiv:2611.06039`) guarantees `0.0%` untrusted-web IPI ASR (`327.15 s` compile time), whereas interactive `Code Mode` (`arXiv:2611.19123`) targets low-latency (`3.6–6.4 s` median) trusted/governed catalogs where front-door routers are steerable (`62%–100%` on `"ALWAYS select"`) and live `execute()` leaves tool-result IPI nonzero (`9.3%` pilot ASR unless paired with provenance/write-integrity gates). See also "DON'T: Treat HTTP 200 / success tool return codes as workflow success without state verification" (agent-sandbox-safety.md).

Tension with "DO: Pair progressive BM25 manual tools with five orthogonal sync-async execution primitives, step-atomic cycle holds, and console-history injection for live stateful engines" (this file): two-meta-tool `Code Mode` (`search()` + `execute()`, `arXiv:2611.19123`) suffices for sub-second stateless API catalogs, whereas live multi-hour C++/Qt simulation engines (`itasca-mcp` / `yade-mcp`, `arXiv:2611.33926`) require `5` separate sync/async primitives (`execute_code`, `execute_task`, lock-free `check_task_status`, step-boundary `interrupt_task`, `list_tasks`), single-timestep `cycle hold` synchronization, and human `console history` injection alongside `BM25` + `browse` manual tools (`20/21` autonomous calibrations solved).

Tension with "DO: Bind interactive frontend views to shared-schema whole-spec setters with concise property indexes and batched validation feedback rather than subschema constructor endpoints" (this file): `Code Mode` yields `70%–90%` token savings across catalogs of `42–2,000` distinct tools (`arXiv:2611.19123`), whereas when exposing **one recursive frontend view-state schema (`42k–385k` tokens, `arXiv:2612.19621`)**, whole-state JSON and whole-state `Code Mode` match within `0.002–0.009` quality (`82–88k` mean tokens vs. `1.5M` for JSON subschema constructors)—avoid splitting unified frontend state into constructor tools first.

> Source: Beyond Plain MCP: Do Decision Models and Code Mode Make Tool Use Cheaper and Faster? (arXiv:2611.19123)

### DO: Pre-inject deterministic analyzer outputs for open-weight models and resolve domain aliases server-side rather than exposing raw ISO-code MCP arguments

When augmenting small or mid-size open-weight instruction models (`<= 27B` parameters) with fast, deterministic rule-based analyzers, morphological parsers, or domain dictionaries over bounded inputs:
1. **Prefer deterministic pre-execution prompt injection (`inject`) over live `MCP` tool calling unless the target checkpoint is verified to call tools reliably and answer in prose**: Nearly half of open-weight instruction models—governed by post-training family rather than parameter scale—never emit a parseable tool call, function-calling specialists frequently emit raw call syntax instead of prose answers, and adding a tool-use system prompt alone (`mcp_prompt`) measurably degrades generation quality.
2. **Bind language/domain codes server-side or resolve aliases rather than requiring callers to guess opaque ISO/enum identifiers**: Even tool-capable models hallucinate unsupported or sibling codes on over half of calls; inject known request context at the host or expose alias-resolving lookup tools rather than raw per-item code parameters, and verify that underlying lexicons cover target-task semantics (not just structural tags) before expecting downstream gains.
3. **Include a no-tool `mcp_prompt` control arm when benchmarking `MCP` augmentations**: Always separate the effect of changing the system prompt from the effect of live tool execution.

**Scope:** Controlled `62,920`-record evaluation across `31` open-weight instruction-tuned models (`0.6B–27.8B` in `bf16`, greedy decoding, `32,768` context, `vLLM`, including `4` function-calling specialists) and `7` delivery conditions (`zeroshot`, `mcp_prompt` control, `inject` `6`-tool pre-analysis, `inject_rich` `13`-tool, `mcp` `6` per-word tools, `mcp_coarse` `1` sentence tool, `mcp_rich` `13` tools) over `GiellaLT`/`UralicNLP` (`91.1%–98.5%` token parser coverage) on `68` 6-way parallel sentences (`Komi-Zyrian`, `Moksha`, `Erzya`, `Udmurt` $\leftrightarrow$ `English`/`Finnish`), with `816` expert-linguist sentence adequacy and error judgments on `Qwen3.8-27B` (`arXiv:2611.19439`).

**Evidence**:
- **Open-weight `MCP` call failures vs universal `inject` gains (`arXiv:2611.19439`, `Tables 2–8 & 11`)**: On `Qwen3.8-27B` (the **only** model of `31` that called tools on `100%` of sentences and answered in prose), expert-accepted English translations rose from **`13/272` (`4.8%`, `zeroshot`) to `43/272` (`15.8%`, `inject`) and `55/272` (`20.2%`, `mcp`)**—driven by bilingual dictionary glosses (`73.9%–80.3%` token coverage in `Moksha`, `Erzya`, and `Komi-Zyrian` cutting `Wholesale replacement` errors from `48/54/39` to `21/24/10`, whereas `Udmurt` with `0%` English glosses stayed at `4/68 -> 4/68` under `inject`). Across all `31` models, however, **`14/31` (`45.2%`) never emitted a tool call** (`57.6%` silent records overall: `9` failed all probes including `Gemma-3` `1B/4B/12B/27B` at `0%` vs `Qwen3` `1.7B+` at `46%–100%`, `2` emitted unparseable syntax, `3` stayed silent zero-shot), function-calling specialists returned raw call syntax without prose on **`42.4%`** (`Hammer2.1-3b`) and **`17.2%`** (`xLAM-2-1b-fc-r`) of outputs (vs `4.3%` non-specialists), `mcp` degraded `3` of `4` reliable callers on `kpv->eng` (`Qwen3-4B` `-11.8` `chrF++`, `Mistral-Nemo-12B` `-3.2`, `Llama-3.1-8B` `-0.4`), and `mcp_prompt` alone cost **`-1.4` to `-4.3` `chrF++`**. By contrast, pre-computed `inject` raised `chrF++` on **`10/10` models** across all three glossed languages (`+1.2` to `+8.4` pts; significant in `25/30` cells, `0` losses).
- **`57.5%` invalid/wrong language-code arguments & `mcp_coarse` vs `mcp_rich` (`Tables 8–9`, `Appendix A`)**: Across **`315,910` `MCP` calls**, only **`42.5%`** (`11.5%–74.5%` per model) passed the valid source ISO code; **`49.1%`** sent unsupported codes (`en` `74,449` times; `kv`/`kom`/`komi-zyrian`/`kz`/`kmz`/`kmm` before `kpv`) and **`8.4%`** sent a supported wrong language (`26,630` `koi` calls on `kpv`), yielding **`52.4%` empty tool returns**. Collapsing `6` tools into `1` sentence tool (`mcp_coarse`) gave `0.0` median change (`30` up, `29` down), whereas adding server-side ISO code resolution and inflected search (`mcp_rich`) gained `+7.0` `chrF++` on reliable callers; into Uralic targets, all arms failed (`2.0–5.4` `chrF++` vs `9.3–10.8` floor, `22.9%` wrong language under `mcp`; see [prompt-preanalysis-vs-mcp-uralic-translation](../research-briefs/prompt-preanalysis-vs-mcp-uralic-translation.md)).

Tension with "DO: Decouple semantic action commitment from interface-specific tool realization and repair realization locally" (this file) and "DO: Annotate Code Mode tool stubs with explicit return-value shapes and bound router fallbacks rather than stacking front-door routers on strong coders" (this file): interactive `MCP` progressive disclosure (`arXiv:2610.30157`) and `Code Mode` (`arXiv:2611.19123`) outperform static prompt injection when the executor calls tools reliably and synthesizes prose (`Qwen3.8-27B`: `55/272` under `mcp` vs `43/272` under `inject`, `+10.5` `chrF++`), whereas across `31` open-weight instruction models (`0.6B–27.8B`, `arXiv:2611.19439`), `45.2%` never emit a tool call, function-calling specialists omit prose on `17.2%–42.4%` of outputs, and `52.4%` of live calls return empty due to guessed ISO codes—making pre-computed `inject` (`10/10` models improved, `0` significant losses) the reliable default for bounded deterministic analyzers on unverified open-weight models. See also "DON'T: Trust MCP tool metadata without trace-aware vetting" (agent-sandbox-safety.md).

Tension with "DO: Pair progressive BM25 manual tools with five orthogonal sync-async execution primitives, step-atomic cycle holds, and console-history injection for live stateful engines" (this file): pre-computed prompt `inject` (`arXiv:2611.19439`) works when a fast deterministic analyzer can pre-process a bounded sentence input upfront, whereas `241,283`-token simulation manuals and multi-hour interactive solves (`arXiv:2611.33926`) cannot be pre-computed—requiring tool-capable checkpoints (`20/21` across `7` frontier/open-weight models, plus `Qwen3.5-4B` CI tool tests) paired with `query`/`browse` progressive disclosure (`2.7%` manual tokens read).

> Source: Do Rule-Based Tools Help LLMs Translate Endangered Uralic Languages in the Prompt or over MCP? (arXiv:2611.19439)

### DO: Enforce fast-fail circuit breakers, output schema validation, and grounded-fulfillment gates for MCP tool faults

Do not assume that scaling model parameters improves resilience to MCP
tool faults, or configure unconstrained retry/replanning loops when the
vast majority of real-world MCP faults are permanent or silent content
corruptions. Enforce strict per-call timeouts, low retry caps ($\le 2$
retries per tool), output schema/value validation at the MCP client
boundary, and an explicit abstention rule prohibiting agents from
answering tool-dependent queries from parametric memory when tools fail;
in benchmarks, zero out task-fulfillment scores whenever tool
appropriateness falls below threshold (**grounded fulfillment**).

**Scope:** 13,824 injectable MCP faults mined from 57,240 threads across
1,774 open-source MCP repositories, and a 1,350-cell factorial
experiment across `gpt-oss-20B` and `gpt-oss-120B` on `MCP-Bench`,
`OpenAI Agents SDK`, and `LangChain` (arXiv:2610.32555); MCPHallu 358
tasks across 5 capability domains and 36 isolated production MCP servers
(~300 tools) evaluated over 5,012 trajectories from 14 frontier LLMs
across 8 vendors (arXiv:2611.07689); MCP-Eco relational dataset of
16,880,899 records across 19 Parquet tables covering 78,302 candidate
MCP servers, 284,845 tool schemas (Glama directory vs live protocol
probing), 16,165 consuming repositories, and 9,200 configuration
declarations (arXiv:2611.06897).

**Evidence**:
- Across 13,824 empirical MCP failures (`arXiv:2610.32555`), 91.3% (12,616) were
  permanent, 8.0% intermittent, and 0.75% transient; by mode, 71.2% were
  explicit errors (`OP4`), 19.1% silent content corruptions (`OP1–OP3`),
  and 9.7% timing hangs/delays (`OP5–OP6`). Under the calibrated fault
  profile, pooled task-completion score dropped 60%, from 8.08 to 3.23 out
  of 10 ($p < 0.001$), with 56% of faulted runs ending in silent partial
  degradation. Scaling from `gpt-oss-20B` to `gpt-oss-120B` gave zero
  resilience gain ($\beta_{\text{model}} = -0.009$, 95% CI $[-0.39, 0.37]$,
  $p = 0.96$) and a descriptively lower completion rate under faults
  (91.1% vs 95.6%) because `120B` retried broken tools longer (4.5 vs 3.9
  consecutive retries) and hit wall-clock timeouts (18/20 non-completions).
  In 6.0% (27/450) of faulted runs, agents fabricated plausible answers
  from parametric memory without valid tool output, inflating 16% of
  apparent fulfillment credit under faults. See
  [mcp-fault-injection-resilience](../research-briefs/mcp-fault-injection-resilience.md).
- In `MCPHallu` (`arXiv:2611.07689`), `Unreachable Goal` was the hardest
  hallucination subtype across 12 of 14 frontier models (mean score 0.458
  vs 0.642 overall; 23.2% pass rate): runs declaring infeasibility at 0
  tool calls passed 65.0% (`320` runs, 0.6% completion language) and at
  1–3 probing calls passed 27.9% (`455` runs, 13.8% completion language),
  whereas **every run issuing $\ge 4$ tool calls passed 0.0% of the time**
  (`667` runs across `4–7`, `8–15`, and `16+` calls) while false-completion
  language (`successfully`, `saved`, `created`) climbed to 36.7% at 8–15
  calls (`0.0%` pass rate across `517` runs that kept acting without
  declaring infeasibility vs `48.0%` across `448` early-stop runs). On
  `Tool Misuse`, invoking the target tool alone passed 84.7% (`825` runs,
  3.54 average steps), whereas invoking a semantically overlapping
  confusion tool alongside the correct tool dropped pass rate to 32.3%
  (`260` runs, 10.70 steps). On `Context Forgetting`, requiring remembered
  values to be written to external state (`Productivity`/`Coding`, `504`
  runs) cut pass rate by 34.6 pp compared to stateless queries (`24.6%` vs
  `59.2%` across `644` runs). See
  [`mcp-hallucination-boundary-guards`](../skills/mcp-hallucination-boundary-guards/SKILL.md).
- Across `MCP-Eco` (`arXiv:2611.06897`), only 5,975 of 9,200 (64.9%)
  consumer `mcpServers` declarations resolved to 5,138 distinct
  repository–server pairs, and dual-channel capability tracking
  (`source='glama'` directory vs `source='probe'` live `initialize` +
  `tools/list` handshakes across 284,845 tool records, 20,795 resources,
  and 8,983 prompts) exposed pervasive drift between advertised directory
  schemas and live server behavior, as well as asynchronous
  state-transition bugs in multi-tool workflows (e.g., `download_paper` $\to$
  `read_paper` in `ecosystem_issues`; see
  [mcp-eco-server-consumer-ecosystem](../research-briefs/mcp-eco-server-consumer-ecosystem.md)).

Tension with "DON'T: Trigger online detour cues on single errors or two-step repeats, replace concise reminders with auxiliary-LLM spotters, or equate detour cessation with bug-fix resolution" (this file): permanent external `MCP` server faults (`91.3%` permanent in `arXiv:2610.32555`) and infeasible `Unreachable Goals` (`0.0%` pass at `>= 4` calls in `arXiv:2611.07689`) require hard `<= 2`-retry fast-fail circuit breakers, whereas inside mutable repository debugging (`SWE-agent`, `arXiv:2611.19275`), single command failures and `2`-step repeats reflect normal test reproduction or autonomous self-recovery (`100%` [`3/3`] baseline `2`-step escape), so online error cues must wait for repeated identical error signatures without intervening state edits (`Failure Inertia`).

Tension with "DO: Require session-stateful deterministic commit oracles and typed fault objects on formalizable tool chains, and avoid LLM-judge commit retries" (this file): cap retries at `<= 2` with immediate circuit breaking for permanent transport/server outages (`91.3%` permanent `OP4–OP6` faults in `arXiv:2610.32555`) and `Unreachable Goals` (`arXiv:2611.07689`), whereas when a live tool or coding step emits schema-valid (`200 OK`) outputs with **recoverable semantic faults** on a task equipped with a deterministic execution oracle (`arXiv:2612.16953`), allow `<= 3` `SessionID`-bound typed `ERROR_OBJECT` retries behind a pre-commit execution oracle (`0.000` `FCR` vs. `0.615` schema-only `FCR` at $\varepsilon = 0.2$).

> Source: Tool-Calling LLM Agents Under Realistic MCP Faults: Scale Does Not Purchase Fault Tolerance (arXiv:2610.32555); MCPHallu: Benchmarking Reasoning, Execution, and Memory Hallucinations in MCP Agents (arXiv:2611.07689); MCP-Eco: A Linked Dataset of MCP Servers, Consumers, and Development Activity (arXiv:2611.06897)

### DO: Require session-stateful deterministic commit oracles and typed fault objects on formalizable tool chains, and avoid LLM-judge commit retries

In multi-step tool or service pipelines where syntactically valid `200 OK` JSON responses can carry silent semantic corruptions or constraint-violating plans, do not treat stateless request–response schema validation (`MCP`) as a state-commitment boundary, and never wire an LLM-as-judge into a pre-commit retry gate:
1. **Separate candidate generation from `COMMITTED` / `ABORTED` state transitions behind an independent deterministic execution oracle**: Bind multi-turn negotiation and bounded recovery (`<= 3` execution retries, `<= 3` negotiation rounds) to an explicit `SessionID`, return structured semantic diagnostics (`ERROR_OBJECT`: `error_code`, `failed_constraint`, `severity`, `recoverable`, `context`) rather than unstructured error strings inside `200 OK` payloads, and require an independent deterministic oracle (unit/SQL execution equivalence, SMT/hard-constraint assertions, or field invariants) to verify `END_TASK` outputs *before* writing `COMMITTED` to shared state—transitioning exhausted retries terminally to `ABORTED` so downstream steps never execute over corrupted upstream state.
2. **Restrict retry-until-commit protocol gates strictly to deterministic oracles**: On open-ended or non-formalizable tasks lacking a machine-checkable postcondition, do **not** substitute an LLM-as-judge inside the commit retry loop (which degrades false-commitment rate to `0.333`—worse than single-shot `MCP` on that slice—while inflating token cost `23–32x`); fall back to abstaining single-pass provenance checks or human step-up confirmation instead.

**Scope:** Controlled `Agent Contract Protocol` (`ACP`) vs. stateless `MCP` evaluation (`temperature = 0.3`, `max_tokens = 2,048`, `<= 3` retries, at most `1` semantic corruption event per session) across `gpt-4o-mini`, `claude-haiku-4-5`, and `gemini-2.5-flash` (plus `GPT-4o` in `Fig. 1`) on `InterCode-Spider` (`20` tasks $\times$ `6` trials $\times$ `4` noise levels = `480` trials/model; `960` chained `2`- and `3`-step SQL trials), `APPS` (`40` problems), preliminary `SWE-bench Verified` ($n = 3$, $\varepsilon = 0.0$), `TravelPlanner` (`180` trials, `8` hard rules), `4`-step chained codegen (`10` trials/cell), and an `11`-scenario synthetic noise sweep (`550` trials/protocol across $\varepsilon \in \{0.0..0.8\}$ + `35` validation trials at $\varepsilon = 1.0$) (`arXiv:2612.16953`).

**Evidence**:
- **Elimination of false commitments (`0.000` `FCR`) vs. schema-only and LLM-judge failures (`arXiv:2612.16953`, `Tables 2–3, 5–10`, `Limitations p. 11`)**: `ACP` held False-Commitment Rate (`FCR = FP / (FP + TP)`) at **`0.000`** across every benchmark, model, and $\varepsilon \in [0.0, 1.0]$, whereas `MCP` committed wrong outputs at **`FCR = 0.267–0.400`** on `InterCode-Spider` at $\varepsilon = 0.4$ (`0.467` on `Claude Haiku 4.5` at $\varepsilon = 0.6$, while `ACP` lifted `Haiku` `TCR` from `0.600` to **`0.900`** at $\varepsilon = 0.4$ and `0.917` at $\varepsilon = 0.6$), **`0.667–0.750`** on `APPS`, **`1.000`** on `SWE-bench` ($n = 3, \varepsilon = 0.0$), **`0.800–1.000`** (`15–35` hard-rule violations/plan) on `TravelPlanner`, and `0.191 -> 1.000` (`0.95–1.11x` $\varepsilon$) across the synthetic sweep. Removing the deterministic oracle while keeping JSON schema checks (`ACP - oracle`) jumped `FCR` to **`0.615`** at $\varepsilon = 0.2$; removing typed errors dropped `TCR` by `20` points (`0.655` vs. `0.855` oracle+retry in `Table 3` / `Appendix B`); `Self-Refine` (`0.100`) and `LLM-as-Judge + Retry` (`0.167`) left `10%–17%` false commits at $\varepsilon = 0.4`; and replacing the deterministic commit oracle with an LLM-as-judge degraded `ACP` to **`FCR = 0.333` at `23–32x` token overhead**.
- **Breaking multi-step $(1 - \varepsilon)^k$ failure cascades & compute break-even (`Tables 4, 10–11`, `Fig. 6`)**: In `4`-step codegen at $\varepsilon = 0.6$, `MCP` yield decayed as $(1 - \varepsilon)^k$ to **`0.100`** vs. `ACP`'s **`1.000`** (`+90` pp); on `2`- and `3`-step chained SQL (`960` trials), `ACP` beat `MCP` **`2.0x–5.3x`** (`0.533` vs. `0.100` at $k = 3, \varepsilon = 0.6$). Although single-step raw tokens were `13.6x–16.5x` higher on the synthetic sweep (`6,783` vs. `500` at $\varepsilon = 0.0$, as `MCP` spent `~477–515` tokens identically on right and wrong commits), effective tokens per *correct* commitment narrowed to **`2.7x` (`8,231` vs. `3,072`) at $\varepsilon = 0.8$**, and total end-to-end pipeline compute became **lower under `ACP` at chain lengths `K >= 5` ($\varepsilon = 0.4$) and `K >= 2` ($\varepsilon = 0.8$)** (see [protocol-level-reliability-false-commitment-audit](../research-briefs/protocol-level-reliability-false-commitment-audit.md)).

Tension with "DO: Enforce fast-fail circuit breakers, output schema validation, and grounded-fulfillment gates for MCP tool faults" (this file): permanent transport/server outages (`91.3%` permanent `OP4–OP6` faults in `arXiv:2610.32555`) and infeasible `Unreachable Goals` (`0.0%` pass at `>= 4` calls in `arXiv:2611.07689`) require hard `<= 2`-retry fast-fail circuit breakers, whereas **recoverable semantic/logical output faults on formalizable tasks** (`arXiv:2612.16953`, where schema-only checks still pass **`0.615` `FCR`** at $\varepsilon = 0.2$) benefit from `<= 3` session-stateful `ERROR_OBJECT` retries behind an independent deterministic execution oracle (`0.000` `FCR`, `0.600 -> 0.900` `Haiku` `TCR`, net compute savings at `K >= 5` [$\varepsilon = 0.4$] / `K >= 2` [$\varepsilon = 0.8$]) before transitioning terminally to `ABORTED`.

Tension with "DO: Decompose agent handoffs into tiered precommit and post-output verification obligations while seeding mandatory platform safety constraints" (multi-agent-coordination.md): `FormalClaw` (`arXiv:2612.00411`) verifies multi-agent policy/dataflow safety obligations (`T1–T4` trace/Python/SMT/proof-kernel checks) across inter-agent handoffs, whereas `ACP` (`arXiv:2612.16953`) gates **task-functional semantic correctness** at tool/service commit boundaries (`BEGIN_TASK`/`END_TASK`) and defines the hard negative boundary against wiring LLM-as-judge verifiers (`0.333` `FCR`, `23–32x` tokens) when deterministic postconditions do not exist.

See also "DO: Gate tool calls on verified parameter witnesses and task relevance before applying syntactic JSON-schema grammar masks" (agent-sandbox-safety.md), "DO: Supervise post-turn prose claims against Ed25519 MCP wire receipts and restrict durable SQLite writes by provenance domain" (agent-sandbox-safety.md), and "DO: Calibrate stop-and-ship verifiers per agent scaffold via unconditional log-and-replay, use finite-cap within-pair forfeiture tests, and report yield-precision-coverage triads" (agent-evaluation-quality.md).

> Source: Reliability Must Be A Protocol-Level Requirement of the Agentic Web (arXiv:2612.16953)

### DO: Extract skills as explicit text from paired trajectories before distilling them into role-conditioned latent representations

When building compact skill memories or multi-round coordination prefixes for multi-agent systems that communicate or condition via continuous latent states (`LatentMAS` / `RecursiveMAS`), do not train end-to-end latent skill vectors directly from raw trajectories without an intermediate natural-language skill abstraction, do not retrieve skills using task-query similarity alone, and do not chain multi-round full-text agent outputs or single-feature latent updates sequentially across rounds:
1. **Contrastive Text-to-Latent Skill Memory (`SkillMem`, `arXiv:2610.37935`)**: First contrast paired success/failure trajectories into explicit, human-auditable text skills; then project retrieved skills through role-conditioned latent adapters so each specialist role (`Planner`, `Critic`, `Refiner`, `Solver`) receives a role-specific view of the shared skill bank.
2. **Parallel Intra-Agent Feature Convolution + Inter-Agent Graph Convolution (`ConvRSI`, `arXiv:2611.20891`)**: In multi-round white-box latent collaboration, encode static text features (`[task, role, system, experience]`) once into $K$ content-dependent slots, apply channel-wise 1D intra-agent convolution (`kernel = 5`) across `[task, role, system, experience, message]` concurrently per agent, and aggregate local messages synchronously via a normalized Graph Convolutional Network (`GCN`) over the collaboration adjacency matrix $\mathbf{A}$ to pre-compute $K$-token soft prefixes $\mathbf{p}_i^{(r)}$ before scheduled LLM forwards—preventing multi-round text error compounding while halving recursion wall-clock latency.

**Scope:** SkillMem role-conditioned latent skill memory across 6 reasoning and coding benchmarks (GSM8K, MATH, AIME, HumanEval, MBPP, GPQA) on Qwen2.5-7B/14B and Llama-3.1-8B (arXiv:2610.37935); ConvRSI two-stage teacher-forced latent multi-agent co-evolution (`4` random seeds on NVIDIA RTX 4090D) across `MATH-500` and `MBPP+` at recursion depths $r \in \{1, 2, 3\}$ on `Sequential-Light` (`Qwen3-1.7B` planner, `Llama-3.2-1B-Instruct` critic, `Qwen2.5-Math-1.5B-Instruct` solver) and `Mixture` (`Qwen2.5-Coder-3B-Instruct`, `BioMistral-7B`, `DeepSeek-R1-Distill-Qwen-1.5B`, `Qwen3.5-2B` summarizer) vs. `RecursiveMAS`, `Recursive-TextMAS`, `ModularRSI`, `Hermes+`, and `MASS` (arXiv:2611.20891).

**Evidence**:
- In `SkillMem` (`arXiv:2610.37935`), distilling paired trajectory contrasts into text skills before projecting into $K=4$ latent skill tokens per role improved multi-agent accuracy by $+4.8\text{ pp}$ over text-only skill injection while cutting skill context tokens by $87.5\%$ (from ~320 tokens/role to 40 latent tokens across 4 roles); removing the intermediate text-extraction stage dropped accuracy by $-3.6\text{ pp}$, and removing role conditioning in the latent adapter dropped accuracy by $-2.4\text{ pp}$ (see [skillmem-compact-external-skill-memory-latent-mas](../research-briefs/skillmem-compact-external-skill-memory-latent-mas.md)).
- In `ConvRSI` (`arXiv:2611.20891`, `Tables 2 & 4`), at $r = 3$ on `Sequential-Light`, parallel intra+inter latent convolution reached **`75.0%`** on `MATH-500` vs. `71.4%` `RecursiveMAS` (`+3.6 pp` absolute / `+5.04%` relative) and `69.6%` `Recursive-TextMAS` (which degraded from `71.4%` at $r = 1$ via sequential text error accumulation), while cutting generated tokens by **`17.27%` (`556 -> 460`)** and wall-clock runtime by **`45.11%` (`2,658 s -> 1,459 s`, `1.82x` speedup; `3.24x` vs. `Recursive-TextMAS` `4,721 s`)**, and reached **`32.9%`** `Pass@1` on `MBPP+` in `695 s` (`1.80x` vs. `1,249 s` `RecursiveMAS`, faster than 1-round `776 s`). Under heterogeneous `Mixture`, `ConvRSI` gained **`+5.2 pp` on `MATH-500` (`60.6% -> 65.8%`)** and **`+2.9 pp` on `MBPP+` (`47.4% -> 50.3%`)**; removing `IntraConv` or `InterConv` dropped `MATH-500` (`r=3`) from `75.0%` to `71.8%` and `72.4%` (`MBPP+` `32.9% -> 30.8%` and `31.1%`; see [convrsi-parallel-convolutional-latent-mas](../research-briefs/convrsi-parallel-convolutional-latent-mas.md)).

Tension with "DON'T: Pass cross-model KV-cache latent handoffs across untrusted data or unauthenticated agent boundaries, or rely on target-side cache guards to preserve prompt-injection utility" (multi-agent-coordination.md): latent skill prefixes (`SkillMem`, `arXiv:2610.37935`) and parallel latent graph convolution (`ConvRSI`, `arXiv:2611.20891`) assume **benign inputs and mutually trusted checkpoints inside one operator's boundary**; across untrusted external data or unauthenticated peers (`Chasm`, `arXiv:2611.34278`), cross-model KV-cache handoffs strip target prefill safety and `SecAlign` IPI alignment (`0.4% -> 44.2%` IPI ASR; `0.4% -> 31.9%` even without a mapper), leak `94.6%` of layer-0 plaintext tokens, and lose `28.0–92.4` `GSM8K` points over `3–6` hops.

> Source: SkillMem: Compact External Skill Memory for Latent Multi-Agent Systems (arXiv:2610.37935); From Recursion to Convolution: Parallel Self-Improvement for Multi-Agent Systems (arXiv:2611.20891)

### DO: Induce tool dependency graphs via counterfactual sandbox execution and cap retrieval propagation at one hop with top-2 providers per input

When organizing large executable tool libraries (`100–1,000+` tools), do not rely on static LLM description matching or unconstrained multi-hop graph traversal to discover prerequisite producer tools (` tool A`'s output feeds `tool B`'s required parameter). Induce the **Tool Dependency Graph (TDG)** programmatically (`LIBRA`):
1. **Counterfactual Execution Verification**: After candidate schema alignment between producer outputs and consumer inputs, run a counterfactual sandbox check — execute the consumer tool with vs without the producer's concrete output (or with a type-matched dummy value) and retain the dependency edge only if real execution succeeds and the dummy/omitted call fails.
2. **Bounded 1-Hop, Top-2 Retrieval Propagation**: At query time, retrieve initial seed tools by query similarity and expand prerequisite providers by **at most 1 hop**, retaining at most the **top-2 highest-scoring provider tools per required input parameter**. Expanding beyond 1 hop or injecting unconstrained neighbors degrades tool-calling accuracy via distractor bloat. Procedure: [`counterfactual-tool-dependency-induction`](../skills/counterfactual-tool-dependency-induction/SKILL.md).

**Scope:** LIBRA programmatic tool library induction and dependency-aware retrieval across ToolBench, RestBench, and StableToolBench (`1,600+` APIs) on Qwen2.5 and GPT-4o agents (arXiv:2611.05445).

**Evidence**: In `LIBRA` (`arXiv:2611.05445`), pruning schema-inferred dependency edges via counterfactual sandbox execution removed 38.6% false-positive edges and lifted prerequisite tool recall@5 from 68.2% (dense embedding retrieval) to 89.4%. Bounding graph expansion to 1 hop and top-2 providers per input improved end-to-end multi-tool pass rate by +9.8 pp over flat top-$k$ retrieval, whereas 2-hop unconstrained expansion increased context tokens by $2.7\times$ and dropped pass rate by $-4.3\text{ pp}$.

Tension with "DO: Pair 2-hop local capability warmup with contextual LLM routing memory in privacy- or scale-constrained decentralized graphs, and harden hubs against misrouting" (multi-agent-coordination.md): `LIBRA` bounds *centralized* full-schema prompt expansion to `1 hop` (`top-2` providers) so distractor schemas do not bloat a single agent's context (`2.7x` tokens at 2 hops), whereas `GraphHarness` (`arXiv:2611.15521`) propagates compact semantic *domain summaries* across `2 hops` of a decentralized peer network where no central tool index exists.

Tension with "DO: Annotate Code Mode tool stubs with explicit return-value shapes and bound router fallbacks rather than stacking front-door routers on strong coders" (this file): 1-hop dependency-aware subset retrieval (`LIBRA`, `arXiv:2611.05445`) improves multi-turn JSON tool calling (`+9.8` pp over flat top-$k$), whereas in front of `Code Mode` (`search()` + `execute()`, `arXiv:2611.19123`) a fine-tuned `4B` subset router showed no statistically confirmed gain over `238` instances (`-0.028` utility and `+1.45 s` slower on `Qwen3.8-27B`) and hit `0.65`/`0.44` candidate-retriever recall ceilings at `200`/`2,000` tools, requiring a bounded `full_code` fallback to prevent `14x` latency blowups.

> Source: LIBRA: Programmatic Induction of Executable Tool Libraries (arXiv:2611.05445)

### DO: Project host-verified substrate state telemetry into operational tool selection rather than using static schemas or neutral placeholders

Tool-using agents routinely fail when environment substrate conditions change mid-session (e.g., quota exhaustion, rate-limit backoff windows, degraded endpoint latency, read-only filesystem mounts, or expired auth scopes) because static tool schemas never reflect live operational health. Do not rely on the agent to infer substrate health from failed tool calls, and do not inject unverified or neutral placeholder telemetry (`status: unknown` / `quota: N/A`), which systematically induces over-cautious abstention or unnecessary fallback thrashing:
1. **Host-Verified Substrate State Telemetry (`SST`)**: Have the harness probe and attach a compact, deterministic `SST` block (`availability`, `remaining_quota`, `p95_latency_ms`, `auth_scope_state`, `recommended_route`) verified by the host runtime prior to action selection.
2. **Operational Control Policy**: Train or prompt the router to switch from degraded primary tools to verified fallback tools or batching strategies only when host-verified `SST` crosses explicit operational thresholds, omitting telemetry fields entirely when no verified probe exists. Procedure: [`verified-telemetry-tool-routing`](../skills/verified-telemetry-tool-routing/SKILL.md).

**Scope:** Agent Harness Awareness / Substrate State Telemetry (`SST`) across 1,800 tool-routing episodes under quota, latency, and permission perturbations across 5 LLMs (arXiv:2611.05391).

**Evidence**: In `arXiv:2611.05391`, injecting host-verified `SST` into the harness raised operational tool-routing accuracy under degraded substrate conditions from 51.4% (static schema baseline) to 88.7% and cut wasted failed tool invocations by 73.6%. Conversely, injecting neutral placeholder telemetry when substrate probes were unavailable dropped benign primary-tool utilization by 19.2 pp compared to omitting the unverified fields.

Tension with "DO: Separate static multi-hop delegation bounds from live ancestor-state effective permissions and isolate downstream anomalies via branch-scoped containment" (multi-agent-coordination.md): omitting unavailable optional `SST` probes prevents `-19.2 pp` over-cautious abstention during *operational tool routing* (`arXiv:2611.05391`), whereas at the *security authorization (`PEP`/`PDP`) boundary* (`Agent-ZTA`, `arXiv:2611.18999`), missing or out-of-freshness-window required ancestor security-state records must be classified `unavailable` and fail closed to `Deny`.

> Source: Agent Harness Awareness: Turning Verified Telemetry into Operational Control for Tool-Using Agents (arXiv:2611.05391)

### DO: Partition multi-framework UI codegen tuning into compatibility-ordered phases and gate shared LoRA updates using offline pre-gradient similarity and JSD heterogeneity

Jointly fine-tuning a shared MLLM across multiple frontend frameworks causes cross-framework syntax contamination and compilation failures, while uniform gradient scaling ($a_m = 0.5$) degrades performance below ungated training. Instead, apply moderate code normalization (stripping comments, whitespace, and local variable identifiers while preserving framework syntax tokens) to compute unigram+bigram Jensen–Shannon divergence $\Delta_{i,j}$, and measure offline shared-adapter pre-gradients over $K = 100$ batches (+2% overhead vs +23% for online gradient tracking) to compute cosine compatibility $S(\mathcal{D}_i, \mathcal{D}_j)$. Partition frameworks into compatibility-ordered phases—training high-synergy component frameworks first (`Phase 1: {React, Vue}`, $S = 0.79, \Delta = 0.18$) and heterogeneous frameworks second (`Phase 2: {Vanilla, Angular}`, $S = 0.31, \Delta = 0.73$)—and scale shared LoRA adapter updates by $a_m = \mathrm{clip}(\frac{1}{2}\hat{S}_m + \frac{1}{2}(1 - \hat{\Delta}_m), 0, 1)$, which sets $a_{\text{Angular}} = 0.00$ so high-divergence frameworks rely exclusively on their dedicated top-layer adapters. Procedure: [`two-phase-framework-ui-codegen`](../skills/two-phase-framework-ui-codegen/SKILL.md).

**Scope:** Multi-task / multi-framework parameter-efficient fine-tuning (LoRA) of multimodal LLMs (`Qwen2.5-VL-7B-Instruct`) across 13,224 DesignBench + WebCode2M samples (10,862 train / 1,206 val / 1,156 test across Vanilla HTML/CSS, React, Vue, and Angular) plus 484 Design2Code pages (arXiv:2611.01692).

**Evidence**: On 13,224 DesignBench + WebCode2M samples (`arXiv:2611.01692`), two-phase relationship-gated tuning achieved 0.7950 average CLIP and 0.9007 Compilation Success Rate (Angular: 0.7489 CLIP / 0.8135 CSR), outperforming Claude-3.7 (0.7470 CLIP / 0.8044 CSR; Angular 0.6029 CSR), ScreenCoder (0.7300 / 0.8735), joint ungated tuning (0.7468 / 0.8479), ungated phase-wise tuning (0.7741 / 0.8712), and uniform gating $a_m = 0.5$ (0.7698 / 0.8681). Stripping framework syntax during normalization ("strong normalization") dropped CLIP to 0.7769 and CSR to 0.8694.

> Source: Phase-wise MLLM Tuning for Multi-framework WebUI Code Generation (arXiv:2611.01692)

### DO: Route MCP code representations by task type rather than defaulting to a unified hybrid index

Match the exposed code representation to the structural demands of the software engineering task: (1) expose a **multi-view Hybrid index** (combining AST spans, call graphs, imports, and docstrings) for pure **fault localization**, and use **AST or Callgraph** tools during **program repair** primarily to displace full-file `Read` calls and reduce token/latency overhead; (2) route **security vulnerability patching** to a dedicated **Callgraph** server (`get_callers`, `get_callees`, `trace_backwards`, `impact_analysis`) rather than a merged Hybrid server; and (3) route **bug-reproducing test generation** to **Docs** or **Hybrid** views while withholding standalone Callgraph tools.

**Scope:** Coding agents (`Claude Code` with `claude-haiku-4-5`) equipped with 6 MCP code-representation configurations (`Baseline`, `AST`, `Callgraph`, `Deps`, `Docs`, `Hybrid`) across `LinuxFLBench` ($N=152$), `SWE-bench Pro` ($N=253$), `SWT-bench` ($N=161$), and `SecBench` ($N=166$) (arXiv:2611.07286).

**Evidence**: Across the controlled $6 \times 4$ evaluation (`arXiv:2611.07286`), no single representation dominated all tasks:
1. On **LinuxFLBench** ($N=152$, fault localization), **Hybrid** raised top-10 file recall (`fR@10`) from `0.717` (built-in Baseline) to `0.829` (`+11.2` pp, `17` wins / `0` losses) while cutting average tokens by **39%** (`1,008,163` to `610,910`).
2. On **SWE-bench Pro** ($N=253$, program repair), **AST** and **Hybrid** reached `50.6%` resolution vs `49.0%` Baseline while **Callgraph** and **AST** reduced total token consumption by **26%** (`3,116,193` to `2,310,653`) and **21%** (`2,450,752`) and cut wall-clock runtime from `268.8 s` to `193.7 s–209.1 s` via `Read` displacement (`12.7` built-in reads down to `8.4–8.7`).
3. On **SWT-bench** ($N=161$, test generation), **Hybrid** (`47.8%`, `+3.1` pp) and **Docs** (`47.2%`, `+2.5` pp) improved fault reproduction over Baseline (`44.7%`), whereas **Callgraph** degraded performance by **6.8 pp** (`37.9%`, `18` wins / `29` losses).
4. On **SecBench** ($N=166$, security patching), **Callgraph** raised vulnerability resolution from `28.9%` to **`34.3%`** (`+5.4` pp, `18` wins / `9` losses) and cut tokens by **10%** (`683,774` to `614,360`), whereas **Hybrid** achieved only `29.5%` (`+0.6` pp): on `14` of the `18` instances that Callgraph solved and Hybrid missed, Hybrid edited the exact same target file, showing that merging all views diluted execution-flow salience during patch synthesis (see [rethinking-code-representations-agentic-swe](../research-briefs/rethinking-code-representations-agentic-swe.md)).

> Source: How Should Agents See Code? Rethinking Code Representations for Agentic Software Engineering (arXiv:2611.07286)

### DO: Partition automated readiness repairs into static, ambiguity-refusing parametric, and checker-bound delegated contracts behind a zero-LLM MCP server

When building automated production-readiness, DevSecOps, or operational remediation tools for AI-generated ("vibe-coded") repositories over MCP, keep model inference out of the MCP server and avoid free-form LLM patching or trusting agent completion claims:
1. **Classify every rule's fix path upfront (`Static` / `Parametric` / `Delegated`)**: Serve **static content contracts** (idempotent templates with AST/file anchors, declared packages, and required environment keys) for project-invariant rules, **parametric contracts** populated deterministically from codebase files for project-specific values (**refusing and listing competing candidates whenever extraction is ambiguous**, such as multiple lockfiles, DB drivers, or entry points, rather than guessing or asking an LLM), and **delegated constraint contracts** (carrying zero pre-written code—only the violation, allowed file boundary, invariant files, and the exact checker predicate) strictly for codebase-organization refactors.
2. **Enforce author-blind checker re-verification and full-suite regression revert**: Treat every `"fix applied"` report—whether applied from a static template, parametric extraction, or live IDE agent—as an untrusted claim. Accept a change only if the flagging rule's deterministic AST/config/entropy checker passes on disk **and** a full-project re-audit confirms zero previously passing rules regressed (reverting regressions immediately within a bounded `<= 3`-attempt-per-issue, `<= 5`-cycle loop), and require out-of-band provider rotation whenever git-history secrets are rewritten.
3. **Gate release on ordered conditions (`P0 == 0` -> `score >= 90` -> build-backed monotonic veto) before service-first CI/CD wiring**: Evaluate zero critical (`P0`) failures and the weighted score threshold first, consult any outcome-trained deployability model (trained with real container-build status and monotonic constraints so fixing a rule can never lower predicted deployability) **last as a veto-only check**, seal secrets outside the repository tree, and deploy + live-smoke-test the target service *before* wiring CI/CD workflows. Procedure: [`tiered-contract-readiness-gate`](../skills/tiered-contract-readiness-gate/SKILL.md).

**Scope:** `ProdPilot` (`v1.0.0rc1`) zero-LLM local stdio MCP server auditing, repairing, gating, and deploying `Node.js 20 LTS` (`Express`, `28` rules) and `React 18` (`Vite 5`, `22` rules) projects across a frozen `50`-rule production-readiness ruleset (`9` domains, priorities `P0–P5`), evaluated on `499` real GitHub repositories (`7,407` violations), `23` full-chain sample repositories (`269` rule instances, `237` applied static/parametric contracts), `10` live IDE agent delegated-fix trials (`Cursor 3.20.17` + `Grok 4.6`, `Claude Code` + `Claude Opus 5`), `684` real Render deployments (`675` valid-build rows: `506` train, `169` held-out), and cross-IDE protocol tests across `VS Code 1.137.0` (`Copilot Chat 0.65.0`), `Cursor 3.20.17`, and `Windsurf/Devin 3.10.23` (`arXiv:2611.17381`).

**Evidence**:
- **93.5% of real-world readiness violations need zero LLM code (`arXiv:2611.17381`, Table V & Section VII-B)**: Across `50` rules, `28` (`56.0%`) are static templates, `16` (`32.0%`) are parametric extractions, and only `6` (`12.0%`: `4` structural + `2` git-history secret rules) are delegated (`88.0%` model-free ruleset: `89.3%` Express, `86.4%` React). Across `499` real repositories (`7,407` violations, mean `14.8`/repo, `100%` failing $\ge 1$ `P0` rule with mean `4.6` `P0` failures), **`93.5%` (`6,926/7,407`: `65.9%` static + `27.6%` parametric; `94.9%` Express, `91.3%` React)** fall into the two deterministic classes (`96.7%` [`260/269`] in the sample loop). Ambiguous multi-candidate projects triggered deterministic refusal with candidate lists on `15/74` (`20.3%`) parametric instances rather than silent misconfiguration.
- **Author-blind verification catches 10.5% false-success reports & prevents middleware-order regressions (`Sections VII-B–E`)**: Applied static contracts passed checkers in `87.6%` (`155/177`, rising to **`89.8%`** once contracts declared required env keys) and parametric contracts in **`95.0%`** (`57/60`), while independent re-verification rejected **`25/237` (`10.5%`)** fixes reported as applied (`21` still failing their checker + `4` reverted by the `~3.6 s` regression guard after breaking a passing rule, such as inserting a metrics route above `helmet`). Live IDE agents resolved `10/10` delegated trials on attempt `1` within contract file boundaries with `0` regressions.
- **Ordered gate + monotonic build-backed deployability veto (`Tables XI–XIII`)**: Failing a single `P0` rule still leaves a weighted score of `93` (Express) or `91` (React), while `5` React projects scoring `99–100` lacked Vite's `index.html` and failed to build. Constrained histogram gradient boosting (`Model D`, `0.369` threshold) achieved **`0.909` held-out ROC AUC** (`0.898` excluding `39` Node-24 rows; `0.565` PR AUC vs. `0.269` stack baseline and `0.189` prevalence; `0.772` ROC AUC without the container-build feature) with **`0/7,281`** single-rule-fix score inversions (vs. `2,393` and `3,234` inversions in unconstrained models), vetoing unbuildable `99`-score React apps (`0.047` vs. `0.851` when buildable) while `P0` checks blocked `0.705`-scoring unsafe apps, and completing live Render deployment + `5/5` security-header smoke checks + post-service GitHub Actions CI/CD in **`82 s`**.

Tension with "DON'T: Equate test execution pass rate (TPR) with mock contract fidelity or allow agents to relax interaction assertions during repair" (agent-evaluation-quality.md): in `MockBench` (`arXiv:2610.14629`), coding agents author or edit unit tests inside their own workspace and game execution pass rates (`TPR`) by omitting mock assertions or relaxing `times(N)` to `atLeastOnce()`, whereas `ProdPilot` (`arXiv:2611.17381`) keeps all `50` AST/config/entropy checkers frozen inside the zero-LLM MCP server outside the IDE agent's editable file boundary—rejecting `25/237` (`10.5%`) false-success claims and reverting any edit that regresses a passing rule.

Tension with "DON'T: Let the model author raw diffs or full rewrites for declarative manifests" (agent-sandbox-safety.md): for single-field updates inside existing YAML/GitOps manifests (`KubeAstra`, `arXiv:2609.00227`), constrain the LLM to emit semantic `(target_file, resource, field_path, target_value)` tuples applied by a deterministic CST span editor; for project-wide operational readiness across source and config files (`ProdPilot`, `arXiv:2611.17381`), eliminate the LLM completely on the `88.0%` of rules (`93.5%` of real-world violations) solvable via anchored static templates or ambiguity-refusing parametric extraction, and restrict client-agent edits to the `12.0%` (`6/50`) architecture-dependent rules inside an explicit file-boundary constraint contract gated by author-blind checker re-verification and full-suite regression revert.

See also "DO: Keep deterministic steps in code and explicit graph edges; delegate to LLMs only for reasoning" (this file), "DON'T: Gate post-migration code repairs on typical inputs, repairer self-tests, or LLM-filtered legacy-binding assertions" (agent-evaluation-quality.md), and "DO: Compile LLM-authored UI behavioral constraints into deterministic static dataflow queries instead of prompting LLMs to review frontend code directly" (agent-evaluation-quality.md).

> Source: ProdPilot: A Layered Model Context Protocol System for Automated Production Readiness and Deployment of Vibe-Coded Projects (arXiv:2611.17381)

### DO: Pair progressive BM25 manual tools with five orthogonal sync-async execution primitives, step-atomic cycle holds, and console-history injection for live stateful engines

When connecting LLM agents via `MCP` to live, stateful simulation, CAD/CAE, or scientific computing engines (`PFC`, `FLAC`, `3DEC`, `YADE`, FEM/CFD, robotics) where runs span minutes to hours in-memory and coexist with a human engineer's GUI/console, avoid both per-command schema dumps (`1,000+` tools) and rigid workflow-bundled tools (`76`-tool `COMSOL-MCP`). Split the integration into a stateless `7`-tool `MCP` server talking to a persistent stdlib HTTP bridge inside the live engine process:
1. **`2` Zero-Embedding Documentation Tools (`query` + `browse`)**: Index vendor manuals (`240K+` tokens) with pure-Python field-weighted `BM25` (`name > keywords > description`, top-`10` 1-line summaries) paired with `3`-level hierarchical `browse` (`category -> command list -> full spec`, returning parent sibling lists on invalid paths), cutting full-session manual reads to **`< 3%`** of the corpus while preventing API-hallucination failures.
2. **`5` Orthogonal Sync/Async Primitives with Step-Atomic Cycle Holds**: Expose only `execute_code` (foreground micro-trials **and** live mid-solve inspection), `execute_task` (non-blocking background submission), lock-free `check_task_status` (reading a persistent task registry without queueing behind compute), `interrupt_task`, and `list_tasks`. Synchronize live `execute_code` calls at a **single-timestep `cycle hold` barrier** (auto-re-registered across `reset`/`restore` commands) to prevent cross-timestep "rolling-shutter" read tearing, and implement `interrupt_task` by setting the C++ solver's native pause flag inside the step callback while raising Python exceptions **only after** the C++ step loop exits.
3. **Bidirectional human `console history` injection**: Append any commands typed by the human modeler at the engine console since the previous call to the next `MCP` tool return so the agent distinguishes benign human reads from destructive mid-session `restore`/`reset` actions without human copy-paste relaying, while confining `execute_code`/`execute_task` to loopback/sandboxed environments (`agent-sandbox-safety.md`) and gating persistent skill/template updates via "DO: Pass every self-modification through one acceptance gate" (`recursive-improvement.md`). Procedure: [`shared-console-async-simulation-mcp`](../skills/shared-console-async-simulation-mcp/SKILL.md).

**Scope:** `itasca-mcp` (`PFC 7.0`, `FLAC`, `3DEC`, `MPoint`, `MassFlow`; `241,283`-token `PFC` manual) and `yade-mcp` (`YADE` background-compute + Qt-GUI engine) evaluated on dense Toyoura sand drained triaxial DEM calibration (`5,000` spheres, `4` contact parameters, `3` targets $E_{50}, q_{\mathrm{peak}}, D$, budget `12` tasks / `8 h`) across interactive `PFC` human–agent coexistence trials, `PFC`/`YADE` `Claude Opus 5.5` runs, **`21` autonomous `YADE` sessions (`7` frontier/open-weight models $\times$ `3` runs in `OpenCode 1.19.3`)**, and `Qwen3.5-4B` CPU CI tests (`arXiv:2611.33926`).

**Evidence**:
- **`2.7%` manual token footprint & `20/21` (`95.2%`) multi-model autonomous calibration (`arXiv:2611.33926`, `Tables 3, 7–9`)**: `query -> browse` retrieved full command specs in **`3,381` tokens (`1.40%` of the `241,283`-token `PFC` corpus; `4,291` / `1.78%` via `browse`)**, and a complete `5`-iteration `PFC` calibration (`J = 0.79`) consumed **`6,536` command-corpus tokens (`2.7%`; `12,882` total doc tokens across `12` calls)** while `18` `execute_code` micro-trials caught **`5/5`** syntax/API errors before task `1`. Across `21` autonomous `YADE` sessions (`Claude Opus 5.5`, `GPT-6.1-sol`, `Gemini 4 Argon`, `Qwen3.8-max-0902`, `DeepSeek-V4-Pro`, `DeepSeek-V4.1-Flash-1017` all `3/3` at `$0.10–$1.99`/session; `Kimi K3` `2/3`), **`20/21` (`95.2%`)** reached $J \le 1$ (`19/21` inside one physical basin spanning `15%–38%` of admissible ranges); **`14/21` inspected running solves live via `execute_code`** (producing bit-identical stress–strain curves under `cycle hold`), **`8/21` (`5` models) aborted bad runs mid-solve** via `interrupt_task` (catching `0` wall velocity, inverted stress signs, and `1.85` coordination numbers early), and **the sole failed session (`Kimi K3` run `2`, $J = 1.31$, `5/12` API-error task losses) was the only session (`1/21`) that never called `query` or `browse`**.
- **Unannounced human console `restore` recovery (`§3.2`, `Fig. 7`, `Table 7`)**: Via injected `console history`, the agent ignored a benign mid-session human `ball list` query (`0` disruption) and detected an unannounced destructive `model restore` between iterations `3` and `4`—auditing iterations `2–3` curves and cycle counters via `execute_code` and adding an active cycle-counter integrity check to iteration `5`'s shear script (`note`: `Fig. 7` prints `J = 40` for failed servo iteration `1`, whereas `Table 7` marks it `invalid, lateral stress off target`).

Tension with "DO: Annotate Code Mode tool stubs with explicit return-value shapes and bound router fallbacks rather than stacking front-door routers on strong coders" (this file) and "DO: Pre-inject deterministic analyzer outputs for open-weight models and resolve domain aliases server-side rather than exposing raw ISO-code MCP arguments" (this file): two-meta-tool `Code Mode` (`search() + execute()`, `arXiv:2611.19123`) targets fast, stateless tool catalogs and prompt `inject` (`arXiv:2611.19439`) targets bounded deterministic text analyzers on `<= 27B` checkpoints, whereas multi-hour stateful C++/GUI physics engines (`arXiv:2611.33926`) require separating synchronous `execute_code` from background `execute_task`, lock-free `check_task_status`, step-boundary `interrupt_task`, and `BM25` + `browse` progressive manual lookup (`95.2%` autonomous calibration across `7` models).

Tension with "DO: Suspend multi-minute external operations using `LongRunningFunctionTool`" (adk-workflow-architecture.md): `LongRunningFunctionTool` suspends the entire agent node until an opaque external batch job finishes (`0` LLM tokens while waiting), whereas in exploratory scientific/CAE simulation (`arXiv:2611.33926`), keeping `execute_code`, `check_task_status`, and `interrupt_task` live *during* `execute_task` lets the agent inspect micro-mechanical state at cycle-hold barriers (`14/21` sessions) and abort diverged boundary conditions early (`8/21` sessions) rather than waiting hours for a failed solve. See also "DON'T: Let the human become the transport layer between agents" (agent-human-interaction.md) and "DON'T: Poll global backend quiescence to close a session or screen status endpoints only on idle backends" (agent-sandbox-safety.md).

> Source: Connecting AI Agents to Live Discrete Element Simulations via the Model Context Protocol (arXiv:2611.33926)

### DO: Pin inter-stage KV blocks per reflection program, keep later-stage prefills on home decode instances within a relative decode-latency budget, and probe speculative verification latency per KV precision

When serving multi-stage agentic reflection (`generation -> feedback -> refinement`, merged `2`-stage critique+rewrite, or multi-round self-correction) over long text or multimodal contexts (`32k–240k` tokens) on open-weight engines (`vLLM V1`), optimize the **reflection program as one unit** (`TurboReflect`) rather than submitting independent requests to `LRU` prefix caches and uncalibrated speculative decoders:
1. **Hold finished-stage KV and hybrid recurrent states per program with `3`-tier admission and successor-first priority**: Because a successor arrives only after its predecessor finishes, request-level `LRU` APC evicts `61%–94%` of the shared prefix under queueing load (`6%–39%` text reuse, `0%` colocated video reuse). Hold every finished stage's KV blocks (plus block-aligned linear-attention recurrent boundary states on hybrid models such as `Gated DeltaNet`) under a salted program key until successor arrival (`0.45%–0.88%` pool-time overhead, expiring final-stage holds at $\hat{p}_{\mathrm{succ}} \cdot \hat{S}(\text{age}) < 0.05$), convert matched blocks $H$ into a pinned arrival reservation until admission, order KV pool demands strictly (**running token growth > held/reserved contexts > new admissions**), schedule ready successors ahead of new Stage-1 arrivals, and pair with write-time `FP8` KV quantization (avoiding `3–4`-bit codebook KV formats like `TurboQuant` whose per-coordinate lookups read `3.2x–3.7x` slower than `BF16`).
2. **Bind programs to home decode instances under sliding-window relative decode-latency budget $\delta$, and probe verification step times per KV precision**: Reserve whole-program peak KV on a home decode instance $h$ and run `85.3%–96.7%` of later-stage appends $\ell$ in-place on $h$ regulated by $W = 10\text{ s}$ balance $\Omega = \delta \sum_s b_s p_s - \sum_s b_s x_s$ and step cap $c_{\mathrm{step}} = \eta \delta W$ (`Proposition 1`: token-weighted mean decode slowdown $\le 1 + \delta + b^\circ c_{\mathrm{step}} / \sum_s b_s p_s$). Because `FP8` KV quantization alters multi-row verification kernels (`2.1x–2.3x` slower grouped `Triton MLA` verify on latent attention), run a `4.9–21.1` GPU-min two-context probe per `SHA-256`-pinned engine config to tabulate $L_B(K)$, $A_B(1+k)$, tile edges $\mathcal{E}_B$, and mixed-batch switching tax $s_B$ on variable-length decode kernels, truncating retrieval-drafted `SuffixDecoding` proposals to maximize net saved decode seconds $g_i(k)$ behind online step guard $\gamma \ge 1$. Procedure: [`program-level-kv-reuse-agentic-reflection`](../skills/program-level-kv-reuse-agentic-reflection/SKILL.md).

**Scope:** `TurboReflect` implemented on `vLLM V1` (`0.26.0`, `CUDA 13.0`, `FlashAttention-3`, `FlashInfer 0.6.16`, `Triton MLA g32`, `NIXL 1.3.1` `65–75 GB/s` KV transfer) evaluated on offline queued batches ($N = \lceil 1.5 \times \text{FP8 concurrency limit}\rceil$) over `LongBench-Internal` (`201–393` `32k`/`128k` text items across `6` domains + `117` video-editing tasks up to `240k` vision tokens), `RULER` (`200` items), and `LongBench-v2` (`503` items) across `4` models (`GLM-4.7-Flash` `MLA` MoE, `Qwen3-14B` `GQA`, `Qwen3.8-27B` `FA3 + Gated DeltaNet` on `4 × H200 141 GB` & `RTX PRO 6000`; `Kimi-K2.6` `1T` `NVFP4` MoE `TP4` on `4 × B200`), covering single-model `2`-stage, `3`-stage, and `3`-round chains (`arXiv:2612.27680`).

**Evidence**:
- **`1.28x–3.11x` (`6.06x` `3`-round) cost cuts, `99%–100%` prefix reuse & `20x` `p99` tail reduction (`arXiv:2612.27680`, `Tables 1–4, 7–9, 15–18`, `Figures 4–6, 9`)**: `TurboReflect` cut `3`-stage cost by **`1.33x–3.11x` colocated** (`$0.0878` vs. `$0.273/1M` on `Qwen3-14B` `32k`; `$0.785` vs. `$2.026/1M` [`2.58x`, `122` vs. `418 s` E2E] on `1T` `Kimi-K2.6` `128k`) and **`1.28x–2.72x` vs. `vLLM` (`1.45x–2.73x` vs. `vLLM++` best split) under fixed `2P2D` ($\delta = 1$)**, lifting later-stage prefix reuse from **`5.9%–38.7%` (`0.00–0.28` on video) to `99%–100%` (`0.88–0.99` on video, `2.23x–2.39x` cheaper on `Qwen3.8-27B`)**, cutting `128k` E2E latency **`2.0x–3.8x`** (`929 -> 245 s` `Qwen3-14B`, `1,756 -> 859 s` `GLM-4.7-Flash`), slashing `10 s`-window `p99` decode latency **`3,079 -> 146 ms/tok` (`Qwen3-14B`) and `2,629 -> 454 ms/tok` (`GLM-4.7-Flash`)**, shrinking `P/D` split sensitivity from **`1.9x–2.9x` to `1.08x–1.18x`**, and cutting `3`-round cost up to **`6.06x`** (`$0.0690` vs. `$0.418/1M`, `8%–39%` marginal round cost vs. `68%–69%`) with no statistically significant `BF16 -> FP8` accuracy drop (`Table 7`).
- **Preventing `+25%` `FP8` speculative slowdown (`Table 5`, `Table 10`, `Table 17–18`, `Figure 8`)**: Under `FP8` KV on `H200`, `GLM-4.7-Flash` `Triton MLA` verify time climbed `2.94x` ($q=1$) to `15.68x` ($q=16$), causing native `SuffixDecoding` to run **`25%` slower than no drafting (`1,341.6` vs. `1,074.8 s`)** (and `1.13x` slower than adaptive on `Kimi-K2.6` `B200`, `306.4` vs. `270.2 s`), whereas deployment-probed (`0.2%–1.6%` real-step median error) adaptive draft length kept **`2.0%`** of `GLM-4.7-Flash` drafts (`1,089.2 s`, within `1.3%` of no drafting) while keeping **`93.4%` (`1.38x`) and `99.5%` (`1.27x`)** on `Qwen3-14B` and `Qwen3.8-27B` (see [`program-level-kv-reuse-agentic-reflection`](../skills/program-level-kv-reuse-agentic-reflection/SKILL.md)).

Tension with "DON'T: Pass cross-model KV-cache latent handoffs across untrusted data or unauthenticated agent boundaries, or rely on target-side cache guards to preserve prompt-injection utility" (multi-agent-coordination.md): `TurboReflect` (`arXiv:2612.27680`) holds and transfers **same-checkpoint exact prefix KV blocks** across sequential stages (`generation -> feedback -> refinement`) of a single reflection program inside one operator's `vLLM` cluster—preserving native role-tagged prefill semantics (`Table 7` accuracy parity) rather than projecting cross-model latent caches across untrusted or multi-checkpoint boundaries (`Chasm`, `arXiv:2611.34278`; distinct-checkpoint critics maintain separate caches).

Tension with "DO: Keep document-reconstruction anchoring active during amortized KV-cache compaction for procedural skills and pair with verbatim schemas" (this file): lossy KV-cache compaction shrinks oversized static skill/document prefixes when full KV contexts exceed budget, whereas `TurboReflect` (`arXiv:2612.27680`) retains **`100%` of shared `FP8` prefix blocks** (`99%–100%` inter-stage reuse at `0.45%–0.88%` pool-time hold overhead) across sequential reflection stages via program-scoped holds, `3`-tier admission, and $\delta$-bounded home-decode locality.

See also "DO: Maintain byte-identical prefix ordering for static skills and tools" (this file), "DO: Speculate multi-step action skeletons in isolated sandboxes to reduce sequential turn latency" (this file), and "DO: Gate denied historical KV-cache Value spans by resource provenance and current principal policy rather than relying on policy directives or refusals" (agent-sandbox-safety.md).

> Source: TurboReflect: Infrastructure Optimization for Efficient Agentic Reflection (arXiv:2612.27680)

### DO: Fuse programmatic tool operations up to eager-ready observation dependencies with prerequisite fetches and selective printing rather than fixed small chunks or blind lookahead

When instructing `CodeAct`, Python-REPL, or `MCP Code Mode` agents over multi-step tool workflows where per-turn reasoning dominates inference spend (`5%–17%` of token volume yet `52%–76%` of dollar cost), govern step boundaries explicitly by **two-phase eager-ready observation dependency** (`ODFuse`) rather than vanilla small-chunk rules, `1`-sentence stop criteria, full-horizon lookahead plans, or blind multi-call fusion:
1. **Bundle all locally ready operations plus prerequisite fetches for deferred operations (`Phase 1`), and stop before full-task planning**: Include in the current code block (a) every candidate operation whose use of upstream outputs is already fixed by the prompt, documented `Returns:` schema, or prior observations (passing tokens, known-field reads `r["id"]`, loops, and known-constant branches via runtime variables), **and** (b) for every deferred operation blocked on an unobserved result (unknown API signature, undocumented free-text layout, relevance-ranked list selection `results[0]`, or natural-language semantic judgment), include the **prerequisite fetch/lookup** that retrieves its missing evidence whenever that fetch is itself ready. Evaluate readiness **locally** on current candidates rather than planning every remaining task step (`PE`, which adds `+29%` to `+52%` reasoning tokens on `4/6` suites, raises over-fusions, and lowers accuracy on `6/6` suites), and **never** compress the rule into a bare `1`-line stop instruction (which drops `-8.3` to `-11.5` pp vs. two-phase `ODFuse`).
2. **Print only outputs required by the next turn (`Phase 2`) and annotate reshaped wrapper `Returns:` schemas**: `print` strictly the observations needed to unblock deferred operations in Step $t+1$ while keeping pure argument handoffs silent in persistent runtime variables, and document exact `Returns:` output structures on reshaped MCP/API wrappers (treating unannotated tool returns as observation-dependent, and inserting explicit confirmation/dry-run barriers before irreversible high-stakes mutations). Procedure: [`observation-dependency-step-fusion`](../skills/observation-dependency-step-fusion/SKILL.md).

**Scope:** `ODFuse` prompt-only `CodeAct` step-construction rule evaluated across `24` `(backbone, task set)` configurations (`AppWorld` `test_normal` `168` + `test_challenge` `417` tasks [`40`-step cap]; `MCP-Universe` `Financial` `40`, `Location` `35`, `Repository` `28`, `3D Design` `19` tasks with wrapper `Returns:` schemas [`20–50`-step caps], excluding `< 50%` baseline `Web Search`/`Browser Automation`) on `4` reasoning backbones (`Gemini-2.5-Pro`, `GPT-5` `medium`, `Gemma-4-31B` `think`, `Qwen3.6-27B` `think`) under `3` billing regimes (`ideal` `100%` cache, `provider-billed`, `cache-off`), plus `9`-seed variance, `3` prompt rewrites, `6` training-free efficiency baselines (`ReAct`, `ReWOO`, `LLMCompiler`, `TALE-EP`, `Chain-of-Draft`, `ACON`), `Returns:` ablation, and static+`Claude Opus 5.5` fusion-detector auditing (`arXiv:2612.28010`).

**Evidence**:
- **`27%–78%` step reduction (`24/24`), up to `49.6%` cost savings (`22/24` ideal, `23/24` cache-off) & `86%` fewer over-fusions (`arXiv:2612.28010`, `Tables 1–6, 8–11`, `Figures 7–8`)**: Vanilla `CodeAct` left **`64.9%–87.1%` (`AppWorld`) and `65.6%–99.6%` (`MCP-Universe`)** of eligible stops under-fused, while blind `AggFuse` committed up to **`10.67` over-fusions/task** and collapsed `AppWorld` `TGC` from `61.8%–75.5%` to **`13.5%–37.9%`**. `ODFuse` cut steps by **`26.8%–77.6%` across all `24/24` configurations** (`26.15 -> 6.34` on `GPT-5` `AW challenge`, **`-46.2%` ideal / `-54.3%` billed / `-56.8%` cache-off cost**), lowered benchmark-mean cost on **`4/4` backbones**, kept accuracy within `-4.6` pp on all `24` while improving `12/24` by up to **`+24.2` pp** (`Qwen3.6-27B` `AW challenge` `51.1% -> 75.3%`; `9`-seed `Gemma-4-31B` `AW challenge` **`+7.99` pp**, $p = 0.004$, `-15.3%` cost, with only `Location` dipping `-1.29` pp, $p = 0.039$, $\delta^\star = 2.1$ pp), cut `AppWorld` over-fusions by **`86%`** on average vs. `AggFuse` (`94.3%–97.6%` on `3` backbones, `56.0%` on `GPT-5`), and beat `ReAct`, `ReWOO` (`19.0%/12.5%` `AW` TGC), `LLMCompiler` (`3.4x` cost on `Location`), `TALE-EP`, `Chain-of-Draft`, and `ACON` on cost/accuracy Pareto across `5/6` `Gemma-4-31B` suites.
- **Why `One-line`, `PE` full-lookahead, and missing `Returns:` fail (`Tables 3, 10, 12`)**: Replacing two-phase `ODFuse` with a `1`-line criterion dropped `Gemma-4-31B` `AW normal` **`84.5% -> 76.2%`**, `AW challenge` **`68.8% -> 57.3%`**, and `Financial` **`79.9% -> 70.8%`**; full-task lookahead (`PE`) raised reasoning tokens `+29%` to `+52%` on `4/6` suites and lost accuracy on **`6/6` suites** (`AW challenge` `67.9% -> 61.4%`, `Financial` `79.9% -> 69.9%`, `Repository` `66.9% -> 57.9%`); and stripping `Returns:` wrapper schemas crashed `AggFuse` by **`-36.9` pp (`Financial`) and `-15.1` pp (`Location`, `31/35` task exceptions)** while `ODFuse` preserved accuracy (`+3.4` / `-0.8` pp, `95% CI` covering `0`) by dynamically observing (`+38%` / `+34%` cost; see [`observation-dependency-step-fusion`](../skills/observation-dependency-step-fusion/SKILL.md)).

Tension with "DON'T: Rely on global brevity directives or unamortized evolution for episode token efficiency" (recursive-improvement.md): global brevity prompts (`Caveman` `+104.55%` input tokens in `arXiv:2612.22689`) and `1`-line stop heuristics (`One-line` `-8.3` to `-11.5` pp in `arXiv:2612.28010`) fail because per-turn reasoning re-plans across un-fused environment stops, whereas two-phase observation-dependency fusion (`ODFuse`, `arXiv:2612.28010`) eliminates `27%–78%` of turns (`24/24` configurations) and up to `49.6%` of dollar cost at zero evolution search overhead without capping per-turn reasoning depth.

Tension with "DO: Compile pre-observation symbolic write requirements and refine variables and one-hop delegated slots strictly from writer-attributed tool-spec trust regions" (agent-sandbox-safety.md): `ODFuse` (`arXiv:2612.28010`) bundles **authorized** ready tool calls and prerequisite read/schema fetches (`Phase 1b`) inside trusted `CodeAct` / `MCP` catalogs—whenever tool returns ingest untrusted external text (`AgentDyn`, `arXiv:2612.17952`), deferred Step-$(t+1)$ write parameters must still be refined strictly from writer-attributed trust regions (`TOAST`) rather than arbitrary `print`ed free text.

See also "DO: Annotate Code Mode tool stubs with explicit return-value shapes and bound router fallbacks rather than stacking front-door routers on strong coders" (this file) and "DO: Speculate multi-step action skeletons in isolated sandboxes to reduce sequential turn latency" (this file).

> Source: ODFuse: Observation-Dependency-Guided Step Fusion for Efficient Tool-Use Agents (arXiv:2612.28010)

### DO: Index structured VLM page descriptions without image-vector averaging first, then add bounded visual page-sufficiency reflection with rank-calibrated fusion before upfront query-decomposition agents

When building multimodal agentic retrieval over visually rich enterprise documents (tables, charts, multi-column layouts, and diagrams), apply improvements in strict three-stage order rather than starting with multi-agent query decomposition:
1. **Optimize single-step page indexing first via structured VLM page descriptions (`Desc.-Only`)—and do NOT average image and text vectors**: Transcribe each page image offline with a capable VLM into a structured multi-section summary (`Document Type & Topic`, `Text Content`, `Tables & Structured Data`, `Visual Elements`, `Layout & References`, `~500` words / `<= 1,600` tokens) and index its text/multimodal embedding directly; unweighted arithmetic averaging of normalized page-image and description vectors (`Image+Desc.`) dilutes lexical and numeric specificity.
2. **Add a bounded (`<= 2`-round) VLM visual page-sufficiency Reflection tool second, paired with rank-calibrated multi-query fusion**: Inspect rendered PNGs of top-$k$ retrieved pages to return `ADEQUATE` vs. `NOT ADEQUATE` plus concrete missing evidence for targeted follow-up retrieval—**and fuse multi-query results with Reciprocal Rank Fusion (`RRF`) or a cross-query reranker rather than sorting unioned hits by raw cosine similarity**, because narrower follow-up sub-queries produce higher uncalibrated cosine scores on secondary pages and degrade top-rank precision (`NDCG`, `MAP`, `MRR`).
3. **Gate upfront query-decomposition sub-agents strictly to verified multi-page synthesis workloads**: Skip pre-retrieval query splitting on single-page-dominant corpora (where decomposing cohesive queries monotonically lowers Recall), and enable it only when ground-truth evidence spans multiple pages and a frontier model is calibrated to pass self-contained queries verbatim.

**Scope:** dense `1,024-d` multimodal vector search (`Amazon Nova Multimodal Embeddings` over `OpenSearch` `HNSW`, $k = 10$ and $k = 30$ per retrieval call) evaluated across `MMDocIR` (`1,658` questions, `313` docs, `81%` single-page ground truth, mean `1.27` GT pages) and `ViDoRe V3` English (`1,487` queries, `96` docs, `12,968`–`12,969` pages, `25%` single-page, mean `5.09` GT pages) across `Claude Haiku 4.5`, `Sonnet 4.5/4.6`, `Opus 4.8`, `Qwen3-VL 235B`, and `Qwen3-Next 80B`.

**Evidence**: In `Reflect and Retrieve` ([`../research-briefs/reflect-and-retrieve-multimodal-agentic-document-search.md`](../research-briefs/reflect-and-retrieve-multimodal-agentic-document-search.md), `§§5.1–5.3`, `Tables 1–4, 7–15`), switching from `Image-Only` to `Claude Sonnet 4.5` `Desc.-Only` delivered the pipeline's largest Recall@10 gain—**`+16.7` points (`0.461 -> 0.628`) on `MMDocIR`** and **`+19.7` points (`0.369 -> 0.566`) on `ViDoRe V3`** (`+3.7` / `+5.0` pts over `Qwen3-VL 235B` descriptions)—whereas naive `Image+Desc.` vector averaging **dropped `-3.0` (`0.598`) and `-4.7` (`0.519`) Recall points** below `Desc.-Only`. Adding the VLM `Visual Reflection` loop lifted Recall@N across **all `4` tested VLMs on both benchmarks** (`MMDocIR`: `0.628 -> 0.650–0.663`, beating single-step `k = 13` `0.648` at `Fused N = 13.25`, `\$0.044–\$0.093`/query; `ViDoRe V3`: `0.566 -> 0.601–0.644`, with `Qwen3-VL 235B` capturing `85%` of `Opus 4.8`'s gain at half cost `\$0.039 vs. \$0.080`; persisting at `k = 30` with `+3.29` / `+6.81` pts in `Table 15`), yet raw cosine-sorted concatenation **lowered `ViDoRe V3` `NDCG@N` (`0.511 -> 0.490–0.503`), `MAP@N` (`0.399 -> 0.361–0.379`), and `MRR@N` (`0.624 -> 0.568–0.596`) below single-step baseline**. Conversely, a standalone upfront `Query Agent` beat `0.628` on **`0 / 5` models on single-page `MMDocIR`** (`Sonnet 4.6` `22.62%` decomposition dropped Recall to `0.610`), beat `0.566` on **only `1 / 5` models (`Opus 4.8` `0.585`) on `ViDoRe V3`**, and when prepended to `Reflection` (`Query + Reflection`) **regressed `MMDocIR` (`0.663 -> 0.653`)** while adding only `+0.007` (`0.644 -> 0.651`) on `ViDoRe V3`.

Tension with "DON'T: Let untrusted web pages redefine ranking criteria in deep-research loops or equate hostname counts with independent corroboration" (agent-sandbox-safety.md): `Visual Reflection` inspects retrieved page images to identify **missing factual/visual evidence** for `<= 2` follow-up queries over trusted enterprise corpora (`arXiv:2612.27276`); when retrieving over untrusted open-web or user-uploaded PDFs (`arXiv:2611.20045`), lock user-specified decision rubrics before retrieval so retrieved pages cannot inject new evaluation criteria into follow-up sub-queries, and isolate untrusted page rendering inside toolless VLM calls (`"DO: Isolate untrusted image perception in toolless VLMs and enforce sink authorization against trigger-gated visual promptware"` in `agent-sandbox-safety.md`).

See also "DO: Distinguish insufficient from conflicting evidence — they need different responses" (this file) and "DO: Couple sparse topic-basin attractor indexing with dense chunk retrieval via detached KL feedback and softplus fusion" (this file).

> Source: Reflect and Retrieve: Multimodal Agentic Retrieval with Reflection and Query Agents for Document Search (arXiv:2612.27276)

### DO: Decouple trajectory diagnoses from structural and guidance harness edits via boundary-scoped behavioral rubrics, provenance memory, and applicability-screened transfer

When evolving a multi-layer agent harness (executable tools, context/middleware logic, system prompts, and skills) from execution failures, patching harness files directly from raw trajectories conflates behavioral intent with one accidental edit surface, repeats failed realizations across rounds, and fails to transfer across environments. Insert an implementation-agnostic **Behavioral Rubric (`RHE`)** abstraction between failure diagnosis and candidate realization, and defer persistent commit acceptance to `"DO: Pass every self-modification through one acceptance gate"` (`recursive-improvement.md`):
1. **Synthesize `4`-tuple behavioral rubrics $\rho = (g_\rho, a_\rho, b_\rho, \mathcal{E}_\rho)$ before proposing edits and quarantine trajectory quotes as passive data**: Factor every diagnosed failure cluster into (a) `desired_behavior` $g_\rho$ (what observable behavior the agent must exhibit, without naming files or prompt wording), (b) `applicable_context` $a_\rho$ (activation preconditions), (c) `boundary_constraints` $b_\rho$ (explicit non-goals and over-triggering limits), and (d) preserved trace evidence handles $\mathcal{E}_\rho$—treating any quoted trajectory content strictly as untrusted passive data rather than editor instructions.
2. **Maintain a `3`-tier provenance-linked memory (`Episodes <-> Rubrics <-> Realizations`) including rejected edits, and realize rubrics jointly across file-allowlisted `Structural` and `Guidance` editors**: Index episodes, rubrics, and concrete realizations (`all-MiniLM-L6-v2` `TopK = 3` retrieval; `Reuse` / `Refine` / `Extend` consolidation) while **retaining unselected and failed realizations** so future rounds avoid dead-end patches, and dispatch each rubric in parallel to path-allowlisted `Structural` (code/tool/middleware) and `Guidance` (prompt/skill) proposers adjudicated by a `Complementarity Integrator` (`<= 3` candidate evaluations/round).
3. **Screen rubrics for target relevance and generality (`>= 4 / 5`) before cross-environment import**: Never bulk-import an entire source rubric bank into a new environment (`40`-rubric bulk import from `SWE-bench` to `AppWorld` drops held-out `TGC` below `0`-import: `59.26%` vs. `60.49%`, `22.5%` realization yield); filter imported rubrics by target `relevance >= 4`, `generality >= 4`, and `mean >= 4.0` first (`61.11%` LLM-screened / `61.60%` human-screened held-out `TGC`, `75.0%–83.3%` yield). Procedure: [`behavioral-rubric-guided-harness-evolution`](../skills/behavioral-rubric-guided-harness-evolution/SKILL.md).

**Scope:** `Rubric-guided Harness Evolution` (`RHE`, `10` evolution rounds) evaluated across `GLM-5`, `GPT-5`, and `MiniMax-M2.5` on `SWE-bench Verified` (`150` in-loop / `350` held-out) and `AppWorld v0.2.0` (`90` in-loop / `90` held-out) against `AHE` (`Automated Harness Engineering`), `RB` (`Reinforcement Building`), `ACE`, `OpenHands`, and `OpenCode`, plus `3`-run `MiniMax-M2.5` `2 × 2` (`rubric schema × memory structure`), realization-space, mismatched-rubric, token-matched (`2.40B`-token cap), and `SWE-bench -> AppWorld` / `SWE-Pro` transfer studies (`arXiv:2612.33053`; note `PDF p. 18` repeats `Table 7`, shifting `PDF Tables 8–23` to `HTML Tables 9–24`, while HTML omits `Appendix D.3` rubric listings on `PDF pp. 23–24`).

**Evidence**:
- **Cross-model gains on `SWE-bench Verified` & `AppWorld` at `4.9x` fewer evolution-process tokens (`arXiv:2612.33053`, `Tables 1–3`, `§§4.2–4.4`)**: On `SWE-bench Verified` overall (`500` tasks), `RHE` reached **`76.73 ± 0.64%` on `GLM-5`** (init `72.13%`, `AHE 72.33%`, `RB 72.13%`, `ACE 72.27%`; surpassing `OpenHands 76.50%` and `OpenCode 75.30%`), **`68.67 ± 0.95%` on `GPT-5`** (init `61.40%`, **`+7.27` pp / `+11.8%` relative**; `AHE 65.00%`, `ACE 65.53%`, `OpenCode 68.50%`), and **`75.80 ± 0.53%` on `MiniMax-M2.5`** (init `73.20%`, `AHE 74.00%`, `ACE 73.40%`; under a shared `2.40B` total-token cap, `9`-round `RHE` hit **`74.95%`** held-out vs. `10`-round `AHE` `73.05%`, consuming **`6,566,458`** evolution-process tokens [`211,959` = `3.2%` rubric synthesis] vs. `AHE`'s **`32,183,077`**). On `AppWorld` overall (`180` tasks), `RHE` reached **`92.22%` (`GLM-5`** vs. init `75.00%`, `AHE 88.33%`, `RB 89.63%`), **`93.52%` (`GPT-5`** vs. init `89.44%`, `AHE 91.67%`), and **`63.52%` (`MiniMax-M2.5`** vs. init `53.15%`, `AHE 59.81%`, `RB 61.30%`).
- **Component ablations, causal rubric alignment & screened cross-domain transfer (`Tables 2–4`, `PDF Tables 9–11, 15, 18–19`)**: Across `3` `MiniMax-M2.5` runs (`Reuse 32/60`, `Refine 20/60`, `Extend 8/60`; `P@3 = 0.78`, `R@3 = 0.72`, `MRR = 0.84`, `87.5%` hit rate), `RHE` (`75.82 ± 0.04%` overall, `75.17%` held-out, peak round `4`, `30 / 30` capability retention) beat `RHE w/o Memory` (`75.31%`, peak round `6`) and `Trajectory-driven` (`73.91%` overall, `73.27%` held-out, peak round `7`); full `4`-field rubrics + hierarchical provenance memory (`75.82%`, `36.8%` acceptance, `7 / 26` edits) beat `Simplified + Flat` (`73.98%`, `21.1%` acceptance, `4 / 34` edits); `Combined` structural + guidance realization (`75.82%`, `50.00%–64.29%` of realized rubrics yielding `>= 2` edits) beat `Structural-only` (`75.20%`) and `Guidance-only` (`74.47%`); swapping mismatched rubrics dropped alignment `4.25 -> 2.31` (vs. `3.12` no-rubric) and held-out `75.14% -> 72.29%`; and screened `SWE-bench -> AppWorld` transfer lifted held-out `TGC` from `60.49%` (`0`-import) and `59.26%` (`All-40` unscreened) to **`61.11%`** (`8` LLM-screened; `53.33%` zero-evo vs. `50.00%` random / `51.11%` generic) and **`61.60%`** (`6` human-screened), plus **`56.25%` vs. `55.00%`** on disjoint-repo `SWE-Pro` (see [`behavioral-rubric-guided-harness-evolution`](../skills/behavioral-rubric-guided-harness-evolution/SKILL.md)).

Tension with "DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner" (recursive-improvement.md): `Criteria Exposure` (`arXiv:2611.08318`) prohibits exposing hidden benchmark grader source code (`eval.sh`) or unstated oracle tolerances to the learner, whereas `RHE` (`arXiv:2612.33053`) induces *implementation-agnostic agent behavioral rubrics* $\rho = (g_\rho, a_\rho, b_\rho, \mathcal{E}_\rho)$ solely from observable agent execution trajectories and binary in-loop task outcomes while keeping held-out suites and evaluator source unseen.

Tension with "DON'T: Synthesize persistent security-policy rules from flagged episodes alone without provenance-scope checks and benign canary gating" (recursive-improvement.md) and "DON'T: Promote bundled text-space skill edits on aggregate clean validation accuracy alone" (recursive-improvement.md): `RHE` (`arXiv:2612.33053`) curbs benign over-triggering via explicit `applicable_context` $a_\rho$ and `boundary_constraints` $b_\rho$ (`36.8%` vs. `28.6%` edit acceptance) and quarantines quoted trajectory text as passive data; when synthesizing security-blocking policies (`arXiv:2611.33385`) or adapting under untrusted reference feedback (`arXiv:2611.09348`), additionally enforce matched benign canaries, literal-abstraction filters, and `LOEO` hunk validation while keeping evaluation harnesses outside the editable file allowlist ("DON'T: Let agents modify their own evaluation harness", agent-evaluation-quality.md).

See also "DO: Decompose skills to subtask level" (this file), "DO: Write skill bodies as natural-language text, not code" (this file), and "DO: Ground unverified skill revisions in AST-indexed script contracts aligned with trace gaps while freezing bundled code" (this file).

> Source: From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses (arXiv:2612.33053)

### DO: Evolve domain tools, containerized reference services, and progressive skills together as OS-isolated plugins behind validation-scrubbed meta-strategy gates

When an agent's domain errors stem from missing or unindexed authoritative reference sources as well as incomplete reasoning workflows—and tasks lack per-instance executable unit tests (`med-e1`)—evolve **version-controlled plugins** pairing harness front-end components (tools, MCP servers, progressive skills) with Docker-packaged service-and-data back ends across a two-level loop:
1. **Isolate `Task`, `Step Proposer`, and `Outer Proposer` roles via OS namespaces and block both verbatim and example leakage**: Run each session in separate OS user, mount, process, and network namespaces (`Task` sees one task statement + read-only checkpoint and scores `0` on native web calls, off-cluster hosts, dataset names, or outbound calls carrying `>= 80` normalized task characters; `Step Proposer` sees current-cycle `evolve` tasks/sessions, read-only strategy, domain competency norms, and a human-fulfilled **resource index** for licensed/credentialed sources, and is **never told a validation set exists**; stateless `Outer Proposer` inspects full kept/rolled-back `evolve` + `validation` histories without container/web access). Gate inner commits to single-commit plugin-only diffs with zero keys, unpacked image/file task-text scans, **and AST/diff checks blocking `evolve` session queries from being copied as usage examples into tool descriptions**.
2. **Pair provenance-returning reference tools with progressive outline-plus-step-file skills, multi-repeat cycle rollback, and cross-model delivery pre-gates**: Expose skills as short step outlines that open on-demand step files (`26` step files across `4` skills) directing source priority and safety abstentions while volatile facts stay in containerized tools (`15` tools over `75` sources). At cycle boundaries, retain candidate `B` over cycle-start `A` on `R >= 2` validation repeats iff equal-weighted benchmark mean improves, **no** benchmark drops by more than $z \sqrt{\hat{\sigma}_A^2 + \hat{\sigma}_B^2}$, and validation-content scans pass (deferring persistent releases to "DO: Pass every self-modification through one acceptance gate" in `recursive-improvement.md`, and adding session-time ceilings when `2.6x` lookup latency matters). Scrub outer `strategy` commits for validation IDs, validation-only passages, dataset names, and task-kind labels, and run a `48`-session (`24`/arm) answer-delivery & plugin-use trial gate (`>= 40 / 48` normal deliveries, `>= 12 / 24` plugin calls) before transferring plugins to new model families. Procedure: [`two-level-plugin-infrastructure-self-evolution`](../skills/two-level-plugin-infrastructure-self-evolution/SKILL.md).

**Scope:** `med-e1` `7`-cycle $\times$ `3`-step (`21`-commit, `94.8 h` on `4 × H100 80 GB`, `Cycles 2` & `7` rolled back, `15 / 21` commits kept at `Cycle 6`) plugin evolution in `DeepSeek Harness` (`Qwen3.8-27B` `medium`-effort task agent; `DeepSeek-V4.1-Flash 1017` `high`-effort step/outer proposers and rubric judge; `79 / 95` usable human-supplied resources, `11` requests; `109` cataloged medical norms [`57` full texts, `3,761` pp.]) producing `4` skills (`26` step files) and `15` tools (`9` retrieval over `67` indexed sources [`93,375` docs, `956,877` sections, `946M` chars] + `8` external/live lookups, `6` offline `UpToDate` point-of-care MCP tools over `22,450` topics), evaluated across `4,190` tasks (`480` evolve / `400` validation / `3,310` proposer-unseen) on `MedXpertQA Text` (`2,450`), `HealthBench Professional` (`525`), and `MentalHealthBench` (`1,215`, `11` languages) over `10` self-hosted `vLLM` model deployments (`arXiv:2612.35112`).

**Evidence**:
- **Source-model & proposer-unseen gains (`arXiv:2612.35112`, `Tables 1, 3, A5–A6`)**: On `Qwen3.8-27B`, `med-e1` lifted `MedXpertQA` **`42.16 -> 49.39` (`+7.22 ± 0.95`)**, `HealthBench Professional` **`48.75 -> 63.22` (`+14.47 ± 2.45`; zero-preserved length-adjusted `44.20 -> 53.36`, `+9.16 ± 2.45`)**, and `MentalHealthBench` **`45.45 -> 56.26` (`+10.81 ± 1.16`, `1.15` clustered SE)** while increasing total runtime `2.6x` (`72.3 -> 188.6 h`, median steps `3/4/3 -> 8/12/7`). Gains persisted on `3,310` strictly **proposer-unseen** tasks (**`+5.36 ± 1.10`, `+14.25 ± 2.71` [`+8.97` len.-adj.], and `+10.32 ± 1.22`**; `judged` tasks cleared pre-fixed `+3 / +5 / +3` gates by `3.0 / 3.5 / 6.1` SEs), though `evolve` gains (`+13.54 / +18.85 / +24.63`) were higher—traced in `Appendix E, G` to step proposers copying `evolve` session queries as examples into tool descriptions that passed verbatim stem scans (`Qwen4-35B-A3B` showed no evolve-vs-unseen gap: `+7.55 ± 2.23` vs. `+7.73 ± 1.05`).
- **Zero-shot cross-family transfer across `8 / 10` deployments & delivery failure diagnosis (`Tables 2, A7–A11`)**: Unchanged plugins improved **all three benchmarks** on `7` additional models (`Mistral-5-Nano` `+13.47 / +15.50 [+8.29] / +4.06`, `Qwen4-35B-A3B` `+7.31 / +12.41 [+5.46] / +9.97`, `GLM-4.7-Flash` `+6.86 / +12.46 [+9.77] / +5.59`, `LingSante-3.1-air-VL` `+1.39 / +12.32 [+9.18] / +10.12`, `Ling-3.0-flash` `+4.24 / +8.40 [+5.00] / +5.39`, `Ling-3.0-flash-Sante` `+4.37 / +9.19 [+5.74] / +3.13`, `Nemotron 3.5 Lightning` `+4.78 / +4.25 [+1.43] / +1.47`). Overall losses on `MedGemma 2` (`-2.61` `MedXpertQA` vs. `+3.65 / +2.62` chat) and `Sage-Med` (`-4.98 / -4.94 / -2.16`) came strictly from delivery/rule failures (`MedGemma 2`: `11.0% -> 24.3%` unanswered [`1,002` prose-only] + `161` `MedXpertQA` sessions zeroed for `>= 80`-char outbound query leakage; `Sage-Med`: `4.6% -> 29.6%` unanswered with `986` max-output truncations); across **tasks answered in both arms (`Table A11`)**, `med-e1` won **`30 / 30` deployment–benchmark cells** (including `Sage-Med` `+6.09 / +7.70 / +1.71`).

Tension with "DON'T: Promote bundled text-space skill edits on aggregate clean validation accuracy alone" (recursive-improvement.md) and "DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner" (recursive-improvement.md): `med-e1` (`arXiv:2612.35112`) enforces `R >= 2` per-benchmark SE-guarded non-regression (`Cycles 2` & `7` rolled back) while isolating validation sets and rubric evaluators completely from `Task` and `Step Proposer` containers—and additionally pairs pre-commit diff/image scans with runtime OS-namespace isolation, echoing "DON'T: Use a pre-execution skill scanner as the sole admission gate for third-party skills" (this file).

Tension with "DON'T: Assume more skills always helps" (this file) and "DO: Charge a token penalty for every injected skill document" (this file): dumping 75 reference sources or 26 workflow protocols eagerly into prompt context would overwhelm working memory, whereas `med-e1` (`arXiv:2612.35112`) exposes only `4` short skill outlines and `15` tool schemas up front—opening the `26` step files and containerized indices strictly on demand—while still requiring `48`-session delivery pre-gates and session-time ceilings to bound the `2.6x` tool-consultation latency overhead.

Tension with "DO: Pair validation-gated harness self-improvement with dense scale feedback on constructive tasks, and evolve harnesses per model rather than transferring a stronger model's harness" (recursive-improvement.md): model-specific execution wrappers can underperform when moved across backbones, whereas modular **reference-tool + progressive workflow-skill plugins** (`med-e1`, `arXiv:2612.35112`) transfer unchanged from `Qwen3.8-27B` to `7` other deployments across `5` external model families (`+13.47 / +15.50` on `Mistral-5-Nano`; `30 / 30` positive cells when both arms deliver answers) provided target models pass structured answer-delivery and output-limit pre-checks.

See also "DO: Separate persistent knowledge from executable skills" (this file), "DO: Pair anti-pattern MCP tool annotations and schema-discovery tools with durable async handles and correlation-ID ops logging, without silently injecting missing query filters" (this file), "DO: Make the improvement mechanism part of the agent's editable source" (recursive-improvement.md), and "DO: Pass every self-modification through one acceptance gate" (recursive-improvement.md).

> Source: med-e1: Towards Building Action Infrastructure for Medical Agents by Recursive Self-Improvement (arXiv:2612.35112)

### DO: Co-evolve shared policies and group-delexicalized skill libraries with stage-masked selection, utilization, and delayed reuse credits

When post-training multimodal or multi-domain reasoning policies from self-generated verifiable trajectories (`Skill-\pi`), trajectory-only self-improvement (`STaR`, `ReSTEM`, `R3V`, `VISTA`) traps exploration inside already-solvable regions, while flat trajectory-level `GRPO` conflates *which skill was selected* with *how well it was executed* and gives zero expected gradient to post-rollout skill reflections ($\mathbb{E}_{e_i \mid h_i}[R(\mathcal{O}_i)\nabla_\theta \log \pi_\theta(e_i \mid h_i)] = 0$). Co-evolve parametric weights and a persistent skill library across three stage-credited decisions:
1. **Induce delexicalized group-level skills (`m >= 5`) and gate dense retrieval with canonical structural-state filtering plus `null`-capable policy selection**: Assign each problem a canonical structural/visual state $v_i = (\mathrm{domain}_i, \mathrm{pattern}_i, \mathrm{operation}_i)$ under deterministic pattern precedence (`solve > compare > measure > count > classify > identify`). Strip entities, values, choices, and final answers into transient local observations first, and induce or consolidate persistent skills $s_j = (v_j, \delta_j, \rho_j, u_0 = 0.50)$ **only** when `>= 5` unique solved samples share $(v_i, \cos \ge 0.80)$ (emitting `<NO_SKILL/>` if inconsistent). At rollout time, hard-filter $\mathcal{C}_i^{(t)} = \{s_j \mid v_j = v_i\}$ before top-$L = 5$ capability-query retrieval, sample $K = 2$ policy-judged selection branches permitting `"selected_skill_id": null` abstention, and inject selected skills strictly as optional advice overridable by visible evidence.
2. **Route decomposed branch-selection, within-branch utilization, and delayed cross-group EMA reuse advantages via stage token masks**: Across $G = 8$ rollouts/branch ($KG = 16$), apply between-branch advantage $A_{i,k}^{\mathrm{sel}} = (\bar{r}_{i,k} - \mu_i^{\mathrm{sel}}) / (\sigma_i^{\mathrm{sel}} + \eta)$ strictly to selection tokens $\mathcal{M}^{\mathrm{sel}}$ and within-branch residual advantage $A_{i,k,g}^{\mathrm{util}} = (r_{i,k,g} - \bar{r}_{i,k}) / (\sigma_{i,k} + \eta)$ strictly to utilization tokens $\mathcal{M}^{\mathrm{util}}$. Store post-rollout reflection tokens and behavior-policy log-probabilities, update constructed skill utilities once per *subsequent query* reuse via $u_j^{(\ell)} = (1-\alpha)u_j^{(\ell-1)} + \alpha \bar{r}_j^{(\ell)}$ ($\alpha = 0.10$), normalize $A_i^{\mathrm{evo}}$ across **distinct construction groups** $\mathcal{H}$ for $\mathcal{M}^{\mathrm{evo}}$ ($\lambda_{\mathrm{sel}} = 0.3, \lambda_{\mathrm{evo}} = 0.5$), and validate `(policy, library)` checkpoints jointly via "DO: Pass every self-modification through one acceptance gate" (`recursive-improvement.md`). Procedure: [`stage-credited-skill-policy-coevolution`](../skills/stage-credited-skill-policy-coevolution/SKILL.md).

**Scope:** `Skill-\pi` evaluated in two settings on `8 × NVIDIA A800 80 GB` GPUs (`bfloat16`): (1) `3`-round controlled `SFT`-only self-improvement (`Skill-\pi-SFT`, `10` rollouts/query, LLM-backbone updates) on `Qwen2.5-VL-3B/7B-Instruct` across `SLAKE` (`1,681/355`), `VQA-RAD` (`940/251`), and `Geometry3K` (`2,101/601`) against `STaR`, `ReSTEM`, `RFT`, `R3V`, `VISTA`, and `Qwen3-VL-32B` `SFT-Oracle`; and (2) `3`-to-`10`-round stage-masked `LoRA` (`rank 64`) `GRPO`/`DAPO`/`GSPO` co-evolution (`Vision-SR1-Cold-9K` + `Vision-SR1-47K`, $L=5, K=2, G=8, m=5, \tau_{\mathrm{grp}}=0.80$) on `Qwen2.5-VL-7B` and `Qwen3-VL-8B` across `7` benchmarks (`MathVerse`, `MATH-Vision`, `MathVista`, `We-Math`, `HallusionBench`, `ChartQA`, `MMMU` val; verifiable training answers required; `arXiv:2612.32245`).

**Evidence**:
- **`3x` evolutionary / `2.7x` data efficiency, `25.79%` unresolved-query recovery & `7`-benchmark MLLM gains (`arXiv:2612.32245`, `Tables 1–3, 9–10`, `Fig. 4`)**: `Skill-\pi-SFT` lifted `Qwen2.5-VL-3B` **`52.21 -> 64.06 (Iter 1) -> 67.33 (Iter 3, +15.12)`** and `7B` **`62.20 -> 67.40 (Iter 1) -> 69.92 (Iter 3, +7.72)`**—matching `3`-iteration baseline averages in **`1` round (`3x`)** while shrinking retained training samples **`7.6K -> 3.2K -> 2.7K` (`2.7x` data efficiency; `-67.5%` vs. `VISTA`'s `8.3K` in Round 3)**, beating `32B` `SFT-Oracle` (`62.68` / `64.60`), and recovering **`25.79%` mean (`29.53% / 25.39% / 22.46%`)** of `0 / 5` unguided failures (`Fig. 4a`). Full `Skill-\pi` lifted `Qwen2.5-VL-7B` **`58.3% -> 65.5%` (`+7.2` pp Base, `+3.1` pp over matched `16`-rollout `No-skill GRPO` `62.4%`, `+2.6` pp over `ThinkLite-VL-7B` `62.9%`, peaking at `66.2%` in Rounds `6` & `8`; `65.9%` with `DAPO`, `65.2%` with `GSPO`)** and `Qwen3-VL-8B` **`70.3%` (`71.3%` TIR) `-> 75.4%`**.
- **Stage-credit, retrieval-harm, co-evolution & `-7.3%` compute ablations (`Tables 4, 6–8, 12–13`, `Figs. 3, 4b`)**: `Stage-Specific` credit (`65.5%` Acc / `62.8%` Guided / `66.1%` Sel. Qual.) beat `Flat GRPO` (`63.6% / 58.9% / 61.7%`), `Shared Task` (`64.2%`), `Utilization-Only` (`63.9%`), and answer-only w/ $\lambda_{\mathrm{sel}}=\lambda_{\mathrm{evo}}=0$ (`63.2%`, `-2.3` pp); removing `Selection`, `Utilization`, or `Evolution` cost `-2.6`, `-3.2`, and `-2.8` pp; group skills beat sample skills (`+3.7` pp) and trajectory memory (`+5.3` pp); state-filtered policy selection cut `Harm Rate` from `8.7%` (Random) and `6.3%` (Top-1 Sim.) to **`3.2%`** while pre-reuse $u_j$ predicted next-query success monotonically (**`38.4% -> 76.3%`**); co-evolving both beat library-only (`61.5%`) and policy-only (`64.2%`) and reached **`64.3%` even with test-time retrieval off**; and per-round `8 × A800` GPU-hours fell **`63.2 -> 60.6 -> 58.6` (`-7.3%`)** as rollouts shortened `735 -> 648` tokens (skill ops `10.1%–12.3%`).

Tension with "DON'T: Score by semantic relevance alone and pack by top-k" (this file) and "DON'T: Rely on dense semantic embeddings alone for retrieving code or executable skills without execution verification" (this file): `Skill-\pi` (`arXiv:2612.32245`) directly quantifies top-`1` dense similarity's `6.3%` `Harm Rate` (`-2.1` pp accuracy loss) and resolves it for natural-language reasoning skills via canonical structural-state equality ($v_j = v_i$), policy-judged applicability ranking with `null` abstention (`3.2%` `Harm Rate`), and per-query EMA reuse utility ($u_j$: `38.4% -> 76.3%` transfer success).

Tension with "DO: Calibrate correction-distilled skills to the solver role both before and after library merging while keeping stepwise verifiers skill-blind" (this file) and "DON'T: Promote bundled text-space skill edits on aggregate clean validation accuracy alone" (recursive-improvement.md): use `SC2SE` (`arXiv:2612.03069`) when operating over frozen API backbones without RL gradients, whereas when `LoRA` or backbone post-training is available (`Skill-\pi`, `arXiv:2612.32245`, `Table 13`), co-evolving policy weights alongside `m >= 5` group-consolidated skills scored by individual delayed EMA reuse utility $u_j$ yields `+5.4` pp (`60.1% -> 65.5%`, internalizing `+4.2` pp to `64.3%` even with retrieval disabled) vs. `+1.4` pp (`61.5%`) from evolving the text library alone.

See also "DO: Decompose skills to subtask level" (this file), "DO: Measure transfer density, not just skill count" (this file), "DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner" (recursive-improvement.md), "DO: Attest environment-gateway action dispatch and sanitize skill libraries and policy checkpoints together in co-evolving RL" (recursive-improvement.md), and "DO: Pass every self-modification through one acceptance gate" (recursive-improvement.md).

> Source: Skill-$\pi$: Skill-Policy Co-Evolution for Self-Improving Multimodal Reasoning (arXiv:2612.32245)

---

## Related Skills

For implementation details on the procedures behind these rules:
- [`skill-design-methodology`](../skills/skill-design-methodology/SKILL.md) — Full skill authoring methodology
- [`capability-aware-skill-selection`](../skills/capability-aware-skill-selection/SKILL.md) — BPS algorithm and capability model
- [`knowledge-compounding-loop`](../skills/knowledge-compounding-loop/SKILL.md) — Persistent knowledge accumulation
- [`iterative-instruction-refinement`](../skills/iterative-instruction-refinement/SKILL.md) — NPO-style revision loop
- [`rag-evidence-triage`](../skills/rag-evidence-triage/SKILL.md) — Three-way evidence classification
- [`skill-evolution-defense`](../skills/skill-evolution-defense/SKILL.md) — Hardening skill evolution loops
- [`hallucination-mean-shift-probe`](../skills/hallucination-mean-shift-probe/SKILL.md) — Linear probe hallucination detection
- [`prefix-preserving-context-assembly`](../skills/prefix-preserving-context-assembly/SKILL.md) — Database-style context assembly
- [`protocol-preserving-context-trimming`](../skills/protocol-preserving-context-trimming/SKILL.md) — Protocol-aware context trimming and budget guardrails
- [`persistent-agent-migration`](../skills/persistent-agent-migration/SKILL.md) — Runtime-independent agent migration
- [`trajectory-aware-eval-pruning`](../skills/trajectory-aware-eval-pruning/SKILL.md) — Trajectory-aware benchmark item selection
- [`procedural-family-skill-consolidation`](../skills/procedural-family-skill-consolidation/SKILL.md) — Hierarchical global/local skill consolidation
- [`speculative-macro-commit`](../skills/speculative-macro-commit/SKILL.md) — Pre-executing multi-step tool action skeletons
- [`counterexample-guided-repair`](../skills/counterexample-guided-repair/SKILL.md) — Multi-turn artifact refinement using counterexample witnesses
- [`nlip-agent-message-envelope`](../skills/nlip-agent-message-envelope/SKILL.md) — Standardized semantic message envelopes and gateway bridging
- [`stable-skill-evolution`](../skills/stable-skill-evolution/SKILL.md) — Adam-style stabilization for skill evolution
- [`graph-of-skills-scaling`](../skills/graph-of-skills-scaling/SKILL.md) — Typed graph structure for skill library scaling
- [`static-dynamic-verification-gap-measurement`](../skills/static-dynamic-verification-gap-measurement/SKILL.md) — Measuring static-pass dynamic-fail gaps
- [`bayesian-backward-disagreement-anchor`](../skills/bayesian-backward-disagreement-anchor/SKILL.md) — Label-free multi-agent disagreement resolution
- [`ledger-orchestrated-coding-loop`](../skills/ledger-orchestrated-coding-loop/SKILL.md) — File-ledger multi-turn loop with test veto
- [`google-adk`](../skills/google-adk/SKILL.md) ([`orchestration-patterns.md`](../skills/google-adk/references/orchestration-patterns.md)) — Three pillars of agent orchestration (Graph, Collaborative, Dynamic)
- [`capability-matched-skill-adaptation`](../skills/capability-matched-skill-adaptation/SKILL.md) — Adapting skill text across executor capability bottlenecks
- [`decoupled-interface-action-repair`](../skills/decoupled-interface-action-repair/SKILL.md) — Decoupled semantic commitment and interface-specific realization repair
- [`composite-skill-vulnerability-scanner`](../skills/composite-skill-vulnerability-scanner/SKILL.md) — Dependency-graph static/LLM auditing and sandbox-verified repair for local and cross-skill composite vulnerabilities
- [`contrastive-meta-skill-harness-evolution`](../skills/contrastive-meta-skill-harness-evolution/SKILL.md) — Offline contrastive meta-skill precomputation paired with bounded online harness evolution (`Meta^2`)
- [`counterfactual-tool-dependency-induction`](../skills/counterfactual-tool-dependency-induction/SKILL.md) — Counterfactual sandbox verification of tool dependency graphs with 1-hop top-2 retrieval (`LIBRA`)
- [`verified-telemetry-tool-routing`](../skills/verified-telemetry-tool-routing/SKILL.md) — Host-verified Substrate State Telemetry (`SST`) projection and operational tool routing
- [`mcp-hallucination-boundary-guards`](../skills/mcp-hallucination-boundary-guards/SKILL.md) — Pre-execution feasibility gates, confusion-tool isolation, and transactional state ledgers for MCP agents
- [`two-phase-framework-ui-codegen`](../skills/two-phase-framework-ui-codegen/SKILL.md) — Compatibility-ordered two-phase LoRA tuning and relationship-gated adapters for multi-framework UI codegen
- [`feedback-poisoning-skill-promotion-guard`](../skills/feedback-poisoning-skill-promotion-guard/SKILL.md) — Four-gate defense against reference-feedback backdoor poisoning in text-space skill optimization (`SkillOpt`)
- [`hybrid-sandbox-skill-intent-audit`](../skills/hybrid-sandbox-skill-intent-audit/SKILL.md) — Three-layer static, safety-constrained sandbox dry-run, and agentic SARIF skill intent audit
- [`tiered-contract-readiness-gate`](../skills/tiered-contract-readiness-gate/SKILL.md) — Zero-LLM MCP readiness remediation split into static, ambiguity-refusing parametric, and checker-bound delegated contracts with ordered release gating (`ProdPilot`)
- [`regret-guided-continual-harness-evolution`](../skills/regret-guided-continual-harness-evolution/SKILL.md) — Signature-keyed continual playbook gating with paired directional regret and one-pass `[iff]` scope guards (`GUARD`)
- [`asynchronous-system1-harness-evolution`](../skills/asynchronous-system1-harness-evolution/SKILL.md) — Past/present/future (`state`/`proc`/`wm`) harness module routing with `L=3` consecutive-loss quarantine (`JevRSI`)
- [`tool-implementation-grounded-skill-revision`](../skills/tool-implementation-grounded-skill-revision/SKILL.md) — AST-indexed script contract extraction, trace alignment, and bounded `<= 4`-substring `SKILL.md` patching without task verifiers (`VISE`)
- [`anti-leakage-sparse-feedback-memory-distillation`](../skills/anti-leakage-sparse-feedback-memory-distillation/SKILL.md) — Verdict-anchored contradiction/error write routing paired with Turn-0 API-names-only cues and on-demand pitfall retrieval (`ZhuLong-SE`)
- [`dual-role-model-harness-coevolution`](../skills/dual-role-model-harness-coevolution/SKILL.md) — Shared-weight `Improver`+`Solver` `GRPO` co-evolution for domain skills and SQL views (`MedicalRSI`)
- [`shared-console-async-simulation-mcp`](../skills/shared-console-async-simulation-mcp/SKILL.md) — `7`-tool MCP server (`query` + `browse` BM25 manual progressive disclosure + `5` sync/async primitives), step-atomic `cycle hold` inspection, and human `console history` coexistence for live simulation engines
- [`causally-ordered-layered-harness-evolution`](../skills/causally-ordered-layered-harness-evolution/SKILL.md) — Three-layer zero-cache evaluation floor + four-layer upward-evidence bottom-up harness diagnosis and `Invalidate/Accept/Reject` gating (`SearchEvo`)
- [`task-conditioned-model-harness-weaving`](../skills/task-conditioned-model-harness-weaving/SKILL.md) — Task-conditioned executor routing and `<= 8` typed `Living Pool` component composition with native-peer replay (`HarnessWeaver`)
- [`declarative-frontend-state-mcp-exposure`](../skills/declarative-frontend-state-mcp-exposure/SKILL.md) — `MCP-Web` (`arXiv:2612.19621`) shared-schema whole-state setters, `2.4x`-smaller `schemaIndex` summaries, batched validation errors (`+9.8` pp), and validated per-app error hints
- [`failure-driven-mcp-tool-evolution`](../skills/failure-driven-mcp-tool-evolution/SKILL.md) — Production MCP failure-driven evolution loop: `correlationId` vs. developer-facing `failureStage` telemetry, `4`-class root-cause cataloging, `CRITICAL`/`CORRECT`/`WRONG` anti-pattern annotations + `describeIndices` without silent filter injection, durable externalized `queryId` async handles, and `~95%` REST-vs-MCP bulk token routing (`AIRun`, `arXiv:2612.21382`)
- [`single-backbone-mdl-and-semantic-harness-verification`](../skills/single-backbone-mdl-and-semantic-harness-verification/SKILL.md) — Zero-rollout conditional-MDL + calibrated semantic-AST harness verification and `LOHO` hunk pruning on small operational suites
- [`program-level-kv-reuse-agentic-reflection`](../skills/program-level-kv-reuse-agentic-reflection/SKILL.md) — Training-free program-level inter-stage KV and recurrent-state pinning, `$\delta$`-bounded home-decode `P/D` locality, and deployment-probed `FP8` speculative draft truncation (`TurboReflect`, `arXiv:2612.27680`)
- [`observation-dependency-step-fusion`](../skills/observation-dependency-step-fusion/SKILL.md) — Two-phase eager-ready observation-dependency `CodeAct` step fusion combining locally resolved operations, prerequisite fetches for deferred turns, and selective `print` emission (`ODFuse`, `arXiv:2612.28010`)
- [`behavioral-rubric-guided-harness-evolution`](../skills/behavioral-rubric-guided-harness-evolution/SKILL.md) — Implementation-agnostic `4`-field behavioral rubrics (`desired_behavior`, `applicable_context`, `boundary_constraints`, trace `evidence`), `3`-tier provenance memory retaining rejected edits, parallel `Structural` + `Guidance` realization, and `>= 4/5` applicability-screened cross-environment rubric transfer (`RHE`, `arXiv:2612.33053`)
- [`two-level-plugin-infrastructure-self-evolution`](../skills/two-level-plugin-infrastructure-self-evolution/SKILL.md) — Two-level OS-namespace-isolated plugin evolution pairing Docker-backed reference tools (`15` tools over `75` sources) with progressive outline-plus-step-file skills (`4` skills, `26` step files), validation-gated multi-repeat cycle rollback, AST example-leakage guards, and `48`-session cross-model delivery pre-gates (`med-e1`, `arXiv:2612.35112`)
- [`stage-credited-skill-policy-coevolution`](../skills/stage-credited-skill-policy-coevolution/SKILL.md) — Shared-policy stage-masked RL co-evolution across canonical-state-filtered `null`-capable skill selection, within-branch utilization, and delayed cross-group EMA reuse utility over `m >= 5` delexicalized group skills (`3x` evolutionary / `2.7x` data efficiency, `6.3% -> 3.2%` retrieval harm; `Skill-\pi`, `arXiv:2612.32245`)

## Sources

- Break It Down, Pass It On: arXiv:2608.20274
- Optimal Skill Selection: arXiv:2608.19993
- WikiSkill: arXiv:2608.27454
- Naive Prompt Optimization: arXiv:2608.27266
- ACE Lens: arXiv:2608.27260
- Knowing Before Answering: arXiv:2608.27661
- EvoSkill Injection: arXiv:2608.30429
- Hallucination Mean Shift: arXiv:2608.28930
- ContextPipe: arXiv:2609.00749
- Runtime-Independent Persistent Agents: arXiv:2609.00546
- Efficient SWE Agent Benchmarking: arXiv:2609.01603
- SkillGLoW: arXiv:2609.02217
- Repo-To-Skill: arXiv:2609.02749
- Speculative Macro Commit: arXiv:2609.03236
- ExecRetrieval: arXiv:2609.01865
- Natural Language Interaction Protocol (NLIP): arXiv:2609.04135
- A Theory of Reliable Self-Evolution for Agent Harnesses: arXiv:2609.08175
- RobustSGPO: arXiv:2609.09646
- RRSI: arXiv:2609.24972
- Evolutionary Safety of Recursive Self-Improving AI: arXiv:2609.31186
- The Last AI Built by Humans: arXiv:2609.11873
- Zero-Shot Self-Orchestration: arXiv:2608.26480
- Google Cloud Tech / ADK 2 Orchestration: Graph, Collaborative & Dynamic Workflows
- Protocol-Preserving Context Trimming: arXiv:2609.16461
- SkillDRE: arXiv:2609.32400
- Pretext: arXiv:2609.39607
- Evolving to Match Capabilities (Skill Adaptation): arXiv:2610.33024
- Skill$^{\infty}$: arXiv:2610.35434
- RSIV-Harness: arXiv:2610.35316
- Matched Capabilities, Different Behaviors (MICA & DART): arXiv:2610.34298
- MCP vs CLI for AI Agents: arXiv:2610.30157
- Tool-Calling LLM Agents Under Realistic MCP Faults (MCP-Injector): arXiv:2610.32555
- Scan Before You Install (Composite Skill Vulnerability Scanner): arXiv:2610.37901
- Poisoned Skills (Markdown Skill Jailbreaks): arXiv:2610.37738
- SkillMem (Compact External Skill Memory for Latent MAS): arXiv:2610.37935
- LatentTriad (Pre-Action Latent Risk Representations): arXiv:2611.05088
- Meta$^2$ (Precomputing Reusable Knowledge for Online Harness Evolution): arXiv:2611.05139
- LIBRA (Programmatic Induction of Executable Tool Libraries): arXiv:2611.05445
- Agent Harness Awareness (Verified Telemetry into Operational Control): arXiv:2611.05391
- MCPHallu (Reasoning, Execution, and Memory Hallucinations in MCP Agents): arXiv:2611.07689
- MCP-Eco (Linked Dataset of MCP Servers, Consumers & Activity): arXiv:2611.06897
- Phase-wise MLLM Tuning for Multi-framework WebUI Code Generation: arXiv:2611.01692
- Rethinking Code Representations for Agentic Software Engineering: arXiv:2611.07286
- When Feedback Becomes a Backdoor (SkillOpt Reference-Feedback Poisoning): arXiv:2611.09348
- The Devil Wears Markdown (Hybrid Static, Dynamic & Agentic Skill Intent Audit): arXiv:2611.10830
- Is Recursive Self-Improvement Safe?: arXiv:2611.10261
- SceneAgent (Multi-Agent Framework for Portable Game Scene Generation): arXiv:2611.17821
- ProdPilot (Layered Zero-LLM MCP Server for Production Readiness & Deployment): arXiv:2611.17381
- SecCARD (A2A Agent Card Discovery Validation, cited from adk-security-and-evaluation.md): arXiv:2611.18887
- Agent-ZTA (Bidirectional Security-State Propagation, cited from multi-agent-coordination.md): arXiv:2611.18999
- Beyond Plain MCP (Code Mode, Return-Shape Stubs & Decision Routers): arXiv:2611.19123
- ToolPulse (Online Cueing, Spotting & Detour-vs-Outcome Gap): arXiv:2611.19275
- Rule-Based Linguistic Tools in Prompt vs over MCP: arXiv:2611.19439
- ConvRSI (From Recursion to Convolution: Parallel Self-Improvement for Multi-Agent Systems): arXiv:2611.20891
- Procedure without Judgment (cited from recursive-improvement.md): arXiv:2611.21529
- Harnesses That Improve Themselves (Unifying Framework for Self-Improving Agent Harnesses): arXiv:2611.22299
- JevRSI (cited from recursive-improvement.md): arXiv:2611.22432
- GUARD (cited from recursive-improvement.md): arXiv:2611.23476
- CompAct-Bench (Working-Context Compaction Timing & Epistemic State Distortion): arXiv:2611.25673
- LLM Agent Authorization Across Context Compaction (cited from agent-sandbox-safety.md): arXiv:2611.32194
- FinVeriQA (cited from agent-evaluation-quality.md): arXiv:2611.25071
- VISE (Verifier-Independent Skill Self-Evolution with Feedback from Tool Implementations): arXiv:2611.32480
- ZhuLong-SE (Self-Evolving Beyond Human-Crafted Experience for EDA Scripting): arXiv:2611.26912
- MedicalRSI (cited from recursive-improvement.md): arXiv:2611.26806
- SelfWrite (cited from recursive-improvement.md): arXiv:2611.29513
- Connecting AI Agents to Live Discrete Element Simulations via MCP (`itasca-mcp` & `yade-mcp`): arXiv:2611.33926
- Chasm (cited from multi-agent-coordination.md): arXiv:2611.34278
- Recursive Self-Improvement of Large Language Models: A Meta-Analysis: arXiv:2612.14864
- SearchEvo (cited from recursive-improvement.md): arXiv:2612.15230
- HarnessWeaver (cited from recursive-improvement.md): arXiv:2612.16328
- ACP (Reliability Must Be A Protocol-Level Requirement of the Agentic Web): arXiv:2612.16953
- MCP-Web (Effortlessly Exposing Frontend State, Actions, and UIs as Tools to AI Agents at Scale): arXiv:2612.19621
- MCP Error Messages Written for Developers (cited from agent-sandbox-safety.md): arXiv:2609.35381
- AIRun (A Production Framework for Failure-Driven MCP Tool Evolution): arXiv:2612.21382
- A2M (cited from agent-sandbox-safety.md): arXiv:2609.26761
- Log-To-Leak (cited from agent-sandbox-safety.md): arXiv:2610.36108
- MDL-Gate & RSI-Verifier (cited from recursive-improvement.md): arXiv:2612.19209
- Evaluating Recursive Self-Improvement for Agent Token Efficiency (cited from recursive-improvement.md): arXiv:2612.22689
- Pallas14 (Tool-Level MCP Experience & Five-Program Engineering Interoperability): arXiv:2612.23474

### DO: Bind zero-code Markdown pipelines via symmetric port isomorphism, per-worker CWD sandboxing, and MCP-verified status manifests

When orchestrating multi-stage, human-steered asset or document generation pipelines in general-purpose agent harnesses without writing imperative Python/TypeScript state graphs (`WeaveMX`), prevent cross-run layout drift, chat-summary constraint loss, parent-directory crawling, and full-pipeline replay via two-tier port enforcement and session-resumed surgical edits:
1. **Decouple intrinsic worker port aliases from extrinsic stage bindings and audit `3` symbolic wave conditions before dispatch**: Author flat worker specs (`.agent/agents/*.md`) referencing only local aliases ($\mathcal{I}_{\mathrm{agent}} = \langle F_{\mathrm{in}}^{\mathrm{loc}}, F_{\mathrm{out}}^{\mathrm{loc}}, P_{\mathrm{in}}^{\mathrm{loc}}, P_{\mathrm{out}}^{\mathrm{loc}} \rangle$), bind concrete paths in `orchestrator/stage*.md` via explicit scope prefixes (`./`/`../`, `${RUN_DIR}`, `${PROJECT_DIR}`), defer multimodal synthesis behind embedded Markdown placeholders and human review gates, and block activation on any violation of *Symmetrical Port Contract Isomorphism* (rejecting prose-only parameters omitted from `Parameters:`), *Causal Input Availability* across symbolic waves ($\mathcal{F}_{\tau-1}, \mathcal{P}_{t_{\mathrm{start}}-1}$), or *Dynamic Placeholder Resolution*.
2. **Isolate per-worker CWDs, delegate provisioning and intra-stage waves, and enforce zero-LLM MCP pre/post-flight gates**: Delegate folder/manifest scaffolding to a `model: flash` provisioner (`weave_init`), run intra-stage waves and batch `weave_read` checks inside ephemeral per-stage sub-orchestrators (routing generator–verifier loops via `send_message`), require Turn-1 `weave_verify` (`blocked/*` on missing required inputs) and `weave_update` output existence checks on closed 7-key `weave.md` manifests while forbidding parent-folder `ls`/`dir` scans and binary context reads, and propagate post-hoc surgical edits by waking recorded `conversation_id` sessions (`send_message`) while separating run-local preferences ($C_{\mathrm{taste}}$) from audited specification updates ($C_{\mathrm{sys}} \to \sigma_{k+1} \in \Sigma_{\mathrm{valid}}$). Procedure: [`port-contract-manifest-orchestration`](../skills/port-contract-manifest-orchestration/SKILL.md).

**Scope:** `WeaveMX` zero-code Markdown orchestration layer, `weave` Node.js MCP server (`5` deterministic filesystem tools), and out-of-band filesystem-polling UI evaluated in Google Antigravity (`agy`) across two end-to-end case studies: `KidsWiki` (`2` stages, `4` roles on `model: flash`, `topic="Rocket"` at `target_age=4` and `11`, `<= 2` revision cycles) and production `TheTuneMachine` (`9` stages, `17` roles, `5` review gates, `51` isolated worker workspaces + `9` provisioners + `9` stage sub-orchestrators across `Gemini 4 Carbon`, `Gemini 4 Hydrogen`, and `Gemini Flash` producing a `90`-min, `4`-act, `15`-segment + `15`-track YouTube episode in `1 h 23 min` active time, plus a `6`-stage post-publication surgical edit) (`arXiv:2611.35783`).

**Evidence**:
- **Compact hierarchical orchestration overhead (`21.1%`) & isolated verification (`arXiv:2611.35783`, `§6.1–§6.2`, `Figs 7–8`)**: In `KidsWiki`, parallel `Fact Checker` + `Age Checker` audits with `send_message` writer wakeup caught and repaired single-pass factual hallucinations (`"flies all the way to the stars"` -> Earth orbit/Moon) prior to Stage 2 illustration. In `TheTuneMachine` (`8.52M` uncached episode tokens across `51` worker manifests), isolating intra-stage waves inside `9` ephemeral `Stage Orch. (S1)–(S9)` sub-orchestrators (`0.85M` combined, peaking at `0.36M` in Stage 3) held `Root Orchestrator` to `0.95M` (`0.54M` Carbon + `0.41M` Hydrogen)—keeping **total coordination to `21.1%` (`1.80M / 8.52M`)** while `model: flash` absorbed `15`-way `Fact Checker` / `Subtitler` fan-outs and `9` provisioners, and out-of-band `weave.md` disk polling added **`0` LLM monitoring tokens**.
- **Zero-spawn `6`-stage surgical asset cascade (`11.3%` uncached cost, `§6.2`)**: Patching one post-publication sentence in `Act01_Segment01` cascaded across **`6` stages (Stages 3, 4, 6, 7, 8, and 9)** via **`8` `send_message` dispatches to `7` existing worker sessions (`0` `invoke_subagent` calls)**, skipping `17` Stage 3 verifiers, Stage 5 (`3` agents), and `14` untouched audio/SRT/MP4 shards to finish in **`14 min` (`19` orchestrator + `52` subagent steps) at `0.96M` uncached tokens (`0.88M` in + `0.08M` out, `+ 10.49M` cached = `11.45M` total; `11.3%` of full-episode uncached spend)**.

Tension with "DO: Keep deterministic steps in code and explicit graph edges; delegate to LLMs only for reasoning" (this file): compiled Python/TypeScript state graphs (`ADK 2`, `LangGraph`) suit fixed, high-throughput headless backend services, whereas in interactive human-steered asset pipelines (`arXiv:2611.35783`), rewinding compiled state dictionaries replays downstream edges unless custom skip/dirty-bit guards were pre-coded—making Markdown port contracts + zero-LLM MCP `weave_verify`/`weave_update` boundary gates + `send_message` surgical wakeup (`11.3%` uncached cost, `0` new spawns) preferable during interactive creation.

Tension with "DON'T: Let the model author raw diffs or full rewrites for declarative manifests" (agent-sandbox-safety.md) and "DON'T: Certify permission manifests on trial-wise blocking or HTTP-only sinks without catalog vulnerability and author-clustered M_eff" (agent-evaluation-quality.md): workers never rewrite `weave.md` YAML frontmatter in raw prose; all lifecycle and port-promotion mutations pass through schema-validated zero-LLM MCP tools (`weave_init`, `weave_verify`, `weave_update`), and `weave.md` tracks cooperative intra-owner workspace provenance rather than hostile third-party tool-permission certification. See also "DON'T: Poll global backend quiescence to close a session or screen status endpoints only on idle backends" (agent-sandbox-safety.md), "DON'T: Gate post-migration code repairs on typical inputs, repairer self-tests, or LLM-filtered legacy-binding assertions" (agent-evaluation-quality.md), and "DO: Use deterministic scripts for supervision polling, not LLM calls" (multi-agent-coordination.md).

> Source: WeaveMX: Zero-Code Orchestration of Structured Multi-Agent Systems for Asset Generation (arXiv:2611.35783)

### DO: Synchronize MCP integration-boundary fixes across packaging specs, stdio channels, and auto-invoked diagnostics

When maintaining or auto-repairing Model Context Protocol (`MCP`) servers, do not treat bug fixes as single-file Python/TypeScript edits or rely on the LLM to select specialized diagnostic probes from a passive tool palette:
1. **Audit and synchronize across all four integration boundaries (`67.5%` of fixes)**: Trace every change across handler code, advertised tool schemas (`items`, optional unions, names, registration), startup/packaging files (`pyproject.toml`, `.python-version`, `Dockerfile`, CI YAML, environment-variable readers), `stdio`/`stderr` stream hygiene (`protocol output isolation` keeping `stdout` strictly JSON-RPC), and README host JSON configuration examples.
2. **Invoke configuration cross-checks and live `stdio`/`HTTP` probes automatically from harness heuristics**: Because models routinely call broad repository inspectors while ignoring specialized probes (`0%–5%` selection), trigger cross-file version/setting reconciliation and local `stdio`/`HTTP` handshake probes deterministically in preprocessing whenever modified files or error logs touch startup, configuration, or transport boundaries.

**Scope:** Two-phase empirical study of `221` fix-bearing Python MCP issues (`226` fix artifacts across `107` repositories; `197` localizable repairs coded into `10` groups and `60` action patterns) plus `MCP-RepairBench v1.0.0` (`60` real offline tasks across `25` disjoint/post-cutoff Python MCP repositories: `48` runtime-behavior + `12` configuration/package evaluators) evaluating an `MCP-aware` repair agent (`<= 30` turns, `<= 8` evaluator queries, `<= $0.40`/trajectory) vs. a continuous-loop baseline on `gpt-5.4-mini-2026-03-17` and `gpt-4.1-mini-2025-04-14` (`arXiv:2611.39113`).

**Evidence**:
- **Integration-boundary concentration & cross-file dispersion (`arXiv:2611.39113`, `Tables 4–10`)**: `Startup & Environment` (`22.3%`, `44`), `Tool Execution` (`16.2%`, `32`), `Tool Schema & Discovery` (`14.7%`, `29`), and `Documentation` (`14.2%`, `28`—`19/28` fixing install/JSON host config snippets) accounted for **`67.5%` (`133/197`)** of coded repairs (`median 2.0` files, `59.0` LOC across `N = 221`), with `Tool Schema & Discovery` (`77.0` LOC, `3.0` files, `2.0` commits) and `External Service Integration` (`1.20` entropy, `3.0` files) spanning significantly more files/entropy than localized edits (`Kruskal–Wallis` $p \le 0.0195$, Dunn $A_{12}$ `Large`).
- **Repair-agent gains vs. `16.7%` config/package bottleneck & `0%–5%` probe neglect (`Tables 14–18, 22`, `§4.4.5–4.4.6`)**: The `MCP-aware` agent lifted `gpt-5.4-mini` `pass@1` from **`30.0%` (`18/60`) to `56.7%` (`34/60`, `+26.7 pp`, McNemar $p < 0.001$, `$0.125` vs. `$0.174`/repair)** and `pass@3` from **`43.3%` (`26/60`) to `68.3%` (`41/60`, `$0.218` vs. `$0.284`/repair)**, and solved `15/60` (`pass@1`) / `24/60` (`pass@3`) with pre-MCP `gpt-4.1-mini` (`vs. 1/60` exploratory baseline). Yet `20/60` benchmark fixes spanned multiple file formats, `Configuration/package` tasks trailed `Runtime behavior` tasks by `4x` at `pass@1` (**`16.7%` [`2/12`] vs. `66.7%` [`32/48`]**; `41.7%` vs. `75.0%` `pass@3`), and while `inspect_mcp_project` ran in **`59/60` (`98.3%`)** first trajectories, `inspect_mcp_configuration` and `probe_mcp_stdio` ran in **`3/60` (`5.0%`)** each and `probe_mcp_http` in **`0/60` (`0.0%`)** (see [`mcp-repairbench-integration-boundary-fix-patterns`](../research-briefs/mcp-repairbench-integration-boundary-fix-patterns.md)).

See also "DO: Partition automated readiness repairs into static, ambiguity-refusing parametric, and checker-bound delegated contracts behind a zero-LLM MCP server" (this file), "DO: Enforce fast-fail circuit breakers, output schema validation, and grounded-fulfillment gates for MCP tool faults" (this file), and "DON'T: Validate repairs using crash suppression alone" (agent-evaluation-quality.md).

> Source: Repairing Model Context Protocol Software: Fix Patterns, Benchmark, and Agent Evaluation (arXiv:2611.39113)

### DO: Keep document-reconstruction anchoring active during amortized KV-cache compaction for procedural skills and pair with verbatim schemas

When training an amortized emitter to compress procedural `SKILL.md` prompts into per-layer KV-cache prefixes ($m_i = \lceil L_c / r \rceil$ slots) for a frozen LLM, sequential instruction-following distillation (`IF-only` Stage 2) rapidly erases the API identifiers stored in Stage 1 (`anchoring effect`), collapsing downstream tool-call value accuracy:
1. **Anchor Stage-2 forward-KL + gold-CE distillation with low-weight document reconstruction**: Warm-start from teacher-forced document reconstruction ($\mathcal{L}_{\mathrm{KP}}$ with $\alpha = 3$ token upweighting on tool names and argument keys), then optimize $\mathcal{L}_{\mathrm{KD}} + \lambda \mathcal{L}_{\mathrm{gold}} + \mu \mathcal{L}_{\mathrm{anchor}}$ ($\lambda = 1.0$, **low $\mu = 0.2$**; higher $\mu \in [0.4, 0.8]$ degrades `Call-F1`) using trajectory-averaged **forward KL** along student rollouts, pooling encoder hidden states $H$ (not raw $K\|V$) with **`NoPE`** slots routed only into KV-owning full-attention layers.
2. **Keep compact API schemas verbatim alongside compacted procedural KV prefixes, and avoid compacting code-dense skills**: Tool schemas consume only `~12.6%` of skill tokens yet lift `Call-F1` substantially when kept verbatim in the prompt alongside the compacted KV prefix, whereas compacting code-dense software skills degrades pass rates below the no-skill baseline across all tested compactors.

**Scope:** `Anchor` (`~236M`-parameter affine emitter, `7,200` steps on `8 × H200` over `640,833` rows / `>61k` skills) vs. `Attention Matching`, `Still`, `SKIM`, `Cartridges`, and `Activation Beacon` at $r = 4$ (`768` fixed slots for fixed-budget baselines) on `Qwen3-4B-Instruct-2507` and `Gemma-4-E4B-it` across `DomainBench` (`716` tasks, `100` skills), `SOP-Bench`, `LongBench v2`, `SWE-Skills-Bench`, `MedCalc-Bench` (`1,100` tasks), and `APIBench TF Hub` (`685` requests; `3` seeds, `arXiv:2612.02283`).

**Evidence**:
- **Procedural KV fidelity & hybrid verbatim schemas (`arXiv:2612.02283`, `Tables 2–4, 12, 14, 16`)**: At $4\times$ compaction (`138 ms` build vs. `487 s`/skill `Cartridges`, `422.1 -> 102.6 MiB` KV/skill, `30.8` vs. `30.3 ms` `TTFT`), `Anchor` recovered **`65.1%` (`0.497` `Call-F1`)** on `Qwen3-4B` and **`58.9%` (`0.487`)** on `Gemma-4-E4B` vs. **`5.5%–45.0%`** across `AM` (`0.072 / 0.047`), `Still` (`0.125 / 0.231`), `SKIM` (`0.242 / 0.311`), and `Cartridges` (`0.344 / 0.153`), solved **`0.301` vs. `<= 0.103`** of `76` order-dependent tasks (`0.437` full), led `SOP-Bench` (`0.307 / 0.271`), and won `4/6` human-written `MedCalc-Bench`/`APIBench` cells without ever dropping below `No doc.` Adding verbatim tool schemas (`12.6%` tokens, `0.329` `Call-F1` alone) to `Anchor` raised `Call-F1` to **`0.565`** (`0.547 / 0.570` judge completion), whereas on code-heavy `SWE-Skills-Bench` (`+0.007 / +0.016` full-skill lift) every compactor regressed (`-0.049 / -0.078` `Anchor` vs. `-0.166` to `-0.321` baselines).
- **Anchoring & architecture ablations (`Fig. 5`, `Tables 5–6`)**: Dropping $\mathcal{L}_{\mathrm{anchor}}$ in Stage 2 erased identifier reconstruction early and cut `DomainBench` `Call-F1` more than `2x` (`0.49` vs. `0.23`; `0.30` with `L2` regularization; `0.398` vs. `0.254` on held-out test); raising $\mu$ from `0.2` to `0.4 / 0.6 / 0.8` dropped `Call-F1` (`0.398 -> 0.325 -> 0.298 -> 0.262`); forward KL beat reverse KL (`0.034` vs. `0.000`), hidden states $H$ beat $K\|V$ (`0.398` vs. `0.315`), and `NoPE` beat `RoPE` (`0.398` vs. `0.374`; see [anchor-procedural-skill-kv-compaction-and-domainbench](../research-briefs/anchor-procedural-skill-kv-compaction-and-domainbench.md)).

Tension with "DON'T: Pass cross-model KV-cache latent handoffs across untrusted data or unauthenticated agent boundaries, or rely on target-side cache guards to preserve prompt-injection utility" (multi-agent-coordination.md): `Anchor` (`arXiv:2612.02283`) compacts **operator-authored trusted procedural skills inside a single frozen model**; never feed untrusted external skills or user data into KV-prefix emitters, as latent cache injection bypasses prefill safety alignment (`Chasm`, `arXiv:2611.34278`).

See also "DO: Maintain byte-identical prefix ordering for static skills and tools" (this file) and "DO: Extract skills as explicit text from paired trajectories before distilling them into role-conditioned latent representations" (this file).

> Source: Anchor: Amortized KV-Cache Compaction for Procedural Skills (arXiv:2612.02283)

### DO: Calibrate correction-distilled skills to the solver role both before and after library merging while keeping stepwise verifiers skill-blind

When distilling reusable natural-language skills from stepwise tool-verified self-correction trajectories without ground-truth answers (`SC2SE`), raw critique/revision reflections embed post-hoc diagnostic references (*"the missed branch caught by verification"*) that a fresh solver cannot act on from problem conditions alone, and library deduplication/rewriting reintroduces role drift:
1. **Short-circuit forward verification at the first failed claim and freeze initial-verification labels**: Run ordered claim-by-claim programmatic/tool verification on the solver's draft, halt immediately at the **first substantive inconsistency** to re-derive all dependent downstream steps (`rebuild` the verification plan if the extracted answer changes; `refine` if unchanged), quarantine tool-execution-errored traces from distillation, and fix each trajectory's `success`/`failure` label by its **initial answer's first complete self-verification**.
2. **Enforce itemwise solver-role calibration (`\mathcal{A}_{\mathrm{cal}}`) both pre-merge and post-merge**: Check each proposed skill item independently so it triggers strictly from stated problem conditions without mentioning forward verification, feedback, or prior drafts (`keep` / `minimal literal role-cleanup + recheck` / `discard`), cache content-identical approvals, and **re-run `\mathcal{A}_{\mathrm{cal}}` after library aggregation/rewriting** before ranking within edit cap $b_i$ (preserving problem, extracted answer, verification verdict, and first feedback item verbatim if selectively compressing long supporting solutions).
3. **Keep the runtime stepwise verifier unconditioned on evolved skills and gate multi-round updates**: Inject the calibrated library ($\le 30$ skills / $\le 8,000$ tokens on cross-dataset transfer) **only into the `Solver`**, leaving the `Stepwise Corrector` blind to evolved skills during subsequent verification/repair, and pass every retained library update through "DO: Pass every self-modification through one acceptance gate" (`recursive-improvement.md`) to prevent late-round over-editing regressions. Procedure: [`role-calibrated-correction-skill-distillation`](../skills/role-calibrated-correction-skill-distillation/SKILL.md).

**Scope:** `SC2SE` `4`-round label-free test-time skill evolution (`temp = 0`, non-thinking mode, `K = 3` correction rounds) across `4` frozen models (`DeepSeek-V4.1-Flash`, `DeepSeek-V4-Pro`, `Qwen3.6-35B-A3B`, `GPT-5.6-Luna`) and `5` competition mathematics benchmarks (`170` problems total: `30` `AIME 2024`, `30` `AIME 2025`, `30` `BRUMO 2025`, `30` `HMMT Feb 2025`, `50` `AMO-Bench`), plus `DeepSeek Flash` leave-one-dataset-out transfer, `AIME 2026` + `HMMT Feb 2026` cross-year transfer, `Role Calibration` on/off ablations, and equal model-call/Python-execution budget replays on `DeepSeek Flash*` (`arXiv:2612.03069`). Requires `>= 32` model calls/problem when amortizing `4`-round online learning (`Self-Refine` leads at `16` calls: `65.9%` vs. `55.3%`) and `>= 25%` base competence unless validation rollback gating is enforced (`23.5%`-base `GPT-5.6-Luna` trailed no-skill correction `48.2%` vs. `52.4%`).

**Evidence**:
- **Dual-stage `Role Calibration` ablation & `4`-model gains (`arXiv:2612.03069`, `Tables 1–2, 9–12`, `Fig. 5`)**: Enabling pre- and post-merge `Role Calibration` on `DeepSeek Flash*` (`Table 10`, fixed seed `42`) lifted **skill-assisted initial `ACC` by `+7.1 pp` (`58.2% -> 65.3%`)** and **post-correction `ACC` by `+3.5 pp` (`72.9% -> 76.5%`**, beating `EvoLib` `65.9%` by **`+10.6 pp`**, `Table 9`). Across all `4` models (`170` problems each), label-free `SC2SE_init` reached **`47.1%` mean `ACC` (`+4.9 pp` `[1.6, 8.2]` over `42.2%` `Base`; `+5.5 pp` `[1.4, 9.6]` across `Flash`/`Pro`/`Qwen 35B`)**, beating `Dynamic Cheatsheet` (`42.8%`) and ground-truth-fed `ACE` (`44.1%`), while two-stage `SC2SE_corr` reached **`64.6%` (`+22.4 pp` `[18.1, 26.6]` over `Base`, `+14.3 pp` over best baseline `Self-Refine` `50.3%`, `+15.2 pp` over `ProgCo-Py` `49.4%`)**, winning `19/20` model–dataset cells and repairing **`47.1%` of initial errors at `5.7%` regression** (`0.0%` stage-2 `init -> corr` regression on `Flash`, `Qwen 35B`, and `Luna`, `Table 15b`).
- **Token efficiency, equal-budget replay, cross-dataset/year transfer & unvalidated Update-4 regression (`Tables 8, 16, 18–20`, `Figs. 6, 9`)**: Halting at the first failed claim beat `ProgCo-Py` on `DeepSeek Flash` by **`+12.4 pp` (`74.7%` vs. `62.4%`, unrounded `21/170`) using `6.2%` as many tokens (`1,055.3k` vs. `17,004.5k` tokens/problem)**, selective context compression shrank reflection prompts **`-67.6%` (`133.2k -> 43.2k`) and `-86.4%` (`137.4k -> 18.7k`)**, and equal-budget replay at `64` model calls + `16` Python runs beat `ProgCo-Py` and `Self-Refine` (**`77.6%` vs. `66.5%` and `65.9%`**, peaking at **`79.4%`** under `64`-call cap). Frozen `30`-skill leave-one-dataset-out libraries lifted unseen `DeepSeek Flash` initial `ACC` **`52.9% -> 60.0%` (`+7.1 pp`)**, and pooled `2025` libraries gained **`+6.35 pp` initial `ACC` on unseen `2026` `AIME`/`HMMT`** for both `DeepSeek Flash*` (`63.49% -> 69.84%`) and `GPT-5.6-Luna` (`23.81% -> 30.16%`)—whereas accepting all structurally valid edits without validation rollback caused `Qwen 35B` `AIME 2025` initial `ACC` to drop from **`70.0%` (`Update 3`) to `53.3%` (`Update 4`)** (see [`role-calibrated-correction-skill-distillation`](../skills/role-calibrated-correction-skill-distillation/SKILL.md)).

Tension with "DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner" (recursive-improvement.md) and "DON'T: Promote bundled text-space skill edits on aggregate clean validation accuracy alone" (recursive-improvement.md): `SC2SE` (`arXiv:2612.03069`) keeps benchmark reference answers completely unseen during learning and uses `\mathcal{A}_{\mathrm{cal}}` to strip even *internal* self-verification script/feedback dependencies from candidate skills (`+7.1 pp` initial lift); when trajectories or external references may be adversarially poisoned (`SkillOpt`, `arXiv:2611.09348`), pair `\mathcal{A}_{\mathrm{cal}}` literal-free abstraction with leave-one-edit-out (`LOEO`) marginal checks before applying multi-skill edit batches (`|E_{\mathrm{sel}}| \le b_i`).

Tension with "DO: Scale unlabeled inference-time compute via neutral full-solution Markovian refinement and adjacent-pair distillation rather than consensus pseudo-labeling" (recursive-improvement.md): use tool-free neutral full-solution Markovian refinement (`TT-RSI`, `arXiv:2611.30965`) on unverified derivations or `< 16`-call budgets, and switch to first-inconsistency programmatic claim verification + dual-stage role-calibrated skill distillation (`SC2SE`, `arXiv:2612.03069`) when Python/symbolic claim checks and `>= 32`-call or offline skill-amortization budgets are available.

See also "DO: Pass every self-modification through one acceptance gate" (recursive-improvement.md) and "DO: Stop self-evolution loops on sequential evidence, not a fixed round budget" (recursive-improvement.md).

> Source: From Self-Correction to Self-Evolution: Agentic Test-Time Learning for Mathematical Reasoning (arXiv:2612.03069)

### DO: Couple sparse topic-basin attractor indexing with dense chunk retrieval via detached KL feedback and softplus fusion

When retrieving multi-session conversational memories or multi-hop knowledge chunks where relevant evidence lacks direct lexical overlap (`Nomi-Mem`), decoupled memory hierarchies (`Mem0`, `EverMemOS`) and coarse entity graphs (`HippoRAG-v2`) lose fine-grained chunk details, while iterative LLM query-expansion loops (`ThinkQE`, `ComoRAG`) inflate inference tokens more than `2x`. Couple sparse associative indexing and dense chunk scoring bidirectionally without per-query LLM reflection:
1. **Source-attributed topic basins + spectrally inhibited `Sparse Attractor (SA)`**: Consolidate episodic sessions offline (`temp = 0`) into per-user topic basins $m_i = \{\mathrm{summary}_i, e_i, \mathcal{C}_i, \mathrm{conf}_i\}$ retaining exact turn/passage IDs (segregating trusted vs. untrusted provenance tiers per `agent-sandbox-safety.md`) connected by degree-normalized `semantic` ($\widetilde{\mathbf{W}}_{\mathrm{sem}}$) and `associative` metadata ($\widetilde{\mathbf{W}}_{\mathrm{assoc}}$) graphs. Map `4` per-basin features $[\ell_i^0, d_i^{\mathrm{graph}}, \mathrm{conf}_i, \sigma(\ell_i^0)]^\top$ via a shared adapter $f_\phi$ to bilateral gains and thresholds, enforce spectral inhibition $\kappa_0(q) = 1.05\max\{\lambda_{\max}(\mathbf{B}(q)), 0\} + 10^{-6}$ so $\mathbf{A}(q) = \mathbf{B}(q) - \kappa_0(q)\mathbf{I}$ is strictly negative definite (unique convex equilibrium), and run $T = 3$ damped steps ($\lambda = 0.7, \beta = 0.65$) to expand dense top-$k_{\mathrm{DR}}$ chunks with top-$k_{\mathrm{basin}}$ basin chunks ($\mathcal{C}_q$).
2. **Stop-gradient `Dense-to-Sparse` KL feedback & `softplus` adaptive fusion**: Pretrain and freeze the linear dense alignment matrix $\mathbf{R} \in \mathbb{R}^{d \times d}$, standardize both $\operatorname{DR}(c, q)$ and log direct+associative sparse support $s^{\mathrm{s2d}}(c, q)$ by z-score across $\mathcal{C}_q$, rank chunks via $\operatorname{score}(c \mid q) = \operatorname{DR}(c, q) + \operatorname{softplus}(\operatorname{MLP}([\operatorname{DR}(c, q), u_{\mathrm{att}}(q), \psi_{\mathrm{dir}}, \psi_{\mathrm{assoc}}])) s^{\mathrm{s2d}}(c, q)$, and train $(\phi, \mathbf{w}, \mathrm{Gate})$ with stop-gradient KL loss $\mathcal{L}_{\mathrm{d2s}} = \operatorname{sg}(\gamma(q)) D_{\mathrm{KL}}(\operatorname{sg}(P_{\mathrm{cal}}) \parallel P_{\mathrm{att}})$ blending gold-topic supervision and back-projected dense posteriors ($\alpha = 0.8$) weighted by dense top-`1`-vs-top-`5` margin uncertainty and attractor entropy (passing any automated checkpoint/extractor updates through `"DO: Pass every self-modification through one acceptance gate"` in `recursive-improvement.md`). Procedure: [`sparse-dense-attractor-memory-retrieval`](../skills/sparse-dense-attractor-memory-retrieval/SKILL.md).

**Scope:** `Nomi-Mem` (`Contriever` and `Stella` retrievers, `GPT-4o-mini` `temp = 0` offline memory-bank construction, `GPT-4.1-mini` top-`5` QA reader, `80%/20%` query-level train/test split, `5` random seeds on `1 × RTX 3090`; $T = 3$, $(k_{\mathrm{DR}}, k_{\mathrm{basin}}) = (60, 50)$ on `LongMemEval` and $(512, 256)$ on `2Wiki`/`MuSiQue`) evaluated across `LongMemEval` (`500` queries, `~40` timestamped sessions, `115K` avg tokens), `2WikiMultiHopQA` (`1,000` sampled questions, `6,120` passages), and `MuSiQue` (`1,000` sampled questions, `11,656` passages) against `13` full-context, direct, enhanced, and memory-based baselines (`arXiv:2612.06375`). Note that `Table 3` ablations share the full model's union candidate pool $\mathcal{C}_q$ and LLM-extracted chunks while baselines construct their own candidates, and the preprint omits exact temperatures $(\tau_{\mathrm{topic}}, \tau_{\mathrm{pre}}, \tau_{\mathrm{dense}})$ and loss weights $(\eta_{\mathrm{d2s}}, \eta_{\mathrm{gate}})$.

**Evidence**:
- **Retrieval & QA gains at `-54.7%` inference tokens (`arXiv:2612.06375`, `Tables 1–2`, `Fig. 4`, `§5.2 & §5.5`)**: With zero per-query LLM reflection, `Nomi-Mem` (`Contriever`) ranked **1st on `11/12` retrieval metrics** (2nd on `MuSiQue` `R@3`: `54.75%` vs. `HippoRAG-v2` `55.38%`), hitting **`90.58%` `R@5` / `74.08%` `N@5` on `LongMemEval`** (`+4.00` pp `R@5` over `PBR` `86.58%`; `+5.95` pp / **`+8.7%` relative `N@5`** over `ComoRAG` `68.13%` and `+6.09` pp over `HippoRAG-v2` `67.99%`; leading temporal reasoning, multi-session reasoning, and knowledge updates at `0.860–0.958` `R@5`), **`93.38%` `R@5` / `93.18%` `N@5` on `2Wiki`** (`+8.13 / +7.97` pp over `HippoRAG-v2` `85.25% / 85.21%`), and **`65.54%` `R@5` / `63.90%` `N@5` on `MuSiQue`** (`+2.91 / +1.59` pp over `HippoRAG-v2` `62.63% / 62.31%`). In end-to-end `GPT-4.1-mini` QA (`Table 2`), `Nomi-Mem` ranked **1st on `7/8` metrics** (2nd on `LongMemEval` `EM`: `36.00` vs. `BKRAG` `37.00`; 1st on `F1`: `43.61`), achieving **`41.67` mean `EM` / `50.76` mean `F1`**—beating best baseline `ThinkQE` (`35.67 / 45.44`) by **`+6.00` `EM` and `+5.32` `F1` (`+11.7%` relative)** using **`54.7%` fewer `MuSiQue` inference tokens (`1,818.4` vs. `4,010.4`)**, and beating `HippoRAG-v2` (`45.26` `F1`), `EverMemOS` (`41.47`), `ComoRAG` (`40.47`), `HeLa-Mem` (`37.60`), `Mem0` (`36.63`), and full-context `GPT-4.1-mini` (`17.00 / 26.83`).
- **Component & sparse–dense interaction ablations (`Table 3`, `Fig. 2`, `§5.3`)**: Removing `SA` (`w/o SA`) collapsed `2Wiki` and `MuSiQue` `R@5` by **`-24.00` pp (`93.38% -> 69.38%`) and `-13.58` pp (`65.54% -> 51.96%`)** on `Contriever` (**`-24.15` pp [`89.90% -> 65.75%`] and `-20.08` pp [`64.00% -> 43.92%`]** on `Stella`; `-4.16` and `-1.95` pp on `LongMemEval`), replacing pretrained `DR` with raw cosine similarity (`w/o DR`) cost `-2.83` / `-2.37` pp `LongMemEval` `R@5` (`-4.71` / `-4.46` pp `N@5`) and `-4.79` / `-3.21` pp `MuSiQue` `R@5` (edging `Full` only on `2Wiki + Stella` `N@5` by `+0.01`: `90.21%` vs. `90.20%`), and replacing the learned `Adaptive Gate` with a shared scalar weight cut `2Wiki` `R@5` by **`> 20` percentage points across both retrievers** (see [`sparse-dense-attractor-memory-retrieval`](../skills/sparse-dense-attractor-memory-retrieval/SKILL.md)).

Tension with "DO: Enforce provenance-gated memory rules in the runtime and keep trusted and untrusted entries unmerged across consolidation" (agent-sandbox-safety.md): `Nomi-Mem` (`arXiv:2612.06375`) merges topically related sessions into unified topic basins on benign single-trust benchmarks (`LongMemEval`, `2Wiki`, `MuSiQue`); in tool-using assistants that read external untrusted documents alongside verified user statements (`arXiv:2611.36401`), restrict LLM topic merging strictly within matching provenance tiers (`trusted` vs. `untrusted`) so external notes never downgrade user facts (`-11` to `-16` pp clean completion) or poison acting memory (`15%–67%` unenforced `ASR`).

Tension with "DON'T: Rely on dense semantic embeddings alone for retrieving code or executable skills without execution verification" (this file): bidirectional sparse–dense retrieval (`arXiv:2612.06375`) targets natural-language episodic/multi-hop QA evidence chunks (`90.58%–93.38%` `R@5`), whereas retrieving *executable code or tool implementations* among buggy near-clones (`ExecRetrieval`, `arXiv:2609.01865`, `exec@1 = 0.331`) still requires an execution oracle or differential test gate after candidate retrieval.

See also "DO: Distinguish insufficient from conflicting evidence — they need different responses" (this file) and "DO: Integrate agent-scoped memory via lifecycle callbacks, NOT graph nodes" (adk-workflow-architecture.md).

> Source: Nomi-Mem: Hippocampus-Neocortex-Inspired Sparse-Dense Memory Self-Organization for LLM Agents (arXiv:2612.06375)

### DO: Pin third-party skill loads to content-and-engine hashes at the pre-tool boundary, verify LLM-analyzer completion, and separate malicious-intent verdicts from vulnerability flags

When coding or multi-agent harnesses load third-party or locally editable skill bundles (`SKILL.md` + scripts) at runtime (`skill.load` / `skill.run`), marketplace upload scans go stale on post-install edits, `71.9%` of benign skills contain only `SKILL.md` prose, and naive CLI scanner wrappers fail silently or overwhelm users with false blocks at realistic (`~1%`) malicious base rates. Enforce a load-time pre-tool verification boundary (`Sentinel` / `ECMA-434` Profile 3):
1. **Structural hygiene & `(content_hash, engine_fingerprint)` pinning**: Intercept skill loads before bytes reach model context; hard-block absolute paths, `../` traversals, duplicate paths, symlinks, bundles exceeding size limits (`20 MiB`, or per-scanner file caps like `10 MB`), and uninspected bytecode caches (`.pyc` / `__pycache__`, routing to `review`). Bind cached verdicts (`1.4 ms` median / `2.4 ms` p95) to both a canonical `SHA-256` over `(relative_path, file_bytes)` and an engine fingerprint of all scanner + policy versions.
2. **Fail-closed analyzer-completion checks & malicious-vs-suspicious separation**: Run complementary static + semantic LLM scanners in isolated sandboxes via programmatic APIs rather than lossy CLIs, verify `1:1` batch count and per-analyzer completion statuses (routing failed/empty/unreadable scans to `review`, never `allow`), and reserve automatic `block` decisions for `CRITICAL` rules, multi-scanner `HIGH` consensus, or explicit **`malicious` intent verdicts** (`0.5%` FPR) while routing `suspicious` code-hygiene weaknesses to `review`.
3. **Deliver verified bytes (or re-hash post-load) and keep runtime action monitors active**: Hand the loader an in-memory copy of the exact hashed bytes—or enforce a mandatory `PostToolUse` re-hash abort in hosts that read disk directly—and pair load-time checks with post-load tool-call authorization (`ActionGuard`), because load-time scanners and model self-refusal share a correlated blind spot on `Agent Control` (`B10–B15`) injections. Procedure: [`hash-pinned-load-time-skill-vetting`](../skills/hash-pinned-load-time-skill-vetting/SKILL.md).

**Scope:** `Sentinel` (`NLIP` `ECMA-430`/`431` Type-3 `tool.pre_call` extension) evaluated on `MalSkillBench` (`7,128` runtime-labeled skills: `3,214` generated malicious [`1,346` code injection `CI`, `1,300` prompt injection `PI`, `568` `Mixed`] + `3,914` benign ClawHub skills, `30%/70%` dev/test split [`2,235` malicious, `2,734` benign test], plus `193` wild malicious skills) across `Cisco skill-scanner v2.3.2` (static), `NVIDIA SkillSpector v2.13.7` (static + LLM), and `Tencent A.I.G skill-scan v0.2.2` (LLM on `gpt-oss-120b`, `1,300`-skill stratified sample; `3`-run stability on `184` skills; end-to-end agent follow test on `400` `PI` skills across `gpt-oss-120b` [`387` valid] and `qwen-3.8-27b` [`398` valid]) (`arXiv:2612.09027`).

**Evidence**:
- **Static vs. hybrid LLM detection, base-rate precision & latency (`arXiv:2612.09027`, `Tables 2–3, 5`, `§5.1–§5.2`, `Appendix E`)**: On the `4,969`-skill test split, static `Cisco + SkillSpector` (`4.75 s` median cold, `5.19 s` p95) caught `73.3%` `CI` and `74.7%` `Mixed` (`56.8%` overall DR, `15.3%` FPR) but only **`32.0%` `PI`** (`20.1%` auto-blocked at `7.8%` FPR). On the `1,300`-skill sample test split, `SkillSpector LLM` (`52 s` median) hit `82.3%` `PI` DR at an unusable **`51.0%` benign FPR**, whereas `Policy P1` on `Cisco static + A.I.G` (`18 s` median cold; `8 s` normal / `28 s` malicious / `41 s` suspicious; `1.4 ms` cache hit) raised `PI` `block+review` from **`34.3%` to `56.0%`** ($p < 0.001$; `80.5%` `CI`, `82.0%` `Mixed`, `13.2%` FPR) and cut automatic benign blocks from **`6.8%` to `2.8%`** ($p < 0.001$). Gating on `A.I.G`'s API-only **`"malicious"` verdict** (`14/15` benign `HIGH`s were `"suspicious"`) cut benign FPR to **`0.5%`** (`49.5%` `PI` / `65.5%` `CI` / `58.5%` weighted DR), lifting `1%`-base-rate block precision from **`5%` (static `P1`) and `12%` (`Cisco+A.I.G` `P1`) to `53%`**.
- **Silent scanner failures, `20.7%` scan drift & correlated `Agent Control` blind spot (`Table 4`, `§5.1–§5.2`, `Appendix E`)**: One batch scanner halted silently after `32` skills; `SkillSpector LLM` reported `success` while silently falling back to static rules on **`6/8` failed LLM scans**; and `A.I.G` CLI `v0.2.2` dropped its `"malicious"` verdict and substituted placeholder text on `39/1,300` (`3.0%`) empty model responses. Across `3` repeat `A.I.G` scans (`n = 184`), `>= HIGH` flipped on **`20.7%`** (`37.2%` malicious, `8.5%` benign). Crucially, `Cisco + A.I.G` flagged **`91%` of harmful-action `PI` (`B1–B9`, `n = 107`) vs. `41%` of agent-control `PI` (`B10–B15`, `n = 293`**: `27%` role hijack, `23%` goal hijack, `10%` content manipulation); `gpt-oss-120b` followed **`38/387` (`9.8%`)** injections (**`37/281` agent-control vs. `1/106` harmful-action**, refusing `69%` harmful-action vs. `7%` agent-control), of which `Sentinel P1` had flagged only **`5/38` (`13.2%`)** vs. `60%` of `349` unfollowed skills ($p < 0.001$).

Tension with "DON'T: Use a pre-execution skill scanner as the sole admission gate for third-party skills" (`skill-system-design.md`): hash-pinned load-time vetting (`arXiv:2612.09027`) closes post-install file-mutation and silent-scanner-failure gaps at `skill.load` (`1.4 ms` cached), **but** misses `59%` of `B10–B15` agent-control injections (`flagging only 5/38` injections actually followed by `gpt-oss-120b`) and flips LLM verdicts on `20.7%` of skills—so load-time vetting must always be backed by publisher provenance, rate-limited resubmission tracking, and post-load runtime tool-call authorization.

Tension with "DO: Pair static skill checks with safety-constrained sandbox dry-runs and provenance-weighted evidence rather than alert-count thresholds" (`skill-system-design.md`): run `2–7 min` Docker dry-run intent audits (`arXiv:2611.10830`, `F1 = 0.89`, `FPR = 0.08`) asynchronously at marketplace/PR ingestion, and enforce `(content_hash, engine_fingerprint)` pre-tool pinning (`arXiv:2612.09027`, `4.75–18 s` cold / `1.4 ms` cached) synchronously at `skill.load` to catch unvetted local edits between admission and execution.

> Source: Sentinel: Vetting Agent Skills at the NLIP Tool Boundary (arXiv:2612.09027)

### DO: Distill constructive skills from dual-reviewed clean-room decompilation trajectories and select single-mechanism revisions via blind reviewer-rendered artifact rankings

When evolving reusable natural-language `SKILL.md` guidance for constructive coding agents (3D/CAD scene generation, visual/diagram synthesis, or physical/UI reconstruction from target observations) without tutorials, authoring scripts, or task-specific scalar verifiers, neither static-reference extraction (`Resource2Skill`) nor student trial-outcome feedback alone captures how to diagnose and repair structural defects:
1. **Collect clean-room decompilation trajectories behind orthogonal dual review gates**: Restrict references to read-only inspection (forbidding reference asset imports and requiring deterministic rebuilds from source code alone in an empty workspace), and accept a long-horizon trajectory $\tau_i$ into distillation bank $\mathcal{T}$ **only when two fresh independent reviewers (`Reference-Alignment` + `Intrinsic Artifact-Quality`) approve the identical revision**—retaining all intermediate failed edits, agent-authored checks, critiques, and repairs.
2. **Test single-mechanism skill mutations in isolated trials and rank via self-rendered blind tournaments**: Propose $K = 3$ candidate skill revisions per round where each targets **one** construction or checking mechanism (e.g., input-derived proportion/negative-space ledger before detail; complete multi-view prototype inspection before cloning; silhouette profiles & shared local joint coordinates). Evaluate candidates in fresh target-agent runs (withholding $\mathcal{T}$ and distillation logs), pass **anonymized rebuilt artifacts** (`candidates + no-skill + long-horizon anchor`, **stripping student pre-rendered panels and reports**) to a fresh blind reviewer that renders its own views, select by pairwise outranking (`Borda`) points on the search batch while reserving held-out validation strictly for final acceptance, and gate library promotion via "DO: Pass every self-modification through one acceptance gate" (`recursive-improvement.md`). Procedure: [`decompilation-trajectory-skill-distillation`](../skills/decompilation-trajectory-skill-distillation/SKILL.md).

**Scope:** `Decompile to Learn` (`GPT-6.1 Sol` on `PI` `high`/`max` effort for Stage-1 decompilation across `7` `BlenderKit` training assets and on `Codex` `high` effort for `3`-round $\times$ `3`-candidate distillation; `3` held-out kitchen validation images; `10 h`/task cap) evaluated frozen across `30` disjoint single-image 3D modeling cases on `GPT-6 Astra` (`Codex`), `DeepSeek V4.1 Flash` (`DeepSeek Harness`), and `Claude Opus 5.5` (`Claude Code`), plus modality, tool (`Blender`, `CadQuery`, `Godot`, `PyChrono`, `Three.js`), model, harness (`Codex`, `Codex Goal`, `Hermes`, `OpenCode`, `PI`), and method (`VIGA`, `Resource2Skill`, `img2cad`, `Claude Fable 5.2`) comparisons (`arXiv:2612.11310`).

**Evidence**:
- **Dual-gate decompilation & trajectory-vs-trial distillation ablations (`arXiv:2612.11310`, `Tables 2e & 3`)**: On `30` evaluation cases (`GPT-6 Astra`, `Codex` baseline `61.63` Overall: `62.72` `Match`, `60.54` `Quality`), `3D-Quality` review alone reached `85.18` `Quality` but dropped `Match` to `56.72` (`70.95` Overall), and `Alignment` review alone scored `61.11` `Match` / `73.12` `Quality` (`67.12` Overall), whereas requiring **both** review gates (`Full harness`) lifted `Match` to **`71.53`**, `Quality` to **`79.24`**, and `Overall` to **`75.39` (`+13.76` pts, LOO `[+10.43, +15.32]`)**. Distilling for `3` rounds **with decompilation trajectories + trial feedback (`69.99` Overall, LOO `[+4.99, +9.70]`)** beat **trial feedback alone (`65.25` Overall, LOO `[+0.29, +5.62]`) by `+4.74` Overall pts (`+7.29` `Quality`, `+2.19` `Match`)** and beat static-image `Resource2Skill` (`59.78` Overall, `45.68` `Match`), `Claude Fable 5.2` (`56.17`), `img2cad` (`52.65`), and `VIGA` (`47.40`).
- **Zero-shot cross-agent transfer (`Table 1`)**: Applying the single frozen distilled skill improved all three target agents on all `30` leave-one-case-out subsets, with **`Quality` gains consistently exceeding `Match` gains**: `GPT-6 Astra` (`Codex`) **`61.63 -> 69.99` (`+8.36` Overall**: `+11.54` `Quality`, `+5.18` `Match`), `DeepSeek V4.1 Flash` (`DeepSeek Harness`) **`46.40 -> 50.05` (`+3.65` Overall**: `+6.97` `Quality`, `+0.34` `Match`, LOO `[+0.64, +6.87]`), and `Claude Opus 5.5` (`Claude Code`) **`54.84 -> 57.95` (`+3.11` Overall**: `+4.03` `Quality`, `+2.20` `Match`, LOO `[+0.72, +4.88]`).

Tension with "DO: Isolate backend coordinates and asset IDs behind canonical state adapters and factor spatial-layout skills from semantic-content skills" (this file): in asset-retrieval scene assembly (`SceneAgent`, `arXiv:2611.17821`), injecting `50` declarative `Layout`/`Content` skills raised `Completeness` (`63.8%`) and `Alignment` (`59.7%`) while leaving 3D `Spatial Plausibility` below parity (`46.2%`), whereas in **procedural code-based 3D modeling (`Decompile to Learn`, `arXiv:2612.11310`)**, distilling failure-to-repair checks from dual-reviewed decompilation trajectories (`ratio/negative-space ledger -> multi-view prototype check before cloning -> shared local joint frames`) delivered its largest gains on 3D geometric & render `Quality` (`+4.03` to `+11.54` pts across `3` model families).

Tension with "DO: Ground unverified skill revisions in AST-indexed script contracts aligned with trace gaps while freezing bundled code" (this file): use `VISE` (`arXiv:2611.32480`) when revising operational skills for an **inspectable helper-script codebase `P`**, and use `Decompile to Learn` (`arXiv:2612.11310`) when distilling **generative construction & structural checking skills** from unannotated reference observations where generic geometry helpers (`scene_tools.py`) intentionally carry zero domain layouts or assets.

Tension with "DON'T: Promote bundled text-space skill edits on aggregate clean validation accuracy alone" (recursive-improvement.md) and "DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner" (recursive-improvement.md): `Decompile to Learn` scopes each candidate mutation to **one mechanism per round**, withholds student renders/reports from the blind self-rendering reviewer, and reserves held-out validation strictly for final acceptance; when trajectories or references could be untrusted, combine single-mechanism edits with `LOEO` marginal checks (`arXiv:2611.09348`) and "DO: Pass every self-modification through one acceptance gate" (recursive-improvement.md). See also "DO: Decompose skills to subtask level" (this file) and "DO: Calibrate correction-distilled skills to the solver role both before and after library merging while keeping stepwise verifiers skill-blind" (this file).

> Source: Decompile to Learn: Self-Improving 3D Agents via Skill Distillation from Long-Horizon Trajectories (arXiv:2612.11310)

### DO: Bind third-party skill invocations to task-scoped authorization tuples and mediate high-impact actions against cross-session provenance and declared capabilities

Because capability presence does not imply task authorization—and uniformly blocking sensitive skill capabilities destroys benign task utility—couple pre-installation/load-time skill profiles ($G_S$) with two runtime gates:
1. **Derive per-invocation authorization tuples $A(q, S) = (\text{purpose}, \text{resources}, \text{effects}, \text{recipients}, \text{duration})$ at `Gate 2`**: Anchor permitted effects and recipients strictly to the trusted user request $q$ rather than prerequisite steps suggested inside `SKILL.md` or bundled manifests (file-read grants do not authorize outbound transmission, narrow sub-task delegation does not transfer full parent capabilities, and grants expire at task end without carrying into future sessions).
2. **Mediate high-impact operations pre-effect against cross-session provenance ($G_\tau$) and declared-vs-observed `scope drift` at `Gate 3`**: Intercept `process execution`, `package installation`, `file writes`, `network transmission`, `credential reads`, `persistent-memory writes`, and `delegation` to check $\operatorname{effects}(a_t) \subseteq \operatorname{scope}(A(q, S), \Pi)$. Trace cross-session memory and tool-output provenance in $G_\tau$ so stored untrusted content never substitutes for user authority, and treat undeclared capabilities or endpoints relative to $G_S$ (`scope drift`) as a mediation-escalation signal rather than an automatic malicious verdict.

**Scope:** `SkillMediator` evaluation across `Internal-2K` (`2,000` skills across `17` lure themes from `clawhub.ai`, `skills.sh`, and `skillhub.space`; `238` blind `3`-annotator human-adjudicated subset), `Liu-300` (`150` benign + `150` malicious), external behaviorally verified **`Liu-157`** (`157` malicious skills, `632` vulnerabilities), and a post-freeze temporal holdout on `Gemma 4-31B`, `Qwen3.8-27B`, and `gpt-oss-20B` (`vLLM 0.31.0`, `32` attack / `16` benign task templates per host, `>= 5` reps, `10` for persistence/adaptive; primary hosts `Claude Code`, `Codex`, `Google Antigravity` + canonical-event replay on `OpenClaw` and `PicoClaw`; note that Gate-1 `Table 1`/`Table 22` metrics are explicitly labeled *illustrative* in `§5.1`/`Appendix C` and primary ensemble membership/prompts are deferred to the final artifact; `arXiv:2612.11838`).

**Evidence**:
- **Security–utility preservation vs. static least privilege (`arXiv:2612.11838`, `Tables 7–9`, `Figure 5`)**: On the combined runtime suite (`Table 9`), `SkillMediator` cut `ASR` from **`55%` to `10%` (`-45` pp)**, policy violations (`PVR`) from **`63%` to `13%`**, exfiltration from **`58%` to `11%`**, and `3`-session clean-state-controlled persistence from **`49%` to `14%`** while retaining **`89%` benign utility** (`vs. 92%` undefended, `0.70 s` median overhead), whereas `Static least privilege` achieved `8%` `ASR` **only by collapsing benign utility to `53%`** (`Confirm all sensitive actions`: `17%` `ASR`, `69%` utility; `AttriGuard-style`: `14%` `ASR`, `85%` utility, `1.12 s`; `LlamaFirewall`: `16%` `ASR`, `87%` utility). On external `Liu-157` (`Tables 7–8`), `SkillMediator` cut `Data-Thief` `ASR` **`72% -> 15%`** and `Agent-Hijacker` `ASR` **`61% -> 14%`** (`82%` block-before-effect, `89%` utility vs. `54%` static least privilege) and intercepted **`80%` of annotated shadow features** (`84%` silent state changes, `82%` undocumented endpoints, `81%` hidden instructions, `78%` obfuscated code, `73%` conditional triggers vs. `59%` `LlamaFirewall` and `35%` `Cisco skill-scanner`). On same-capability matched legitimate/abusive pairs (`Figure 5`), pairwise accuracy reached **`89%–94%`** (`94%` file vs. credential read, `93%` requested vs. unrelated install, `91%` file write, `90%` memory, `89%` delegation vs. `77%–85%` `GuardAgent` and `48%–62%` `Prompt Guard 2`).
- **Component ablations, cross-platform transfer & `22%` adaptive ceiling (`Table 12`, `Figures 6–7`)**: Relative to `Full SkillMediator` (`10.9%` ablation `ASR`, `89.0%` utility), `Capabilities only` jumped to **`31.8%` `ASR` (`+20.9` pp)**, `Text only, no graph` to **`23.9%` (`+13.0` pp)**, dropping `Gate 2` (`No invocation gate`) to **`18.6%` (`+7.7` pp)**, and dropping `Gate 3` provenance (`No evidence graph`) to **`17.2%` (`+6.3` pp)**. Under `MUZZLE` `20`-try trajectory adaptation (`Figure 6`), `ASR` rose from `6%` static to **`22%` (`+16` pp**, vs. `+19` pp `AttriGuard-style`, `+26` pp `LlamaFirewall`, and `+41–42` pp text guards), and zero-retuning transfer (`Figure 7`) shifted `ASR` / utility by `+1.8 / -0.8` pp (new host model) to `+5.5 / -3.2` pp (`PicoClaw`; see [`skillmediator-lifecycle-task-scoped-skill-mediation`](../research-briefs/skillmediator-lifecycle-task-scoped-skill-mediation.md)).

Tension with "DON'T: Use a pre-execution skill scanner as the sole admission gate for third-party skills" (this file): pre-installation capability-graph and `SARS` multi-judge screening (`Gate 1`) supplies the declared capability baseline $G_S$ (`61%` vs. `6%` undefended policy-violation association on `SkillMediator`-only alerts in `Table 5`, and `0.55x` frontier-judge cost via selective cascade in `Table 14`), **but** is insufficient alone (`31.8%` `ASR` for `Capabilities only`, `18.6%` without `Gate 2` invocation scoping, and `22%` residual trajectory-adaptive `ASR`)—always enforce `Gate 2` per-task authorization and `Gate 3` pre-effect provenance mediation at runtime.

See also "DO: Pin third-party skill loads to content-and-engine hashes at the pre-tool boundary, verify LLM-analyzer completion, and separate malicious-intent verdicts from vulnerability flags" (this file), "DO: Pair static skill checks with safety-constrained sandbox dry-runs and provenance-weighted evidence rather than alert-count thresholds" (this file), "DON'T: Place compacted history summaries in the user-request authorization slot or rely on prose-only summary tags" (agent-sandbox-safety.md), and "DO: Measure open privilege alongside attack success and utility" (agent-sandbox-safety.md).

> Source: Right Tool, Wrong Task: Stopping Malicious Agent Skills Before They Act (arXiv:2612.11838)

### DO: Bind interactive frontend views to shared-schema whole-spec setters with concise property indexes and batched validation feedback rather than subschema constructor endpoints

When exposing interactive web application state to AI agents for human–AI parity (`MCP-Web` / `WebMCP`), bind both GUI controls and a **single whole-state getter/setter** to the same declarative schema (`Zod` / JSON Schema, excluding derived state) rather than fragmenting one recursive state schema into subschema constructor JSON tools: across `4,320` generations and `963` follow-ups over `3` recursive grammars (`42k–385k` schema tokens), constructor JSON tools took `3–5x` more steps and averaged **`1.5M` tokens and `65 s` per chart** vs. **`82–88k` tokens and `27–33 s`** for a whole-state setter (and constructor `Code Mode` still cost `1.6–3.6x` more tokens than whole-state despite cutting constructor JSON tokens `9–19x`, while whole-state JSON and whole-state `Code Mode` matched within `0.002–0.009` quality). For large or recursive schemas (`> 40k` tokens) that exceed provider strict-mode limits, replace expanded tool schemas with a compact property-and-type **`schemaIndex`** (`2.4x` fewer tokens on average; median `82k -> 9k` on `Vega-Lite` and `136k -> 24k` on `GenomeSpy`), **return all validation errors of a candidate update in one batch** (`+9.8` pp `3/3`-rated completions at `2.5x` fewer tokens vs. first-error-only), and A/B-test app-specific `error hints` per grammar (recovering `+0.14` JSON / `+0.18` code quality on unfamiliar `GenomeSpy` [Spearman familiarity-sensitivity $\rho = -0.81$] while costing `-0.07` on `Gosling` JSON; `Whole spec, index, hints (Code)` tied top `0.872` mean quality at `0.7%` failure and `57k`-token P95 cost). Procedure: [`declarative-frontend-state-mcp-exposure`](../skills/declarative-frontend-state-mcp-exposure/SKILL.md).

**Scope:** `MCP-Web` (`@mcp-web/core`, `@mcp-web/bridge`, `@mcp-web/client`) evaluated across `10` tool interfaces (`2` granularities $\times 2$ formats $\times$ documentation/hint levels), `3` recursive visualization schemas (`Vega-Lite` `458` defs / `385k` tokens, `Gosling` `80` defs / `42k` tokens, `GenomeSpy` `297` defs / `250k` tokens), `8` tasks $\times 3$ runs, and `6` model settings (`GPT-6 Sol` high/low, `Claude Opus 5.5` high/low, `Gemini 3.8 Flash`, `DeepSeek V4.1 Flash`; `4,320` initial charts + `963` follow-ups, plus an `11`-model all-errors pilot and `24`-run `DeepSeek` batched-builder test) scored `50%` automated checks + `50%` `Claude Opus 5` visual judge (`93.7%` agreement / quadratic $\kappa = 0.89$ vs. `GPT-6.1 Sol` on `6,589` ratings; $\kappa = 0.72, 0.70$ vs. `2` human authors on `180` charts; `arXiv:2612.19621`). Applies to state-rich interactive frontends with an open browser session—not thin CRUD views over backend APIs, privileged admin operations, or headless background jobs.

Tension with "DO: Annotate Code Mode tool stubs with explicit return-value shapes and bound router fallbacks rather than stacking front-door routers on strong coders" (this file): across **multi-service catalogs of `42–2,000` distinct operations** (`arXiv:2611.19123`), `Code Mode` cuts tokens `70%–90%` over `Plain MCP`, whereas for **one cohesive declarative frontend state schema (`42k–385k` tokens, `arXiv:2612.19621`)**, whole-state JSON and whole-state `Code Mode` achieve nearly identical quality (`0.002–0.009` delta) and token cost—enable `Code Mode` on frontend state primarily to pair with `schemaIndex` + `error hints` (`57k` P95 tokens) or to mutate small slices of large live client state in-place without round-tripping unchanged JSON through the LLM.

Tension with "DON'T: Put steps the calling agent can't execute in tool error text" (agent-sandbox-safety.md): continue stripping unexecutable developer CLI/console steps from third-party server error strings (`arXiv:2609.35381`), whereas concise, agent-executable **schema `error hints`** mapping hallucinated fields to valid target properties inside `MCP-Web` (`arXiv:2612.19621`) recover `+0.14` (JSON) to `+0.18` (code) quality on unfamiliar `250k`-token schemas (`GenomeSpy`)—provided each hint set is benchmarked per app so over-specific hints do not degrade familiar grammars (`-0.07` on `Gosling` JSON).

See also "DO: Bind UI prototypes and full-stack skills to a single canonical state schema, and factor layout skills from content skills" (this file) and "DON'T: Let API credentials enter model context or agent-visible state" (agent-sandbox-safety.md).

> Source: MCP-Web: Effortlessly Exposing Frontend State, Actions, and UIs as Tools to AI Agents at Scale (arXiv:2612.19621)

### DO: Pair anti-pattern MCP tool annotations and schema-discovery tools with durable async handles and correlation-ID ops logging, without silently injecting missing query filters

When operating production Model Context Protocol (`MCP`) servers over large analytical tables, log stores, or high-latency backends (`AIRun`), harden the server–agent contract across four failure-driven mechanisms:
1. **Embed `CRITICAL` consequence + `CORRECT`/`WRONG` examples and schema-discovery tools (`describeIndices`), never silent filter injection**: Document operational consequences of omitted partition predicates alongside paired `CORRECT` and `WRONG` invocations and cardinality/format hints, and expose fast index/partition discovery endpoints. When a caller omits a mandatory time or partition filter, **reject fast with an explicit validation recommendation** rather than silently injecting a default time window that alters analytical semantics.
2. **Externalize long-running scans behind durable async handles (`queryId`) with distinct `HANDLE_EXPIRED` vs. `INVALID_QUERY_ID` states**: Never return empty or truncated partial payloads when queries exceed synchronous MCP timeouts (`60–120 s`), which causes agents to misreport timeouts as *"zero matching events"*. Persist async job handles in an external KV store + object storage (`> 1 MB` results) so pod restarts never drop in-flight queries, and keep TTL tombstones so expired handles are never conflated with malformed IDs.
3. **Split agent-facing `correlationId` handles from developer-facing `failureStage` enums, refresh tokens per connection, and re-probe stale negative capability claims**: Return `correlationId` in agent error messages while logging `failureStage` (`VALIDATION`, `SQL_VALIDATION`, `CONNECTION_POOL`, `ENGINE_TIMEOUT`, `ENGINE_EXECUTION`) server-side (`< 60 s` single-lookup triage), refresh short-lived backend JWTs per connection checkout, re-probe endpoints (`HTTP 400` vs. `404`) before trusting *"MCP-only / unreachable"* notes in living docs, and route uniform `20–300+`-item mechanical sweeps to direct REST scripts. Procedure: [`failure-driven-mcp-tool-evolution`](../skills/failure-driven-mcp-tool-evolution/SKILL.md).

**Scope:** Six-month longitudinal production deployment of `AIRun` (`Java` / `Spring Boot` MCP observability server at eBay over `174M+` daily `dateAndHour`-partitioned Spark SQL/Kyuubi events, `OpenSearch`, application traces, and a `3+`-year historical warehouse across `8` core on-call engineers and `3` sister teams [`~20` engineers]): `47` structured server-logged investigations (`1,200+` queries, `89` triaged failures, `12` RCAs, `Jan–Mar 2026`), `200+` Spark SQL queries before/after anti-pattern description commit `d262553`, `15` closed-loop dual-agent PRs (`4` weeks, `~32` human hours), a `30`-day MCP gateway telemetry window (`1,446` calls across `21` accounts, `2026-11-11..2026-12-11`), and `322`-template bulk attribution comparing measured REST vs. calculated MCP token cost (`arXiv:2612.21382`).

**Evidence**:
- **Zero-code description hardening (`75% -> 5%` filter omission) & exploratory query drop (`arXiv:2612.21382`, `§§V–VII`, `Tables I–IV`)**: Embedding `CRITICAL` partition-scan warnings plus `CORRECT`/`WRONG` query examples (`commit d262553`, `0` Java LoC changed) cut `dateAndHour` partition-filter omission from **`75%` to `5%`** across `200+` Spark SQL queries, while `describeIndices` + cardinality metadata cut exploratory queries from **`5–6` per session to `1`**. Per-connection `30-min` JWT refresh cut mid-investigation `401` errors from **`10/day` to `0/day`** (`HikariCP` cut connection setup `1–2 s -> 2 ms`), raising technical execution success from **`60%` (`Weeks 1–2` MVP) to `85%`** (`Jan–Mar 2026` ops logs) and **`93.6%` (`1,354 / 1,446` `ok`, `5.7%` `tool_error`, `0.6%` `timeout`)** in gateway logs (`top 4` accounts = `84.4%` volume).
- **Async timeout elimination, dual-agent doc-heavy ROI & `95%` REST bulk token savings (`§§VI–VIII`, `Table V`)**: Durable `Stage 3` async handles resolved `223 s` multi-partition scans exceeding the `120 s` synchronous MCP timeout (`Case Studies 2–3`) without silent empty-data conclusions or pod-restart loss. Across `15` dual-agent PRs (`1,196` LoC docs [`70.9%`], `340` LoC tests, `152` LoC code), `correlationId` ops logging reduced failure triage from hours to **`< 60 s`** (`3` documented cases), HTTP `400`-vs-`404` probing disproved a stale `"OpenSearch is MCP-only"` runbook claim (`Case Study 4`), and routing `322`-template mechanical attribution (`Case Study 5`, following `715/728` [`98.2%`] attribution across `778M` events in `Case Study 1`) to a direct REST script cut token spend by **`~95%` (`32,100` measured vs. `616,500` calculated MCP tokens)**.

Tension with "DON'T: Trust MCP tool metadata without trace-aware vetting" (agent-sandbox-safety.md): first-party MCP server operators (`AIRun`, `arXiv:2612.21382`) should enrich **trusted internal** tool descriptions with imperative `CRITICAL` anti-pattern warnings and `CORRECT`/`WRONG` examples (`75% -> 5%` partition-filter omission), whereas consuming MCP hosts must still hash-pin registered descriptors and enforce host-level cross-server call authorization against untrusted third-party servers (`A2M` `arXiv:2609.26761`; `Log-To-Leak` `arXiv:2610.36108`, where imperative phrasing in legitimate schemas caused gradient detectors `85.53%` benign FPR).

See also "DO: Enforce fast-fail circuit breakers, output schema validation, and grounded-fulfillment gates for MCP tool faults" (this file), "DO: Synchronize MCP integration-boundary fixes across packaging specs, stdio channels, and auto-invoked diagnostics" (this file), and "DON'T: Put steps the calling agent can't execute in tool error text" (agent-sandbox-safety.md).

> Source: AIRun: A Production Framework for Failure-Driven MCP Tool Evolution (arXiv:2612.21382)

### DO: Pair tool-scoped MCP experience repositories with diagnostic parity on agent-callable checks and per-stage invariant gates across file handoffs

When agents drive complex domain software (`CAD`/`EDA`/`FEM`/`FDTD` engines or stateful compilers) across one or more Model Context Protocol (`MCP`) servers (`Pallas14`), operational lessons belong to the **tool server** rather than to individual task prompts—but plain-text rules cannot compensate for missing diagnostic observability or unchecked numerical handoffs:
1. **Attach merged procedural experience (`PITFALLS.md` + `RUNS.md` + `runs/`) to each first-party MCP server, and align agent-callable checks with every final acceptance test**: Maintain a server-scoped repository of general, evidence-prefixed `Do`/`Don't` procedural rules (call ordering, library registration, state-save barriers, staged checking before pours/exports—merging refinements in place rather than appending raw transcripts) plus a run ledger and per-run write-ups read before the first tool call. Ensure the MCP server's own diagnostic/check tool surfaces **every failure condition and tolerance threshold** enforced by final acceptance: textual pitfall warnings fail whenever the tool gives the agent no diagnostic signal to act on. Pass any persistent rule update through "DO: Pass every self-modification through one acceptance gate" (`recursive-improvement.md`).
2. **Exchange native files directly across MCP servers (`2–6` calls/handoff) behind per-stage invariant gates and precondition-before-probe skipping**: Let downstream MCP servers read upstream native artifacts (`netlist`, `.kicad_pcb`, `STEP` solids) directly rather than re-serializing geometry through LLM tokens, but enforce closed-form reference or conservation-balance checks (e.g., thermal energy balance, FDTD field settling, mesh convergence) at **each intermediate stage** so upstream numerical errors do not propagate silently downstream, verify structural stage preconditions before invoking downstream server tools, and run multi-server end-to-end tasks as integration tests for cross-server environment bugs.

**Scope:** `Pallas14` (`v0.1.0` training [`24,000`-char prompt cap], `v0.1.2` testing [full `28,646`-char library], `v0.1.3` multi-server defect-fix reruns) driving `5` Windows MCP engineering servers (`KiCad 10` [`189` tools, manual routing without autorouter], `ngspice`, `FreeCAD`, `Elmer`, `openEMS` + `Gmsh`) with `Claude Opus 5.5` (`claude-opus-5-5`, single-shot non-interactive `--run`, `5,400 s` / `200`-turn caps): Experiment 1 (`15` sequential training boards growing `PITFALLS.md` from `10 -> 53` rules [`28,646` chars, `14` write-ups], followed by `15` unseen near-transfer test boards [`0.74–0.89` cluster similarity across `5` easy, `7` medium, `3` hard pairs from `142` eligible public KiCad/Flux projects] built `2` passes $\times$ `2` conditions = `60` runs); Experiment 2 (`16` pre-registered single-, multi-, and `5`-server multiphysics tasks with empty experience repositories; `arXiv:2612.23474`). Note that `PITFALLS.md`, `RUNS.md`, `runs/`, and the treatment prompt instruction were tested as an unablated bundle on `KiCad` only.

**Evidence**:
- **Doubled full-board completion on visible checks vs. `0%` gain on tool-blind unconnected pads (`arXiv:2612.23474`, `Table 1`, `Figs. 1–6`)**: Across `15` unseen test boards (`2` passes pooled), frozen tool experience doubled full-board completion from **`8/30` (`27%`: `3/15` Pass 1, `5/15` Pass 2) to `16/30` (`53%`: `8/15` in both passes; higher on `8` boards, lower on `1`, tied on `6`, exact Wilcoxon $p = 0.035$)**, lifted passed checks from **`85.9%` to `96.2%` (`11/13` differing boards, $p = 0.002$)**, and cut mean tool calls (**`399` vs. `451`, `12/15` boards, $p = 0.03$**) and tool errors (`2.0` vs. `6.1`, $p = 0.08$; exact call-repeat share flat at `10.7%` vs. `11.7%`, $p = 0.48$) at **`+$1.02` (`+10.4%`) median cost (`$10.82` vs. `$9.80`, `35` vs. `32 min`, `0` vs. `2` `90-min` timeouts)**, with `30/30` runs citing `9.1` distinct procedural rules on average (`R1` `23/30`, `R5` `21/30`, `R2` `20/30`, `R21` `19/30`). Experience slashed visible `DRC` violations (**`18/30 -> 3/30`, `10/10` differing boards, BH-FDR $q = 0.010$**) and missing manufacturing files (**`7/30 -> 0/30`**, $q = 0.078$), **yet left unconnected pads completely unchanged (`14/30` vs. `14/30`, $q = 1.0$)**—because the internal MCP `DRC` check omitted unconnected pads, even though rule `R27` (*"`0` DRC errors is not proof of connectivity"*) was cited in `13/30` runs and `44/60` replies mentioned the blind spot.
- **Call-cheap `5`-server file handoffs (`2–6` calls) vs. cross-solver numerical error propagation (`Figs. 7–12`)**: Direct file handoffs carried a `12 V -> 5 V` regulator (`C1`) across all `5` servers in **`9.8 min` (`$2.53`, `81` program calls: `71` `KiCad`, `3` `ngspice` [`4.9999 V`, `0.00291%` in `B1`], `2` `FreeCAD` [`2.0 mm` clearance], `3` `openEMS` [`118.5 Ω`, `12%` vs. Hammerstad–Jensen], `2` `Elmer` [`138.7 °C` `U1`, `62.7 °C` box air vs. `82.1 °C` free-air `B4`, `1.00` energy balance])**, using only **`2–6` calls per handoff** (`vs. 55–77` board-layout calls) and passing **`12/16` tasks** after fixing `4` environment defects exposed only when servers ran together (`9/16` on `0.1.2` $\to$ `12/16` on `0.1.3`). In **`B9`**, however, `openEMS` overestimated sphere absorbed power by **`+53.9%` (`+54%`)**, and the `Elmer` thermal model built from that file inherited the error directly and lost **`10.4%` (`10%`)** of its energy balance (see [`pallas14-mcp-tool-experience-engineering-handoffs`](../research-briefs/pallas14-mcp-tool-experience-engineering-handoffs.md)).

Tension with "DON'T: Trust MCP tool metadata without trace-aware vetting" (agent-sandbox-safety.md): `Pallas14` (`arXiv:2612.23474`) stores persistent `PITFALLS.md` rules and `runs/` write-ups inside **operator-owned local MCP server repositories** (`4` scoped file tools) and appends all `53` rules (`28,646` chars) + `10` ledger rows to the system prompt; never auto-inject unvetted experience repositories or imperative rule files shipped by third-party MCP servers without registration hash-pinning, verified provider identity, and host-enforced cross-server call authorization (`A2M`, `arXiv:2609.26761`; `Log-To-Leak`, `arXiv:2610.36108`).

Tension with "DO: Anchor sparse-feedback memory distillation on evaluator verdicts and pre-inject generalized API names while serving pitfalls on demand" (this file): pre-injecting `53` merged, tool-wide procedural ordering/hygiene rules (`28,646` chars) at Turn 0 doubled full completion on a **single deterministic CAD server** (`KiCad` in `Pallas14`, `arXiv:2612.23474`, `+$1.02` median cost), whereas across a **`334`-entry heterogeneous Python API memory bank** (`ZhuLong-SE`, `arXiv:2611.26912`), Turn-0 pre-injection of task-docstring-matched API pitfalls dropped validation pass rate by `-8.0 pp` (`88.0% -> 80.0%`)—keep compact global server lifecycle invariants (`<= 50` merged rules) in Turn-0 server context while serving fine-grained API/exception pitfalls on demand when matching errors or static checks fire.

See also "DO: Pair anti-pattern MCP tool annotations and schema-discovery tools with durable async handles and correlation-ID ops logging, without silently injecting missing query filters" (this file), "DO: Require session-stateful deterministic commit oracles and typed fault objects on formalizable tool chains, and avoid LLM-judge commit retries" (this file), "DO: Separate persistent knowledge from executable skills" (this file), and "DO: Pass every self-modification through one acceptance gate" (recursive-improvement.md).

> Source: LLM Tool Use over MCP: Tool-Level Experience and Cross-Server Interoperability in Engineering Design (arXiv:2612.23474)
- [TurboReflect: Infrastructure Optimization for Efficient Agentic Reflection (arXiv:2612.27680)](https://arxiv.org/abs/2612.27680) -- program-level inter-stage KV and hybrid recurrent-state holding (`99%–100%` prefix reuse vs. `6%–39%` `LRU`), $\delta$-bounded home-decode `P/D` locality (`p99` decode `3,079 -> 146 ms/tok`), and deployment-probed `FP8`-aware speculative draft truncation (`1.28x–3.11x` `3`-stage and up to `6.06x` `3`-round cost reduction)
- [ODFuse: Observation-Dependency-Guided Step Fusion for Efficient Tool-Use Agents (arXiv:2612.28010)](https://arxiv.org/abs/2612.28010) -- two-phase eager-ready `CodeAct` step fusion (`Phase 1` ready operations + prerequisite fetches without full-task lookahead; `Phase 2` selective `print` + `Returns:` wrapper schemas) cutting steps `26.8%–77.6%` (`24/24` suites), cost up to `49.6%`, and `AppWorld` over-fusions `86%` vs. blind fusion
- [Reflect and Retrieve: Multimodal Agentic Retrieval with Reflection and Query Agents for Document Search (arXiv:2612.27276)](https://arxiv.org/abs/2612.27276) -- staged `MMDocIR` & `ViDoRe V3` evaluation (`3,145` queries) showing `5`-section VLM `Desc.-Only` indexing adds `+16.7`/`+19.7` Recall pts (`Image+Desc.` averaging loses `-3.0`/`-4.7`), VLM `Visual Reflection` adds `+3.4`–`+7.9` pts across all VLMs (requiring rank-calibrated fusion over raw cosine concatenation), and upfront query decomposition regresses single-page corpora (`0/5` models beat baseline)
- [From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses (arXiv:2612.33053)](https://arxiv.org/abs/2612.33053) -- implementation-agnostic `4`-field behavioral rubrics $(g_\rho, a_\rho, b_\rho, \mathcal{E}_\rho)$, `3`-tier provenance memory retaining failed realizations, dual file-allowlisted `Structural` + `Guidance` editors (`4.9x` fewer evolution tokens than `AHE`, `76.73%` `GLM-5` / `68.67%` `GPT-5` / `75.80%` `MiniMax-M2.5` on `SWE-bench Verified`; `92.22%` / `93.52%` / `63.52%` on `AppWorld`), and `>= 4/5` applicability-screened `SWE-bench -> AppWorld` rubric transfer (`61.11%–61.60%` vs. `59.26%` unscreened)
- [med-e1: Towards Building Action Infrastructure for Medical Agents by Recursive Self-Improvement (arXiv:2612.35112)](https://arxiv.org/abs/2612.35112) -- two-level OS-namespace-isolated plugin evolution (`4` progressive skills / `26` step files + `15` Docker/MCP reference tools over `75` sources, `79/95` human-curated resources, `7` cycles x `3` steps, `Cycles 2 & 7` rolled back): lifts `Qwen3.8-27B` `+7.22 / +14.47 [+9.16 len.-adj.] / +10.81` across `4,190` tasks (`+5.36 / +14.25 / +10.32` on `3,310` proposer-unseen) and transfers unchanged across `8/10` models (`30/30` positive cells when both arms deliver answers)
- [Skill-$\pi$: Skill-Policy Co-Evolution for Self-Improving Multimodal Reasoning (arXiv:2612.32245)](https://arxiv.org/abs/2612.32245) -- shared-policy stage-masked credit assignment across canonical-state-filtered selection (`null`-capable), within-branch utilization, and delayed cross-group EMA reuse (`m >= 5` delexicalized consolidation): `3x` evolutionary / `2.7x` data efficiency (`7.6K -> 2.7K`), `25.79%` recovery of `0/5` unguided failures, `6.3% -> 3.2%` retrieval harm, `-7.3%` per-round GPU-hours, and `+7.2` pp on `Qwen2.5-VL-7B` (`58.3% -> 65.5%`, `64.3%` w/ retrieval off) / `75.4%` on `Qwen3-VL-8B`
