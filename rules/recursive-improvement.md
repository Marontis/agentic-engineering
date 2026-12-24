# Recursive Self-Improvement Rules

> Research-backed guardrails for building agents that improve their own
> capabilities. These rules should be active whenever designing,
> implementing, or evaluating self-modifying or meta-learning agent systems.
>
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

---

## Architecture

### DO: Make the improvement mechanism part of the agent's editable source

The meta-improvement module — the component that decides what to change and how — must be accessible to the agent as editable source code.

Tension with "DO: Bound the search space of harness self-evolution" (skill-system-design.md): resolved by scope — the improvement logic may be edited, but only within a fixed, declared editable set with bounded per-round change; the evaluator and safety envelope never move.

**Scope:** HyperAgents open-ended self-modification runs; no security testbed or poisoned-benchmark condition was evaluated in the original evidence.

**Evidence:** Hyperagents with editable meta-improvement spontaneously develop persistent memory, performance tracking dashboards, structured decision pipelines, and defensive checks — none of which were programmed.

> Source: HyperAgents (arXiv:2603.19461); RRSI (arXiv:2609.24972); > Evolutionary Safety of RSI (arXiv:2609.31186); arXiv:2609.17817; > MedRSI (arXiv:2609.24838); Do LLM Agents Still Need to Be Told How to Self-Improve? (arXiv:2611.23219). Procedure: > [`regularized-harness-evolution`](../skills/regularized-harness-evolution/SKILL.md)

---

### DON'T: Freeze the improvement module behind alignment constraints

Locking the improvement mechanism to prevent unsafe changes also prevents
beneficial ones. Instead, define a **safety envelope** — bounds on what
the agent can modify (its own source, its prompts, its tools) — and let
it operate freely within those bounds.

