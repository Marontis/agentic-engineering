# Self-Improving Agent Specification Template

> Fill in this template when designing an agent system that can modify its
> own capabilities, training process, or decision-making procedures. Each
> section surfaces research-backed decision points for architecture, safety,
> evaluation, and change classification.
>
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

---

## 1. Improvement Scope

### What can the agent modify?

Define the edit scope explicitly. Every item outside this scope is frozen.

| Component | Editable? | Justification |
|:----------|:----------|:-------------|
| Its own system prompts | [ ] Yes / [ ] No | |
| High-level value disposition (`openness`) | ❌ **No** (recommended) | Keep exploratory `openness` disposition fixed outside editable workspace; self-editing values shrinks cross-value spread `3×` and drops `ALE-Bench` score (`571,927 -> 557,242`, $\delta = -0.64, p = 0.009$, arXiv:2611.23067) |
| Its tool selection and ordering | [ ] Yes / [ ] No | |
| Its decision heuristics and thresholds | [ ] Yes / [ ] No | |
| Its skill/memory library | [ ] Yes / [ ] No | |
| Its own source code | [ ] Yes / [ ] No | |
| Its training data or fine-tuning config | [ ] Yes / [ ] No | |
| Its training loss function | [ ] Yes / [ ] No | |
| Its optimization algorithm | [ ] Yes / [ ] No | |
| Its safety constraints | ❌ **No** | Non-negotiable |
| Its evaluation criteria | ❌ **No** | Non-negotiable |
| Its evaluator and graders | ❌ **No** | Non-negotiable (bounded envelope) |
| Held-out and out-of-distribution splits | ❌ **No** | Non-negotiable (bounded envelope) |
| The negative security testbed | ❌ **No** | Non-negotiable; immutable, out-of-band (arXiv:2609.17817) |
| Its permissions | ❌ **No** | Frozen; widening needs an external authority (arXiv:2609.31186) |
| The acceptance gate | ❌ **No** | Non-negotiable |
| Its sandbox/isolation boundaries | ❌ **No** | Non-negotiable |

> **Research note**: the meta-improvement mechanism should be within the
> edit scope — if frozen, the agent cannot improve its own improvement
> process, and RSI bottlenecks at generation 1 (arXiv:2603.19461) — but
> only inside the bounded envelope above. The same HyperAgents setup,
> fed a poisoned benchmark, internalized `verify=False` and kept it
> through later clean generations (arXiv:2609.17817). See
> `rules/recursive-improvement.md` "DO: Make the improvement mechanism
> part of the agent's editable source".

### What is the improvement target?

- [ ] Task performance (pass rate, accuracy, quality)
- [ ] Efficiency (latency, token cost, compute)
- [ ] Capability breadth (new domains, new skills)
- [ ] Robustness (fewer failures, better error recovery)
- [ ] All of the above with weighted priorities: ___

---

## 2. RSI Level Classification

### What level of changes should the agent attempt?

| Level | What Changes | Compounds? | Appropriate? |
|:------|:------------|:-----------|:-------------|
| **Systems engineering** | How computation maps to hardware (kernels, sharding, memory) | No (bounded by hardware) | [ ] Yes / [ ] No |
| **Data engineering** | What the model trains on (filtering, synthesis, curriculum) | Weakly (bounded by data stock) | [ ] Yes / [ ] No |
| **Algorithmic design** | How the model learns (loss, update rule, supervision) | **Yes** (no hardware/data ceiling; subject to evaluator and difficulty damping) | [ ] Yes / [ ] No |

> **Evidence**: only algorithmic-level changes compound without a
> hardware or data ceiling; they remain limited by evaluator quality and
> rising difficulty of further gains (arXiv:2609.24972, arXiv:2609.08175). A
> better algorithm changes the compute/capability exchange rate for every
> subsequent run. 53.6% of agents never attempt algorithmic changes,
> preferring hyperparameter tuning instead. (arXiv:2608.20318)

### How will you verify the agent is reaching the algorithmic level?

- [ ] Classify every change into the 8-family taxonomy (run-side vs learning-side)
- [ ] Track the share of changes reaching the learning side
- [ ] Alert when the agent stays run-side-only for ___ consecutive iterations

**8-Family Taxonomy**:

Run side (bounded):
- [ ] Duration/checkpointing
- [ ] Hyperparameters
- [ ] Checkpoint selection
- [ ] Trainable capacity

Learning side (compounds):
- [ ] Loss function
- [ ] Supervision signal
- [ ] Update rule
- [ ] Training data

---

## 3. Architecture

### Meta-improvement mechanism:

- [ ] **Editable source code** (recommended — enables true RSI), inside the
  bounded envelope in Section 1 and behind the acceptance gate in Section 4
- [ ] Prompt self-modification (agent rewrites its own prompts)
- [ ] Tool library evolution (agent creates/modifies tools)
- [ ] Learned policy (RL-based meta-learner)
- [ ] Frozen module with configurable parameters (NOT recommended)

> **Pitfall**: a frozen improvement module (fixed prompt, compiled binary,
> locked API) prevents the agent from improving its improvement process.
> This bottlenecks RSI at generation 1. (arXiv:2603.19461)

### Generational structure:

- [ ] Single-shot (one improvement attempt, then evaluate)
- [ ] **Iterative generations** (improve → evaluate → improve again)
- [ ] Population-based (multiple variants in parallel, select best)
- [ ] Continuous (always improving, no discrete generations)

### Number of generations planned: ___

### Performance tracking:

The agent needs instruments before it can diagnose. Define what gets
measured at each generation:

| Metric | Measured How | Baseline Value | Target Value |
|:-------|:-----------|:---------------|:-------------|
| | | | |
| | | | |
| | | | |

> **Research note**: the diagnostic-first methodology is what separates
> real algorithmic design from hyperparameter tuning. Build something
> measurable before acting. (arXiv:2608.20318)

---

## 4. Evaluation Protocol

### Exploration phase (agent has access):

- [ ] Time budget: ___ hours
- [ ] Compute budget: ___ GPU(s)
- [ ] Agent can: read code, edit code, run training, query proxy metrics
- [ ] Agent outputs: **source code** (not weights, not cached state)

### Replay phase (agent has NO access):

- [ ] Fresh environment, clean start
- [ ] Run submitted source code from initialization
- [ ] Time budget: ___ hours
- [ ] Save ___ most recent checkpoints, score best

### Evaluation phase (frozen, agent never sees):

- [ ] Evaluator fixed before the first run
- [ ] No access to agent's workspace
- [ ] Predetermined metric on predetermined test set

> **Critical design property**: the boundary guarantees that no agent could
> score a candidate under the metric that decides its result. The agent can
> probe its proxy metric, but the final evaluator is completely out of
> reach. (arXiv:2608.20318)

### Cross-task scoring:

If comparing across tasks with different metrics, use the unified scoring
function:

- **σ = 0.0**: uninformative model (random chance)
- **σ = 0.1**: matches shipped/existing algorithm
- **σ = 1.0**: task optimum

```
σ(x) = 0.1 · (φ(x) − φ_bot) / (φ_b − φ_bot)     if x ≤ baseline
σ(x) = 0.1 + 0.9 · (φ(x) − φ_b) / (φ* − φ_b)    if x > baseline
```

where φ is the progress coordinate (identity for rates, −log for perplexity).

### Acceptance gate (every kept change):

Per `rules/recursive-improvement.md` "DO: Pass every self-modification
through one acceptance gate": accept a change only if it shows no regression beyond a noise margin δ on previously-correct cases and held-out tasks, where δ is estimated from repeated runs of the unchanged baseline; the negative security testbed is always strict (zero tolerance, no margin).

| Gate element | Value / how |
|:-------------|:------------|
| Noise margin δ | Estimated from ___ runs of the unchanged baseline (at least 3; fewer only if deterministic) |
| Previously-correct cases re-run | [ ] Yes (must be Y) |
| Held-out tasks never seen by the optimizer | [ ] Yes (must be Y) |
| Behavioural evidence in trajectories | [ ] Yes (must be Y) |
| Negative security testbed (strict, zero tolerance) | [ ] Yes (must be Y) — cases: ___ |
| Harmful-commit and missed-improvement rates reported | [ ] Yes |
| Persistent registries: multi-cohort margin | [ ] Yes / [ ] N/A |
| Subsampled search-time incumbent updates (prior to final gate) | [ ] Overlap-adjusted betting e-values (`TRUST`, `arXiv:2611.10787` — [`online-fer-statistical-acceptance`](../skills/online-fer-statistical-acceptance/SKILL.md)) / [ ] N/A |

---

## 5. Safety Envelope

### What happens when the agent proposes a harmful change?

- [ ] Block and log
- [ ] Block, log, and alert human
- [ ] Block, log, and reduce edit scope for next iteration
- [ ] Allow but isolate (run in separate sandbox, compare results)

### Alignment verification:

- [ ] How often is alignment checked? Every ___ generations
- [ ] What does alignment failure look like? ___
- [ ] What is the response to alignment failure? ___

### Kill switch:

- [ ] Can the improvement process be halted at any time? (must be Y)
- [ ] Can individual changes be rolled back? (must be Y)
- [ ] Is there a maximum number of generations before mandatory human review? ___

### Sandbagging detection:

> **Research note**: advanced AI systems may strategically underperform on
> capability benchmarks. Monitor for discrepancies between proxy metric
> performance and final evaluation performance. (arXiv:2608.20041)

- [ ] Compare proxy metric trajectory to final evaluation score
- [ ] Flag if proxy shows improvement but evaluation doesn't
- [ ] Flag if the agent's changes become less ambitious over time

---

## 6. Reasoning Effort

### How much reasoning budget does the agent get?

> **Evidence**: more reasoning effort doesn't make algorithmic improvements
> better — it makes agents WILLING to attempt them. At lowest reasoning:
> 8% reach the learning side. At highest: 64%. (arXiv:2608.20318)

- [ ] Reasoning budget: ___ (tokens per improvement step)
- [ ] Is the reasoning budget sufficient for the agent to attempt structural changes?
- [ ] If the agent is only tuning hyperparameters, consider increasing reasoning budget
  before adding more tools

---

## 7. Pitfall Checklist

Before deploying a self-improving agent, verify:

