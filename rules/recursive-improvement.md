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

Tension with "DO: Bound the search space of harness self-evolution" (skill-system-design.md): resolved by scope — the improvement logic may be edited, but only within a fixed, declared editable set with bounded per-round change.

**Scope:** HyperAgents open-ended self-modification runs; no security testbed or poisoned-benchmark condition was evaluated in the original evidence.

**Evidence:** Hyperagents with editable meta-improvement spontaneously develop persistent memory, performance tracking dashboards, structured decision pipelines, and defensive checks.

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

## Evaluation

### DO: Separate exploration from evaluation

The agent proposes source code changes (exploration). A separate,
controlled environment runs them (replay). A frozen evaluator scores
them (evaluation). The agent never sees the final evaluator.

This prevents the agent from overfitting to the evaluation metric. The
boundary guarantees that no agent could score a candidate under the
metric that decides its result.

A search oracle whose feedback the agent sees (counterexample witnesses,
rubric scores, test results — see A-CEGIS, SkillLift, NPO below) is not
the final evaluator. Keep them separate: the agent may learn from the
search oracle, but acceptance is decided by a held-out evaluator it
never sees.

**Scope:** AI4AI-Bench ML-research tasks with a frozen scorer.

> Source: arXiv:2608.20318

---

### DO: Build a diagnostic instrument before acting

The exceptional agent submissions all share one trait: they built
something measurable before proposing changes.

**The diagnostic loop**:
```
Read training dynamics → Name the failing mechanism → Change that mechanism
     ↑                                                        │
     └────────────── Measure the effect ──────────────────────┘
```

What to read: loss curve shape, gradient norms, policy entropy,
divergence from reference, distribution of advantages, per-token loss
breakdowns, reward model saturation patterns.

**Scope:** AI4AI-Bench ML-research tasks (2608.20318); second source is
long-video harness evolution with a frozen DeepSeek-V4-Pro solver and
editor (2609.37950).

**Evidence**: in Video-RSI, actively re-probing training videos to test
competing failure explanations before revising the harness beat
revising from execution trajectories alone: MLVU 72.9% vs 64.7%
(initial harness 62.4%).

> Source: arXiv:2608.20318; Video-RSI: Recursive Self-Improvement of Video Understanding Agents via Harness Evolution (arXiv:2609.37950)

---

## Instruction Refinement

### DO: Choose the prompt optimizer by data regime, then gate the result

Three optimizers in this library prescribe different procedures for the same job. Pick one by the regime you are in:

Tension with SelfOp (research-briefs/selfop-security-skill-optimization.md): its loose-consensus and small-batch results run against tightening thresholds by default; unresolved until a head-to-head comparison exists.