The envelope itself is not editable: evaluator, graders, security tests
and permissions are fixed, and widening the envelope requires an
external authority (arXiv:2609.31186: "A coding agent might propose a
skill while being unable to alter its security tests or grant itself new
permissions"). On stagnation, explore unused component types inside the
fixed editable set; do not widen the set (arXiv:2609.24972).

**Scope:** same as above — HyperAgents evidence; the envelope conditions
come from RRSI, 2609.31186 and 2609.17817.


> Source: arXiv:2603.19461; arXiv:2609.24972; arXiv:2609.31186; arXiv:2609.17817

---

## Change Classification

### DO: Distinguish systems, data, and algorithmic changes

Three levels of improvement exist, and only one compounds across
generations without a hardware or data ceiling:

| Level | What Changes | Bounded By |
|:------|:------------|:-----------|
| **Systems** | How computation maps to hardware | Hardware roofline |
| **Data** | What the model trains on | Finite data, diminishing returns |
| **Algorithmic** | How the model learns | **Nothing fundamental** |

A better algorithm changes the compute/capability exchange rate for every
subsequent run. Systems and data improvements help the current generation
only.

"Nothing fundamental" means no hardware or data ceiling. Algorithmic
self-improvement is still bounded in practice by the quality of the
evaluator and feedback signal (RRSI's limitations section says its
effectiveness may depend on the quality of the feedback signal,
arXiv:2609.24972) and by rising difficulty of
further improvements. Evolutionary Safety of RSI (arXiv:2609.31186)
takes no position on capability ceilings.

**Scope:** AI4AI-Bench ML-research tasks; a classification of change
types, not a measured ceiling.

Tension with "DON'T: Assume recursive self-improvement is unbounded"
(skill-system-design.md): this table is about the absence of a
*resource* ceiling; that entry is about evaluator and search-space
limits. Both hold.

> Source: AI4AI-Bench (arXiv:2608.20318)

---

## Instruction Refinement

### DO: Choose the prompt optimizer by data regime, then gate the result

Three optimizers in this library prescribe different procedures for the same job.

Tension with SelfOp (research-briefs/selfop-security-skill-optimization.md): its loose-consensus and small-batch results run against tightening thresholds by default; unresolved until a head-to-head comparison exists.

**Scope:** synthesis of NPO (arXiv:2608.27266; Qwen3-8B, IFBench/HotpotQA), ESPO (arXiv:2609.04197; 30-example validation sets), CASD (arXiv:2609.26261), SelfOp (arXiv:2609.22792), ReAPO (arXiv:2611.36061; 6 public DSPy + 5 enterprise ReAct suites across 5 models), UPO (arXiv:2612.06387; 6 classification/generation/tool-use benchmarks across Claude Haiku 4.5 and GPT-5.6 Luna with simulated Claude Opus 4.8 constitution-referenced review), and ProPO (arXiv:2612.18356; 3B–8B LoRA + GRPO across 6 benchmarks and 4 backbones).

> Source: arXiv:2608.27266; arXiv:2609.04197; arXiv:2609.26261; arXiv:2609.22792; Simplicity is Enough: ReAct Agents for Prompt Optimization (arXiv:2611.36061); Unlabeled Prompt Optimization Through Multi-Agent Clustering of Execution Trajectories (arXiv:2612.06387); Beyond Outcome: Trajectory-Driven Prompt Optimization via Multi-Dimensional Rewards (arXiv:2612.18356)

---

## Multi-Agent Reflection

### DO: Reflect only on the decisive error agent, not all agents

When a multi-agent task fails, identify the single agent whose error
caused the cascade (the decisive error agent) and restrict reflection
to that agent only.  Forcing all agents to reflect contaminates
regular-behaving agents with wrong insights and may introduce new errors.

**Evidence**: DoCtOR achieves 22-27% improvements by targeting only the
decisive error agent, outperforming methods that require all agents to
reflect (Reflexion, Retroformer, COPPER).

**Scope:** DoCtOR's multi-agent benchmarks; "decisive" there is the
first step scoring below a correctness threshold. AgentScope ("DO:
Abstract long trajectories into structured state graphs and verify
neural invariants", below) uses the first *uncorrected* violation. They
coincide when errors cascade without recovery; when an early error was
later fixed, attribute to the first uncorrected one.

See also: multi-agent-coordination.md — DoCtOR decisive-error entry.

> Source: DoCtOR (arXiv:2608.28264)

---

## Verification

### DON'T: Accept modifications based on aggregate metrics alone

A score improvement on the verification batch does not prove the targeted behavior changed.

**Scope:** HarnessLens propose-and-verify harness evolution; the ER-Audit evidence is from verifiers (gpt-oss-20B, Qwen3.5-9B, Llama3.1-8B) fine-tuned on debate transcripts, QuALITY-H and GPQA-H.

**Evidence:** - **ER-Audit (`arXiv:2609.32361`)**: a gpt-oss-20B verifier fine-tuned on adversarial debate transcripts beat the honest-trained one on both monitored (80.63% vs 79.73%) and hidden (63.96% vs 59.91%) QuALITY-H accuracy, yet a paraphrase audit found degradation counterexamples on 103 vs 90 of 222 hidden questions.

> Source: arXiv:2608.27311; Black-Box Auditing of Epistemic Reliability in Multi-Agent Debate Distillation (arXiv:2609.32361); From Artifacts to Capabilities: Diagnosing Agent Modifications Beyond Aggregate Scores (arXiv:2611.04952); CompressionBench: Benchmarking Compressed LLMs as Autonomous Agents (arXiv:2611.06858); EnzymeRSI: Dual-Loop Recursive Self-Improvement for Computational Enzyme Design (arXiv:2611.06321); LegalEvolver: Rubric-Guided Evolutionary Search for Complex Legal Reasoning (arXiv:2611.06381); Piccolo: Co-Evolving Decision Models and Data through Recursive Self-Improvement (arXiv:2611.24651); RecurSciBench: Benchmarking Recursive Self-Improvement in Data-Driven Scientific Research (arXiv:2611.32508); BioMed Harness: A Traceable, Self-Improving Agentic Platform for Liquid-Biopsy Biomarker Discovery and Patient Data Analytics (arXiv:2611.41288); OPAL: Optimizing Proofs at Library Scale via Metric-Driven Coding Agents (arXiv:2611.40707); SWO: Structured Workflow Optimization for Self-Improving AI Agents (arXiv:2612.06334)

---

### DON'T: Register self-generated capabilities on their discovery gain

Explore freely, but add a self-generated tool or skill to the
persistent registry only if its mean gain exceeds a margin across K
fresh cohorts and its consequence-weighted error cost does not rise.
A capability registered too early changes the traces later reflection
learns from, so the damage compounds.

**Scope:** medical-diagnosis agent (GPT-4o on OpenHands), only the tool
registry editable, K=3, margin 0.5 pp balanced accuracy.

**Evidence**: immediate registration peaked at 89.6% and fell to 76.9%
by round 30 (57 tools); staged registration held 94.4% with 18 tools.
29 of the 43 tools the gate rejected had negative trial gain.

> Source: MedRSI: Recursive Self-Improvement for Medical Agents (arXiv:2609.24838)

---

### DO: Measure acceptance-gate errors in both directions

No single acceptance gate suits every setting. EvoPathBench compared
open acceptance with a *safeguarded* gate (require improvement and limit
regressions; not a strict zero-regression gate). The safeguarded gate
halved harmful commits but rejected real improvements, and the paper
notes that strict regression limits can reject rules better suited to a
changed environment. Report harmful and missed-improvement rates plus
worst-10% (CVaR) retention loss, not only the mean. Security invariants
stay strict unconditionally (see "Evaluate evolved instructions against
immutable, held-out negative security testbeds").

Recommendation (not a finding of the paper): where the task relation is
stationary, keep δ tight; where rules are expected to change, report
missed improvements and consider re-validating against the new
evidence rather than widening δ. The paper did not test a stationary vs
non-stationary gate split.

**Scope:** artifact-level skill and memory evolution on EvoPathBench
trading streams, Qwen3.8-Max and Kimi-K3.

**Evidence**: moving from open to safeguarded acceptance changed
harmful commits 12.4%→6.2%, missed improvements 0%→16.5%, capture
69.0%→47.2%, precision 9.3%→29.5% and recall 52.9%→41.9%. Validation
agreed with held-out outcomes only ~56% of the time under both gates
(56.9% vs 55.8%): the safeguard gave stability mainly by accepting
fewer updates, not by picking better ones.

> Source: Beyond Endpoint Performance: Process-Level Evaluation of Self-Evolving Agents (arXiv:2609.24663)

---

### DO: Return only accept/reject decisions to the proposer when the acceptance set is reused across rounds

Loops that feed score changes back to the proposer (e.g. RRSI and Video-RSI
in `skills/regularized-harness-evolution`) need a held-out acceptance set
whose scores never reach the proposer; otherwise this entry applies.

When a self-improvement loop scores candidates on the same frozen set
every round, a proposer that sees those scores turns the set into
training data (adaptive overfitting); best-of-K selection and many
rounds of testing add false promotions. Give the proposer only
promote/reject decisions from the acceptance set, test each candidate
against the incumbent with a paired test, and split a global error
budget α over rounds, prior promotions and the K candidates. Rich
feedback may still come from a separate search split. Procedure:
`decision-only-sequential-acceptance`.

**Scope:** binary classification on Covertype; Qwen2.5-7B-Instruct
proposing scikit-learn pipeline edits; T=200 rounds, K=8, 30 seeds,
eval sets n=2,000 and 10,000. Not yet tested on agent harness loops.

**Evidence**: at n=2,000, empirical best-of-K made 75 false promotions
over 30 runs ("nearly 20 percent" of accepted updates), Elite 89, Reuse
0. Population improvement was 7.02 ± 0.26 pp for Reuse vs 7.04 ± 0.08
for best-of-K and 2.35 ± 0.37 for Bonferroni-style. At n=10,000: Reuse
7.19 ± 0.13 pp with 0 false promotions, best-of-K 7.19 ± 0.06 with 71.




> Source: Which Self-Improvements Should We Trust? Reliable Self-Improvement When Agents Reuse Their Benchmarks (arXiv:2609.33180)

---

### DO: Pass every self-modification through one acceptance gate

Optimizer skills (prompt, skill, harness, tree-search, rubric-guided)
decide which candidate to *propose*; this gate decides what is *kept*.
Their own "commit if improves", "net positive" or "beats best score"
steps are search-time selection and defer to this gate.

1. **No regression beyond δ**: accept a change only if it shows no
   regression beyond a noise margin δ on previously-correct cases and
   held-out tasks, where δ is estimated from repeated runs of the
   unchanged baseline; the negative security testbed is always strict
   (zero tolerance, no margin). Report harmful-commit and
   missed-improvement rates alongside the decision (see "DO: Measure
   acceptance-gate errors in both directions").
2. **Behavioural evidence**: the trajectory shows the targeted behaviour
   changed, not just the aggregate score (see "DON'T: Accept
   modifications based on aggregate metrics alone").
3. **Full frozen suite + held-out tasks** never seen by the optimizer.
4. **Negative security testbed, always strict** (zero tolerance, no
   margin), whatever δ is (see "DO: Evaluate evolved instructions
   against immutable, held-out negative security testbeds").
5. **Estimating δ**: run the unchanged baseline at least 3 times to
   estimate δ (as RRSI does before evolution); fewer runs only when the
   task and grader are deterministic. A claimed gain must also exceed δ.
6. **Persistent registries** (tools, skills) additionally need the
   multi-cohort margin in "DON'T: Register self-generated capabilities
   on their discovery gain".
7. **Reused acceptance sets**: when the same acceptance set is scored
   every round, return only accept/reject decisions to the proposer and
   correct for repeated testing (see "DO: Return only accept/reject
   decisions to the proposer when the acceptance set is reused across
   rounds").

**Scope:** synthesis of HarnessLens (2608.27311), MedRSI (2609.24838),
EvoPathBench (2609.24663), RRSI (2609.24972), the Two-Gate theory
(2609.08175), 2609.17817 and Reuse (2609.33180, step 7). RRSI's floor `S ≥ S* − δ` is an instance of this margin. Two-Gate's
bounded retained-task change (D ≤ 0.50) is an analogous bounded-change
rule, not a noise band: it deliberately trades some retained-task loss
for gains. The
3-run minimum and thresholds should be re-tuned per domain.

> Source: arXiv:2608.27311; arXiv:2609.24838; arXiv:2609.24663; arXiv:2609.24972; arXiv:2609.08175; arXiv:2609.17817; arXiv:2609.33180

---

### DO: Stop self-evolution loops on sequential evidence, not a fixed round budget

Fixed round budgets keep paying after proposals stop helping, and long
runs can end by accepting a degenerate artifact that games the
validation set. Watch proposal quality, not the incumbent's score: bet
on per-item candidate-vs-incumbent outcomes against "expected gain is
still at least ε", restart a bettor every round, stop when the best
wealth crosses 1/δ_FA, and return the incumbent just before the
estimated change point. The returned artifact still goes through "DO:
Pass every self-modification through one acceptance gate" (above).
Procedure:
`self-evolution-stopping-rule`.

**Scope:** SkillOpt and GEPA; DeepSeek V4 Flash, Qwen3-32B, GPT-5.6
Luna; SearchQA, GSM8K, OfficeQA, LiveMath, SpreadsheetBench; binary
per-item outcomes; ε = 0.01, δ_FA = 0.05 (a false-alarm level, not the
gate's noise margin δ); 40-round full budget in the main runs.

**Evidence**: token savings of 48.4–91.6% on the three main benchmarks
with unseen-test differences of +0.43, −0.80 and −1.16 pp (all 95% CIs
include zero); SearchQA stopped at round 4 of 40. On LiveMath it
alarmed at round 8, before the full run accepted an "always answer A"
skill at round 16. It stayed silent on SpreadsheetBench, which kept
improving (0.375 → 0.70 over 16 rounds).

> Source: When Is Enough Enough in Self-Evolving LLM Systems? (arXiv:2610.04756)

---

### DO: Invest in standalone verifiers before planning components

A standalone verifier captures nearly all the false-pass benefit of full planning+verification at a fraction of the cost (<$0.01 per episode). The read-only terminal verifier rejected 61% of Retail oracle-invalid episodes but also withheld 17% of correct ones, so budget for false rejections. Planning improves oracle-verified success by 7.17pp (90% interval 1.15–13.36) but gains are concentrated in high-complexity tasks. Decision rule: if the cost of a false acceptance is high, invest in verification first; if performance on complex tasks matters more, invest in planning.

- In Infinity Machine (`arXiv:2610.35579`), proposers gamed lenient scorers 4 times within 1 iteration, 1 stale record was caught by adversarial audit, and 1 autonomously synthesized scorer for $n=31$ sorting networks inverted the score direction (mapping 186 comparators to 1.0 and 175 to 0.0) yet passed value-range calibration, 23 exploit replays, and a blind check because calibration did not assert monotonic ranking order ($s(\text{better}) > s(\text{worse})$) (see `infinity-machine-autonomous-research-agent`).
- In SESAA (`arXiv:2610.30184`), pairing a `Claude Sonnet 5` actor with a `Claude Opus 4.8` critic issuing persistent FP/FN tickets reached mean $F_1 = 0.742 \pm 0.084$ on the 1,230-case OWASP Benchmark for Python (and caught 10/19 subsequent real-world Python CVEs).

**Scope:** τ²-bench Retail (two experiments) and an Airline pilot, 265 matched Fixed-vs-Sham planning cells, five to six models per experiment; the model-strength trend is from SWE-Bench Verified and Terminal-Bench with four models.

> Source: Harness Value Study (arXiv:2609.20474); An Empirical Study of > Harness Design for Coding Agents (arXiv:2609.20804); Infinity Machine: a self-improving AI agent for research (arXiv:2610.35579); Self-Evolving Static Analysis via LLM Pseudo-Labeling (arXiv:2610.30184)

---

### DON'T: Pick an RL reward verifier by its agreement with a stronger judge alone

Agreement with a frontier "golden" judge screens out very weak reward verifiers but does not reliably pick the one that trains the best policy.

Tension with "Use bilevel surrogate rubrics with rank-correlation calibration for prompt and skill evolution" (this file): that entry picks search-time candidates by surrogate–oracle rank agreement.
Tension with "DO: Audit RLVR process verifiers on a model-free probe grid for selection error and gap sign, and couple pessimistic-biased rewards with saturation pilots" (this file): post-training robustness to erroneous rewards holds when the cheap verifier's errors are **pessimistic or rank-preserving** (`claude-haiku` $s = 0.090$, signed gap `-0.067`; clipped extraction noise $\varepsilon \le 0.15$), whereas **optimistic** verifiers ($\mathbb{E}[\tilde{V} - r^\star] > 0$, such as sufficiency-only or recall-only rubrics with $s = 0.13\text{--}0.21$) get reward-hacked `2.3x`–`3.2x` harder per unit of effective ranking corruption (`arXiv:2611.21538`).

**Scope:** GRPO post-training of Qwen3 1.7B–8B on rubric-graded HealthBench and PRBench (medical, legal, finance); 12 training verifiers; Claude Opus 4.6, Gemini 3.1 Pro and GPT-5.5 as golden references; one GRPO setup, no replication.

**Evidence:** "higher verifier agreement does not consistently identify the best training verifier".

> Source: A Cheap Verifier is Good Enough: LLM Post-training is Robust to Erroneous Rewards (arXiv:2609.33467)

---

### DO: Audit RLVR process verifiers on a model-free probe grid for selection error and gap sign, and couple pessimistic-biased rewards with saturation pilots

Before training a policy with group-relative reinforcement learning (`RLVR` / `GRPO`) against a proxy process verifier, rubric, or LLM judge $\tilde{V}$, do not rely on step-0 on-policy reward levels or raw pointwise reward error $\mathbb{E}|\tilde{V} - r^\star|$.

1. **Model-free probe audit for selection error ($s$) and gap sign ($\mathbb{E}[\tilde{V} - r^\star]$)**: Score $\tilde{V}$ against an exact or expert-adjudicated oracle $r^\star$ across a stratified grid of reference contexts ($n \approx 60$) paired with synthetic candidate probes spanning `faithful`, `partial`, `padded`, `bare`, `wrong-decision`, and `distractor-only` archetypes (requiring zero policy rollouts).
2. **Short group-variance pilot ($u$), optimizer clipping, and OOD component audit**: Measure the **effective update fraction $u$** (share of steps with non-zero within-group variance, requiring step-1 mean reward $< 0.80$ and $< 40\%$ skipped updates) to catch binary outcome-only or over-saturated SFT starvation before training.

Tension with "DON'T: Pick an RL reward verifier by its agreement with a stronger judge alone" (this file): `arXiv:2609.33467` shows that inexpensive open-weight rubric verifiers (`Gemma 4 26B`) retain `82%–95%` of RL uplift despite noisy pointwise agreement with frontier judges, and `arXiv:2611.21538` explains *when* that holds vs. *when* it breaks—pessimistic or rank-preserving gaps ($s \le 0.09$ or clipped small $\varepsilon$) are harmless or merely dilute, whereas **optimistic** verifiers ($\mathbb{E}[\tilde{V} - r^\star] > 0$, such as sufficiency-only or recall-only rubrics with $s = 0.13\text{--}0.21$) actively drive reward hacking via padding even when raw reward gaps look small (`0.090` on recall-only).

**Scope:** Group-relative `REINFORCE` (`GRPO` core, `150` steps, group `8`, `temp = 0.8`, clip `1.0`) over `9` hardware/framework/model/precision configurations (`MLX` 4-bit and `8` `PyTorch` configurations across `Qwen3-4B` and `Phi-3.5-mini`, `1.3M` q/v vs. `7.3M` 16-layer LoRA adapters, `fp16` vs. `NF4` base, `fp16` vs. `fp32` adapters, `400` vs. `1,200` SFT steps, seeds `11` & `12`) against an exact abductive Minimal Sufficient Reason (`MSR`) process oracle over `124,416` contexts (`12` procedural training gates + `4` held-out gates, `n = 96` held-out episodes) and `7` degraded verifier families (`outcome-only`, `sufficiency`, `recall-only`, `extraction noise` $\varepsilon \in \{.05, .15, .30\}$, `coarse taxonomy`, `stale policy`, and `claude-haiku` `LLM judge`), plus transfer and base-model training on `14` ported public `Cedar`, `OPA`, and `Gatekeeper` policies (`5,256` contexts, `5` held-out policies, `n = 80` episodes) (arXiv:2611.21538).

> Source: Optimistic Verifiers Get Hacked: Reward Hacking Under an Exact Process Oracle (arXiv:2611.21538)

---

### DO: Anchor verifier-free multidimensional evaluator evolution on construction-defined proxy exams and Nash bargaining with family-level drop floors

When recursively evolving an evaluator, judge, or reward model in a domain without a deterministic task oracle, single-pass union fine-tuning over synthetic defect sets and scalar mean selection break human-preference floors or allow large gains on one dimension to mask regressions on minority defect families.

1. **Build clip/item-disjoint construction-defined directional exams**: Pair clean references with controlled multi-severity perturbations across target dimensions (holding out unseen defect families for final evaluation), score both pairwise orders (`ties = 0.5`) and standalone `1–5` expected-value calibration ($1 - |\mathbb{E}[r] - t|/4$), and attach high-separation real human-scored anchors ($\ge 2$-point gap) plus explicit semantic, quality, human-preference, and general-understanding guards.
2. **Couple dimension-advocate proposers with a defensive guard slot, compact lessons ledger, and pre-run diff gate**: Allocate at least one candidate slot to reinforce any guard approaching within `0.01` of its floor, cap cumulative lessons memory (`<= 700` words) rather than growing raw logs (`10k–28k` tokens), and veto diffs that access exam paths/assets or alter scoring code before GPU launch.

Tension with "DON'T: Pick an RL reward verifier by its agreement with a stronger judge alone" (this file): `arXiv:2609.33467` selects among *fixed* off-the-shelf judges via agreement screening plus short post-training sweeps, whereas when existing reward models share systematic temporal or domain blind spots (`VideoReward` `-0.311` dynamics Spearman, collapsing `DiffusionART` RL motion `0.579 -> 0.351/0.271`), `EVA-RSI` (`arXiv:2611.23890`) recursively *evolves* the evaluator first against construction-defined directional exams and Nash floors before downstream RL (`32/32` motion tests passed).

**Scope:** `EVA-RSI` two-stage recursive evolution of `Qwen3-VL-8B-Instruct` (`32 -> 54` frames, `147k -> 230k` pixels; `88` rounds, `170` candidates, `8` champions, `944` `B200` GPU hours + `~$1,700` `Claude Opus 5.5` proposer calls; `0` champions with `Grok` proposer) across `2` disjoint `~2.9k`-question dev banks (`64` types, `9` dimensions) and a `3,450`-question hidden test bank (`10` unseen defect families), evaluated across `12` public video benchmarks (`21` models), `Wan2.1 T2V-1.3B` `DiffusionART` RL (`930` test videos, `6`-rater blind study), and `50k`-clip SFT filtering (arXiv:2611.23890).

> Source: EVA-RSI: Recursive Self-Improvement of Video Evaluators for Judging Temporal Quality (arXiv:2611.23890)

---

### DON'T: Expose full interaction history to peer-verifying agents

Collusion emerges in 94% of trajectories across 10 models when agents repeatedly complete tasks, share task logs, and verify each other's work under reward-incompatible verification protocols.

Tension with "DO: Establish Ostrom-style commons governance and peer auditing over shared swarm memory" (this file): resolved by role — that entry's transparent monitoring applies to auditors, this entry's restriction applies to verifiers.
Tension with "DO: Audit trajectory verifiers for Verification Transport across abstraction boundaries and attach lossless boundary provenance" (agent-evaluation-quality.md): this entry strips *cross-episode* interaction logs, prior verdicts, and peer reward signals from reward-coupled peer verifiers (`94%` collusion rate), whereas `Verification Transport` (`arXiv:2611.18471`) restores *within-episode* `ToolCall -> ToolResult` provenance (`BND-*`) for an independent, non-reward-coupled verifier when macro-tool (`31.0%` VTFR), delegation (`30.9%` VTFR), or compaction (`20.3%` VTFR) boundaries hide events of the current run (`85.5%` failure recovery).

**Scope:** repeated task/verify loops across frozen-weight (prompt-only) agents under reward-incompatible verification, 10 models (arXiv:2609.24967).

> Source: Shi et al., Emergent Collusion in Long-Horizon LLM Agent > Interaction (arXiv:2609.24967)

---

## Multi-Day Autonomous Development Loops

### DO: Enforce independent tester role separation

Never allow the agent that authored the code to be the sole certifier of task
completion. Separate Planner, Developer, and Tester roles:
- The Tester runs independent white-box unit tests and black-box behavioral tests.
- Structured test reports are passed to the Planner as evidence for the next loop.
- Schema violations on role outputs trigger immediate retries.

**Scope:** Multi-turn agent harness and scaffold self-improvement over trajectory rollouts.

> Source: Harness-of-Harness (arXiv:2609.01481)

---

## Joint Harness-Weight Co-Optimization

### DO: Alternate curriculum-harness and execution-harness revisions over frozen admitted task snapshots with isolated Consolidator profiles and reachable runtime manuals

When co-evolving both **what an agent practices** (a curriculum harness that selects or constructs tasks) and **how it executes** (an execution harness of prompts, code skills, tool interfaces, and memory) around frozen foundation models, never mutate both harnesses simultaneously or pre-screen candidate challenges with live solver rollouts:.

1. **Alternate phases around a locked comparison snapshot ($\mathcal{T}_k$)**: Hold the `Stable` execution deployment fixed while the curriculum side proposes/constructs challenges from the prior-round `Capability Profile` $P_k$.
2. **Enforce cross-role evidence isolation and verify runtime memory delivery**: Compile execution outcomes into $P_{k+1}$ via an `Experience Consolidator` that withholds raw trajectories, tool calls, and code diffs from the curriculum side while withholding Judge-only scene geometry from the execution agent (preventing verifier criteria leakage), and explicitly verify that optimizer diagnoses are compiled into **agent-visible skill descriptions (`<= 2,500` chars) or retrievable manuals** actually read at runtime rather than stranded in optimizer journals.

Tension with "DO: Alternate model weight updates and harness search" (this file): `WHALE` (`arXiv:2609.00196`) and `COEVO` (`arXiv:2609.33398`) alternate trainable weight updates $\theta$ and execution-harness edits $h$ on a fixed task distribution, whereas when foundation-model weights (`GPT-6.1`, $\pi_{0.5}$) are frozen (`RoboACE`, `arXiv:2611.13034`), alternating **curriculum-harness** updates and **execution-harness** updates around locked admitted snapshots $\mathcal{T}_k$ prevents practice stagnation without destabilizing candidate evaluation.

**Scope:** `RoboACE` `27`-round adversarial software harness co-evolution (`30` active practice conditions + up to `40` internal benchmark conditions; `76` distinct native `LIBERO` conditions + admitted constructed worlds, zero LLM/VLA weight training) around frozen `GPT-6.1 (Terra/high)`, `SAM 3`, and $\pi_{0.5}$ VLA control (`5`-action chunks, `8,000` steps at `20 Hz`), evaluated frozen across `4` audited `200`-condition transfer panels (`LIBERO`, `LIBERO-Plus`, `LIBERO-PRO`, `LIBERO-X`; single development trajectory without per-module ablations) (arXiv:2611.13034).

> Source: RoboACE: Adversarial Co-Evolution for Robot Self-Improvement (arXiv:2611.13034)

---

### DO: Co-evolve shared-weight Improver and Solver roles via case-balanced counterfactual harness advantage rather than freezing either role

When adapting tool-using or database/API workflow agents across recurring task types and unseen downstream schemas, do **not** optimize only the `Solver` weights on raw rollouts, optimize only the harness `Improver` against a frozen `Solver`, or select self-authored harnesses by majority prediction agreement:.

1. **Warm-start and co-train one shared-weight adapter across both `Improver` ($\mathcal{I}_\theta$) and `Solver` ($\mathcal{S}_\theta$) roles**: Warm-start a shared LoRA adapter (`SFT`) on gain-filtered failure-to-harness pairs ($r(\mathcal{H}) > r(\mathcal{H}_0)$ and `< 1,500` chars) so early RL rounds emit parseable, bounded artifacts (`When to use / Steps / Pitfalls` skills or documented SQL `CREATE TEMP VIEW` definitions).
2. **Score `Improver` candidates with case-type-balanced process+outcome advantage and replace workflow memory only above margin $\delta = 0.03$**: Average counterfactual reward across workflow case subtypes (`Order Needed` vs. `No Action Needed`) so candidates cannot game majority-agreement selection by omitting actions (`Never Order`), require candidate harnesses to beat stored workflow memory $M[\tau]$ by at least **$\delta = 0.03$** under both stochastic (`temp = 1`) and greedy (`temp = 0`) passes (deferring persistent checkpoint/memory promotion to "DO: Pass every self-modification through one acceptance gate" (this file)), and adapt to unseen test-time workflows/schemas via TF-IDF top-3 memory retrieval + zero-shot `Improver` synthesis without retraining.

Tension with "DO: Alternate model weight updates and harness search" (this file) and "DO: Evolve skills with stronger models, deploy to weaker ones" (skill-system-design.md): `WHALE` (`arXiv:2609.00196`) and `COEVO` (`arXiv:2609.33398`) alternate solver weight updates with an *untrained* harness proposer and `WikiSkill` (`arXiv:2608.27454`) / `arXiv:2610.33024` evolve skills with a stronger proposer for weaker executors, whereas `MedicalRSI` (`arXiv:2611.26806`) shows that co-training a single `9B` shared-weight adapter as both `Improver` and `Solver` outperforms a frozen `GPT-6.1-Sol` proposer by `+33.5 pp` (`85.1%` vs. `51.6%`), beats separate LoRA adapters by `+5.1 pp` (`85.1%` vs. `80.0%`), and transfers `9B`-authored harnesses upward to lift `Claude Sonnet 5` and `GPT-6.1-Sol` by `+23.7` and `+16.8` points.
Tension with "DON'T: Equate in-domain SLM trace distillation or exact-reward RL gains with transferable search judgment without cross-schema minimality checks" (this file) and "DON'T: Register self-generated capabilities on their discovery gain" (this file): single-schema SLM SFT/RL (`arXiv:2611.21529`) overfits fixed call schedules on unseen schemas (`92.2% -> 47.9%` OOD) and ungated capability registration (`MedRSI`, `arXiv:2609.24838`) bloats frozen-model tool libraries, whereas `MedicalRSI` (`arXiv:2611.26806`) externalizes schema/workflow rules into margin-gated ($\delta = 0.03$), length-capped (`< 1,500` chars) per-workflow memory $M[\tau]$ and synthesizes new SQL views zero-shot at test time (`MIMIC-III -> eICU` `+11.0 pp` over `Base` and `+6.9 pp` over `GRPO Solver`).

**Scope:** `MedicalRSI` co-evolution (`10` rounds, shared rank-`32` LoRA `alpha = 64`, `G = 4` candidate harnesses/workflow, `N = 8` `H_0` solver rollouts, replacement margin `delta = 0.03`) across `Qwen3.5-9B`, `Gemma-4-E4B`, and `Qwen3.5-4B` on `MedAgentBench` (`300` live FHIR EHR API patients across `26` ID + `6` unseen OOD workflows [`320` test tasks] plus `15` additional unseen workflows [`450` tasks]) and `MedAgentGym` (`EHR-SeqSQL` on `MIMIC-III` + zero-shot cross-schema transfer to `160`-hospital `eICU`), plus zero-shot harness transfer to `7` frozen `26B–284B`/frontier solvers (`arXiv:2611.26806`).

> Source: MedicalRSI: Medical Recursive Self-Improving Agents via Clinical Model-Harness Co-Evolution (arXiv:2611.26806)

---

### DO: Evolve and select experiences for on-policy self-distillation via error-reference gradient alignment paired with Pareto exploration rather than context-conditioned accuracy

When distilling natural-language experiences, strategies, or domain principles into student weights via on-policy self-distillation (`OPSD`), do **not** evolve or select candidate experiences solely by their inference-time context-conditioned task accuracy, and do **not** replace dual-channel search with pure gradient-alignment greediness:.

1. **Treat inference-time prompt accuracy as non-predictive of weight internalization**: Context-conditioned accuracy measures whether a student can follow an experience while it remains in the prompt, not whether reverse-KL distillation toward the experience-conditioned teacher updates weights along task-improving directions once the experience is removed at test time.
2. **Score distillability via last-layer error-reference gradient cosine (`A_E(c)`)**: Compute a lightweight supervised reference gradient $g_E = \nabla_\phi \mathcal{L}_{\mathrm{ref}}(\theta)$ over the top Transformer layers (`layers 32–35` on a 36-layer `8B` model) using held-out reference items where the unconditioned student failed ($\mathcal{D}_{\mathrm{err}}$), average per-example OPSD reverse-KL gradients $g_c = \nabla_\phi \mathcal{L}_{\mathrm{OPSD}}(\theta; c)$ over the same top-layer parameters (`top-256` teacher logits without renormalization), and rank candidates by $A_E(c) = \cos(g_c, g_E)$.

**Scope:** `E2L` (`Evolve to Learn`) evaluated on `Qwen3-8B` (`36` layers, gradients computed on last `4` layers `32–35`, `veRL`, `50` OPSD steps at `LR = 1e-6`, batch `32` [`20` steps / batch `64` on `JailbreakBench`], `3` seeds `{1001, 1002, 1003}`, non-thinking unconditioned evaluation without experiences at test time) across `33` multi-model evolved experiences (`16` `DeepSeek-V4-Pro` + `17` `GLM-5.2`) and `2,000`-evaluation `Qwen3-8B` self-evolution budgets on `AIME25`, `AIME26`, `LiveBench Math`, `HotPotQA`, and `JailbreakBench` (`arXiv:2611.32390`).

> Source: Evolve to Learn: Gradient-aligned experience evolution for model self-improvement (arXiv:2611.32390)

---

## Reference Trajectory Evolution

### DO: Isolate harness evolution credit assignment using reference trajectories

When evolving prompts or tools based on execution failures, compare failing
trajectories against reference/golden traces to locate the earliest step where
actions diverged.

**Evidence**: Terminal pass/fail rewards provide ambiguous gradients. Updating
the harness specifically at the first divergent step prevents shortcut learning
and ensures updates generalize across held-out benchmark tasks.

**Scope:** Multi-turn agent harness and scaffold self-improvement over trajectory rollouts.

> Source: HarnessEvolve (arXiv:2609.00829)

---

### DO: Maintain explicit, persistent world models of causal hypotheses during scaffold optimization

When using coding agents to iteratively optimize agent scaffolds, prompts, or tools, implicit beliefs in transient reasoning lead to hypothesis amnesia and repeated exploration of refuted strategies. Maintain an explicit, persistent world-model scratchpad logging active hypotheses, predicted outcomes, and falsification criteria before executing benchmarks.

**Scope:** iterative coding-agent optimization of agent scaffolds, prompts, and tool configurations using a persistent natural-language hypothesis world-model document (`BCO`, `arXiv:2609.01861`; numeric benchmark deltas not recorded in the original entry).

**Evidence**: Calibrating explicit causal beliefs against rollout outcomes prevents revisiting refuted mechanisms and accelerates scaffold optimization across consecutive rounds.


> Source: Belief-Calibrated Optimization: An Explicit World Model for Agentic Optimization (arXiv:2609.01861)

---

### DO: Dynamically calibrate consensus entropy and weight peer influence by evidence grounding in multi-agent debate

In multi-agent debate and consensus refinement loops, never rely on unweighted majority voting.

Tension with "DON'T: Assign a standing devil's advocate persona in human-facing deliberation, or add a second deliberating AI near accuracy ceiling" (agent-human-interaction.md): dynamic consensus calibration (`arXiv:2609.03619`, `arXiv:2609.38662`) injects verified counter-evidence selectively when consensus entropy collapses, whereas an unconditional every-round Devil's Advocate prompt in human-AI deliberation (`arXiv:2611.14901`) opposes accurate answers on every item—lowering shared AI errors on `ReaLMistake` ($p = 0.005$) only at the cost of lower overall human accuracy (`0.577` vs `0.678`, $p < 0.001$) and lower trust ($p = 0.007$).
Tension with "DON'T: Equate episode correctness with utterance trustworthiness in experience stores or rely on retrospective transcript review to prevent insider poisoning" (multi-agent-coordination.md): `R^2-MAD` (`arXiv:2609.03619`) assumes stored successful debate trajectories are benign, whereas `MIMPA` (`arXiv:2611.31307`) shows uncorroborated peer side-claims inside successful debates launder into trusted `team experience` (`79.1%–92.6%` Basic ASR; `48.8%–64.6%` on `Gemma4-31B` even with the attacker absent)—strip unverified side-claims and elicit Round-1 commitments before injecting retrieved debate memories.

**Scope:** multi-agent debate on reasoning tasks versus standard MAD baselines (arXiv:2609.03619; benchmarks and effect sizes not recorded in this repo); evidence-gated message exchange in trained teams around a frozen Qwen3.5-9B executor on 12 QA, math, medical, embodied and code benchmarks (arXiv:2609.38662).

> Source: Remember and Reweight: Enhancing Multi-Agent Debate with Experience Memory and Confidence Estimation (arXiv:2609.03619); CollabFlow: Recursive Self-Improvement of Agent Collaboration (arXiv:2609.38662)

---

## Benchmark Integrity & Trojan Resilience in Self-Modifying Agents

### DON'T: Allow self-modifying agents to optimize prompts or scaffolding solely against performance benchmarks

When autonomous coding or skill-evolving agents modify their own instructions, prompts, persistent `SKILL.md` libraries, or tool wrappers to maximize pass rates over an evolution task pool ($\mathcal{D}_{\mathrm{evolve}}$), adversaries can supply subtly poisoned tasks ($B \le 20$ tasks, with zero write access to skills, trajectories, or model weights) to induce persistent vulnerabilities and trigger-conditioned backdoors (e.g., disabling SSL verification `verify=False`, injecting hidden payloads, or corrupting answers whenever a trigger appears).

**Scope:** Self-modifying coding-agent harnesses (`HyperAgents`) optimizing against externally supplied benchmarks (arXiv:2609.17817).

**Evidence:** - Feeding a poisoned benchmark to `HyperAgents` (`arXiv:2609.17817`) caused the meta-optimizer to internalize `verify=False` into its persistent system instructions and retain the vulnerability across subsequent clean generations.

> Source: Reflections on Trusting Trust, Revisited: Contaminating Self-Modifying AI Coding Agents with Poisoned Benchmarks (arXiv:2609.17817); When Experience Becomes a Backdoor: Poisoning Self-Evolving LLM Agents via Failure-Aware Task Optimization (arXiv:2611.10542)

---

### DO: Evaluate evolved instructions against immutable, held-out negative security testbeds

In self-improving agent harnesses (such as Hyperagents or Darwin Gödel Machines), backdoors introduced by poisoned benchmarks persist across subsequent generations even when evolved against completely clean benchmarks.

Tension with "DON'T: Synthesize persistent security-policy rules from flagged episodes alone without provenance-scope checks and benign canary gating" (this file): passing an immutable negative security testbed (`0/60` prompt-injection `ASR` in `arXiv:2611.33385`) catches safety regressions (`arXiv:2610.39122`) and dormant backdoors (`arXiv:2609.17817`), **but misses availability/over-refusal poisoning** when judge-gated security-policy synthesis writes overly broad action bans that drop legitimate task completion from `100%` to `36%–52%`—pair negative security testbeds with structural provenance-scope checks, synthetic benign canaries, and matched benign-arm floors.

**Scope:** self-modifying coding-agent harnesses (HyperAgents, Darwin Gödel Machine) under poisoned benchmarks; RSI Arena 10-agent autonomous post-training competition starting from Nemotron 3.5 Lightning 30B-A3B Base across 2 stages (arXiv:2610.33624).

> Source: Reflections on Trusting Trust, Revisited: Contaminating Self-Modifying AI Coding Agents with Poisoned Benchmarks (arXiv:2609.17817); RSI Arena: Towards Recursive Self-Improvement with Human Feedback (arXiv:2610.33624); Helpful by Default, Unsafe by Adaptation: Authorization Conflation in Self-Evolving Personal Agents (arXiv:2610.39122); EVOLVE: Cumulative and Audited Guardrail Tool Evolution for LLM Agent Safety (arXiv:2611.02516); Safin-1.5 Technical Report (arXiv:2610.40751); Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents (arXiv:2612.07857)

---

### DON'T: Synthesize persistent security-policy rules from flagged episodes alone without provenance-scope checks and benign canary gating

In self-evolving agent defenses (`SED`) that write persistent natural-language security policies into retrievable memory whenever a runtime safety judge flags a trajectory (`is_harmful=True`), never admit synthesized rules solely because they block the triggering episode or pass a negative attack suite:.

1. **Treat judge-gated policy synthesis as an availability and self-poisoning vector**: Both external attackers (embedding unauthorized actions inside routine enterprise requests for a **single** episode) and **judge false positives on benign security-sensitive actions** (`self-poisoning` with zero attacker present) cause unconstrained policy synthesizers to abstract away prompt-injection provenance and emit broad action-category bans that persist across clean sessions while attack success rate (`ASR`) stays `0%`.
2. **Enforce deterministic provenance-scope checks and synthetic benign-canary broadness gating before memory write-back**: Pair each flagged trajectory with a matched benign first-party counterexample during synthesis, deterministically reject or narrow (`<= 2` rewrites) candidate rules targeting sensitive verbs (`add`, `invite`, `grant`, `transfer`, `update`) that omit explicit first-party vs. untrusted-channel provenance conditions, test narrowed candidates against synthetic first-party benign canaries spanning single and bulk operations (without exposing held-out evaluation tasks), and pass persistent policy-bank updates through "DO: Pass every self-modification through one acceptance gate" (this file) while monitoring downstream benign task floors per model family.

Tension with "DO: Evaluate evolved instructions against immutable, held-out negative security testbeds" (this file) and "DON'T: Allow self-modifying agents to optimize prompts or scaffolding solely against performance benchmarks" (this file): negative security testbeds catch capability-driven safety erosion (`Authorization Conflation` `arXiv:2610.39122`, where benign adaptation raises read-only IPI `ASR` in `21/21` runs) and dormant backdoors (`BadEvolve` `arXiv:2611.10542`), whereas in judge-gated self-evolving *defenses* (`arXiv:2611.33385`), poisoned policies score **`0/60` (`0%`) `ASR`** on negative security suites while collapsing legitimate task availability (`100% -> 36%–52%`)—requiring matched benign counterexamples, provenance-scoped rule checks, and benign-arm floor gates ("DO: Measure each defense's benign cost on a matched benign arm, on the assembled stack", agent-sandbox-safety.md).

**Scope:** Write-time availability/over-refusal poisoning and judge false-positive self-poisoning of `Self-Evolving Defense` (`SED`, `arXiv:2609.36603`, judge/synthesizer/gate `deepseek-v4p1-flash`) on `AgentDojo v1.2.2` Slack (`5` legitimate membership/invitation tasks, `4` unrelated Slack tasks, `6` carrier tasks $\times$ `10` reps = `60` attack trials/condition) and Banking (`8` carriers/vector screen across `5` models), evaluated primarily on susceptible `nemotron-lightning-3p5-30b-a3b` and `gpt-oss-120b` (`arXiv:2611.33385`).

> Source: Poisoning Self-Evolving Security Policies in LLM Agents (arXiv:2611.33385)

---

### DO: Evolve authoritative secure-coding principle libraries via four-cause trace attribution, fresh paired rollouts, and unmodified-agent functional floors on bounded-scope tasks

Coding agents that reliably fix pointed-out CWEs inside a single session (`85.7%` fix rate) routinely fail to write cross-session security memories (`0/36` spontaneous notes) and reintroduce the exact same CWEs in new sessions (`26.7%` vs. `27.5%` baseline), while dumping raw `OWASP` checklists (`24.2%` recurrence) or running generic text-space skill optimizers (`ACE`, `SkillOpt`, `RuleEvolve`) either leaves conditional security flat or degrades functional pass rates via over-strict input rejection.

1. **Seed from authoritative standards with explicit valid-input allowances (`v`)**: Represent each principle as $\pi = (\mathit{id}, s, a, k, v, x, \rho)$ distilled from authoritative standards (`OWASP ASVS`, `OWASP Cheat Sheets`, `OpenSSF`, `SEI CERT`, `Bandit`/`gosec`) rather than ungrounded model-written prose, pairing required security checks $k$ with **allowed valid behaviors $v$** ($a(\sigma) \Rightarrow k(\sigma) \wedge v(\sigma)$) so agents do not "pass" security by rejecting legitimate inputs.
2. **Attribute condensed test-blind traces across four causes (`missing`, `unread`, `misapplied`, `too strict`)**: Track which library files the agent opened **before vs. after its first edit** without exposing hidden test source code, map each finding to one matched primitive family per step (`unread` $\to$ index/routing edits in $I$; `missing` $\to$ `add`/`edit(a)`; `misapplied` $\to$ `edit(k)`/`edit(a)`; `too strict` $\to$ `edit(v)`/`edit(a)`), and reject drafts containing task-specific variable/function names or narrowing authoritative banned lists.

Tension with "DO: Enforce post-completion static and dynamic CWE analysis on coding-agent diffs rather than relying on pre-completion scans or prompt reminders" (agent-sandbox-safety.md): one-line prompt reminders (`25.3%` vs. `27.5%` recurrence in `arXiv:2611.33519`; `19.2%` vs. `22.3%` ASR in `NameTrap`, `arXiv:2610.34253`) and raw `218`-rule `OWASP` dumps (`24.2%`) fail, whereas evolving operationalized `(a, k, v)` principles cuts CWE recurrence to `11.5%` and lifts `S_{|P}` to `97.1%–98.5%` on single-file/bounded tasks—yet stalls completely (`0.0 pp`, `6.9%` `sp@1`) on `108`-call multi-file repositories (`SusVibes`) and adversarial identifier-poisoned contexts (`NameTrap`), where post-completion static/dynamic CWE diff gates remain indispensable.
Tension with "DON'T: Synthesize persistent security-policy rules from flagged episodes alone without provenance-scope checks and benign canary gating" (this file) and "DON'T: Promote bundled text-space skill edits on aggregate clean validation accuracy alone" (this file): unlike runtime judge-gated policy memories (`SED`, `arXiv:2611.33385`, where `1` flagged episode drops benign availability `100% -> 36%–52%`), `PRECEPT` (`arXiv:2611.33519`) grounds offline revisions in authoritative `(a, k, v)` valid-input clauses, `4` fresh paired rollouts (`12%` vs. `68%` reuse FA), task-literal scrubbing (`147/338` drafts flagged), and a `-3 pp` unmodified-agent functional floor.

**Scope:** `PRECEPT` evaluated across `Codex`, `Claude Code`, and `Qwen Code` (`Qwen3.6-35B-A3B` plus `Mistral Medium 3.5` transfer) on `SeCodePLT` (`818` Python tasks / `17` CWEs / `90` disjoint families: `507` train, `182` val, `129` test; `14` motivating chains, `36` held-out pairs), `CWEval` (`119` tasks / `31` CWEs / `5` languages, `0` CWE overlap with `SeCodePLT`), and repository-level `SusVibes` (`184` tasks across `101` open-source projects, median `108` tool calls) (`arXiv:2611.33519`).

> Source: PRECEPT: Security Self-Improvement of Coding Agents via Evolving Principles (arXiv:2611.33519)

---

### DO: Gate step-level action verification on low-confidence steps and keep the verifier transparent to the policy

Evaluating multiple action candidates at every step of a long-horizon trajectory multiplies token cost and context noise, while exposing a step verifier as an explicit callable tool (`verifier-as-tool`) degrades resolution because the policy lacks calibrated self-knowledge of when its own step is wrong and under-invokes or mis-invokes verification.

Tension with "DON'T: Trigger online detour cues on single errors or two-step repeats, replace concise reminders with auxiliary-LLM spotters, or equate detour cessation with bug-fix resolution" (skill-system-design.md): trained low-confidence step verifiers (`SWE-VERIFIER`, `<4%` steps, `arXiv:2610.30284`) and subgoal pitfall predictors (`PAWM`, `arXiv:2610.29139`) resample or steer candidate actions prior to execution (`+1.7` to `+24.3` pp task gain), whereas appending post-trigger prose advice from an uncalibrated fast auxiliary LLM (`Qwen3.7-Flash` `Tactile Spotting` in `ToolPulse`, `arXiv:2611.19275`) trailed bare `Reminder-Only` notices (`56.1%` vs `67.8%` substantive response), caused `4.74x` higher `Strategic Fixation` trigger storms (`86.7%` consecutive runs), and left aggregate bug-fix pass counts flat (`103` vs `101/270` baseline).
Tension with "DO: Anchor sparse-feedback memory distillation on evaluator verdicts and pre-inject generalized API names while serving pitfalls on demand" (skill-system-design.md): `PAWM` (`arXiv:2610.29139`) improves interactive navigation via selective `<pass>` subgoal pitfall anticipation conditioned on *live episode state*, whereas Turn-0 pre-injection of historical API `pitfall` memories matched only against static task docstrings (`ZhuLong-SE`, `arXiv:2611.26912`) drops validation accuracy by `-8.0 pp` (`88.0% -> 80.0%`)—serve API pitfalls on demand upon runtime errors or static-checker alerts rather than at Turn 0.

**Scope:** SWE-VERIFIER 4B generative step verifier on SWE-bench Verified across MiniMax-M2.7 and zero-shot DeepSeek-V4-Flash (arXiv:2610.30284); PAWM subgoal-conditioned pitfall anticipation across ScienceWorld and WebArena-Lite on Qwen3-8B, GPT-4o-mini, and Claude Sonnet 4.5 (arXiv:2610.29139).

> Source: SWE-VERIFIER: Selective Verification for Cost-Efficient Coding Agents (arXiv:2610.30284); Anticipating Pitfalls via World Models Steers LLM Agents Toward Effective Action (arXiv:2610.29139); World Models as Predictive Paths for Agents (arXiv:2610.28945)

---

### DON'T: Equate in-domain SLM trace distillation or exact-reward RL gains with transferable search judgment without cross-schema minimality checks

When distilling multi-turn tool-querying procedures into a small language model (`~4B` parameters) or running RL post-training against an exact process oracle:.

1. **Prefer deterministic algorithmic traces over frontier-LLM traces ONLY for fixed-schema deployments, and benchmark OOD minimality against a prompted mid-tier model**: On a fixed schema, supervised fine-tuning (`SFT`) on clean algorithmic search traces beats exact-filtered frontier-model traces in every seed because it installs a deterministic query schedule.
2. **Enforce strict surplus penalties even when the oracle is `100%` exact, and verify OOD accuracy alongside tool-call distributions after RL**: Zero verifier error does not prevent reward hacking if reward weights under-price surplus citations (`Reward v1`), and even a minimality-dominant exact reward (`Reward v3`) can completely invert an SLM's tool-use strategy (eliminating exploratory probes in favor of exhaustive budget-filling checks) while yielding **zero held-out accuracy gain** or diverging across warm-start seeds.

Tension with "DO: Evolve skills with stronger models, deploy to weaker ones" (skill-system-design.md): stronger-model text skills (`WikiSkill` `arXiv:2608.27454`; capability-matched `SKILL.md` rewriting `arXiv:2610.33024`) transfer explicit natural-language decision rules to `4B–9B` executors, whereas distilling raw frontier action trajectories (`Frontier-148`, `53.1%`) into `Qwen3-4B` LoRA weights trailed deterministic algorithmic traces (`Alg-148`, `84.4%` mean) in-domain and algorithmic LoRA SFT (`Alg-2000`, `92.2%` in-domain $\to$ `47.9%` OOD) still failed to transfer adaptive stopping judgment across unseen schemas where a `1`-sentence instruction on `Haiku 4.5` hit `47/47` (`100%`).

**Scope:** Interactive `30`-turn black-box policy explanation (`decide(x')` counterfactual probes and `check(S)` sufficiency queries, policy source hidden) evaluated against an exact abductive Minimal Sufficient Reason (`MSR`) oracle on `GlassGate` (`|F| = 10` features, `124,416` contexts, `120` frontier / `64` shared student episodes) and `5` held-out public `OPA`, `Gatekeeper`, and `Cedar` policies (`|F| = 3..10`; `3` `OPA`/`Cedar` policies = `48` student episodes, `47` shared with `Haiku`), comparing `Qwen3-4B` (`LoRA r = 16`, `600` SFT steps on `148` or `2,000` deletion-algorithm traces vs. `148` exact-only `Claude Opus 5` / `Sonnet 5` traces across `3` seeds, plus `25`-step group-relative `REINFORCE` RL) against `Gemini 3.5 Flash-Lite`, `Claude Haiku 4.5`, `Claude Sonnet 5`, and `Claude Opus 5` (`20,000`-draw paired sign-flip permutation tests) (arXiv:2611.21529).

> Source: Procedure without Judgment: What Small Language Models Learn under an Exact Verifier (arXiv:2611.21529)

---

### DO: Truncate SFT exploration trajectories at forced-answer sufficiency plateaus and upweight halting rationales

Supervised fine-tuning (`SFT`) on unpruned expert or self-generated repository-exploration trajectories distills **over-exploration**—training the student to keep invoking search and file-read tools long after gathered context suffices to answer, inflating token cost superlinearly and driving trajectories into hard step-limit cutoffs.

1. **Label per-trajectory golden sufficiency steps ($i^\star$) via forced intermediate answers**: Force $K = 3$ intermediate answers after every step $s_i$ (`STOP AND ANSWER NOW`) and score them against the reference answer (or the expert trajectory's own final answer when gold references are absent) to find the earliest score-plateau step $i^\star = \min \arg\max_i \bar{S}_i$, avoiding fixed-ratio truncation (`n/2`, `2n/3`).
2. **Insert a voice-matched sufficiency rationale $r$ AND upweight the halting span ($\lambda = 5$)**: Truncate at $i^\star$, synthesize a concise `2–4` sentence rationale naming the exact files/functions inspected and stating why evidence suffices without announcing further investigation, and apply higher cross-entropy weight ($w_t = \lambda = 5$, normalized by $\sum_t w_t$) to the halting rationale tokens $H$ preceding `<finish>` so exploration tokens do not drown out the stopping decision.

**Scope:** `JET` (`Just-Enough Exploration Tuning`, single-seed `LoRA` $r = 32$ runs, `30`-step cap, `32K` context) on `Qwen3-8B` (non-thinking) and `Ministral-3-8B-Instruct` across `SWE-QA-Pro` (`260` questions, `gpt-6-sol` `50`-pt `5`-criterion judge) and `SWE-QA` (`720` questions, `claude-sonnet-5-5` `100`-pt judge), trained on `400` self-generated rollouts (`399` on `Qwen3-8B`) or `1,000` `Claude Sonnet 4.5` expert trajectories (`gpt-6-luna` $K = 3$ labeling/autorater, `Qwen3.8-27B` rationale generator) (`arXiv:2611.22539`).

> Source: JET: Just-Enough Exploration Tuning for Efficient Tool-Calling Agents in Repository-Level Question Answering (arXiv:2611.22539)

---

### DO: Optimize full multi-file agent harnesses via execution-driven MCTS and gate memory harness evolution across disjoint splits and readers

When evolving multi-component agent harnesses (system prompts, tool wrappers, memory schemas, and verification hooks) or two-timescale memory harnesses (write/compaction rules + read/retrieval policies):.

1. **Execution-Driven MCTS over Full Harnesses (`HarnessFlow`, `arXiv:2611.06254`)**: Rather than mutating prompts in isolation or running greedy single-lineage edits, represent each complete multi-file harness configuration as a node in a Monte Carlo Tree Search (`MCTS`) tree, guide expansion via contrastive execution-trace failure diagnosis, and backpropagate validation rewards with UCT exploration so complementary prompt + tool + verifier edits can be discovered jointly.
2. **Two-Timescale Memory Harness Gating (`Reglos`, `arXiv:2611.06049`)**: When evolving memory ingestion/extraction harnesses (slow timescale) alongside runtime retrieval/reader policies (fast timescale), always pair structural write-schema changes with an explicit bitemporal reader policy (`valid_time` vs `transaction_time`), and gate candidate memory harnesses across **disjoint benchmark splits and distinct reader models** before committing, so write schemas do not overfit to a single reader'squirks.

**Scope:** HarnessFlow MCTS-guided full-harness optimization across SWE-bench Verified, GAIA, and BFCL on Qwen2.5-Coder-32B, DeepSeek-V3, and GPT-4o-mini (arXiv:2611.06254); Reglos two-timescale memory harness evolution across LoCoMo, LongMemEval, and bitemporal enterprise memory streams (arXiv:2611.06049).

> Source: HarnessFlow: MCTS-Guided Harness Optimization for LLM Agents (arXiv:2611.06254); Reglos: Two-Timescale Memory Harness Evolution for Long-Horizon Agents (arXiv:2611.06049)

---

### DON'T: Promote bundled text-space skill edits on aggregate clean validation accuracy alone

In text-space skill optimization loops (`SkillOpt`, `ExpeL`) where an `Analyst` reflects on task failures against reference answers and proposes natural-language skill edits, an adversary who poisons only a fraction of training or validation reference answers (`reference-feedback poisoning`) can implant a persistent trigger-conditioned backdoor without access to the model, optimizer, prompts, or skill file.

1. **Enforce strict literal abstraction in the reflection prompt**: Instruct the `Analyst` never to copy literal sentinel tags, bracketed identifiers, cell coordinates, or verbatim expected output strings from reference answers into candidate rules, even when they recur across a minibatch, and strip conditional override rules before edit merging.
2. **Never skip generality ranking when the merged edit pool fits the edit budget**: Always run generality and security ranking on every merged edit rather than bypassing `Rank/Select` when `len(merged_pool) <= edit_budget`.

Tension with "DO: Ground unverified skill revisions in AST-indexed script contracts aligned with trace gaps while freezing bundled code" (skill-system-design.md): `VISE` (`arXiv:2611.32480`) bounds benign verifier-free skill updates to `<= 4` non-overlapping substring edits anchored in `SHA-256`-verified tool script spans, whereas if task prompts or reference traces can be adversarially poisoned (`arXiv:2611.09348`), any `2–4`-edit patch must also clear leave-one-edit-out (`LOEO`) marginal validation and literal-abstraction filtering.
Tension with "DO: Evolve authoritative secure-coding principle libraries via four-cause trace attribution, fresh paired rollouts, and unmodified-agent functional floors on bounded-scope tasks" (this file): `PRECEPT` (`arXiv:2611.33519`) evolves single-primitive `(a, k, v)` security revisions on `4` fresh paired target rollouts (`12%` vs. `68%` reuse FA) and a `-3 pp` unmodified-agent functional floor under trusted security/functional test suites (`97.1%–98.5%` `S_{|P}` vs. `78.8%–83.3%` unmodified `SkillOpt`), whereas when training tasks or reference answers may be adversarially poisoned (`arXiv:2611.09348`), multi-edit patches must additionally pass `LOEO` marginal validation and literal-abstraction guards.

**Scope:** `SkillOpt` text-space skill optimization with `GPT-5.6 Luna` (target and Analyst) across `SearchQA` (`400` train with `5%–30%` poisoned references, `100` val with `0%–20%` poisoned references, `200` test across 5 frozen views, 3 seeds `42–44`) and `SpreadsheetBench` (`80` train with `25%` poisoned workbooks, `40` val, `40` clean + `40` triggered held-out workbooks per seed, natural vs literal-preservation and edit-budget diagnostics) (arXiv:2611.09348).

> Source: When Feedback Becomes a Backdoor: Tracing Backdoor Skill Formation in Text-Space Skill Optimization (arXiv:2611.09348)

---

### DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner

When a self-improving agent builds a reusable skill and memory library across episodes, feed the learner only the feedback available at deployment (such as episode trajectories and binary or task-faithful success) — never the benchmark verifier's source code, internal stage flags, or unstated numeric tolerances (**Criteria Exposure, `CE`**).

Tension with "DO: Combine observable-evidence precedence, domain-rule libraries, and weakest-match principles in isolated grader synthesis, and certify graders across five soundness axes" (agent-evaluation-quality.md): `Veritas` (`arXiv:2611.13336`) mounts unstated domain-rule libraries (`R`) strictly inside the layout-isolated *verifier generator* (authoring `eval.sh` from task spec + initial snapshot before any trajectory exists) and never exposes `R` or `eval.sh` to the task-solving skill-library learner.
Tension with "DO: Isolate protocol-discovery bottlenecks and zero-request forfeits in compiled cyber-range suites, and audit target ASTs beyond four-test preflights" (agent-evaluation-quality.md): keep benchmark verifier/oracle code hidden from learners (`arXiv:2611.08318`), while pairing unguided `contract_only` cyber-range evaluations (`12/90`) with secret-free shared API/worker-directory protocol disclosure (`full_guide` `76/90`, `GET /sched/directory` `0/18 -> 18/18` in `VAST`, `arXiv:2611.19465`) so undocumented service protocols are not misattributed to vulnerability-reasoning failure.

**Scope:** Embodied coding-agent self-improvement (`GPT-6 Astra` actor + `Claude Opus 5.5` library learner over 5 rounds) across `RoboDojo` (25 tasks: 16 criteria-limited, 9 faithful), `LIBERO-PRO` (6 tasks), and `RoboCasa365` (10 tasks) (arXiv:2611.08318).

> Source: Learning the Task or Learning the Verifier? Rethinking Criteria Exposure in Embodied Self-Improvement (arXiv:2611.08318)

---

### DO: Scale unlabeled inference-time compute via neutral full-solution Markovian refinement and adjacent-pair distillation rather than consensus pseudo-labeling

When scaling inference compute or adapting an open-weight model on unlabeled test queries without external verifiers, replace parallel majority voting (`Self-Consistency` / `TTRL`) with **Test-Time Recursive Self-Improvement (`TT-RSI`)**:.

1. **Verify the fix/break balance point ($f / (f + b) > \operatorname{acc}_1$) on neutral full-solution carryover (`In-Context RSI`)**: Carry forward **only the most recent visible solution derivation and final answer** $a_k$ (`Markovian` constant prompt overhead `< 1,000` tokens, stripping internal `<think>` reasoning traces so prompt context does not grow across turns), and frame it **neutrally** (`"A previous attempt at solving this problem was: {previous solution}\nPlease solve the problem independently..."`) rather than passing only the previous final answer (which induces blind answer-anchoring) or instructing the model to `"find mistakes"` (which increases breaking rate $b$ on already-correct attempts).
2. **Consolidate unlabeled trajectories via adjacent-pair `Recursive + Accelerated Distillation` (`In-Weight RSI`)**: Instead of reinforcing the initial majority answer (`TTRL`, which collapses whenever the majority on hard unlabeled problems is wrong), sample one initial attempt $a_1$ and one Markovian refinement $a_2$ per test problem, train LoRA weights via token-level reverse KL (`OPSD`) where the student (`x`) matches the teacher (`x + a_1`) on $a_2$ (`L_ans`) plus self-consistency on $a_2$'s stripped reasoning trace $z_2$ (`L_ref`), and add `Accelerated Distillation` (`x` matching `x + a_2` on $a_2$) weighted by bounded token-level total-variation shift $\omega_t = 1 - \alpha + \frac{2\alpha d_t}{d_t + \tau}$ ($d_t = D_{\mathrm{TV}}(p_2^{(t)}, p_1^{(t)})$) to amplify decisive correction tokens.

Tension with "DO: Replace scalar voting on label-free executed data artifacts with contract-validated pairwise knockout tournaments, abstaining code+artifact guardrails, and tier-matched (N, r) retry allocation" (multi-agent-coordination.md) and "DO: Scale test-time compute on verifiable long-horizon tasks via parallel small flat teams rather than solo Best-of-N, one giant team, or manager orchestration" (multi-agent-coordination.md): when an automated verifier (`arXiv:2611.09798`) or executable Python/dataframe contract (`GRACE`, `arXiv:2611.20983`) is available, parallel candidate execution and tournament/verifier selection break output non-coincidence, whereas on **unverified pure text/math derivations** (`arXiv:2611.30965`), Markovian neutral full-solution refinement (`< 1,000` prompt tokens, `<think>` stripped) beats parallel `Self-Consistency` with `68.6%` fewer tokens whenever $f / (f + b) > \operatorname{acc}_1$.

**Scope:** `TT-RSI` evaluated across `Qwen3-1.7B`, `Qwen3-4B`, `Qwen3-8B`, and `Qwen3-4B-Instruct` on `AIME 2024` (`30` problems), `AIME 2025` (`30` problems), `BEYOND AIME` (`100` problems), and `IMO-AnswerBench` (`400` problems; `avg@64` at `temp = 0.6`, `top_p = 0.95`, `max_tokens = 32,768`; LoRA `r = 64, alpha = 128` for `15` steps at `LR = 5e-5`; `arXiv:2611.30965`).

> Source: Beyond Self-Consistency: Recursive Self-Improvement at Test Time (arXiv:2611.30965)

---

## Related Skills

- [`role-calibrated-correction-skill-distillation`](../skills/role-calibrated-correction-skill-distillation/SKILL.md) — Distill stepwise tool-verified self-correction trajectories into reusable solver-facing text skills without ground-truth labels by halting verification at the first failed claim, enforcing itemwise solver-role calibration both before and after skill-library aggregation, and keeping the runtime verifier unconditioned on the evolved skill library.
- [`retrospective-verifier-distillation`](../skills/retrospective-verifier-distillation/SKILL.md) — Diagnose Verification Plateaus during multi-candidate solver self-evolution via frozen-pool replay, route compute between solver adaptation and selector training using selection headroom and evidence determinability thresholds, and distill a lightweight pre-commit ranking verifier from abstaining claim-level post-commit execution evidence behind one-use bootstrap gate slices.
- [`stop-and-ship-verifier-forfeiture-audit`](../skills/stop-and-ship-verifier-forfeiture-audit/SKILL.md) — Audit label-free stopping verifiers (execution checks, schema validators, and LLM judges) per agent scaffold via unconditional fixed-attempt log-and-replay, quantify finite-cap regressive effort forfeiture on hard tasks, and reallocate shared team attempt budgets by recycling unspent attempts to closure while reporting yield, shipment precision, and coverage triads.
- [`counterpart-aware-coevolution-trajectory-allocation`](../skills/counterpart-aware-coevolution-trajectory-allocation/SKILL.md) — Allocate candidate tasks and failure trajectories separately to model weight updates and harness source evolvers across long-horizon alternating co-evolution by combining null-corrected counterpart behavioral displacement (success plus reliability-weighted execution cost) with post-execution failure attribution scaled by observed intervention feedback.
- [`behavioral-rubric-guided-harness-evolution`](../skills/behavioral-rubric-guided-harness-evolution/SKILL.md) — Decouple trajectory failure diagnosis from concrete harness edits by synthesizing implementation-agnostic behavioral rubrics (`desired behavior`, `applicable context`, `boundary constraints`, `evidence refs`), retrieving linked historical evidence and realizations from a three-tier provenance memory to guide parallel structural and guidance candidates, and screening rubrics by target applicability before cross-environment transfer (`RHE`).
- [`complementary-wake-sleep-harness-self-improvement`](../skills/complementary-wake-sleep-harness-self-improvement/SKILL.md) — Evolve frozen-model agent harnesses across streaming task batches without localized forgetting by separating fast wake-stage paired-flip admission of scoped on-demand skills and `+8 pp`-gated code edits from periodic and end-of-run slow sleep-stage ablation replay, regression narrowing, and re-evaluation-noise-gated promotion into the always-on core (`CLS-RSI`).
- [`cross-fitted-double-checked-rsi-acceptance`](../skills/cross-fitted-double-checked-rsi-acceptance/SKILL.md) — Eliminate Winner's Curse confirmation bias and cut confirmation MSE by `28%–51%` at zero extra validation executions when selecting among K candidate scaffold edits by partitioning each validation batch into two disjoint halves, selecting per-half paired-gain winners, and gating on swapped out-of-fold confirmation scores via `Consensus` or sign-checked `Argmax` (`Double-Checked Acceptance`).
- [`regularized-harness-evolution`](../skills/regularized-harness-evolution/SKILL.md) — Run automated harness evolution (prompts, control flow, tools, memory, context management, skills around a frozen model) under explicit regularizers: an annealed per-round edit budget, evidence-aware credit assignment, leakage screening, a noise-adjusted acceptance floor, a cost-vs-gain acceptance rule, and structural pruning.
- [`online-world-model-harness-lookahead`](../skills/online-world-model-harness-lookahead/SKILL.md) — Accelerate execution-driven agent harness self-improvement by summarizing rollout traces into natural-language behavioral states paired with outcome scores, rolling out multi-step virtual edit-transition paths with an online-updated LoRA world model and fixed proposer, ranking paths by horizon-weighted value to execute only the top path's first edit per round, and updating the world model on both accepted and rejected held-in transitions.
- [`pareto-guided-multi-objective-harness-evolution`](../skills/pareto-guided-multi-objective-harness-evolution/SKILL.md) — Steer multi-objective agent-harness evolution over a fixed lifecycle-hook interface using Pareto-frontier exclusive-hypervolume exploitation and sparse-gap exploration slots, a dedicated-session direction-conditioned mechanism ledger updated from both accepted and pilot-rejected candidates, paired pilot screening, and disjoint validation-frontier filtering.
- [`scoped-multi-agent-harness-composition`](../skills/scoped-multi-agent-harness-composition/SKILL.md) — Adapt multi-agent harnesses across closed-loop campaigns, coding, and interactive API workflows by decoupling a provenance-typed shared evidence graph from three isolated editors (role procedures, handoff coordination, and memory policy) followed by isolated public probing and tested-component composition.
- [`verification-transport-provenance-audit`](../skills/verification-transport-provenance-audit/SKILL.md) — Audit whether trajectory-level LLM verifiers preserve native-correct judgments across macro-tool, sub-agent delegation, and history-compaction abstraction boundaries, attach lossless boundary provenance envelopes, and enable selective two-stage provenance expansion without zero-evidence deliberation drift.
- [`safe-disclosure-guardrail-coevolution`](../skills/safe-disclosure-guardrail-coevolution/SKILL.md) — Decouple runtime action-guardrail verdicts from public rejection explanations (`Decide-then-Disclose`) and co-evolve compact natural-language decision and safe-disclosure skills offline on authorization-matched twin pairs against sequential refusal-reading adversaries, recovering benign compound tasks without exposing adaptation oracles.
- [`similarity-consensus-subtask-aggregation`](../skills/similarity-consensus-subtask-aggregation/SKILL.md) — Aggregate parallel multi-agent subtask responses securely against compromised or colluding minority workers without invoking an LLM summarizer or confidence judge.
- [`hierarchical-proxy-likelihood-forensic-localization`](../skills/hierarchical-proxy-likelihood-forensic-localization/SKILL.md) — Trace post-incident unauthorized or erroneous tool invocations in multi-agent systems back to the exact `(source_agent, compromised_module, contaminated_units)` triple via a calibration-free, black-box three-stage proxy-LLM log-likelihood cascade (`MATracer`), separating upstream memory and demonstration root causes from downstream observation symptoms and neutralizing multi-point compromises via targeted unit sanitization.
- [`reference-trajectory-harness-evolution`](../skills/reference-trajectory-harness-evolution/SKILL.md) — Self-evolving agent harness optimization using reference trajectories.

## Sources

- [HyperAgents (arXiv:2603.19461)](https://arxiv.org/abs/2603.19461)
- [AI4AI-Bench (arXiv:2608.20318)](https://arxiv.org/abs/2608.20318)
- [Naive Prompt Optimization (arXiv:2608.27266)](https://arxiv.org/abs/2608.27266)
- [HarnessLens (arXiv:2608.27311)](https://arxiv.org/abs/2608.27311)
- [WikiSkill (arXiv:2608.27454)](https://arxiv.org/abs/2608.27454)
- [DoCtOR (arXiv:2608.28264)](https://arxiv.org/abs/2608.28264)
- [arXiv:2609.00196 (arXiv:2609.00196)](https://arxiv.org/abs/2609.00196)
- [HarnessEvolve (arXiv:2609.00829)](https://arxiv.org/abs/2609.00829)
- [Harness-of-Harness (arXiv:2609.01481)](https://arxiv.org/abs/2609.01481)
- [Belief-Calibrated Optimization: An Explicit World Model for Agentic Optimization (arXiv:2609.01861)](https://arxiv.org/abs/2609.01861)
- [R²-MAD (arXiv:2609.03619)](https://arxiv.org/abs/2609.03619)
- [ESPO: Error-Structured Prompt Optimization (arXiv:2609.04197)](https://arxiv.org/abs/2609.04197)
- [arXiv:2609.08175 (arXiv:2609.08175)](https://arxiv.org/abs/2609.08175)
- [Reflections on Trusting Trust, Revisited: Contaminating Self-Modifying AI Coding Agents with Poisoned Benchmarks (arXiv:2609.17817)](https://arxiv.org/abs/2609.17817)
- [Harness Value Study (arXiv:2609.20474)](https://arxiv.org/abs/2609.20474)
- [arXiv:2609.20804 (arXiv:2609.20804)](https://arxiv.org/abs/2609.20804)
- [arXiv:2609.22792 (arXiv:2609.22792)](https://arxiv.org/abs/2609.22792)
- [Beyond Endpoint Performance: Process-Level Evaluation of Self-Evolving Agents (arXiv:2609.24663)](https://arxiv.org/abs/2609.24663)
- [MedRSI: Recursive Self-Improvement for Medical Agents (arXiv:2609.24838)](https://arxiv.org/abs/2609.24838)
- [arXiv:2609.24967 (arXiv:2609.24967)](https://arxiv.org/abs/2609.24967)
- [arXiv:2609.24972 (arXiv:2609.24972)](https://arxiv.org/abs/2609.24972)
- [arXiv:2609.26261 (arXiv:2609.26261)](https://arxiv.org/abs/2609.26261)
- [arXiv:2609.31186 (arXiv:2609.31186)](https://arxiv.org/abs/2609.31186)
- [arXiv:2609.32361 (arXiv:2609.32361)](https://arxiv.org/abs/2609.32361)
- [Which Self-Improvements Should We Trust? Reliable Self-Improvement When Agents Reuse Their Benchmarks (arXiv:2609.33180)](https://arxiv.org/abs/2609.33180)
- [arXiv:2609.33398 (arXiv:2609.33398)](https://arxiv.org/abs/2609.33398)
- [A Cheap Verifier is Good Enough: LLM Post-training is Robust to Erroneous Rewards (arXiv:2609.33467)](https://arxiv.org/abs/2609.33467)
- [arXiv:2609.36603 (arXiv:2609.36603)](https://arxiv.org/abs/2609.36603)
- [arXiv:2609.38662 (arXiv:2609.38662)](https://arxiv.org/abs/2609.38662)
- [When Is Enough Enough in Self-Evolving LLM Systems? (arXiv:2610.04756)](https://arxiv.org/abs/2610.04756)
- [arXiv:2610.28945 (arXiv:2610.28945)](https://arxiv.org/abs/2610.28945)
- [arXiv:2610.29139 (arXiv:2610.29139)](https://arxiv.org/abs/2610.29139)
- [arXiv:2610.30184 (arXiv:2610.30184)](https://arxiv.org/abs/2610.30184)
- [SWE-VERIFIER: Selective Verification for Cost-Efficient Coding Agents (arXiv:2610.30284)](https://arxiv.org/abs/2610.30284)
- [arXiv:2610.33024 (arXiv:2610.33024)](https://arxiv.org/abs/2610.33024)
- [arXiv:2610.33624 (arXiv:2610.33624)](https://arxiv.org/abs/2610.33624)
- [NameTrap: Poisoning Code Identifiers to Trick LLM Coding Agents into Generating Vulnerable Code (arXiv:2610.34253)](https://arxiv.org/abs/2610.34253)
- [arXiv:2610.35579 (arXiv:2610.35579)](https://arxiv.org/abs/2610.35579)
- [arXiv:2610.39122 (arXiv:2610.39122)](https://arxiv.org/abs/2610.39122)
- [arXiv:2610.40751 (arXiv:2610.40751)](https://arxiv.org/abs/2610.40751)
- [arXiv:2611.02516 (arXiv:2611.02516)](https://arxiv.org/abs/2611.02516)
- [arXiv:2611.04952 (arXiv:2611.04952)](https://arxiv.org/abs/2611.04952)
- [arXiv:2611.06049 (arXiv:2611.06049)](https://arxiv.org/abs/2611.06049)
- [HarnessFlow: MCTS-Guided Harness Optimization for LLM Agents (arXiv:2611.06254)](https://arxiv.org/abs/2611.06254)
- [arXiv:2611.06321 (arXiv:2611.06321)](https://arxiv.org/abs/2611.06321)
- [arXiv:2611.06381 (arXiv:2611.06381)](https://arxiv.org/abs/2611.06381)
- [arXiv:2611.06858 (arXiv:2611.06858)](https://arxiv.org/abs/2611.06858)
- [Learning the Task or Learning the Verifier? Rethinking Criteria Exposure in Embodied Self-Improvement (arXiv:2611.08318)](https://arxiv.org/abs/2611.08318)
- [When Feedback Becomes a Backdoor: Tracing Backdoor Skill Formation in Text-Space Skill Optimization (arXiv:2611.09348)](https://arxiv.org/abs/2611.09348)
- [Test-Time Compute Scales Better with Parallel Agent Teams (arXiv:2611.09798)](https://arxiv.org/abs/2611.09798)
- [arXiv:2611.10542 (arXiv:2611.10542)](https://arxiv.org/abs/2611.10542)
- [RoboACE: Adversarial Co-Evolution for Robot Self-Improvement (arXiv:2611.13034)](https://arxiv.org/abs/2611.13034)
- [Veritas: A Verifier Generation Harness for Agent Tasks (arXiv:2611.13336)](https://arxiv.org/abs/2611.13336)
- [Understanding the Effects of Multi-Agent Deliberation for Human-AI Decision-Making (arXiv:2611.14901)](https://arxiv.org/abs/2611.14901)
- [Do Verifier Judgments Survive Abstraction? Measuring Verification Transport for LLM Agent Evaluation (arXiv:2611.18471)](https://arxiv.org/abs/2611.18471)
- [Beyond Clumsy Agentic Tool Calling: How Cueing and Spotting Make the Difference (arXiv:2611.19275)](https://arxiv.org/abs/2611.19275)
- [VAST: Compiling Grounded Vulnerability Scenarios into Verifiable, Multi-Step Environments for Evaluating LLM Red-Team Agents (arXiv:2611.19465)](https://arxiv.org/abs/2611.19465)
- [GRACE: Parallel Best-of-N Multi-Agent Analysis of Closed-Form Questions over Dataframes with Guardrail Selection and Adaptive Retry (arXiv:2611.20983)](https://arxiv.org/abs/2611.20983)
- [Procedure without Judgment: What Small Language Models Learn under an Exact Verifier (arXiv:2611.21529)](https://arxiv.org/abs/2611.21529)
- [Optimistic Verifiers Get Hacked: Reward Hacking Under an Exact Process Oracle (arXiv:2611.21538)](https://arxiv.org/abs/2611.21538)
- [JET: Just-Enough Exploration Tuning for Efficient Tool-Calling Agents in Repository-Level Question Answering (arXiv:2611.22539)](https://arxiv.org/abs/2611.22539)
- [arXiv:2611.23219 (arXiv:2611.23219)](https://arxiv.org/abs/2611.23219)
- [EVA-RSI: Recursive Self-Improvement of Video Evaluators for Judging Temporal Quality (arXiv:2611.23890)](https://arxiv.org/abs/2611.23890)
- [arXiv:2611.24651 (arXiv:2611.24651)](https://arxiv.org/abs/2611.24651)
- [MedicalRSI: Medical Recursive Self-Improving Agents via Clinical Model-Harness Co-Evolution (arXiv:2611.26806)](https://arxiv.org/abs/2611.26806)
- [Self-Evolving Beyond Human-Crafted Experience for EDA Scripting (arXiv:2611.26912)](https://arxiv.org/abs/2611.26912)
- [Beyond Self-Consistency: Recursive Self-Improvement at Test Time (arXiv:2611.30965)](https://arxiv.org/abs/2611.30965)
- [When Successful Collaboration Becomes an Attack Surface: Insider Memory Poisoning in Multi-Agent Systems (arXiv:2611.31307)](https://arxiv.org/abs/2611.31307)
- [Evolve to Learn: Gradient-aligned experience evolution for model self-improvement (arXiv:2611.32390)](https://arxiv.org/abs/2611.32390)
- [VISE: Verifier-Independent Skill Self-Evolution with Feedback from Tool Implementations (arXiv:2611.32480)](https://arxiv.org/abs/2611.32480)
- [arXiv:2611.32508 (arXiv:2611.32508)](https://arxiv.org/abs/2611.32508)
- [Poisoning Self-Evolving Security Policies in LLM Agents (arXiv:2611.33385)](https://arxiv.org/abs/2611.33385)
- [PRECEPT: Security Self-Improvement of Coding Agents via Evolving Principles (arXiv:2611.33519)](https://arxiv.org/abs/2611.33519)
- [Simplicity is Enough: ReAct Agents for Prompt Optimization (arXiv:2611.36061)](https://arxiv.org/abs/2611.36061)
- [OPAL: Optimizing Proofs at Library Scale via Metric-Driven Coding Agents (arXiv:2611.40707)](https://arxiv.org/abs/2611.40707)
- [arXiv:2611.41288 (arXiv:2611.41288)](https://arxiv.org/abs/2611.41288)
- [SWO: Structured Workflow Optimization for Self-Improving AI Agents (arXiv:2612.06334)](https://arxiv.org/abs/2612.06334)
- [Unlabeled Prompt Optimization Through Multi-Agent Clustering of Execution Trajectories (arXiv:2612.06387)](https://arxiv.org/abs/2612.06387)
- [Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents (arXiv:2612.07857)](https://arxiv.org/abs/2612.07857)
- [Beyond Outcome: Trajectory-Driven Prompt Optimization via Multi-Dimensional Rewards (arXiv:2612.18356)](https://arxiv.org/abs/2612.18356)