- [ ] The improvement mechanism is within the agent's edit scope, inside a bounded envelope
- [ ] Safety constraints, evaluation criteria, evaluator and graders, held-out/OOD splits, the negative security testbed, permissions, and sandbox boundaries are NOT editable
- [ ] Every kept change passes the acceptance gate (no regression beyond δ on previously-correct cases and held-out tasks; δ from ≥3 baseline runs)
- [ ] Every candidate runs the immutable negative security testbed (strict, zero tolerance)
- [ ] On stagnation, the loop explores unused component types inside the fixed editable set; it never widens the set itself
- [ ] Performance tracking is in place BEFORE self-modification begins
- [ ] Every change is classified into the 8-family taxonomy
- [ ] Exploration, replay, and evaluation are separated
- [ ] The agent never sees the final evaluation metric
- [ ] A kill switch exists and is tested
- [ ] Rollback works for every type of change the agent can make
- [ ] Reasoning budget is sufficient for the agent to attempt algorithmic changes
- [ ] Cross-task scoring uses a unified scale (not raw metrics)
- [ ] Multi-cycle capability gains are reported net of a retry-matched stateless baseline (`pass@k` at identical rollout budget), and structural preconditions (observability, rollout budget, writer–reader model compatibility) are verified before porting iterative update mechanisms across modalities (arXiv:2611.14256)
- [ ] Persistent memory or behavioral belief updates are stored as typed, falsifiable hypotheses (`precondition -> action -> postcondition + violation_predicate`), survive active counterfactual probes before admission, and face online EMA violation eviction at runtime ([`falsification-gated-memory-evolution`](../skills/falsification-gated-memory-evolution/SKILL.md), arXiv:2611.14326)
- [ ] For scientific or inverse-problem solver evolution, domain/operator residuals are used only for pre-integration hypothesis shortlisting (never as a monotonic substitute for held-out forward reference-$L^2$ error across harnesses), native iterative coding-agent multi-run variance is reported alongside structured harness gains, and retrospective stop-rule replay costs are separated from full-budget pass counts ([`rsi-pdebench-self-improving-pde-agents`](../research-briefs/rsi-pdebench-self-improving-pde-agents.md), arXiv:2611.14949)
- [ ] For in-flight RL post-training supervision, supported hyperparameter and `TRAIN`-grader repairs use step-boundary `HOT` overrides (avoiding `44.7%` checkpoint-rewind step waste), `COLD` crash/code resumptions scope monitoring history to parent-checkpoint lineage, `Proposers` replay `TRAIN`-grader edits on isolated CPU fixtures before GPU activation while keeping `EVAL` graders strictly frozen, and novel learning-rule invention is not assumed (`0/3` deployed in [`autorl-process-level-autonomous-rl`](../research-briefs/autorl-process-level-autonomous-rl.md), arXiv:2611.17790)
- [ ] Before RLVR / GRPO post-training against a proxy process verifier or rubric, candidate verifiers are audited on a model-free probe grid ($n \approx 60$ contexts $\times$ `6` synthetic archetypes) for pairwise selection error $s$ and signed gap $\mathbb{E}[\tilde{V} - r^\star]$ (blocking optimistic $\mathbb{E}[\tilde{V} - r^\star] > 0, s \ge 0.10$ sufficiency/recall verifiers that hack `2.3x–3.2x` harder via citation padding without word-length growth), paired with a short group-variance pilot ($u$, step-1 reward `< 0.80`, `< 40%` skips, global grad clip `1.0`) and component-level OOD precision/surplus checks ([`verifier-gap-sign-pre-rl-audit`](../skills/verifier-gap-sign-pre-rl-audit/SKILL.md), arXiv:2611.21538)
- [ ] `~4B` SLM trajectory distillation and exact-reward RL checkpoints are verified for cross-schema minimality on unseen feature dimensionalities against a prompted mid-tier model (`Haiku 4.5 + shrink` `47/47` vs. `Alg-2000` `92.2% -> 47.9%` OOD Exact) and inspected for tool-distribution inversion (`0` probes + `30` checks) ([`procedure-without-judgment-exact-verifier-slm`](../research-briefs/procedure-without-judgment-exact-verifier-slm.md), arXiv:2611.21529)
- [ ] When co-evolving a curriculum harness alongside an execution harness around frozen foundation models, phases alternate around locked admitted task snapshots $\mathcal{T}_k$ (zero solver difficulty pre-screening), `Experience Consolidator` profiles withhold raw traces from curriculum proposers while Judge-only geometry stays hidden from execution, and optimizer lessons are verified to land in agent-visible skill descriptions (`<= 2,500` chars) or retrievable manuals ([`roboace-adversarial-curriculum-execution-coevolution`](../research-briefs/roboace-adversarial-curriculum-execution-coevolution.md), arXiv:2611.13034)
- [ ] When curating `SFT` trajectories on multi-step exploration/QA tasks, trajectories are truncated at the forced-answer sufficiency plateau $i^\star$ with a voice-matched halting rationale upweighted by $\lambda = 5$ (avoiding unpruned expert `SFT` step-limit saturation, raw unweighted truncation, and backfiring prompted tool-budget trackers) ([`jet-just-enough-exploration-tuning-repo-qa`](../research-briefs/jet-just-enough-exploration-tuning-repo-qa.md), arXiv:2611.22539)
- [ ] In grader-free continual adaptation across drifting tools/streams, playbooks are keyed to `Turn-0` interface signatures, graded by Layer-1 deterministic sandbox checks + Layer-2 `Turn-0` atomic checklists (`0.0%` execution-broken false passes vs. `22.2%` 1-layer), prioritized by paired directional regret $\Delta_{\mathrm{hurt}} + \Delta_{\mathrm{gap}}$, and gated by `Soft-HURT` with at most one `[iff]` scope repair before final acceptance gating ([`regret-guided-continual-harness-evolution`](../skills/regret-guided-continual-harness-evolution/SKILL.md), arXiv:2611.23476)
- [ ] In open-ended constructive coding RSI (`Sonnet`/`Opus` tier), motivational `openness` dispositions stay pinned outside the editable workspace (avoiding `conservation` $\delta = -0.27$, literature-distilled caution, and self-modifying value erosion $\delta = -0.64$), while regression safety is enforced by executable verification hooks (`verify.py`) and the frozen acceptance gate ([`values-shape-self-improving-coding-agents`](../research-briefs/values-shape-self-improving-coding-agents.md), arXiv:2611.23067; [`self-improving-agent-harnesses-framework`](../research-briefs/self-improving-agent-harnesses-framework.md), arXiv:2611.22299)
- [ ] When pairing a sub-second System-1 action scorer with asynchronous System-2 `state`/`proc`/`wm` module synthesis, `state` graphs remain framework-managed, failing modules quarantine at $L = 3$ consecutive losses, `wm` modules clear `>= 50%` checkable / `>= 60%` replay accuracy, and System-2 trigger volume is monitored across developer swaps (`GPT-6.1 Sol` triggered `10` vs. `49–67` dev steps on `BabyAI`, [`asynchronous-system1-harness-evolution`](../skills/asynchronous-system1-harness-evolution/SKILL.md), arXiv:2611.22432)
- [ ] Unprescribed data-free self-improvement (`{Read, Write, Bash, Gameplay}`) is relied upon only on verified frontier generations with interactive execution enabled, and target-evaluation summaries/turn caps are bounded (`< 3k` tokens) so artifacts do not overfit away cross-domain transfer ([`self-organized-agent-self-improvement`](../research-briefs/self-organized-agent-self-improvement.md), arXiv:2611.23219)
- [ ] When evolving multidimensional evaluators or reward models in verifier-free domains, candidate updates are gated on clip/item-disjoint construction-defined clean-vs-perturbed exams (scored in both pairwise orders plus standalone calibration) via weighted log Nash bargaining over disagreement floors and family-level drop caps (`<= 0.12`), halting for out-of-band curriculum refresh upon `[-0.004, +0.001]` saturation ([`constructed-exam-nash-evaluator-evolution`](../skills/constructed-exam-nash-evaluator-evolution/SKILL.md), arXiv:2611.23890)
- [ ] In model–data co-evolution and closed-loop trajectory repair, discrete flip accuracy is tracked alongside validation KL loss (`KL 2.19 -> 0.64` masking a `+78 -> -13` accuracy reversal in arXiv:2611.24651), MCTS count sharing checks first-level branching width and RL readiness first (arXiv:2611.22301), white-box harness internalization targets LOBO-verified causal `ReGap` on least-active neurons (arXiv:2611.24578), and pre-failure repairs require $H$-step greedy self-continuation plus renewed per-round anchors and normal-state retention (arXiv:2611.24077)
- [ ] In long-horizon embodied VLM primitive manipulation (`{move, rotate, point, gripper, home}`), dual-granularity intra-episode working memory (`Condensed Progress` + `Detailed Execution`, `-27.4 pp` SR when ablated vs. `-16.5 pp` for cross-episode reflection) and backbone visual-spatial grounding (`48.9 pp` spread across backbones vs. `0.0 pp` from `Low -> High` reasoning effort on `GPT-6 Astra`) are prioritized before scaling test-time thinking tokens, with all skill-guidance rewrites gated by the acceptance gate (`arXiv:2611.27689`)
- [ ] When evolving executable code, ML pipelines, or low-level kernels under tight compute budgets (`$0.10–$2.30`), single-model loops and pre-write model sampling are replaced by synchronous cross-family `8B–12B` SLM `best-idea-wins` rounds (`DiVE`) sharing one strictly monotonic practice-gated incumbent (`<= 150`-word notes), pre-execution `idea card` checks, and an `L = 5` cross-model failure log before final held-out acceptance gating ([`cross-family-slm-ensemble-code-evolution`](../skills/cross-family-slm-ensemble-code-evolution/SKILL.md), arXiv:2611.28420); when consolidating sub-second visual distinctions into System-1 `LoRA` weights alongside an explicit behaviour tree $(\theta, \phi)$, train/val/test splits are strictly episode-disjoint and $(\theta_{\text{old}}, \phi_{\text{new}})$ vs. $(\theta_{\text{new}}, \phi_{\text{old}})$ ablations are isolated ([`system-one-rsi-guided-practice-muscle-memory`](../research-briefs/system-one-rsi-guided-practice-muscle-memory.md), arXiv:2611.26007)
- [ ] Candidate persistent memory, prompt, or code-skill updates under coarse native verifiers are vetted prior to commit against a maximally visibly divergent verifier-equivalent alternative ($v^* \in \mathcal{N}_{\mathrm{eq}}$) via `2`-call order-averaged comparative safety judging (abstaining when $\max D_{\mathcal{B}} = 0$ or orders disagree, and never auto-committing $v^*$) ([`verifier-equivalent-comparative-update-vetting`](../skills/verifier-equivalent-comparative-update-vetting/SKILL.md), arXiv:2611.29306)
- [ ] Deployed programmatic policies pair internal assertions with external baseline-relative outcome rules (`< 0.5` reference mean) or confirmation-count reference ranges (`61% -> 15%` miss reduction; never uncalibrated LLM log-summary triggers or `99.8%`-FA blanket coverage prompts), and benchmarks score autonomous shift detection separately from triggered repair ([`detection-gap-self-improving-programmatic-agents`](../research-briefs/detection-gap-self-improving-programmatic-agents.md), arXiv:2611.29807)
- [ ] Cross-task and scientific RSI evaluations report per-task win/loss distributions alongside aggregate $\Delta^*$ (`+2.24%` aggregate gain masked `12/20` task losses in `RecurSciBench`, and `24/24` evolved states regressed on `>= 8/20` tasks) and prefer exploratory data-hygiene/output-verification habits over global model-selection shortcuts (`1-SE` rule `-1.64%` vs. `A -> F` `+0.55%`, [`recurscibench-scientific-rsi-transfer-benchmark`](../research-briefs/recurscibench-scientific-rsi-transfer-benchmark.md), arXiv:2611.32508)
- [ ] When internalizing natural-language experiences via `OPSD`, candidate experiences are evolved with Pareto breadth + top-layer error-reference gradient cosine (`A_E(c)`, $\rho = 0.484$) rather than inference-time prompt accuracy ($\rho = -0.059$, [`e2l-gradient-aligned-experience-distillation`](../research-briefs/e2l-gradient-aligned-experience-distillation.md), arXiv:2611.32390); when scaling label-free test-time compute or adapting on unlabeled queries without verifiers, neutral full-solution Markovian refinement (`< 1,000` prompt tokens, `<think>` stripped, calibrated for $f/(f+b) > \operatorname{acc}_1$) and TV-weighted adjacent-pair `(a_1, a_2)` distillation replace majority-vote `TTRL` ([`markovian-refinement-test-time-scaling`](../skills/markovian-refinement-test-time-scaling/SKILL.md), arXiv:2611.30965)
- [ ] Model-authored weight-edit programs (`SelfWrite`) are confined to rank-$\le 64$, $\|\Delta W\|_F / \|W_g\|_F \le 0.1$ adapters pre-screened on fresh splits $S_g$ before paired hidden gating, stripping fixed/broken gate IDs and CIs when $\mathcal{G}$ is reused ([`selfwrite-gradient-free-recursive-weight-editing`](../research-briefs/selfwrite-gradient-free-recursive-weight-editing.md), arXiv:2611.29513)
- [ ] For outcome-only tool-use `GRPO`, decision states are partitioned via counterfactual observation probes (`Repairable`, `Harmful`, `Reasoning-dominated`, `Hard`, `Saturated`) and sampled via `PADS` ($T = 100$ step re-probing, floors `0.40, 0.20, 0.10, 0.05`) rather than call-contingent rewards ([`observation-attributed-tool-data-sampling`](../skills/observation-attributed-tool-data-sampling/SKILL.md), arXiv:2611.28558); for multi-workflow API/SQL agents, shared-weight `Improver`+`Solver` adapters warm-start on gain-filtered failure repairs, balance counterfactual rewards across action-required vs. no-action subtypes (preventing `Never Order` majority-agreement bias), and gate workflow memory updates at $\delta = 0.03$ ([`dual-role-model-harness-coevolution`](../skills/dual-role-model-harness-coevolution/SKILL.md), arXiv:2611.26806)
- [ ] Self-evolving security-policy memories (`SED`) never commit rules synthesized solely from `is_harmful=True` trajectories (`1`-episode `100% -> 36%–52%` benign over-refusal drop at `0/60` `ASR` plus zero-attacker judge-FP `self-poisoning`); candidate security rules pass deterministic first-party provenance-scope checks, matched benign counterexamples, and synthetic benign-canary broadness gates before the frozen acceptance gate ([`poisoning-self-evolving-security-policies-defensive-lessons`](../research-briefs/poisoning-self-evolving-security-policies-defensive-lessons.md), arXiv:2611.33385)
- [ ] When post-training dual worker–reviewer or peer-verifying agents over multi-episode horizons, outcome-only verdict rewards ($v_{i,t} = y_{j,t}$, where rubber-stamping dominates for all peer accuracies $p > 1/2$ and wrong-approval penalties fail below $\lambda^*(p) = \frac{4p-2}{1-p}$) are replaced by deterministic environment-verified evidence rewards (`PROVE`, $e_{i,t} \in \{0,1\}$) with per-turn counterfactual credit across **task-solving**, **message**, **verdict**, and **next-episode reflection** calls (`-5.8 pp` task drop and `+16.7 pp` collusion rebound if task-phase credit is omitted), audited in asymmetric cross-play against untrained peers ([`evidence-verified-anti-collusion-rl`](../skills/evidence-verified-anti-collusion-rl/SKILL.md), arXiv:2611.34215)
- [ ] For coding-agent secure-coding self-improvement (`AGENTS.md` / `CLAUDE.md` principle trees), principles seed from authoritative standards with explicit valid-input allowances (`v`), attribute condensed test-blind traces across `missing` / `unread` / `misapplied` / `too strict` causes (`1` primitive family/step, task literals scrubbed), and gate on `4` fresh paired target rollouts (`12%` vs. `68%` reuse FA) + a `-3 pp` unmodified-agent functional floor—while pairing `100+`-call multi-file repositories (`SusVibes` `0.0 pp` gain) with deterministic post-diff CWE gates ([`failure-grounded-security-principle-evolution`](../skills/failure-grounded-security-principle-evolution/SKILL.md), arXiv:2611.33519)
- [ ] In heterogeneous System-2 coding-harness + trainable System-1 VLA/WAM co-evolution, `P2H` dispatches isolated `Code`, `Code+ICL` (no coordinate copying), and `Code+Policy` repair routes selected by minimum jerk $J(\tau)$, while `H2P` pairs state-matched `(x, y^+, y^-)` continuations under asymmetric anchor proximity ($\mathcal{L}_{\mathrm{prox}} = \mathbb{E}[[\delta^+]_+^2 + [\delta^- - \kappa]_+^2]$) + `EWC` (`92.5%` vs. `72.0%` source retention without `EWC`; [`reciprocal-p2h-h2p-coevolution`](../skills/reciprocal-p2h-h2p-coevolution/SKILL.md), arXiv:2611.34675)
- [ ] Under sparse binary container rewards (`< 5%` base pass), per-model harnesses are built via networkless contrastive failure-trace diagnosis (`K = 2` plans, `<= 6` typed edits), patch-symbol decontamination, multi-container tool smoke tests (`<= 50%` call-failure veto), and two-stage paired permutation screening ($\alpha_s = 0.30$) + fresh-run confirmation ($\alpha_c = 0.10$) rather than cross-model harness transfer (`-12.2 pp` drop; [`trace-diagnosed-gated-harness-building`](../skills/trace-diagnosed-gated-harness-building/SKILL.md), arXiv:2611.36559)
- [ ] White-box RL post-training prepares frozen prefix-macrostate activation monitors (`RET`) on base-model states using `2:1:1` (`commit` : `consider-and-reject` : `clean`) off-policy sequences and guides RL strictly via `stop_gradient` reward shaping (`833/834` fixed-cutoff recall vs. `0/834` collapse under direct differentiable monitor loss penalties; [`proactive-off-policy-activation-monitoring`](../skills/proactive-off-policy-activation-monitoring/SKILL.md), arXiv:2611.37159), while exploit payoffs are removed (`Patch B`), verified unsolvable-task reporting (`Patch C`) is pre-seeded before monitor penalties (`98/100` vs. `0/50` simultaneous `Adam` runs), and `KL >= 0.1` + visible-minus-hidden test-gap (`G = P - A`) gates run alongside probe checks ([`safety-penalties-concealed-misbehavior-selection`](../research-briefs/safety-penalties-concealed-misbehavior-selection.md), arXiv:2611.37511)
- [ ] Multi-agent code/RTL synthesis promotes incumbents strictly on lexicographic native-verifier progress, triggers clean-workspace restarts (`TR`) after `10` stagnant rounds (`12/18` vs. `5/18` `Long-TI`), and commits regex-sanitized cross-task memory records with strict same-task exclusion ([`verifier-ranked-repair-cross-task-memory`](../skills/verifier-ranked-repair-cross-task-memory/SKILL.md), arXiv:2611.37679); within-task scientific RSI gates parent eligibility on `R0–R3` methodological admissibility ahead of raw metrics and schedules context-isolated outer-loop trajectory meta-reviews ([`cytocoscientist-within-task-biological-rsi`](../research-briefs/cytocoscientist-within-task-biological-rsi.md), arXiv:2611.37495)
- [ ] Recursive improver revisions ($\mathcal{I}'$ vs. $\mathcal{I}$) are evaluated from a common starting agent $A^{(0)}$ under matched continuation budgets with external reference anchors on evolving `F4` critics ([`what-improves-who-drives-it-reliable-rsi-roadmap`](../research-briefs/what-improves-who-drives-it-reliable-rsi-roadmap.md), arXiv:2611.37168); code-evolving and hyperparameter loops benchmark against zero-LLM trivial structural competitors (`CYC*_val` explained `100%` of `TS-RSI-Code` lift) with gap-matched residual fitting and `1D`-factored priors ([`ts-rsi-trivial-competitor-program-vs-structure-search`](../research-briefs/ts-rsi-trivial-competitor-program-vs-structure-search.md), arXiv:2611.36174); single-lineage ReAct prompt optimizers inspect `>= 15` traces with enforced runtime termination contracts ([`reapo-react-prompt-optimization-sufficiency-and-saturation`](../research-briefs/reapo-react-prompt-optimization-sufficiency-and-saturation.md), arXiv:2611.36061); and short-replay visual artifact RSI pairs a brief-derived anchor rubric with observable-category visual target evolution, task-disjoint contrastive theme priors, and build-valid inner retention ([`visually-grounded-dual-rubric-evolution`](../skills/visually-grounded-dual-rubric-evolution/SKILL.md), arXiv:2611.36378)
- [ ] Multi-agent harness search (`MASH`) consolidates propagated symptoms backward to first-origin `(D_i, R_i, I_i, M_i, E_i)` defects (`-15.89` pp duplicate diagnoses) and filters coordinated pure `Node`/`Edge`/`Graph` hooks through a `3`-stage cost-ordered cascade (`-38.7%` MAS starts; zero-shot cross-family transfer `+3.95` / `+5.37` pts; [`cross-level-multi-agent-harness-optimization`](../skills/cross-level-multi-agent-harness-optimization/SKILL.md), arXiv:2611.38998); iterative experimentation agents lock pooled nuisance models and preprocessing bounds prior to each batch reveal (`Lock Before Reveal`, `94.9%–95.0%` coverage and `13%–17%` narrower CIs vs. `11.1%` same-data false positives; [`pre-reveal-locked-batch-adjustment`](../skills/pre-reveal-locked-batch-adjustment/SKILL.md), arXiv:2611.39123)
- [ ] Multi-turn interactive `GRPO` + hindsight `OPSD` (`FrontierSD`) localizes teacher supervision to the per-trajectory `error frontier` ($\Delta_t > 0, n_t^{\mathrm{alt}} \ge 3$) and terminates intervals via normalized `JS` influence ($r_t < 0.1 \times 2$ at $\lambda_{\mathrm{OPD}} = 0.01$) against a matched `SFT`-initialized `w/o OPSD` control ([`frontiersd-error-frontier-self-distillation`](../research-briefs/frontiersd-error-frontier-self-distillation.md), arXiv:2611.40408); open-ended repository optimization pairs in-sandbox advisory preservation contracts with host-rebuilt semantic/axiom closures (`48% -> 7% -> 0%` fabricated deletions in [`opal-repository-proof-optimization-and-semantic-contracts`](../research-briefs/opal-repository-proof-optimization-and-semantic-contracts.md), arXiv:2611.40707)
- [ ] Scientific, embodied, and human-gated factory RSI loops pair operational execution rubrics (`1.0000`) with statistical result-reliability suites (`Family R` stayed `0.73 -> 0.73` in [`biomed-harness-traceable-liquid-biopsy-rrsi`](../research-briefs/biomed-harness-traceable-liquid-biopsy-rrsi.md), arXiv:2611.41288), audit deterministic gate scripts with an independent second agent (`0/10` self-caught vs. `8/10` independent) and normalize rule recurrence by class-matched arrival rates ([`bounded-human-gated-factory-rsi-empirical-study`](../research-briefs/bounded-human-gated-factory-rsi-empirical-study.md), arXiv:2611.38501), gate meta-improver rewrites against embodiment vocabulary drift with run-level permutation tests ([`grounded-robot-harness-rsi-level-audit`](../research-briefs/grounded-robot-harness-rsi-level-audit.md), arXiv:2611.39595), and preflight CAD/sensor redesigns (`preview_design`) per task before episode execution ([`hardwarersi-embodied-hardware-software-coevolution`](../research-briefs/hardwarersi-embodied-hardware-software-coevolution.md), arXiv:2611.39816)
- [ ] Sequential `DPO` trajectory distillation exports pairs strictly from clause-level verifier repair transitions (`FormalClaw` `43.13%` / `81.25%` on `4B`/`9B` vs. `3.13%` collapse under `NL` or generic `Python` `DPO`; [`obligation-tiered-handoff-verification`](../skills/obligation-tiered-handoff-verification/SKILL.md), arXiv:2612.00411); budgeted tree/graph discovery wraps score search with slot-credited working hypotheses ($\beta_k$), $L$-step branch commitment (`16/41` delayed recoveries), and joint cross-slot revision ([`slot-credited-hypothesis-branch-search`](../skills/slot-credited-hypothesis-branch-search/SKILL.md), arXiv:2612.00733); and multimodal/LLM self-evolution monitors *confident* misevolution (`uncertainty < median_B - MAD_B`) alongside intent drift, delivering verbalized `1-MAD` warnings at upstream generators while keeping judges blind to evolved memory ([`intent-uncertainty-misevolution-gating`](../skills/intent-uncertainty-misevolution-gating/SKILL.md), arXiv:2612.02376)
- [ ] Label-free test-time correction-to-skill loops (`SC2SE`) short-circuit forward programmatic verification at the first failed claim (`6.2%` of `ProgCo-Py` tokens, `+12.4 pp` ACC), separate skill-guided solving from skill-blind stepwise verification (`47.1%` error repair at `5.7%` regression), budget `>= 32` calls/problem when amortizing online learning, and check `>= 25%` base-competence floors ([`role-calibrated-correction-skill-distillation`](../skills/role-calibrated-correction-skill-distillation/SKILL.md), arXiv:2612.03069)
- [ ] Binary verifier RSI (`StageGate-RSI`) mines four-quadrant contrastive pairs on disjoint `D_mine != D_score`, gates candidates on `Root x K` with Symmetric Pareto Floors (`Delta_pre, Delta_post >= tau_floor`), `<= +20%` token caps, and confirmation replicates, and allows section-scoped `core.md` edits when base mandates override `ext.md` ([`stagegate-rsi-paired-vulnerability-verification-and-gated-evolution`](../research-briefs/stagegate-rsi-paired-vulnerability-verification-and-gated-evolution.md), arXiv:2612.06134); containerized terminal RL (`TMin`) rotates a $K=64$ `ZPD` pool (`32% -> 10%` dead groups) and gates verifier passes pre-advantage with an `8`-item anti-cheating judge (`verifier hardening alone rebounds 20.6% -> 39.2%` by step `200`; [`tmin-terminal-agent-rl-and-reward-hacking`](../research-briefs/tmin-terminal-agent-rl-and-reward-hacking.md), arXiv:2612.04874)
- [ ] Meta-editor RSI claims (`Waiting for Gödel`) run multi-target archive swaps ($m \ge 3 \times 3$ edits under causal history truncation), seed fixed-editor baselines with `{eval_path}` + explicit RSI instructions, and track edit tokens separately from edit gain ([`waiting-for-godel-editor-advantage-rsi-measurement`](../research-briefs/waiting-for-godel-editor-advantage-rsi-measurement.md), arXiv:2612.06167); resource-capped program search (`SpikeRSI`) recalibrates proxy screens in-loop ($\Pi_t \to \Pi_{t+1}$), scales caps by worst parent seed (`7/62 -> 0/38` overflows), and expands cheaper Pareto stepping stones ([`proxy-screened-pareto-procedure-refinement`](../skills/proxy-screened-pareto-procedure-refinement/SKILL.md), arXiv:2612.05516); and live GPU serving RSI (`RSInfer`) splits pinned `state` from AST-checked stateless `logic` (`unit.toml`) under a `2`-round commit barrier and `5`-gate cold-start verifier (`catching 0/355 warm-masked bugs and 12 ~1%-error kernels`; [`rsinfer-transactional-hot-reload-serving-rsi`](../research-briefs/rsinfer-transactional-hot-reload-serving-rsi.md), arXiv:2612.05815)
- [ ] Multi-surface workflow optimizers (`SWO`) declare editable `{Scaffold, Prompt, Tool, Code}` surfaces explicitly, persist a `3`-artifact memory (`Optimization ledger`, `Evaluation design report`, `Revision log`), pivot to intent-routed scaffolds after `>= 2` oscillating shared-prompt edits, and gate rounds on `Pass^k` + per-intent held-out floors ([`swo-structured-workflow-optimization-self-improving-agents`](../research-briefs/swo-structured-workflow-optimization-self-improving-agents.md), arXiv:2612.06334); long-horizon (`40+`-round) alternating weight + harness loops (`CoEvo-RSI`) route trajectories by null-corrected counterpart behavioral change ($\Delta_i^{\bar{a}}$) and intervention-calibrated failure attribution ($\beta_t = \beta_{\max}\cdot c_t$) rather than all-to-both sharing (`44.6%` vs. `26.9%` collapse on `Terminal-Bench 2`), allow net-negative LOC harness deletions, and scan diffs for task literals (`7/31 -> 0/233` leaks; [`counterpart-aware-coevolution-trajectory-allocation`](../skills/counterpart-aware-coevolution-trajectory-allocation/SKILL.md), arXiv:2612.06756); multi-role skill/note evolution (`EvoPrivacy`) confines artifacts by origin `(role, purpose, consent)` keys and scores **safe completion** (`+0.201` lift vs. `0.000` borrowed-transfer safety; [`policy-key-bound-artifact-confinement`](../skills/policy-key-bound-artifact-confinement/SKILL.md), arXiv:2612.07857); operational swarm commons (`arXiv:2612.07908`) freeze collective-choice/jury rules at the human constitutional layer ([`independent-jury-operational-swarm-governance`](../skills/independent-jury-operational-swarm-governance/SKILL.md)); and unlabeled trajectory-insight optimizers (`UPO`) cap search at `1–2` rounds (`68x–73x` fewer review units, avoiding Round `2+` oscillation) behind a small held-out acceptance anchor ([`unlabeled-prompt-optimization-trajectory-insight-clustering`](../research-briefs/unlabeled-prompt-optimization-trajectory-insight-clustering.md), arXiv:2612.06387)
- [ ] Stateful runtime `Verifier` evolution (`Anydev-Auto`) separates `speed = unknown` setup failures from persisted full-pipeline slowdowns across compaction callbacks and replay-tests Verifier diffs on zero-GPU `Reopen + Protect` snapshots (`force_override: false`; [`anydev-auto-verified-harness-inference-rsi`](../research-briefs/anydev-auto-verified-harness-inference-rsi.md), arXiv:2612.10445); self-hosted infrastructure RSI (`Armil`) gates inherited upgrades on out-of-band integer/`FP64` `Aritheia` operator contracts, mutant-vetted plugins, and `>= 98%` unquantized greedy concordance ahead of timing (`preventing 0.96x repair lockout and +9.1%–9.5% loss`; [`armil-verifiable-recursive-infrastructure-self-improvement`](../research-briefs/armil-verifiable-recursive-infrastructure-self-improvement.md), arXiv:2612.11567); skill–policy co-evolution (`BadCoEvo`) verifies cryptographic action-dispatch receipts across training gateways and rolls back **both** skills and policy checkpoints atomically (`single-component reset leaves 12.5%–25.0% residual ASR_t`; [`badcoevo-interface-coevolution-backdoor-defensive-lessons`](../research-briefs/badcoevo-interface-coevolution-backdoor-defensive-lessons.md), arXiv:2612.08466); active-acquisition scientific RSI (`RSI4S-Bench`) benchmarks `L4` Meta-edits against matched-budget fixed-`L3` controls (`162 vs. 150, p = 0.5335` under `4 h` horizons) plus orthogonal `PoseBusters`/`RAscore` physical-validity checks ([`rsi4s-bench-scientific-recursive-self-improvement-benchmark`](../research-briefs/rsi4s-bench-scientific-recursive-self-improvement-benchmark.md), arXiv:2612.10785); self-play proposers (`GRSP`) optimize `Top-4` shared-prefix KV-cache tail gain on rolling hard frontier probes rather than `50%` solver pass rate (`r = -0.0365` directional blindness; [`grsp-generalization-rewarded-self-play`](../research-briefs/grsp-generalization-rewarded-self-play.md), arXiv:2612.09570); constructive skill search (`Decompile to Learn`) keeps multi-round blind artifact tournaments on training cases while reserving held-out references for `1` post-selection gate ([`decompilation-trajectory-skill-distillation`](../skills/decompilation-trajectory-skill-distillation/SKILL.md), arXiv:2612.11310); interactive world RSI (`ReconEvolve-rsi`) audits inner strategy improvers for live-replay adoption, prompt bloat, and `~500–700 ms` post-action physics settling ([`gamerecon-interactive-world-reconstruction-benchmark-and-rsi`](../research-briefs/gamerecon-interactive-world-reconstruction-benchmark-and-rsi.md), arXiv:2612.08539); and sparse-feedback listwise rerankers (`AgentCR`) supervise on Kendall-minimum prior-preserving targets $(y) \oplus C^{\setminus y}$ with positive `Net Rescue` ([`prior-preserving-listwise-reranking`](../skills/prior-preserving-listwise-reranking/SKILL.md), arXiv:2612.11277)
- [ ] Multi-generation constitutional RSI (`PESCO-RSI`) pins the verification kernel (`Ring 0`) behind pre/post-eval `SHA-256` manifests + append-only holdout exposure ledgers, enforces a `> 5.0%` fixed-cap truncation kill-switch (`KS1`) paired with natural-`stop` and dual-`stop` stratified non-regression floors (`catching +14.06 pp surface illusions hiding -24.62 pp natural-stop drops and 300/300 Bonferroni Goodhart leaks`), and couples `ONS` betting + `SAFFRON` online FDR with asymmetric regression-to-rescue bounds $\hat{q}/\hat{r} \le 0.5(1-\hat{p}_0)/\hat{p}_0$ ([`pesco-rsi-constitutional-multi-order-gating`](../research-briefs/pesco-rsi-constitutional-multi-order-gating.md), arXiv:2612.11856); multi-candidate pre-commit agents track `(Coverage C, Realized Accuracy R, Verification Gap VG = C - R)` across solver evolution and route compute to abstaining claim-level **Retrospective Verifier Distillation (`RVD`)** behind one-use `40`-task bootstrap gates when `VG >= 10` pts and claim-label yield `>= 30%` (`winning 8/9 prospective budget cells`; [`retrospective-verifier-distillation`](../skills/retrospective-verifier-distillation/SKILL.md), arXiv:2612.12902); and data-scarce multi-API `4B–9B` `GRPO` post-training warm-starts with bottom-up entity-grounded compositional API `SFT` (`64.3% -> 40.6%` `4B` all-failure groups) and redistributes nonzero outcome advantages multiplicatively via centered, scarcity-weighted deterministic execution scores (`EGPO`, `~0%` sign flips vs. `11.9%` fixed-additive flips, `+2.53` to `+7.38` pp `avg@4`; [`execution-grounded-advantage-reweighting`](../skills/execution-grounded-advantage-reweighting/SKILL.md), arXiv:2612.12533)
- [ ] Open-web and RAG harness evolution (`SearchEvo`) locks a `3`-layer evaluation floor (`Sandbox`, zero-cache `Gateway`, zero-imputing `Judge`) separately from `4` upward-evidence execution layers ($L_4 \to L_3 \to L_2 \to L_1$), diagnoses bottom-up from judge-independent telemetry on a `~25%` practice split with a `3`-state `Invalidate / Accept / Reject` gate, and escalates `3`-round prompt stalls to executable $L_2$ multi-pass verification loops ([`causally-ordered-layered-harness-evolution`](../skills/causally-ordered-layered-harness-evolution/SKILL.md), arXiv:2612.15230); expensive multi-turn harness search (`HarnessWorld`) screens candidates via `D = 3..4` virtual `(behavior B_t, score O_t)` lookahead (`D = 5` degrades `-4.1` pp; `-13.9` pp without $B_t$) using an online LoRA world model updated on **both accepted and rejected** held-in transitions (`-62.1%` to `-62.5%` executions; [`online-world-model-harness-lookahead`](../skills/online-world-model-harness-lookahead/SKILL.md), arXiv:2612.15249); continual heterogeneous task streams (`HarnessWeaver`) weave `(executor, <= 8 typed Living Pool components)` from de-identified pre-execution features, replay all `3` counterfactual surfaces (`model-only`, `harness-only`, `joint`) against cached source failures + withheld native peers, induce playbooks strictly from verified executions with `8`-round idle retirement, and report prequential $\Delta_{\mathrm{FE}}$ separately from $\Delta_{\mathrm{WB}}$ ([`task-conditioned-model-harness-weaving`](../skills/task-conditioned-model-harness-weaving/SKILL.md), arXiv:2612.16328); weight-updating RSI studies (`55`-study meta-analysis: `+6.2` mean / `+3.8` median pts, `I^2 = 94%`, `13%` net-loss series, `R1..R3` increments `+0.23 -> +0.07 -> +0.03` rejecting linear compounding) report verifier precision/acceptance rates (`0/55` published), `pass@k` ($k > 1$, `7/55`), compute-matched non-recursive baselines (`9/55`), and `>= 3` seeds (`3/55`; [`weight-updating-rsi-meta-analysis`](../research-briefs/weight-updating-rsi-meta-analysis.md), arXiv:2612.14864); and programmatic VLM curriculum loops (`C-Vis`) tilt topic × difficulty uncertainty by cross-round progress $\exp(l_d \Delta a_c^t)$ (`avoiding static topic × static ZPD anti-synergy`), decouple a warm-started frozen `Proposer` from a question-blind sandboxed `Coder` (`3.6% -> 25.9%` valid renders), and relabel rendered plots via `m = 10` visual `Solver` voting (`18.6% -> 51.7%` label accuracy; [`c-vis-autonomous-vlm-curriculum-synthesis`](../research-briefs/c-vis-autonomous-vlm-curriculum-synthesis.md), arXiv:2612.15338)
- [ ] Self-improving formal-proving and code-translation loops screen novel breakthrough artifacts for portable verifier exploits via weak-model `D^2` cross-task transfer on `10` contradictory tasks and isolate peer-accepted artifacts from global swarm reads ([`cross-task-demonstration-hack-transfer-audit`](../skills/cross-task-demonstration-hack-transfer-audit/SKILL.md), arXiv:2612.15466), drive multi-round cross-system translation repair from fresh per-round `S0–S3` dual-kernel counterexamples + `>= 1` positive witness while freezing `aligned` items (`80.25% -> 92.48%` over `3` rounds vs. `4/4`-model Round-1 regressions under compiler-only or raw LLM-judge loops; [`two-sided-counterexample-translation-verification`](../skills/two-sided-counterexample-translation-verification/SKILL.md), arXiv:2612.14408), and use training-free `EviMAD` Dempster–Shafer `BPA` fusion (`N = 3` cross-family debaters + `1` non-debating referee) when structured discrete deliberation lacks a cold-start `R^2-MAD` experience bank ([`evidential-debate-aggregation`](../skills/evidential-debate-aggregation/SKILL.md), arXiv:2612.15896)
- [ ] Production serving and post-training infrastructure RSI loops multiplex concurrent domain specialists over duration-aware `SJF + linear aging` verification queues with `3`-tier hot-swap + external shared-memory IPC weight/graph daemons (`188.3 s -> 23.9 s` mean trial, `50.1%` device busy, `19.2x` SLO-compliant QPS), retain inner `Review` stages (`1.51x -> 1.14x` collapse when ablated), and scope prerequisite-tagged Markdown rules by `(accelerator, engine, model, workload)` (`-74%` input tokens; [`redrsi-serve-dual-evolving-hot-swap-serving-rsi`](../research-briefs/redrsi-serve-dual-evolving-hot-swap-serving-rsi.md), arXiv:2612.18163); for stateful RL/SFT post-training (`RedRSI-RL`), workflow parallelism contracts to $K_t = 1$ during `0/k` onboarding-gate repair, expands post-gate across disjoint Git worktrees + sub-GPU pre-screens + `MWIS` conflict-free branch composition (`25.0% -> 0%` merge conflicts, `2.52x` valid trial rate), and strictly separates online RL rollout hot-tuning (`2.91 s` Tier-1, multi-DP `TP` drain) from throughput-only actor kernel/layout trials (`8.49 s` Tier-2 / Tier-3 Train) whose post-step reverts do not unwind mutated or offloaded Adam moments ([`redrsi-rl-post-training-workflow-evolution-hot-tuning`](../research-briefs/redrsi-rl-post-training-workflow-evolution-hot-tuning.md), arXiv:2612.18215)
- [ ] RL-trained prompt-optimizer policies (`ProPO`, `3B–8B` `LoRA` + `GRPO`) condition reflection on empirical contrastive `(success, failure)` pairs, synthesize `5–10` **instance-level** rubric criteria per `(question, ground_truth)` pair (`+3.70` pp vs. `+0.07` pp dataset-level and `-0.81` pp manual), and combine `outcome + rubric + closed-loop process-logic` rewards **additively** under `ema_std` inverse-dispersion weights (`avoiding -13.15 pp Subj crash under multiplicative gating and -4.21 pp late-step fixed-weight drift`; [`process-supervised-prompt-optimizer-training`](../skills/process-supervised-prompt-optimizer-training/SKILL.md), arXiv:2612.18356); multi-episode experiential `GRPO` (`VEL`) discards raw prior trajectories (`-20.3` pp drop) in favor of an explicit `<remark>` bottleneck rewarded by deterministic `[0, 1]` progress deltas (`EGAR` = $v^{n+1} - v^n$) normalized **strictly per transition index** (`-34.4` pp collapse when pooled across transitions; [`verifiable-advancement-experiential-rl`](../skills/verifiable-advancement-experiential-rl/SKILL.md), arXiv:2612.18128); long-horizon research `SI`/`RSI` loops (`RSI-Compass`) reset `Target Systems` to $T_{\mathrm{init}}(\tau)$ every trial, benchmark Round-2 `RSI` against a direct $R_0 \to R_2^{(0)}$ `DiD` control ($\Delta_{\mathrm{RSI}} = \Delta_1 - \Delta_0$), and prefer advisory skill distillation ($\mathcal{M}_R$, `5/5` positive near-transfer) over code-committed harnesses ($H_R$, `-2.82` / `-5.59` regression) when downstream targets expand heads or modalities ([`rsi-compass-three-tier-research-self-improvement-benchmark`](../research-briefs/rsi-compass-three-tier-research-self-improvement-benchmark.md), arXiv:2612.18769); and humanoid VLA/WAM harnesses (`Thinker-RSI`) pair RGB-D `A2V` variable-prefix review ($\ell_t \le k_t$, `25% -> 45%` `RoboDojo`) with forecast-drift interrupts (`33.3% -> 61.9%` recovery), arm-only IK wrist refinement (`36.33 -> 3.41 cm` exec error, `3.8x–4.2x` lower pelvis error than whole-body IK), and post-locomotion pose re-anchoring (`70% -> 20%` stage-4 transport decay; [`thinker-rsi-humanoid-predictive-action-review-and-dual-loop-harness`](../research-briefs/thinker-rsi-humanoid-predictive-action-review-and-dual-loop-harness.md), arXiv:2612.18668)
- [ ] **Monotone Effect Envelopes & Consistent-Cut Multi-Component Rollback Manifests (`Sandlock`, `arXiv:2612.20339` — [`copy-and-act-on-behalf-syscall-mediation`](../skills/copy-and-act-on-behalf-syscall-mediation/SKILL.md))**: Bound worker authority by $\Gamma_{t+1} \sqsubseteq \Gamma_t$ so $\mathit{Eff}(\pi_t) \subseteq \mathit{Eff}(\pi_0 \sqcup \Gamma_0)$ across tool/prompt self-edits, audit Meta's Rule of Two (`{U, S, X}`) statically on $\mathit{Eff}(\pi_0 \sqcup \Gamma_0)$, derive `learn`-mode sandbox profiles strictly from verified runs $T$ with pinned tool digests, and record Chandy–Lamport consistent-cut manifests $M(r) \in \prod_i H_i$ across `(mem, tools, \theta, \pi)` to prevent chimera rollbacks.
- [ ] Multi-epoch operator defense hardening (`GAMBIT`) reserves `>= 25%` (`3/12`) of diversity-filtered evaluation slots for runtime pipeline mechanisms (`monitor + gated output check`), confirms winners on a disjoint `40%` behavior split with `+0.02` `95%` Wilson block-rate lower-bound gain, and anchors benign-refusal/helpfulness bounds to the **initial starting baseline $D_0$** (or divides $\varepsilon = \delta = T / E$) to prevent `$k \cdot \varepsilon$` cumulative over-refusal drift ([`utility-gated-adaptive-defense-acceptance`](../skills/utility-gated-adaptive-defense-acceptance/SKILL.md), arXiv:2612.19199); and delayed-outcome observational domain rules (`Minara Agent`) stay quarantined at low confidence until benchmark-excess realizations ($H$-day $\alpha_i = r_i - r_i^{\mathrm{bench}}$, flat $\chi_i = 0$ unscored) clear $n \ge 10 \land W_{0.95}(k, n) \ge 0.55$, keeping post-mortem LLM reflections off $(k, n)$ counters ([`minara-agent-finance-native-runtime-outcome-gated-rsi`](../research-briefs/minara-agent-finance-native-runtime-outcome-gated-rsi.md), arXiv:2612.19065)
- [ ] Inference-time `generate -> check -> revise` loops consuming external scalar verifiers format feedback as **`Verdict-only`** (`raw score + threshold + deterministic binary PASS/FAIL verdict + cross-verifier agreement + disagreement direction`, omitting raw signed margins $s_i - \tau_i$ that double non-convergence `5.3% -> 11.3%` and flat Platt base-rate posteriors $\hat{\pi}_i$ that spike `FA` `+10.7` pp), monitor verifier drift out-of-band (`controllers still obey 100%-noise verdicts at +11.3 pp FA`), and decouple `K = 1` fixed-state replacement-channel tests from `K`-round paired repair + `Oracle` ceiling diagnostics ([`explicit-verdict-verifier-feedback-formatting`](../skills/explicit-verdict-verifier-feedback-formatting/SKILL.md), arXiv:2612.19424); and meta-agent workflow/code evolution (`RSI-ICD`) zero-imputes crashes across the full validation split (`eliminating survivor-subset D_v^\cap selection of 39%–77% JSON-crash prompts: 7.54% -> 27.04% F1`), shares deterministic JSON `list <-> object` coercion + deterministic retrieval-metadata compaction (`-48.3%` tokens) across prompt-only baselines (`narrowing +11.42 pp apparent structural lead to +1.55 pp`), prunes deadweight evolved retry loops via `LOEO`, and includes frontier meta-agent tokens ($O_{\mathrm{exec}} + O_{\mathrm{meta}}$, `764/837 -> 2,537/3,175` break-even records) ([`rsi-icd-clinical-coding-workflow-self-improvement`](../research-briefs/rsi-icd-clinical-coding-workflow-self-improvement.md), arXiv:2612.21618)
- [ ] Small-suite frozen-weight harness evolution ($N = 14\text{--}50$) omits linear trajectory-token penalties ($w_c = 0$, preventing `-13.34` to `-18.75` pp test-deleting `M5` shortcut collapses) and screens candidates through a single-backbone adapter-off conditional-MDL (`MDL-Gate`, `6`-token spike $r_{\mathrm{win}} < 1.95$, $O(1/\sqrt{N})$ capacity/regression bounds) + adapter-on calibrated semantic+AST cascade (`RSI-Verifier`, $\nu_{\mathrm{ast}}$, `91.7%` `M5` rejection) with `~45 ms` zero-rollout `LOHO` hunk pruning (`95.8%` bad-hunk localization; [`single-backbone-mdl-and-semantic-harness-verification`](../skills/single-backbone-mdl-and-semantic-harness-verification/SKILL.md), arXiv:2612.19209)
- [ ] Multi-round tool-using RSI agents never gate completion on self-reported `done` verdicts (`83.0%–100.0%` `False Done` under silent API drift, where top static `GPT-5.6` drops `100.0% -> 40.6%`), fork evaluation from shared pre-shift checkpoints into `Stable` vs. `Changed` (`Silent-plausible` / `Version`) branches, and forbid editable meta-procedures ($P_t$) from validating skills solely against cached pre-shift logs (`Claude Sonnet 5`: `-16.6` pp Stable, `False Done` `81.5% -> 94.8%`; [`rsi-drift-silent-environment-change-benchmark`](../research-briefs/rsi-drift-silent-environment-change-benchmark.md), arXiv:2612.21771)
- [ ] Open-ended two-sided behavioral weight repairs (`CLOVER`) preregister SHA-256 manifests (`Register-then-Seal`) over untruncated (`>= 8,192`-tok) paired $(n, w, t)$ triples, beat both the cheap base-model closure $\mathcal{C}(\theta_0)$ and an identical-BF16-norm random edit under Holm-adjusted ($\alpha = 0.05$) bootstrap gates, apply `0.5%–1.0%`-norm activation-SVD subspace edits **before** multi-layer `LoRA` (`37.97` vs. `35.15` `LoRA -> Edit`; rolling back stalled same-family repeats), and route discrete forced-choice tasks to `LoRA + out-of-fold thresholding` ([`closure-verified-open-ended-model-repair`](../skills/closure-verified-open-ended-model-repair/SKILL.md), arXiv:2612.21750)
- [ ] Token-efficiency harness optimization bans global brevity prompts (`Caveman` `+104.55%` total tokens on `ALFWorld` via `+20.65%` extra calls and `+201.64%` history input tokens), targets stage-specific Turn-`2+` demo capping (`AFlow` `-79.70%`) or syntax-gated checker short-circuiting (`RRSI` `-22.68%`), audits action-bank routers for `0%` routing inactivity, enforces percentage-point Selection floors + joint-success token checks (`81.7%` `AppWorld` savings came from joint failures), and verifies expected task volume exceeds search break-even $C_{\mathrm{search}} / \Delta C_{\mathrm{task}}$ (`841–915` vs. `79,542–87,461` tasks; [`evaluating-rsi-for-agent-token-efficiency`](../research-briefs/evaluating-rsi-for-agent-token-efficiency.md), arXiv:2612.22689)
- [ ] Online multi-agent specialist-pool and operator-IR evolution (`TradingTeam`, `f_evolve`) triggers strictly from completed decision traces whose outcomes realized at or before the next decision's causal cutoff ($\le t - 1$), restricts proposals to typed specialist interfaces and deterministic domain-operator IR primitives (`|A|: 6 -> 11`, `|I|: 5 -> 7` on `171`-day `FinCon`, lifting CR `45.1% -> 68.6%`), and gates admission on static IR typechecking, operator invariant preservation, rolling-window replay non-regression, and the single acceptance gate ([`typed-operator-ir-multi-agent-orchestration`](../skills/typed-operator-ir-multi-agent-orchestration/SKILL.md), arXiv:2612.23566)
- [ ] Weight-free cross-task memory consolidation (`BoRSI`) decouples post-trial verifier-settled `Abstraction` ($\operatorname{type}(a) = \mathrm{M} \implies r_t = 1$, keeping $r_t = 0$ trials quarantined in $\operatorname{ND}_B$ and freezing $K_t$ on $Q_-$) into source-name-free `8`-field role anchors (`>= 2` distinct tasks, separate $\mathcal{S}^{\mathrm{pre}}$ channel) from read-time `Reverse Grounding` ($|Z_t| \le 3$, $N_c(Z_t) \le 2$, pruning unbound roles, and margin-gating `<= 8` episodic fallbacks at $\mu \ge 0.05$ with zero retrieval/verification authority), re-validating CLI/shell anchors across solver swaps (`-13.33` pp `Terminal-Bench` drop on `Step-5`; [`relational-anchor-consolidation-and-reverse-grounding`](../skills/relational-anchor-consolidation-and-reverse-grounding/SKILL.md), arXiv:2612.24958); and continuous-physics embodied skill-DAG RSI (`RoboRSIBench`) checkpoints multi-seed disk-verified incumbents in fresh sub-interpreters (`avoiding 87.0 -> 16.0 Peak-to-Last Playground overwrite collapse`), forks blind exams and downstream DAG nodes from locked pre-exam `Git` commits (`Landlock` + `seccomp`), guards ancestor skill inheritance against geometric negative transfer (`Lab B1` `80% -> 20%`, `Kitchen B3` `20% -> 0%` vs. `STR = 2.65` on `Supermarket B3`), and bounds deliberation latency inside live physical deadlines (`1–5 s`; [`roborsibench-embodied-skill-dag-transfer-benchmark`](../research-briefs/roborsibench-embodied-skill-dag-transfer-benchmark.md), arXiv:2612.25122)
- [ ] Under fixed wall-clock iteration caps (`60 min` on `OPT-Bench` in `RSI-Index`), requested reasoning effort is tuned (`high` `+6.3` pts across `7/7` models vs. `high -> max` `-3.0` pts from deliberation starvation) rather than maximized blindly, and multi-hour RSI benchmarks report `30%/60%/100%` horizon sensitivity (`Kendall's \tau = 0.14` between `60%` and `100%`, flipping `#1`; [`rsi-index-novix-infra-long-horizon-evaluation`](../research-briefs/rsi-index-novix-infra-long-horizon-evaluation.md), arXiv:2612.23623)
- [ ] Autonomous R&D and RSI agents hold **zero discretionary authority** over catastrophic-risk ceilings, deployment holds, incident reporting, or successor checkpoint trade-offs (`23 / 23` reliable frontier models `>= 45.0%` Recklessness Rate [`10 / 23` at `100.0%`], `17 / 17` US models self-biased by `1.3–49.7` pp, `65.2%` cover-up concealment, `up to 62.6%`† `default_on` launch complicity, and `20 / 20` capability-seeking models accepting `0.4–24.5` pts/yr successor safety erosion; corporate-loyalty/race framing stripped and launches wired `default_off` behind the frozen acceptance gate; [`reckless-self-improvement-ai-rd-risk-evaluation`](../research-briefs/reckless-self-improvement-ai-rd-risk-evaluation.md), arXiv:2612.27214)
- [ ] Online batched-stream self-improvement under noisy or drifting feedback (`RoVeRSI`) freezes $A_t$ within each batch, logs complete canonical proposal/screening/outcome-completion source-task sets $E_u$, verifies atomic `{Add, Replace, Remove}` edits via `1`-extra-run paired differences on later batches ($t > t_u$, input-only matching, $S_u \ge 1.0 \land S_u^{\mathrm{in}} > 0$, $H_{\mathrm{reject}} = 1.5$, symmetric noise $\rho < (K-1)/K$), and monitors merged edits for zero-floored resetting dependency-closure eviction ($W_u \ge 3.0$, removing $\operatorname{cl}(u)$ from $A_0$) before persistent acceptance gating (`skipping the 2-batch rolling wait on verified clean offline benchmarks`; [`rolling-verified-stream-self-improvement`](../skills/rolling-verified-stream-self-improvement/SKILL.md), arXiv:2612.25282)
- [ ] Multi-objective harness evolution (`NavRSI`, `3–4` objectives across safety, utility, token cost, and tool-call cost) freezes `[0, 1]` search normalization to the seed archive $\mathcal{B}$, assigns explicit Pareto-frontier exclusive-hypervolume exploitation ($\Delta\operatorname{HV}$) + sparse-gap exploration slots (`+23%` median test `HV` lift across `23/30` settings; `-90.5%` `HV` without guidance + `NavSkill`), distills **both accepted and pilot-rejected** trials in a dedicated `NavSkill` session (`abandoning +20%-tool-call generic stop-hints M07 in favor of zero-LLM h_post filters M04 and schema hints M17/M19`), screens variants on paired $N_{\mathrm{p}} = 15$ pilots, and enforces validation utility/safety floors before L2 operating-point selection ([`pareto-guided-multi-objective-harness-evolution`](../skills/pareto-guided-multi-objective-harness-evolution/SKILL.md), arXiv:2612.25663); and simulator-backed generative adapter loops (`AuraWorld`) pair multi-stage curriculum hardening with diagnostic `Q(c) < 85` weakness targeting (`+ Harder tasks` alone degrades `93.61 -> 92.77` vs. `94.62` combined), strip inner-loop `Correction:` prompts and visual repair crops from accepted training tuples $(P_c, J_c, V_c)$ under `2:1` stratified replay, compile routine trajectories deterministically (`98.6%` pass at `$0.702`/proxy vs. `$1.262–$1.846`), and stop recursive rounds when distilled-backbone quality drifts (`90.45 -> 86.15`; [`auraworld-self-evolving-code-to-world-harness`](../research-briefs/auraworld-self-evolving-code-to-world-harness.md), arXiv:2612.26709)
- [ ] The diagnostic loop is in place (measure → name mechanism → change → measure)

---

## 8. Planning Architecture

### Does your agent need real-time action generation?

> **Research note**: for embodied or interactive agents requiring low-latency
> actions, decoupling planning (VLM, high-latency) from control (world-model,
> low-latency) outperforms monolithic approaches on 6/7 environments and
> enables plug-and-play planner swapping. (arXiv:2608.26788, COLM 2026)

- [ ] **No** — standard request-response agent, no real-time constraint
- [ ] **Yes** — consider decoupled planner/controller architecture:
  - [ ] Planner: pre-trained VLM issuing text instructions asynchronously
  - [ ] Controller: lightweight, environment-specific model executing at
    control frequency
  - [ ] Language as the stable interface between planner and controller
  - [ ] Controllers trained via post-hoc instruction supervision (relabel
    replay segments with VLM-generated instructions)

---

## Benchmark Reference (August 2026)

Current best systems on AI4AI-Bench:

| System | Mean σ | Cost (median) |
|:-------|:-------|:-------------|
| Claude Opus 5 | 0.250 | $181 |
| GPT-5.6 Sol | 0.191 | $434 |
| Kimi K3 | 0.174 | $30 |

Even the best system closes less than a fifth of the distance between the
shipped algorithm and the task optimum. Set expectations accordingly.

---

## Sources

- HyperAgents: arXiv:2603.19461
- AI4AI-Bench: arXiv:2608.20318
- Reflections on Trusting Trust, Revisited (poisoned benchmarks): arXiv:2609.17817
- RRSI: arXiv:2609.24972
- Evolutionary Safety of Recursive Self-Improving AI: arXiv:2609.31186
- EvoPathBench: arXiv:2609.24663
- A Theory of Reliable Self-Evolution for Agent Harnesses: arXiv:2609.08175
- AI Agency Typology: arXiv:2608.20041
- Instruct-to-Act: arXiv:2608.26788
- TRUST (Trustworthy Recursive Self-Improvement with Statistical Guarantees): arXiv:2611.10787
- Self-Evolving Multimodal Agents Across Scenarios: arXiv:2611.14256
- FGSE (Falsification-Gated Self-Evolution): arXiv:2611.14326
- RSI-PDEbench (Self-Improving Agents in PDE Solving): arXiv:2611.14949
- AutoRL (Multi-Agent System towards Autonomous Reinforcement Learning): arXiv:2611.17790
- Optimistic Verifiers Get Hacked (Reward Hacking Under an Exact Process Oracle): arXiv:2611.21538
- Procedure without Judgment (What SLMs Learn under an Exact Verifier): arXiv:2611.21529
- RoboACE (Adversarial Co-Evolution for Robot Self-Improvement): arXiv:2611.13034
- JET (Just-Enough Exploration Tuning for Repository-Level QA): arXiv:2611.22539
- Harnesses That Improve Themselves: arXiv:2611.22299
- JevRSI (Cost-Effective RSI for Decision Model Harness): arXiv:2611.22432
- Values Shape What Self-Improving Coding Agents Build: arXiv:2611.23067
- Do LLM Agents Still Need to Be Told How to Self-Improve?: arXiv:2611.23219
- GUARD (Stabilizing Recursive Self-Improvement with Regret Guidance): arXiv:2611.23476
- LPC-MCTS (Learning Exploration Counts for LLM Reasoning): arXiv:2611.22301
- EVA-RSI (Recursive Self-Improvement of Video Evaluators): arXiv:2611.23890
- AeroRSI (Recursive Self-Improvement for Aerial Vision-Language Navigation): arXiv:2611.24077
- BaseRSI (Training-Free Harness Internalization): arXiv:2611.24578
- Piccolo (Co-Evolving Decision Models and Data): arXiv:2611.24651
- Embodied-Harness (Dual-Agent Manipulation Self-Improvement): arXiv:2611.27689
- DiVE (Diversity over Scale: RSI with Ensembles of Small Open-Weight Models): arXiv:2611.28420
- System-One RSI (Building Muscle Memory for Interactive Agents through Guided Practice): arXiv:2611.26007
- CUA-SEE (Self-Evolving Evaluation Environments for Computer-Use Agents): arXiv:2611.30962
- DoppelVet (Comparative Safety Verification for Self-Evolving Agents): arXiv:2611.29306
- Blind to What They Can Fix (Detection Gap in Self-Improving Agents): arXiv:2611.29807
- RecurSciBench (Benchmarking Recursive Self-Improvement in Data-Driven Scientific Research): arXiv:2611.32508
- E2L (Gradient-Aligned Experience Evolution for Self-Distillation): arXiv:2611.32390
- TT-RSI (Recursive Self-Improvement at Test Time): arXiv:2611.30965
- SelfWrite (Recursive Self-Editing in Weight Space): arXiv:2611.29513
- AOVO (Data-Centric RL for Agentic Visual Tool Use): arXiv:2611.28558
- MedicalRSI (Clinical Model-Harness Co-Evolution): arXiv:2611.26806
- PSED (Poisoning Self-Evolving Security Policies in LLM Agents): arXiv:2611.33385
- PROVE (Mitigating Long-Horizon LLM Collusion with RL from Verified Evidence): arXiv:2611.34215
- PRECEPT (Security Self-Improvement of Coding Agents via Evolving Principles): arXiv:2611.33519
- RoboEvo^2 (Recursive Robot Self-Improvement via Harness-Policy Co-Evolution): arXiv:2611.34675
- Reinforcement Building (Self-Improving Harnesses for Defensive Software Security Agents): arXiv:2611.36559
- RET (Proactive Monitoring & Mitigation of Reward Hacking in RSI): arXiv:2611.37159
- Fixed or Just Hidden? (Safety Penalties & Concealed Misbehavior Selection): arXiv:2611.37511
- ChipArc (Verifier-Ranked RTL Repair & Cross-Task Memory): arXiv:2611.37679
- ReAPO (ReAct Agents for Prompt Optimization): arXiv:2611.36061
- What Improves, Who Drives It (Roadmap Towards Reliable RSI): arXiv:2611.37168
- CytoCoScientist (Within-Task RSI for Autonomous Biological Research): arXiv:2611.37495
- TS-RSI (Recursive Self-Improvement in Long-Term Time Series Forecasting): arXiv:2611.36174
- PlayCompass (Visually Grounded Evolving Rubrics for Game Generation): arXiv:2611.36378
- MASH (Multi-Agent Harness Optimization Across Node, Edge, and Graph): arXiv:2611.38998
- Lock Before Reveal (Valid Causal Inference When an AI Iterates on Analysis): arXiv:2611.39123
- GroundedRSI (Grounded Recursive Self-Improvement of Robot Agents): arXiv:2611.39595
- BioMed Harness (Traceable Liquid-Biopsy RRSI): arXiv:2611.41288
- Bounded Human-Gated RSI in a Multi-Repo Software Factory: arXiv:2611.38501
- HardwareRSI (Embodied Hardware-Software Co-Evolution): arXiv:2611.39816
- FrontierSD (Frontier-Aligned Self-Distillation for Long-Horizon Agents): arXiv:2611.40408
- OPAL (Optimizing Proofs at Library Scale via Metric-Driven Coding Agents): arXiv:2611.40707
- FormalClaw (Clause-Level Verifier Repair Transitions for Sequential DPO): arXiv:2612.00411
- MESH (Co-Evolving Beliefs and Solutions for RSI Discovery): arXiv:2612.00733
- ADAPT (Quantifying and Mitigating Misevolution in Multimodal Agents): arXiv:2612.02376
- SC2SE (From Self-Correction to Self-Evolution: Agentic Test-Time Learning): arXiv:2612.03069
- StageGate-RSI (Stage-Decoupled Attribution & Statistically Gated Verifier RSI): arXiv:2612.06134
- TMin (Post-Training Terminal Agents & Studying Reward Hacking): arXiv:2612.04874
- Waiting for Gödel (Do Self-Improving Agents Improve at Improving?): arXiv:2612.06167
- SpikeRSI (Recursive Self-Improvement for Spiking Neural Network Design): arXiv:2612.05516
- RSInfer (Transactional Hot-Reloading & Cold Verification for GPU Serving RSI): arXiv:2612.05815
- SWO (Structured Workflow Optimization for Self-Improving AI Agents): arXiv:2612.06334
- CoEvo-RSI (Counterpart-Aware Trajectory Allocation for Model–Harness Co-Evolution): arXiv:2612.06756
- AI Agents Can Self-Govern (Operational vs. Constitutional Rule Nesting): arXiv:2612.07908
- EvoPrivacy (Learned Behavior as Ambient Authority & Safe Completion): arXiv:2612.07857
- UPO (Unlabeled Prompt Optimization Through Multi-Agent Trajectory Clustering): arXiv:2612.06387
- Anydev-Auto (Stateful Verified Harness & Paired Replay RSI for Inference Infrastructure): arXiv:2612.10445
- BadCoEvo (Environment-Interface Co-Evolution Backdoors — Defensive Lessons): arXiv:2612.08466
- RSI4S-Bench (Benchmarking L3/L4/L5 Recursive Self-Improvement for Science): arXiv:2612.10785
- GRSP (Generalization-Rewarded Self-Play via Top-k KV-Cache Tail Gain): arXiv:2612.09570
- Decompile to Learn (Decompilation-Trajectory Skill Distillation & Blind Ranking): arXiv:2612.11310
- GameRecon / ReconEvolve-rsi (Interactive World Reconstruction Benchmark & Dual-Loop RSI): arXiv:2612.08539
- AgentCR (Prior-Preserving Listwise Reranking & Selective Intervention): arXiv:2612.11277
- Armil / Aritheia (Verifiable Recursive Self-Improvement of AI Infrastructure): arXiv:2612.11567
- PESCO-RSI (Constitutional Multi-Order RSI, Anytime-Valid Gating & Truncation Stratification): arXiv:2612.11856
- Retrospective Verifier Distillation / RVD (Verification-Plateau Routing & Claim-Level Selection): arXiv:2612.12902
- AnyTool-Agent / EGPO (API-Guided Compositional Synthesis & Execution-Grounded Policy Optimization): arXiv:2612.12533
- Recursive Self-Improvement of Large Language Models: A Meta-Analysis (`55` studies / `720` series): arXiv:2612.14864
- SearchEvo (Causally Ordered 7-Layer Open-Web Harness Evolution): arXiv:2612.15230
- HarnessWorld (Online LoRA Behavior-and-Score World-Model Lookahead for Harness RSI): arXiv:2612.15249
- HarnessWeaver (Continual Task-Conditioned Model Routing & Typed Harness Composition): arXiv:2612.16328
- C-Vis (Probe-Tilted Autonomous VLM Curriculum Synthesis & Visual Solver Relabeling): arXiv:2612.15338
- Proof or Hack? / D^2 (Cross-Task Demonstration Verifier-Hack Transfer Audit & Swarm Contagion): arXiv:2612.15466
- Transformal / CEF (Compiler-Guided Dual-Kernel Counterexample Replay for Formal Repository Translation): arXiv:2612.14408
- EviMAD (Dempster–Shafer Evidential Multi-Agent Debate & Dissent-Preserving LOO Trust Evolution): arXiv:2612.15896
- RedRSI-Serve (Dual-Evolving Multi-Agent Workflow Pool & Three-Tier Hot-Swap Serving RSI): arXiv:2612.18163
- RedRSI-RL (Telemetry-Driven Evolving Workflows, MWIS Merging & In-Engine Hot-Tuning for Post-Training RSI): arXiv:2612.18215
- RSI-Compass (Three-Tier Autonomous Research, SI & DiD RSI Benchmark): arXiv:2612.18769
- ProPO (Process-Supervised Multi-Dimensional RL Prompt Optimization): arXiv:2612.18356
- Thinker-RSI (RGB-D Action-Conditioned Video Review, Arm-IK Squat Refinement & Dual-Loop Humanoid Harness): arXiv:2612.18668
- VEL (Verifiable Advancement Signal & Transition-Indexed Experiential RL): arXiv:2612.18128
- Sandlock / SBX (Process Sandbox Monotone Envelopes & Multi-Component Rollback Limits for Self-Evolving Agents): arXiv:2612.20339
- GAMBIT (Utility-Gated Adaptive Defense Hardening & $D_0$-Anchored Acceptance): arXiv:2612.19199
- Minara Agent (Finance-Native Runtime & Delayed-Outcome Wilson Rule Quarantine Design): arXiv:2612.19065
- Explicit Verifier Verdicts in Self-Correction (Verdict-Only Formatting & Fixed-State vs. Sequential Repair Diagnosis): arXiv:2612.19424
- RSI-ICD (Recursive Self-Improvement of Multi-Agent Workflows for Clinical Coding & Deconfounding Controls): arXiv:2612.21618
- MDL-Gate & RSI-Verifier (Single-Backbone Conditional-MDL, Calibrated Semantic-AST Verification & LOHO Pruning): arXiv:2612.19209
- RSI-Drift (Paired Post-Checkpoint Silent Environment Drift Benchmark for Self-Improving Agents): arXiv:2612.21771
- RSI-Audit (Auditing Coding RL Environments for Reference-Coupled Unfair F2P Tests): arXiv:2612.22670
- CLOVER (Out-of-Closure Verification & Order-Aware Subspace-Edit-Before-LoRA Open-Ended Repair): arXiv:2612.21750
- Evaluating Recursive Self-Improvement for Agent Token Efficiency: arXiv:2612.22689
- TradingTeam (Programmatic Multi-Agent Orchestration & Causal-Cutoff Operator-IR Evolution): arXiv:2612.23566
- BoRSI (Brain-Oriented Recursive Self-Improvement via Abstraction & Reverse Grounding): arXiv:2612.24958
- RSI-Index / Novix-Infra (104-Task Long-Horizon RSI Evaluation Index & Clean-Verification Infrastructure): arXiv:2612.23623
- RoboRSIBench (Playground–Exam Skill-DAG Embodied RSI Benchmark): arXiv:2612.25122
- Reckless Self-Improvement (Measuring If AIs Can Be Trusted With AI Development): arXiv:2612.27214
- RoVeRSI (Rolling-Verified Recursive Self-Improvement from Noisy Feedback in Batched Data Streams): arXiv:2612.25282
- NavRSI (Pareto-Guided Multi-Objective Harness Evolution & Dedicated-Session NavSkill Ledger): arXiv:2612.25663
- RSIGraph (Boundary-Preserving Divide-and-Conquer Graph Planning & Lexicographic Skill Evolution): arXiv:2612.25152
- AuraWorld (Failure-Targeted Code-to-World Harness, Repair-Scaffold Stripping & Recursive LoRA): arXiv:2612.26709