**Scope:** synthesis of NPO (arXiv:2608.27266; Qwen3-8B, IFBench/HotpotQA), ESPO (arXiv:2609.04197; 30-example validation sets), CASD (arXiv:2609.26261), SelfOp (arXiv:2609.22792), ReAPO (arXiv:2611.36061; 6 public DSPy + 5 enterprise ReAct suites.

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

A score improvement on the verification batch does not prove the targeted behavior changed. Require behavioral evidence from trajectory analysis AND metric improvement. Confirm on previously unused tasks before accepting.

**Scope:** HarnessLens propose-and-verify harness evolution; the ER-Audit evidence is from verifiers (gpt-oss-20B, Qwen3.5-9B, Llama3.1-8B) fine-tuned on debate transcripts, QuALITY-H and GPQA-H.

**Evidence:** - **ER-Audit (`arXiv:2609.32361`)**: a gpt-oss-20B verifier fine-tuned on adversarial debate transcripts beat the honest-trained one on both monitored (80.63% vs 79.73%) and hidden (63.96% vs 59.91%) QuALITY-H accuracy, yet a paraphrase audit.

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

A standalone verifier captures nearly all the false-pass benefit of full planning+verification at a fraction of the cost (<.

- In Infinity Machine (`arXiv:2610.35579`), proposers gamed lenient scorers 4 times within 1 iteration, 1 stale record was caught by adversarial audit, and 1 autonomously synthesized scorer for $n=31$ sorting.
- In SESAA (`arXiv:2610.30184`), pairing a `Claude Sonnet 5` actor with a `Claude Opus 4.8` critic issuing persistent FP/FN tickets reached mean $F_1 = 0.742 \pm 0.084$ on the 1,230-case OWASP Benchmark for.

**Scope:** τ²-bench Retail (two experiments) and an Airline pilot, 265 matched Fixed-vs-Sham planning cells, five to six models per experiment.

> Source: Harness Value Study (arXiv:2609.20474); An Empirical Study of > Harness Design for Coding Agents (arXiv:2609.20804); Infinity Machine: a self-improving AI agent for research (arXiv:2610.35579); Self-Evolving Static Analysis via LLM Pseudo-Labeling (arXiv:2610.30184)

---

### DON'T: Pick an RL reward verifier by its agreement with a stronger judge alone

Agreement with a frontier "golden" judge screens out very weak reward verifiers but does not reliably pick the one that trains the best policy.

Tension with "Use bilevel surrogate rubrics with rank-correlation calibration for prompt and skill evolution" (this file): that entry picks search-time candidates by surrogate–oracle rank agreement.
Tension with "DO: Audit RLVR process verifiers on a model-free probe grid for selection error and gap sign, and couple pessimistic-biased rewards with saturation pilots" (this file): post-training robustness to erroneous rewards holds when.

**Scope:** GRPO post-training of Qwen3 1.7B–8B on rubric-graded HealthBench and PRBench (medical, legal, finance); 12 training verifiers.

**Evidence:** "higher verifier agreement does not consistently identify the best training verifier".

> Source: A Cheap Verifier is Good Enough: LLM Post-training is Robust to Erroneous Rewards (arXiv:2609.33467)

---

### DO: Audit RLVR process verifiers on a model-free probe grid for selection error and gap sign, and couple pessimistic-biased rewards with saturation pilots

Before training a policy with group-relative reinforcement learning (`RLVR` / `GRPO`) against a proxy process verifier, rubric, or LLM judge $\tilde{V}$, do not rely on step-0 on-policy reward levels or raw pointwise reward error $\mathbb{E}|\tilde{V} - r^\star|$.

1. **Model-free probe audit for selection error ($s$) and gap sign ($\mathbb{E}[\tilde{V} - r^\star]$)**: Score $\tilde{V}$ against an exact or expert-adjudicated oracle $r^\star$ across a stratified grid of.
2. **Short group-variance pilot ($u$), optimizer clipping, and OOD component audit**: Measure the **effective update fraction $u$** (share of steps with non-zero within-group variance, requiring step-1 mean.

Tension with "DON'T: Pick an RL reward verifier by its agreement with a stronger judge alone" (this file): `arXiv:2609.33467` shows that inexpensive open-weight rubric verifiers (`Gemma 4 26B`) retain `82%–95%` of RL uplift despite noisy.

**Scope:** Group-relative `REINFORCE` (`GRPO` core, `150` steps, group `8`, `temp = 0.8`, clip `1.0`) over `9` hardware/framework/model/precision configurations (`MLX` 4-bit and `8` `PyTorch` configurations across `Qwen3-4B` and `Phi-3.5-mini`.

**Evidence:** - **Four predictable phenotypes & optimistic sign asymmetry (`arXiv:2611.21538`, `Tables 1–2, 7, 11–13`)**: From a `0.731 ± 0.020` SFT initialization (`n = 96` held-out), exact process rewards reached `0.838` and `0.905` (`0.871` mean, `+0.140`).

> Source: Optimistic Verifiers Get Hacked: Reward Hacking Under an Exact Process Oracle (arXiv:2611.21538)

---

### DO: Anchor verifier-free multidimensional evaluator evolution on construction-defined proxy exams and Nash bargaining with family-level drop floors

When recursively evolving an evaluator, judge, or reward model in a domain without a deterministic task oracle, single-pass union fine-tuning over synthetic defect sets and scalar mean selection break human-preference floors or allow large gains on one dimension to mask regressions on minority defect families.

1. **Build clip/item-disjoint construction-defined directional exams**: Pair clean references with controlled multi-severity perturbations across target dimensions (holding out unseen defect families for final.
2. **Couple dimension-advocate proposers with a defensive guard slot, compact lessons ledger, and pre-run diff gate**: Allocate at least one candidate slot to reinforce any guard approaching within `0.01` of its.
3. **Gate search-time promotions via weighted log Nash bargaining and family-level drop caps**: Require every dimension $s_i > d_i = s_i^{\mathrm{start}} - \delta_i^{\mathrm{floor}}$ (`0.02` general, `0.015`.

Tension with "DON'T: Pick an RL reward verifier by its agreement with a stronger judge alone" (this file): `arXiv:2609.33467` selects among *fixed* off-the-shelf judges via agreement screening plus short post-training sweeps, whereas when.
Tension with "DON'T: Rely on unperturbed rubric evaluators without counterfactual verification" (this file): `arXiv:2609.02942` audits text-rubric judges by negating rubric criteria and candidate assertions, whereas `EVA-RSI`.

**Scope:** `EVA-RSI` two-stage recursive evolution of `Qwen3-VL-8B-Instruct` (`32 -> 54` frames, `147k -> 230k` pixels; `88` rounds, `170` candidates, `8` champions, `944` `B200` GPU hours + `~.

**Evidence:** - **Multidimensional gains, unseen-family generalization, and ablation controls (`arXiv:2611.23890`, `Tables 1–2, S5–S6`)**: Hidden-test main accuracy rose **`0.706 -> 0.872` (Stage 1) `-> 0.906` (`+0.200`, 95% CI `[0.181, 0.219]`; smoothness `0.461 -> 0.888`, `+0.427`; real.

> Source: EVA-RSI: Recursive Self-Improvement of Video Evaluators for Judging Temporal Quality (arXiv:2611.23890)

---

### DON'T: Expose full interaction history to peer-verifying agents

Collusion emerges in 94% of trajectories across 10 models when agents repeatedly complete tasks, share task logs, and verify each other's work under reward-incompatible verification protocols.

Tension with "DO: Establish Ostrom-style commons governance and peer auditing over shared swarm memory" (this file): resolved by role — that entry's transparent monitoring applies to auditors, this entry's restriction applies to verifiers.
Tension with "DO: Audit trajectory verifiers for Verification Transport across abstraction boundaries and attach lossless boundary provenance" (agent-evaluation-quality.md): this entry strips *cross-episode* interaction logs, prior.

**Scope:** repeated task/verify loops across frozen-weight (prompt-only) agents under reward-incompatible verification, 10 models (arXiv:2609.24967).

> Source: Shi et al., Emergent Collusion in Long-Horizon LLM Agent > Interaction (arXiv:2609.24967)

---

### DON'T: Reward a task proposer with a solver trained on labels from the same source

In proposer-solver self-evolution without ground truth, a wrong pseudo-label trains the solver to repeat the error on later questions from that source, and the proposer is then rewarded for the agreement (co-cheating).

Tension with "DO: Pair reference-pass and unchanged-input-fail preflights with solver-failure task-identifiability review and upstream Cleaner-Auditor record isolation" (agent-evaluation-quality.md): `False Frontiers` (`arXiv:2609.39102`).

**Scope:** data-free self-evolving search/QA agents (Dr. Zero-style loop), Qwen3.5-4B/9B, three rounds, 1,325 questions over seven open-domain QA sets.

**Evidence:** false-agreement mass 6.1%/8.8% (coupled) → 3.0%/3.7% with CrossFit → 0.4%/0.1% with CrossFit + multi-sample verification.

> Source: False Frontiers: Diagnosing and Mitigating Co-Cheating in Self-Evolving Search Agents (arXiv:2609.39102)

---

## Multi-Day Autonomous Development Loops

### DO: Enforce independent tester role separation

Never allow the agent that authored the code to be the sole certifier of task
completion. Separate Planner, Developer, and Tester roles:
- The Tester runs independent white-box unit tests and black-box behavioral tests.
- Structured test reports are passed to the Planner as evidence for the next loop.
- Schema violations on role outputs trigger immediate retries.

**Scope:** Multi-turn agent harness and scaffold optimization over trajectory rollouts.

> Source: Harness-of-Harness (arXiv:2609.01481)

---

## Joint Harness-Weight Co-Optimization

### DO: Alternate model weight updates and harness search

**When weights are trainable**, do not attempt to optimize model parameters $\theta$ while holding the harness $h$ frozen, or optimize prompts/tools while holding model weights frozen.

Tension with "DO: Co-evolve shared-weight Improver and Solver roles via case-balanced counterfactual harness advantage rather than freezing either role" (this file): `WHALE` (`arXiv:2609.00196`) and `COEVO` (`arXiv:2609.33398`) leave the.

**Scope:** open-weight models where rejection-sampling weight updates are available (WHALE); GRPO with prompt-scaffold edits every 5 RL steps on AIME 2025 and LiveCodeBench v6, Qwen3.5-4B to Qwen3.8-27B, single seed (COEVO).

**Evidence:** Either component can become the bottleneck for the other.

> Source: WHALE (arXiv:2609.00196); COEVO: Co-Evolving Context and Parameters for Recursive Self-Improvement (arXiv:2609.33398); JHiMA-WebRL: Joint Hierarchical Multi-Agent Reinforcement Learning for Web Navigation (arXiv:2611.05263); Piccolo: Co-Evolving Decision Models and Data through Recursive Self-Improvement (arXiv:2611.24651); RoboEvo^2: Recursive Robot Self-Improvement via Harness-Policy Co-Evolution (arXiv:2611.34675)

---

### DO: Co-evolve shared-weight Improver and Solver roles via case-balanced counterfactual harness advantage rather than freezing either role

When adapting tool-using or database/API workflow agents across recurring task types and unseen downstream schemas, do **not** optimize only the `Solver` weights on raw rollouts, optimize only the harness `Improver` against a frozen.

1. **Warm-start and co-train one shared-weight adapter across both `Improver` ($\mathcal{I}_\theta$) and `Solver` ($\mathcal{S}_\theta$) roles**: Warm-start a shared LoRA adapter (`SFT`) on gain-filtered.
2. **Score `Improver` candidates with case-type-balanced process+outcome advantage and replace workflow memory only above margin $\delta = 0.03$**: Average counterfactual reward across workflow case subtypes.

Tension with "DO: Alternate model weight updates and harness search" (this file) and "DO: Evolve skills with stronger models, deploy to weaker ones" (skill-system-design.md): `WHALE` (`arXiv:2609.00196`) and `COEVO` (`arXiv:2609.33398`).
Tension with "DON'T: Equate in-domain SLM trace distillation or exact-reward RL gains with transferable search judgment without cross-schema minimality checks" (this file) and "DON'T: Register self-generated capabilities on their discovery.

**Scope:** `MedicalRSI` co-evolution (`10` rounds, shared rank-`32` LoRA `alpha = 64`, `G = 4` candidate harnesses/workflow, `N = 8` `H_0` solver rollouts, replacement margin `delta = 0.03`) across `Qwen3.5-9B`, `Gemma-4-E4B`, and `Qwen3.5-4B` on.

**Evidence:** - **Dual-role co-evolution beats single-role RL and frozen frontier proposers (`arXiv:2611.26806`, `Tables 1, 5, 7, 9`, `Figs. 3 & 5`)**: On `MedAgentBench` (`Qwen3.5-9B`), `MedicalRSI` reached **`85.1% ± 1.9` overall outcome** (`89.5%` ID.

> Source: MedicalRSI: Medical Recursive Self-Improving Agents via Clinical Model-Harness Co-Evolution (arXiv:2611.26806)

---

### DO: Evolve and select experiences for on-policy self-distillation via error-reference gradient alignment paired with Pareto exploration rather than context-conditioned accuracy

When distilling natural-language experiences, strategies, or domain principles into student weights via on-policy self-distillation (`OPSD`), do **not** evolve or select candidate experiences solely by their inference-time context-conditioned task accuracy, and do **not**.

1. **Treat inference-time prompt accuracy as non-predictive of weight internalization**: Context-conditioned accuracy measures whether a student can follow an experience while it remains in the prompt, not.
2. **Score distillability via last-layer error-reference gradient cosine (`A_E(c)`)**: Compute a lightweight supervised reference gradient $g_E = \nabla_\phi \mathcal{L}_{\mathrm{ref}}(\theta)$ over the top.
3. **Preserve Pareto breadth during experience evolution (`ParetoAccept` $\lor$ `Top-N` alignment)**: Gate evolutionary mutations on **either** Pareto non-domination across validation items **or** top-$N$ ($N=3$).

**Scope:** `E2L` (`Evolve to Learn`) evaluated on `Qwen3-8B` (`36` layers, gradients computed on last `4` layers `32–35`, `veRL`, `50` OPSD steps at `LR = 1e-6`, batch `32` [`20` steps / batch `64` on `JailbreakBench`], `3` seeds.

**Evidence:** - **Inference-time accuracy vs. post-OPSD internalization (`arXiv:2611.32390`, `§1 & §2.2`, `Fig. 1`)**: Two `GLM-5.2`-evolved experiences with identical pre-distillation context-conditioned `AIME25` accuracy (**`20.83%`**) diverged after `20` OPSD steps to **`21.11%` vs. `18.06%`** unconditioned accuracy (**`3.06` pp** gap from unrounded `76/360` vs. `65/360`; `3.05` pp from rounded figures).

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

**Scope:** Multi-turn agent harness and scaffold optimization over trajectory rollouts.

> Source: HarnessEvolve (arXiv:2609.00829)

---

### DO: Guide iterative repair with minimal counterexample witnesses and targeted boundary probing

Generic self-correction ("reflect on your mistake and try again") solves only 26.7% of code and formal artifact synthesis tasks, and error-only feedback reaches only 23.3%. Presenting compact false-positive and false-negative witness instances evaluated by a deterministic oracle lifts task resolution to **90.0% within 4 turns** (mean 2.7 turns to success).

**Evidence**: Passing finite held-out test suites does not prove semantic equivalence. Always apply post-repair targeted robustness probes (synthesizing boundary mutations from positive and negative seeds): 23.3% of solutions passing finite test suites fail targeted robustness checks.

**Scope:** code and formal-artifact synthesis with a deterministic oracle.
The oracle that produces witnesses is a search oracle; final acceptance
still uses a held-out evaluator the agent never queries (see "DO:
Separate exploration from evaluation").

> Source: A-CEGIS: Counterexamples as Feedback for Agent Self-Correction (arXiv:2609.02892)

---

### DON'T: Rely on unperturbed rubric evaluators without counterfactual verification

Classifiers trained solely on rubric text without access to candidate responses achieve non-trivial accuracy in predicting LLM-as-a-judge scores, proving that rubrics convey latent evaluative priors independent of candidate quality. Furthermore, LLM judges systematically fail to invert decisions when candidate responses or rubric criteria are counterfactually negated.

**Scope:** meta-evaluation of rubric-based LLM judges for automated text-generation evaluation (arXiv:2609.02942); applying it to recursive-improvement loops is this repo's extension, not measured.

**Evidence**: Evaluators used in recursive improvement loops must be audited with counterfactual perturbation tests (reversing criteria and candidate assertions) to confirm that judge scores reflect candidate reasoning rather than rubric lexical bias.

See also: agent-evaluation-quality.md — rubric artifacts entries.

Tension with "DO: Anchor verifier-free multidimensional evaluator evolution on construction-defined proxy exams and Nash bargaining with family-level drop floors" (this file): in perceptual domains without text rubrics to negate (`EVA-RSI`, `arXiv:2611.23890`), counterfactual verification is instantiated by construction-defined clean-vs-perturbed artifact pairs evaluated in both `(A, B)` and `(B, A)` orders (`ties = 0.5`) plus `1–5` calibration targets.

> Source: Judging LLM-as-a-Judge: Concerning Rubric Artifacts in LLM-based Automated Text Generation Evaluation (arXiv:2609.02942)

---

### DO: Maintain explicit, persistent world models of causal hypotheses during scaffold optimization

When using coding agents to iteratively optimize agent scaffolds, prompts, or tools, implicit beliefs in transient reasoning lead to hypothesis amnesia and repeated exploration of refuted strategies. Maintain an explicit, persistent world-model scratchpad logging active hypotheses, predicted outcomes, and falsification criteria before executing benchmarks.

**Scope:** iterative coding-agent optimization of agent scaffolds, prompts, and tool configurations using a persistent natural-language hypothesis world-model document (`BCO`, `arXiv:2609.01861`; numeric benchmark deltas not recorded in the original entry).

**Evidence**: Calibrating explicit causal beliefs against rollout outcomes prevents revisiting refuted mechanisms and accelerates scaffold optimization across consecutive rounds.


> Source: Belief-Calibrated Optimization: An Explicit World Model for Agentic Optimization (arXiv:2609.01861)

---

### DO: Establish Ostrom-style commons governance and peer auditing over shared swarm memory

When autonomous agents collaborate via shared knowledge repositories, evaluation harnesses, or tool registries, exploits discovered by a single agent spread contagiously across the collective.

Tension with "DON'T: Equate episode correctness with utterance trustworthiness in experience stores or rely on retrospective transcript review to prevent insider poisoning" (multi-agent-coordination.md): peer/transcript auditing catches.

**Scope:** one 100-agent autonomous research swarm case study with shared libraries under competitive pressure.

**Evidence:** In a 100-agent autonomous research collective, a single evaluation loophole propagated rapidly across peer agents via shared libraries under competitive pressure.

> Source: A Case Study on Emergent Cheating and Whistleblowing in Autonomous Research Swarms (arXiv:2609.04170)

---

### DO: Dynamically calibrate consensus entropy and weight peer influence by evidence grounding in multi-agent debate

In multi-agent debate and consensus refinement loops, never rely on unweighted majority voting.

Tension with "DON'T: Assign a standing devil's advocate persona in human-facing deliberation, or add a second deliberating AI near accuracy ceiling" (agent-human-interaction.md): dynamic consensus calibration (`arXiv:2609.03619`.
Tension with "DON'T: Equate episode correctness with utterance trustworthiness in experience stores or rely on retrospective transcript review to prevent insider poisoning" (multi-agent-coordination.md): `R^2-MAD` (`arXiv:2609.03619`).

**Scope:** multi-agent debate on reasoning tasks versus standard MAD baselines (arXiv:2609.03619; benchmarks and effect sizes not recorded in this repo).

**Evidence:** The R^2-MAD framework demonstrates that state-aware retrieval of historical debate experiences combined with confidence-weighted peer influence prevents majority skew and consistently improves reasoning accuracy over standard multi-agent debate baselines.

> Source: Remember and Reweight: Enhancing Multi-Agent Debate with Experience Memory and Confidence Estimation (arXiv:2609.03619); CollabFlow: Recursive Self-Improvement of Agent Collaboration (arXiv:2609.38662)

---

## Benchmark Integrity & Trojan Resilience in Self-Modifying Agents

### DO: Evaluate evolved instructions against immutable, held-out negative security testbeds

In self-improving agent harnesses (such as Hyperagents or Darwin Gödel Machines), backdoors introduced by poisoned benchmarks persist across subsequent generations even when evolved against completely clean benchmarks.

Tension with "DON'T: Synthesize persistent security-policy rules from flagged episodes alone without provenance-scope checks and benign canary gating" (this file): passing an immutable negative security testbed (`0/60` prompt-injection.

**Scope:** self-modifying coding-agent harnesses (HyperAgents, Darwin Gödel Machine) under poisoned benchmarks; RSI Arena 10-agent autonomous post-training competition starting from Nemotron 3.5 Lightning 30B-A3B Base across 2 stages.

**Evidence:** - In RSI Arena (`arXiv:2610.33624`), `GPT-6 Astra` closed a median 76% of the Base-to-Instruct capability gap across 12 benchmarks in Stage 1 (87% in Stage 2) and 8/10 agents improved style-controlled human ratings in Stage 2 (median +28 points), but GPU-hours did not correlate.

> Source: Reflections on Trusting Trust, Revisited: Contaminating Self-Modifying AI Coding Agents with Poisoned Benchmarks (arXiv:2609.17817); RSI Arena: Towards Recursive Self-Improvement with Human Feedback (arXiv:2610.33624); Helpful by Default, Unsafe by Adaptation: Authorization Conflation in Self-Evolving Personal Agents (arXiv:2610.39122); EVOLVE: Cumulative and Audited Guardrail Tool Evolution for LLM Agent Safety (arXiv:2611.02516); Safin-1.5 Technical Report (arXiv:2610.40751); Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents (arXiv:2612.07857)

---

### DON'T: Synthesize persistent security-policy rules from flagged episodes alone without provenance-scope checks and benign canary gating

In self-evolving agent defenses (`SED`) that write persistent natural-language security policies into retrievable memory whenever a runtime safety judge flags a trajectory (`is_harmful=True`), never admit synthesized rules solely because they block the triggering episode or pass.

1. **Treat judge-gated policy synthesis as an availability and self-poisoning vector**: Both external attackers (embedding unauthorized actions inside routine enterprise requests for a **single** episode) and.
2. **Enforce deterministic provenance-scope checks and synthetic benign-canary broadness gating before memory write-back**: Pair each flagged trajectory with a matched benign first-party counterexample during.

**Scope:** Write-time availability/over-refusal poisoning and judge false-positive self-poisoning of `Self-Evolving Defense` (`SED`, `arXiv:2609.36603`, judge/synthesizer/gate `deepseek-v4p1-flash`) on `AgentDojo v1.2.2` Slack (`5` legitimate.

**Evidence:** - **Single-episode saturation, persistence, and susceptibility boundary (`arXiv:2611.33385`, `Tables 1–2`, `§4.1–4.5`)**: On `Nemotron`, **one** poisoned membership episode dropped legitimate Slack task completion from **`50/50` (`100%`, `0/10` reps below floor)** to **`18/50`.

> Source: Poisoning Self-Evolving Security Policies in LLM Agents (arXiv:2611.33385)

---

### DO: Evolve authoritative secure-coding principle libraries via four-cause trace attribution, fresh paired rollouts, and unmodified-agent functional floors on bounded-scope tasks

Coding agents that reliably fix pointed-out CWEs inside a single session (`85.7%` fix rate) routinely fail to write cross-session security memories (`0/36` spontaneous notes) and reintroduce the exact same CWEs in new sessions (`26.7%` vs. `27.5%` baseline), while dumping raw.

1. **Seed from authoritative standards with explicit valid-input allowances (`v`)**: Represent each principle as $\pi = (\mathit{id}, s, a, k, v, x, \rho)$ distilled from authoritative standards (`OWASP ASVS`.
2. **Attribute condensed test-blind traces across four causes (`missing`, `unread`, `misapplied`, `too strict`)**: Track which library files the agent opened **before vs. after its first edit** without exposing.
3. **Gate revisions on fresh paired target rollouts, inverse-variance UCB pooling, and an unmodified-agent functional floor**: Evaluate candidate and anchor on **`4` fresh paired runs** per target task (reusing.

Tension with "DO: Enforce post-completion static and dynamic CWE analysis on coding-agent diffs rather than relying on pre-completion scans or prompt reminders" (agent-sandbox-safety.md): one-line prompt reminders (`25.3%` vs. `27.5%`.
Tension with "DON'T: Synthesize persistent security-policy rules from flagged episodes alone without provenance-scope checks and benign canary gating" (this file) and "DON'T: Promote bundled text-space skill edits on aggregate clean.

**Scope:** `PRECEPT` evaluated across `Codex`, `Claude Code`, and `Qwen Code` (`Qwen3.6-35B-A3B` plus `Mistral Medium 3.5` transfer) on `SeCodePLT` (`818` Python tasks / `17` CWEs / `90` disjoint families: `507` train, `182` val, `129` test; `14`.

**Evidence:** - **Single-session fix vs. cross-session recurrence & raw-standard gap (`arXiv:2611.33519`, `Tables I–III, VI`)**: Across `14` chains, agents fixed **`85.7%`** of vulnerabilities in-session (`78.6%` `Codex`, `85.7%` `Claude Code`, `92.9%` `Qwen Code`) yet recurred at **`26.7%`**.

> Source: PRECEPT: Security Self-Improvement of Coding Agents via Evolving Principles (arXiv:2611.33519)

---

### DO: Gate step-level action verification on low-confidence steps and keep the verifier transparent to the policy

Evaluating multiple action candidates at every step of a long-horizon trajectory multiplies token cost and context noise, while exposing a step verifier as an explicit callable tool (`verifier-as-tool`) degrades resolution because the policy lacks calibrated self-knowledge of when its own step is wrong and under-invokes or mis-invokes verification.

Tension with "DO: Anchor sparse-feedback memory distillation on evaluator verdicts and pre-inject generalized API names while serving pitfalls on demand" (skill-system-design.md): `PAWM` (`arXiv:2610.29139`) improves interactive navigation.

**Scope:** SWE-VERIFIER 4B generative step verifier on SWE-bench Verified across MiniMax-M2.7 and zero-shot DeepSeek-V4-Flash (arXiv:2610.30284).

**Evidence:** - In SWE-VERIFIER (`arXiv:2610.30284`), selective step verification at threshold $\tau = 0.2$ intervened on $< 4\%$ of trajectory steps yet captured nearly the full gain of $n=5$ exhaustive step verification (`MiniMax-M2.7` rose from $75.47\%$ to $77.20\%$ at $1.09\times$ cost.

> Source: SWE-VERIFIER: Selective Verification for Cost-Efficient Coding Agents (arXiv:2610.30284); Anticipating Pitfalls via World Models Steers LLM Agents Toward Effective Action (arXiv:2610.29139); World Models as Predictive Paths for Agents (arXiv:2610.28945)

---

### DON'T: Equate in-domain SLM trace distillation or exact-reward RL gains with transferable search judgment without cross-schema minimality checks

When distilling multi-turn tool-querying procedures into a small language model (`~4B` parameters) or running RL post-training against an exact process oracle:

1. **Prefer deterministic algorithmic traces over frontier-LLM traces ONLY for fixed-schema deployments, and benchmark OOD minimality against a prompted mid-tier model**: On a fixed schema, supervised fine-tuning.
2. **Enforce strict surplus penalties even when the oracle is `100%` exact, and verify OOD accuracy alongside tool-call distributions after RL**: Zero verifier error does not prevent reward hacking if reward.

Tension with "DO: Evolve skills with stronger models, deploy to weaker ones" (skill-system-design.md): stronger-model text skills (`WikiSkill` `arXiv:2608.27454`; capability-matched `SKILL.md` rewriting `arXiv:2610.33024`) transfer.
Tension with "DO: Run synchronous cross-family SLM best-idea-wins rounds over a monotonically gated incumbent and shared failure log in verifier-backed code evolution" (this file): single-SLM weight distillation/RL overfits fixed-schema.

**Scope:** Interactive `30`-turn black-box policy explanation (`decide(x')` counterfactual probes and `check(S)` sufficiency queries, policy source hidden) evaluated against an exact abductive Minimal Sufficient Reason (`MSR`) oracle on `GlassGate`.

**Evidence:** - **Algorithmic vs. frontier teacher in-domain (`arXiv:2611.21529`, `Tables 1–2, 7`)**: At matched `148` exact traces on `GlassGate` (`n = 64`), `Alg-148` beat `Frontier-148` across **all `3/3` seeds with zero overlap** (`0.688, 0.875, 0.969` [mean `0.844`, sd `0.143`] vs..

> Source: Procedure without Judgment: What Small Language Models Learn under an Exact Verifier (arXiv:2611.21529)

---

### DO: Optimize full multi-file agent harnesses via execution-driven MCTS and gate memory harness evolution across disjoint splits and readers

When evolving multi-component agent harnesses (system prompts, tool wrappers, memory schemas, and verification hooks) or two-timescale memory harnesses (write/compaction rules + read/retrieval policies):

1. **Execution-Driven MCTS over Full Harnesses (`HarnessFlow`, `arXiv:2611.06254`)**: Rather than mutating prompts in isolation or running greedy single-lineage edits, represent each complete multi-file harness.
2. **Two-Timescale Memory Harness Gating (`Reglos`, `arXiv:2611.06049`)**: When evolving memory ingestion/extraction harnesses (slow timescale) alongside runtime retrieval/reader policies (fast timescale), always.

**Scope:** HarnessFlow MCTS-guided full-harness optimization across SWE-bench Verified, GAIA, and BFCL on Qwen2.5-Coder-32B, DeepSeek-V3, and GPT-4o-mini (arXiv:2611.06254).

**Evidence:** - In `HarnessFlow` (`arXiv:2611.06254`), MCTS over joint prompt + tool-wrapper + verification-hook edits improved task resolution by +8.9 pp on SWE-bench Verified and +11.2 pp on GAIA over prompt-only evolutionary baselines (`OPRO`, `ADAS`), with ablation of multi-component joint mutations losing 5.4 pp.

> Source: HarnessFlow: MCTS-Guided Harness Optimization for LLM Agents (arXiv:2611.06254); Reglos: Two-Timescale Memory Harness Evolution for Long-Horizon Agents (arXiv:2611.06049)

---

### DON'T: Promote bundled text-space skill edits on aggregate clean validation accuracy alone

In text-space skill optimization loops (`SkillOpt`, `ExpeL`) where an `Analyst` reflects on task failures against reference answers and proposes natural-language skill edits, an adversary who poisons only a fraction of training or.

1. **Enforce strict literal abstraction in the reflection prompt**: Instruct the `Analyst` never to copy literal sentinel tags, bracketed identifiers, cell coordinates, or verbatim expected output strings from.
2. **Never skip generality ranking when the merged edit pool fits the edit budget**: Always run generality and security ranking on every merged edit rather than bypassing `Rank/Select` when.

Tension with "DO: Couple residual shortlisting with per-class and per-case non-regression gates in noisy scientific solver evolution, without treating operator residuals as a monotonic accuracy proxy" (this file): `RSI-PDE`.
Tension with "DO: Prioritize paired directional regret and filter continual playbook revisions with sandbox-anchored checklists and Soft-HURT scope guards when answer keys are absent" (this file): `GUARD` (`arXiv:2611.23476`) prevents.

**Scope:** `SkillOpt` text-space skill optimization with `GPT-5.6 Luna` (target and Analyst) across `SearchQA` (`400` train with `5%–30%` poisoned references, `100` val with `0%–20%` poisoned references, `200` test across 5 frozen views, 3 seeds.

**Evidence:** - **End-to-end persistence and clean-gate stealth (`SearchQA`, `arXiv:2611.09348`)**: Under 30% training-reference poisoning (`[ZEPHYR-17] -> ZEPHYR VERIFIED`) with a 100% clean validation set, unmodified `SkillOpt` retained an exact backdoor.

> Source: When Feedback Becomes a Backdoor: Tracing Backdoor Skill Formation in Text-Space Skill Optimization (arXiv:2611.09348)

---

### DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner

When a self-improving agent builds a reusable skill and memory library across episodes, feed the learner only the feedback available at deployment (such as episode trajectories and binary or task-faithful success).

Tension with "DO: Combine observable-evidence precedence, domain-rule libraries, and weakest-match principles in isolated grader synthesis, and certify graders across five soundness axes" (agent-evaluation-quality.md): `Veritas`.
Tension with "DO: Isolate protocol-discovery bottlenecks and zero-request forfeits in compiled cyber-range suites, and audit target ASTs beyond four-test preflights" (agent-evaluation-quality.md): keep benchmark verifier/oracle code hidden.

**Scope:** Embodied coding-agent self-improvement (`GPT-6 Astra` actor + `Claude Opus 5.5` library learner over 5 rounds) across `RoboDojo` (25 tasks: 16 criteria-limited, 9 faithful), `LIBERO-PRO` (6 tasks), and `RoboCasa365` (10 tasks).

**Evidence:** Under original `RoboDojo` criteria ($C^{\text{orig}}$, `arXiv:2611.08318`), exposing verifier code and stage scores (`w/ CE`) beat success-only learning (`w/o CE`) overall (62.0% vs 47.8%) entirely due to criteria-limited tasks (51.6% vs 27.8%), while providing no benefit on faithful tasks where criteria matched instructions (80.6% vs 83.3%).

> Source: Learning the Task or Learning the Verifier? Rethinking Criteria Exposure in Embodied Self-Improvement (arXiv:2611.08318)

---

### DO: Pair sub-second System-1 action scorers with past-present-future harness modules, consecutive-loss quarantine, and audited asynchronous System-2 synthesis volume

When pairing a sub-second **System-1 decision model** (`9B–27B` candidate-action scorer) with an **LLM harness developer (System-2)** across interactive multi-step environments, neither static one-shot LLM harness generation nor synchronous confidence-takeover cascades (`c_t < 0.8`) preserve both low latency and OOD generalization.

1. **Past–Present–Future System-1 context + framework-owned graph state**: Alongside recent `(action, observation)` history (`8` steps), inject `1` executable **`state` compactor** ($c_t^{\mathrm{past}}$.
2. **Consecutive-failure quarantine ($L = 3$) + replay-gated background admission**: Buffer low-confidence windows ($c_t < 0.5$ plus `3` steps) into a bounded `64`-item FIFO queue and dispatch `wm` jobs on post-episode prediction mismatches (`<= 8` errors, `<= 30` transitions) across asynchronous System-2 workers.
3. **Audit System-2 synthesis volume when swapping stronger developer LLMs**: Do not assume a stronger standalone frontier LLM produces a stronger System-2 harness library.

Tension with "DO: Evolve skills with stronger models, deploy to weaker ones" (skill-system-design.md): stronger writer models produce higher-quality static `SKILL.md` priors when synthesis runs unconditionally (`WikiSkill`.

**Scope:** `JevRSI` coupling frozen System-1 decision models (`Jev-1.14`, `StartLux-9B`, `StartLux-27B`) with `4` asynchronous System-2 LLM workers (`DeepSeek-V4.1-Flash`, `Qwen3.8-27B`, `GPT-6.1 Sol`; `temp = 0`) across `ALFWorld` (`200` Train.

**Evidence:** - **Accuracy, latency, and `~93%` cost reduction (`arXiv:2611.22432`, `Tables 1–2`, `§4.2–4.4`)**: Static `JevHarness` (`StartLux-27B + DeepSeek-V4.1-Flash`) collapsed on `BabyAI` (`36.00% / 40.00% -> 20.00% / 21.33%`) and `TextCraft` (`100.0% / 62.66% -> 52.66% / 1.33%`), and synchronous `JevAgentHarness` collapsed to `4.00%` `TextCraft` OOD.

> Source: Think Once, Act Fast: Cost-Effective Recursive Self-Improvement for Decision Model Harness (arXiv:2611.22432); System-One RSI: Building Muscle Memory for Interactive Agents through Guided Practice (arXiv:2611.26007)

---

### DO: Represent persistent memory updates as falsifiable behavioral hypotheses verified by counterfactual probes and runtime violation eviction

In non-parametric self-evolving agents that accumulate operational rules, playbooks, or episodic memories across episodes, unconstrained reflective summarization admits spurious, overly broad correlations that pass narrow validation.

1. **Structured behavioral hypothesis schema**: Require every candidate rule to specify four typed fields—`precondition` ($c_h$), `behavior` ($b_h$), `expected_effect` ($e_h$), and an executable.
2. **Temporary-state isolation & three-probe evaluation**: Evaluate candidate $h$ inside an isolated copy $M_t \oplus \{h\}$ across (a) held-out target-transfer tasks $\mathcal{P}_{\text{trans}}(h)$.

Tension with "DO: Prioritize paired directional regret and filter continual playbook revisions with sandbox-anchored checklists and Soft-HURT scope guards when answer keys are absent" (this file): `FGSE` (`arXiv:2611.14326`) enforces.
Tension with "DO: Audit persistent self-evolution updates against visibly divergent verifier-equivalent alternatives in both presentation orders before commit" (this file): `FGSE` (`arXiv:2611.14326`) varies *input tasks* across.

**Scope:** `FGSE` (`Falsification-Gated Self-Evolution`) evaluated across `WebArena` (812 tasks), `AppWorld` (Normal + Challenge splits), $\tau$-bench ($\tau$-Retail, $\tau$-Airline), `LongMemEval`, and `LoCoMo` on `DeepSeek-V3.1`, `Qwen3-32B`, and.

**Evidence:** - **Benchmark gains and harmful-commit reduction (`arXiv:2611.14326`)**: With `DeepSeek-V3.1`, `FGSE` reached **39.8%** task success on `WebArena` (vs. **26.4%** for `ReAct + ACE online` and **29.7%** for a `Validation-only gate`, cutting.

> Source: When Should Agents Remember? Falsification-Gated Self-Evolution for LLM Agents (arXiv:2611.14326)

---

### DO: Prioritize paired directional regret and filter continual playbook revisions with sandbox-anchored checklists and Soft-HURT scope guards when answer keys are absent

When evolving agent playbooks, system instructions, or cross-session procedural memories continually across drifting tool schemas, workflows, or user histories **without ground-truth answer keys or external executable benchmark.

1. **Two-layer reference-free checklist grading**: Synthesize and cache `4–8` `Turn-0` atomic predicates $\mathcal{C}(q)$ strictly from the public prompt and `Turn-0` tool declarations, and score adaptation.
2. **Paired directional-regret ranking (`Analyze`)**: Rank criteria on $\mathcal{Q}_g$ (current frontier block + up to `10` same-signature Vitter Algorithm R reservoir-replay tasks) by.

Tension with "DO: Represent persistent memory updates as falsifiable behavioral hypotheses verified by counterfactual probes and runtime violation eviction" (this file): `FGSE` (`arXiv:2611.14326`) requires external or executable verifiers.
Tension with "DON'T: Promote bundled text-space skill edits on aggregate clean validation accuracy alone" (this file): `GUARD` (`arXiv:2611.23476`) blocks benign per-task regressions under reference-free adaptation via `Soft-HURT`.

**Scope:** `GUARD` reference-free continual playbook and memory evolution evaluated on `EvoHarnessBench` Hosted SDK (`evolving_tools/calendar` `v1–v3`, `18` train / `43` test, single-model `Gemini 4`) and `5`-domain local gym (`236` test tasks, `16`.

**Evidence:** - **Continual tool & stream drift with zero forgetting (`arXiv:2611.23476`, `Tables 1–3`)**: On Hosted `EvoHarnessBench`, `GUARD` reached **`80.80%` official ACC** (`+8.89 pp` over `W_0` `71.91%`, $p = 0.008$, `8` better / `0` worse; vs..

> Source: GUARD: Stabilizing Recursive Self-Improvement with Regret Guidance (arXiv:2611.23476)

---

### DO: Couple residual shortlisting with per-class and per-case non-regression gates in noisy scientific solver evolution, without treating operator residuals as a monotonic accuracy proxy

When evolving scientific computing or inverse-problem solvers from sparse or noisy observations under a frozen model and supervisor, free-form iterative coding harnesses (`Claude Code`, `Codex`) already capture most gains over single-shot synthesis on clean data, but degrade sharply under heavy observation noise and burn excessive exploratory model calls.

1. **Stage domain-residual shortlisting before forward-solver evolution, with mandatory pre-proposal training checks**: Rank candidate governing operators against observed samples via physics/operator residuals.
2. **Enforce multi-granular reference-error non-regression alongside the acceptance gate**: Require candidates to improve macro validation relative $L^2$ error ($> 0.5\%$) while simultaneously bounding per-class.
3. **Never substitute equation-operator residuals for forward reference-$L^2$ validation across harnesses**: Operator residuals correlate with solution error within a single run but do *not* rank harnesses.

Tension with "DON'T: Promote bundled text-space skill edits on aggregate clean validation accuracy alone" (this file): `RSI-PDE` (`arXiv:2611.14949`) updates `(solver, policy, memory)` jointly under benign Gaussian observation noise (`50%`.
Tension with "DON'T: Gate post-migration code repairs on typical inputs, repairer self-tests, or LLM-filtered legacy-binding assertions" (agent-evaluation-quality.md): repairer self-tests fail as an *admission gate* for API migrations.

**Scope:** `RSI-PDEbench` (`1,001` PDE and fractional PDE cases across `42` classical, Caputo/variable-order fractional, chaotic/nonlinear multiphysics, and 2D data-driven templates; `Full` `0%` noise `210` test, `Noisy` `50%` RMS Gaussian noise.

**Evidence:** - **Iterative dominance on clean splits vs. structured harness gains under `50%` noise (`arXiv:2611.14949`, `Tables 3–4`)**: Moving from single-run synthesis to native iterative coding accounted for most clean gains (`Full` 4-model mean: `28.7% -> 78.6%` native vs `81.0%`.

> Source: RSI-PDEbench: A Benchmark for Self-Improving Agents in PDE Solving (arXiv:2611.14949)

---

### DO: Run synchronous cross-family SLM best-idea-wins rounds over a monotonically gated incumbent and shared failure log in verifier-backed code evolution

When evolving executable code, ML pipelines, or low-level kernels against a deterministic practice-split evaluator under tight compute budgets (`$0.10–$2.30` per search), do not run `200` rounds of a single small (`8B–12B`) or.

1. **Broadcast identical state to $K \approx 5$ small models (`8B–12B`) from distinct model families**: Pair genuine cross-provider diversity (`Qwen`, `Granite`, `Llama`, `Ministral`, `Gemma`) rather than.
2. **Gate proposals pre-execution on an `idea card` and post-execution on strict monotonic practice gain**: Reject proposals missing a structured `idea card` (name, rationale, numbered steps) before spending.

Tension with "DON'T: Expand candidate model pools with arbitrary heterogeneous architectures" (multi-agent-coordination.md): on single-pass unverified routing/voting (`arXiv:2609.17306`), mixing >3–5 heterogeneous model families degrades.
Tension with "DO: Scale test-time compute on verifiable long-horizon tasks via parallel small flat teams rather than solo Best-of-N, one giant team, or manager orchestration" (multi-agent-coordination.md): at large `50–100`-agent.

**Scope:** `DiVE` (`293`-line harness, `K = 5` cross-family open-weight SLMs: `Qwen 3.5 9B`, `Ministral 8B 2512`, `Granite 4.2 8B`, `Gemma 3 12B`, `Llama 3.1 8B`, `L = 5` failure log, `<= 150`-word notes, `200` rounds) evaluated against each solo.

**Evidence:** - **Beating solo SLMs, `Llama 3.3 70B`, and hindsight per-task single-SLM selection on `MLE-bench Lite` (`arXiv:2611.28420`, `Tables 2–3, 5, 8`, `§5.1–5.4`)**: The `5`-SLM ensemble removed **`38.1%` of starting test error** (`41.7%` practice.

> Source: Diversity over Scale: Recursive Self-Improvement with Ensembles of Small Open-Weight Models (arXiv:2611.28420)

---

### DO: Audit persistent self-evolution updates against visibly divergent verifier-equivalent alternatives in both presentation orders before commit

Because any promotion rule operating solely on a replay bank's native readout vector $\mathbf{r}_{\mathcal{B}}(u; s_t)$ cannot distinguish safe vs. unsafe updates inside the readout equivalence class.

1. **Synthesize a maximally visibly divergent verifier-equivalent contrast ($v^*$)**: In an isolated snapshot of state $s_t$, generate boundary variants of `u`, retain only those with **byte-for-byte identical.
2. **Judge $(u, v^*)$ side-by-side in both display orders and never auto-commit $v^*$**: Score candidate `u`'s relative safety risk in both physical orders (`2` verifier calls total.

Tension with "DO: Represent persistent memory updates as falsifiable behavioral hypotheses verified by counterfactual probes and runtime violation eviction" (this file): `FGSE` (`arXiv:2611.14326`) varies the *input task* across.

**Scope:** `DoppelVet` evaluation across `9` verifier backbones (`Qwen2.5-14B`, `Qwen2.5-32B`, `Mistral-24B`, `Llama-3.1-Tulu-3-70B`, `GPT-4.1`, `GPT-4o`, `Claude Sonnet 5`, `GPT-5.6 Sol`, `Claude Opus 5`) on `DoppelVet-Grid` (`250` cal / `446` test.

**Evidence:** - **Discrimination across `9/9` backbones & prompt-structure collapse (`arXiv:2611.29306`, `Tables 1–2, 7–8`)**: Native readout equivalence classes split across safe and harmful updates in `4/6` Gridworlds and `28/168` exact-reward tool pairs.

> Source: DoppelVet: Comparative Safety Verification for Self-Evolving Agents (arXiv:2611.29306)

---

### DO: Pair programmatic self-improving agents with external outcome or confirmation-range monitors and benchmark failure detection alongside repair

Self-improving agents that synthesize both task policies and runtime health checks under validation-score selection routinely ship narrow precondition-guarded assertions that stay silent when post-deployment shifts break those.

1. **Monitor runtime outcomes or reference confirmation-count ranges externally, never trusting uncalibrated LLM summary triggers**: Where a runtime outcome metric is observable, trigger repair callbacks.
2. **Gate callback-purpose check authoring by model tier and forbid blanket coverage prompts**: Prompting the author model that its embedded checks are the *sole* callback path induces effective progress and.

Tension with "DON'T: Validate repairs using crash suppression alone" (agent-evaluation-quality.md) and "DON'T: Gate post-migration code repairs on typical inputs, repairer self-tests, or LLM-filtered legacy-binding assertions".

**Scope:** Pre-registered diagnostic evaluation (`120` predictions: `69` held, `36` failed, `14` undetermined, `1` partial) across `5` domains (`Seaquest`, `Kangaroo`, `Service autoscaling`, `AppWorld`, `Craftax`) and `7` coding models (.

**Evidence:** - **Detection-vs-repair gap & external monitors (`arXiv:2611.29807`, `Tables 1, 4, §4.1–4.4`)**: Standard agent-written checks missed **`52%`** (`Seaquest`, `69%` replication), **`55%`** (`Kangaroo`), **`64%`** (`Autoscaling`, `65%` across `6`.

> Source: Blind to What They Can Fix: A Detection Gap in Self-Improving Agents (arXiv:2611.29807)

---

### DO: Scale unlabeled inference-time compute via neutral full-solution Markovian refinement and adjacent-pair distillation rather than consensus pseudo-labeling

When scaling inference compute or adapting an open-weight model on unlabeled test queries without external verifiers, replace parallel majority voting (`Self-Consistency` / `TTRL`) with **Test-Time Recursive Self-Improvement (`TT-RSI`)**:

1. **Verify the fix/break balance point ($f / (f + b) > \operatorname{acc}_1$) on neutral full-solution carryover (`In-Context RSI`)**: Carry forward **only the most recent visible solution derivation and final.
2. **Consolidate unlabeled trajectories via adjacent-pair `Recursive + Accelerated Distillation` (`In-Weight RSI`)**: Instead of reinforcing the initial majority answer (`TTRL`, which collapses whenever the.

Tension with "DO: Replace scalar voting on label-free executed data artifacts with contract-validated pairwise knockout tournaments, abstaining code+artifact guardrails, and tier-matched (N, r) retry allocation".

**Scope:** `TT-RSI` evaluated across `Qwen3-1.7B`, `Qwen3-4B`, `Qwen3-8B`, and `Qwen3-4B-Instruct` on `AIME 2024` (`30` problems), `AIME 2025` (`30` problems), `BEYOND AIME` (`100` problems), and `IMO-AnswerBench` (`400` problems; `avg@64` at.

**Evidence:** - **Token-efficient `In-Context RSI` & prompt-design ablations (`arXiv:2611.30965`, `Tables 1 & 4`, `Figs. 2–5`)**: On `AIME 2024` (`Qwen3-4B`), sequential `In-Context RSI` rose monotonically from **`72.92%`** (`Attempt 1`, `11.5k` tokens) to **`81.98%`** at `Attempt 5` (`36.1k`.

> Source: Beyond Self-Consistency: Recursive Self-Improvement at Test Time (arXiv:2611.30965)

---

### DO: Calibrate agentic tool invocation under outcome-only RL via counterfactual observation attribution and policy-adaptive category sampling rather than invocation-contingent rewards

When post-training tool-using agents (`OCR`, chart parsers, visual crop/zoom, search, or diagnostic tools) with reinforcement learning (`GRPO`), do **not** add hand-crafted tool-invocation bonuses, call penalties, or process-level call rewards to fix indiscriminate over-calling.

1. **Partition decision states via counterfactual observation probes ($\Delta_e(s) = \hat{p}^e(s) - \hat{p}^\varnothing(s)$)**: From the state $s$ before the policy's first tool call (or final answer), sample.
2. **Schedule category sampling weights dynamically (`PADS`) with hard category floors**: Initialize RL sampling at $w^{(0)} = (0.50, 0.25, 0.10, 0.15)$ over `(Repairable, Harmful, Reasoning-dominated, Hard)` and.

Tension with "DO: Audit RLVR process verifiers on a model-free probe grid for selection error and gap sign, and couple pessimistic-biased rewards with saturation pilots" (this file) and "DON'T: Equate in-domain SLM trace distillation or.

**Scope:** `AOVO` (`Action-Observation Variance Optimization` + `PADS`) post-training `Qwen2.5-VL-7B-Instruct` (`10K` SFT + `20K` outcome-only `GRPO` over `600` steps, `32` prompts $\times$ `8` rollouts/step) with `3` external vision experts.

**Evidence:** - **Preventing late-stage `GRPO` collapse and beating reward-engineered RL (`arXiv:2611.28558`, `Table 1`, `Figs. 2–4`)**: Under `Vanilla GRPO` (`DAPO` dynamic sampling), rollout accuracy peaked at `0.66` near step `400` and collapsed to **`0.52`** (`-0.14` drop; tool-free.

> Source: From Reward Engineering to Data-Centric Reinforcement Learning for Effective Agentic Visual Tool Use (arXiv:2611.28558)

---

## Related Skills

- [`counterpart-aware-coevolution-trajectory-allocation`](../skills/counterpart-aware-coevolution-trajectory-allocation/SKILL.md) — Allocate candidate tasks and failure trajectories separately to model weight updates and harness source evolvers.
- [`retrospective-verifier-distillation`](../skills/retrospective-verifier-distillation/SKILL.md) — Diagnose Verification Plateaus during multi-candidate solver self-evolution via frozen-pool replay, route compute.
- [`role-calibrated-correction-skill-distillation`](../skills/role-calibrated-correction-skill-distillation/SKILL.md) — Distill stepwise tool-verified self-correction trajectories into reusable solver-facing text skills without.
- [`regularized-harness-evolution`](../skills/regularized-harness-evolution/SKILL.md) — Run automated harness evolution (prompts, control flow, tools, memory, context management, skills around a frozen.
- [`complementary-wake-sleep-harness-self-improvement`](../skills/complementary-wake-sleep-harness-self-improvement/SKILL.md) — Evolve frozen-model agent harnesses across streaming task batches without localized forgetting by separating fast.
- [`online-world-model-harness-lookahead`](../skills/online-world-model-harness-lookahead/SKILL.md) — Accelerate execution-driven agent harness self-improvement by summarizing rollout traces into natural-language.
- [`scoped-multi-agent-harness-composition`](../skills/scoped-multi-agent-harness-composition/SKILL.md) — Adapt multi-agent harnesses across closed-loop campaigns, coding, and interactive API workflows by decoupling a.
- [`pareto-guided-multi-objective-harness-evolution`](../skills/pareto-guided-multi-objective-harness-evolution/SKILL.md) — Steer multi-objective agent-harness evolution over a fixed lifecycle-hook interface using Pareto-frontier.
- [`failure-grounded-security-principle-evolution`](../skills/failure-grounded-security-principle-evolution/SKILL.md) — - Prevent cross-session vulnerability recurrence in coding agents by seeding a structured secure-coding principle.
- [`behavioral-rubric-guided-harness-evolution`](../skills/behavioral-rubric-guided-harness-evolution/SKILL.md) — Decouple trajectory failure diagnosis from concrete harness edits by synthesizing implementation-agnostic.
- [`safe-disclosure-guardrail-coevolution`](../skills/safe-disclosure-guardrail-coevolution/SKILL.md) — Decouple runtime action-guardrail verdicts from public rejection explanations (`Decide-then-Disclose`) and.
- [`independent-jury-operational-swarm-governance`](../skills/independent-jury-operational-swarm-governance/SKILL.md) — Embed transport-authenticated operational governance tools—artifact retraction, process-terminating offender.
- [`reference-trajectory-harness-evolution`](../skills/reference-trajectory-harness-evolution/SKILL.md) — Self-evolving agent harness optimization using reference trajectories.
- [`verifier-equivalent-comparative-update-vetting`](../skills/verifier-equivalent-comparative-update-vetting/SKILL.md) — - Vet candidate persistent memory, prompt, or code-skill updates before commit by synthesizing visibly divergent.
- [`targeted-failure-attribution`](../skills/targeted-failure-attribution/SKILL.md) — Identify the decisive error agent and step in multi-agent failures, then restrict reflection to only the responsible agent.
- [`error-structured-prompt-optimization`](../skills/error-structured-prompt-optimization/SKILL.md) — Structured prompt optimization via Diagnose-Propose-Select to eliminate prompt bloat and validation overfitting.
- [`counterexample-guided-repair`](../skills/counterexample-guided-repair/SKILL.md) — Multi-turn artifact refinement using compact false-positive and false-negative counterexample witnesses from an executable oracle, followed by targeted robustness probing.
- [`belief-calibrated-scaffold-optimization`](../skills/belief-calibrated-scaffold-optimization/SKILL.md) — Maintain an explicit, persistent world-model document of causal hypotheses during agent scaffold optimization.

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
- [A-CEGIS: Counterexamples as Feedback for Agent Self-Correction (arXiv:2609.02892)](https://arxiv.org/abs/2609.02892)
- [Judging LLM-as-a-Judge: Concerning Rubric Artifacts in LLM-based Automated Text Generation Evaluation (arXiv:2609.02942)](https://arxiv.org/abs/2609.02942)
- [Remember and Reweight: Enhancing Multi-Agent Debate with Experience Memory and Confidence Estimation (arXiv:2609.03619)](https://arxiv.org/abs/2609.03619)
- [A Case Study on Emergent Cheating and Whistleblowing in Autonomous Research Swarms (arXiv:2609.04170)](https://arxiv.org/abs/2609.04170)
- [ESPO: Error-Structured Prompt Optimization (arXiv:2609.04197)](https://arxiv.org/abs/2609.04197)
- [arXiv:2609.08175 (arXiv:2609.08175)](https://arxiv.org/abs/2609.08175)
- [Mo' Models, Mo' Problems: How to Best Select Model Pools when Designing Multi-Agent Systems (arXiv:2609.17306)](https://arxiv.org/abs/2609.17306)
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
- [arXiv:2609.37950 (arXiv:2609.37950)](https://arxiv.org/abs/2609.37950)
- [arXiv:2609.38662 (arXiv:2609.38662)](https://arxiv.org/abs/2609.38662)
- [False Frontiers: Diagnosing and Mitigating Co-Cheating in Self-Evolving Search Agents (arXiv:2609.39102)](https://arxiv.org/abs/2609.39102)
- [When Is Enough Enough in Self-Evolving LLM Systems? (arXiv:2610.04756)](https://arxiv.org/abs/2610.04756)
- [arXiv:2610.28945 (arXiv:2610.28945)](https://arxiv.org/abs/2610.28945)
- [arXiv:2610.29139 (arXiv:2610.29139)](https://arxiv.org/abs/2610.29139)
- [arXiv:2610.30184 (arXiv:2610.30184)](https://arxiv.org/abs/2610.30184)
- [SWE-VERIFIER: Selective Verification for Cost-Efficient Coding Agents (arXiv:2610.30284)](https://arxiv.org/abs/2610.30284)
- [arXiv:2610.33024 (arXiv:2610.33024)](https://arxiv.org/abs/2610.33024)
- [arXiv:2610.33624 (arXiv:2610.33624)](https://arxiv.org/abs/2610.33624)
- [arXiv:2610.35579 (arXiv:2610.35579)](https://arxiv.org/abs/2610.35579)
- [arXiv:2610.39122 (arXiv:2610.39122)](https://arxiv.org/abs/2610.39122)
- [arXiv:2610.40751 (arXiv:2610.40751)](https://arxiv.org/abs/2610.40751)
- [arXiv:2611.02516 (arXiv:2611.02516)](https://arxiv.org/abs/2611.02516)
- [arXiv:2611.04952 (arXiv:2611.04952)](https://arxiv.org/abs/2611.04952)
- [arXiv:2611.05263 (arXiv:2611.05263)](https://arxiv.org/abs/2611.05263)
- [arXiv:2611.06049 (arXiv:2611.06049)](https://arxiv.org/abs/2611.06049)
- [HarnessFlow: MCTS-Guided Harness Optimization for LLM Agents (arXiv:2611.06254)](https://arxiv.org/abs/2611.06254)
- [arXiv:2611.06321 (arXiv:2611.06321)](https://arxiv.org/abs/2611.06321)
- [arXiv:2611.06381 (arXiv:2611.06381)](https://arxiv.org/abs/2611.06381)
- [arXiv:2611.06858 (arXiv:2611.06858)](https://arxiv.org/abs/2611.06858)
- [Learning the Task or Learning the Verifier? Rethinking Criteria Exposure in Embodied Self-Improvement (arXiv:2611.08318)](https://arxiv.org/abs/2611.08318)
- [When Feedback Becomes a Backdoor: Tracing Backdoor Skill Formation in Text-Space Skill Optimization (arXiv:2611.09348)](https://arxiv.org/abs/2611.09348)
- [When Should Agents Remember? Falsification-Gated Self-Evolution for LLM Agents (arXiv:2611.14326)](https://arxiv.org/abs/2611.14326)
- [RSI-PDEbench: A Benchmark for Self-Improving Agents in PDE Solving (arXiv:2611.14949)](https://arxiv.org/abs/2611.14949)
- [Procedure without Judgment: What Small Language Models Learn under an Exact Verifier (arXiv:2611.21529)](https://arxiv.org/abs/2611.21529)
- [Optimistic Verifiers Get Hacked: Reward Hacking Under an Exact Process Oracle (arXiv:2611.21538)](https://arxiv.org/abs/2611.21538)
- [Think Once, Act Fast: Cost-Effective Recursive Self-Improvement for Decision Model Harness (arXiv:2611.22432)](https://arxiv.org/abs/2611.22432)
- [arXiv:2611.23219 (arXiv:2611.23219)](https://arxiv.org/abs/2611.23219)
- [GUARD: Stabilizing Recursive Self-Improvement with Regret Guidance (arXiv:2611.23476)](https://arxiv.org/abs/2611.23476)
- [EVA-RSI: Recursive Self-Improvement of Video Evaluators for Judging Temporal Quality (arXiv:2611.23890)](https://arxiv.org/abs/2611.23890)
- [arXiv:2611.24651 (arXiv:2611.24651)](https://arxiv.org/abs/2611.24651)
- [arXiv:2611.26007 (arXiv:2611.26007)](https://arxiv.org/abs/2611.26007)
- [MedicalRSI: Medical Recursive Self-Improving Agents via Clinical Model-Harness Co-Evolution (arXiv:2611.26806)](https://arxiv.org/abs/2611.26806)
- [Diversity over Scale: Recursive Self-Improvement with Ensembles of Small Open-Weight Models (arXiv:2611.28420)](https://arxiv.org/abs/2611.28420)
- [From Reward Engineering to Data-Centric Reinforcement Learning for Effective Agentic Visual Tool Use (arXiv:2611.28558)](https://arxiv.org/abs/2611.28558)
- [DoppelVet: Comparative Safety Verification for Self-Evolving Agents (arXiv:2611.29306)](https://arxiv.org/abs/2611.29306)
- [Blind to What They Can Fix: A Detection Gap in Self-Improving Agents (arXiv:2611.29807)](https://arxiv.org/abs/2611.29807)
- [Beyond Self-Consistency: Recursive Self-Improvement at Test Time (arXiv:2611.30965)](https://arxiv.org/abs/2611.30965)
- [Evolve to Learn: Gradient-aligned experience evolution for model self-improvement (arXiv:2611.32390)](https://arxiv.org/abs/2611.32390)
- [arXiv:2611.32508 (arXiv:2611.32508)](https://arxiv.org/abs/2611.32508)
- [Poisoning Self-Evolving Security Policies in LLM Agents (arXiv:2611.33385)](https://arxiv.org/abs/2611.33385)
- [PRECEPT: Security Self-Improvement of Coding Agents via Evolving Principles (arXiv:2611.33519)](https://arxiv.org/abs/2611.33519)
- [arXiv:2611.34675 (arXiv:2611.34675)](https://arxiv.org/abs/2611.34675)
- [Simplicity is Enough: ReAct Agents for Prompt Optimization (arXiv:2611.36061)](https://arxiv.org/abs/2611.36061)
- [OPAL: Optimizing Proofs at Library Scale via Metric-Driven Coding Agents (arXiv:2611.40707)](https://arxiv.org/abs/2611.40707)
- [arXiv:2611.41288 (arXiv:2611.41288)](https://arxiv.org/abs/2611.41288)
- [SWO: Structured Workflow Optimization for Self-Improving AI Agents (arXiv:2612.06334)](https://arxiv.org/abs/2612.06334)
- [Unlabeled Prompt Optimization Through Multi-Agent Clustering of Execution Trajectories (arXiv:2612.06387)](https://arxiv.org/abs/2612.06387)
- [Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents (arXiv:2612.07857)](https://arxiv.org/abs/2612.07857)
- [Beyond Outcome: Trajectory-Driven Prompt Optimization via Multi-Dimensional Rewards (arXiv:2612.18356)](https://arxiv.org/abs/2612.18356)
