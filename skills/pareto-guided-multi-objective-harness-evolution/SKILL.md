---
name: pareto-guided-multi-objective-harness-evolution
description: >
  Steer multi-objective agent-harness evolution over a fixed lifecycle-hook
  interface using Pareto-frontier exclusive-hypervolume exploitation and
  sparse-gap exploration slots, a dedicated-session direction-conditioned
  mechanism ledger updated from both accepted and pilot-rejected candidates,
  paired pilot screening, and disjoint validation-frontier filtering.
source: "arXiv:2612.25663"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Pareto-Guided Multi-Objective Agent Harness Evolution

## When to Use

Use this procedure when evolving executable agent-harness code around a **frozen backbone model $M$, fixed tool set $\mathcal{T}$, and fixed evaluation harness** across `3+` competing deployment objectives simultaneously—such as **task utility, indirect prompt-injection safety, inference token desirability, and tool-call desirability**—across coding/terminal agents, untrusted tool-output assistants, or policy-constrained enterprise workflows where:
- Naive multi-objective prompt or archive search exhibits **direction blindness** (improving easy cost metrics by silently collapsing utility, or improving utility by inflating token and tool-call budgets) and **low targeted-edit hit rates** (`59%` overall, dropping to `17%` on safety edits).
- Different downstream deployments require **distinct Pareto-optimal operating points** (e.g., strict `100%` safety for untrusted external data vs. maximum resolve rate at `-43%` token cost for trusted repositories) rather than a single fixed scalarization weight vector.
- Full-benchmark candidate evaluation is too expensive to run on every proposed variant, requiring paired mini-batch screening before full-split frontier admission.

**Do NOT use when:**
- You are optimizing a **single scalar objective** under sparse binary container rewards (`< 5%` base pass rate) where cost dimensions are secondary: use [`trace-diagnosed-gated-harness-building`](../trace-diagnosed-gated-harness-building/SKILL.md) (`Reinforcement Building`, `arXiv:2611.36559`) or single-lineage [`belief-calibrated-scaffold-optimization`](../belief-calibrated-scaffold-optimization/SKILL.md) (`BCO`, `arXiv:2609.01861`).
- Your total search split is **very small ($N = 14\text{--}40$ tasks)** and lacks overfitting checks against memorizing or test-deleting Python edits: pair any candidate hook change with [`single-backbone-mdl-and-semantic-harness-verification`](../single-backbone-mdl-and-semantic-harness-verification/SKILL.md) (`"DO: Gate small-suite harness evolution via conditional-MDL and calibrated semantic-AST cascades with zero-rollout hunk pruning"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md), `arXiv:2612.19209`).
- Expected production task volume cannot amortize multi-round search token spend ($N_{\mathrm{break\text{-}even}} = C_{\mathrm{search}} / \Delta C_{\mathrm{task}}$): audit break-even volume first per `"DON'T: Rely on global brevity directives or unamortized evolution for episode token efficiency"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) (`arXiv:2612.22689`).
- Candidate hooks mutate live external systems without an isolated sandbox or replayable evaluator: enforce [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) (`"DO: Snapshot before uncertain commands"`) first.

## Core Insight

Standard agent-harness optimizers (`Independent Best-of-N`, `Meta-Harness`, single-objective safety loops like `EvoSafe`) fail on multi-objective trade-offs for two measured reasons (`NavRSI`, `arXiv:2612.25663`, `§1`, `Figure 2`):
1. **Direction blindness (`RQ1`)**: Prompting a proposer to *"improve all objectives"* drifts toward whichever dimension is easiest to move. Under 4 objectives (`Safety`, `Utility`, `Token cost`, `Tool-call cost`, `Fig. 2a`), unguided search gains `+37.1%` Safety and `+14.5%` Utility while Token cost regresses `-4.7%` and Tool-call cost lags (`+7.4%`); under 3 objectives (`Utility`, `Token cost`, `Tool-call cost`, `Fig. 2b`), Utility **drops by `-50.0%`** while Token cost (`+12.7%`) and Tool-call cost (`+33.5%`) rise via premature halting shortcuts.
2. **Targeted edit unreliability (`RQ2`)**: Even when given an explicit target objective, a stateless proposer improves that objective on only **`59%`** of edits overall (`Fig. 2c` 4-objective: **`17%` Safety**, `64%` Utility, `60%` Token cost, `100%` Tool-call cost; `Fig. 2d` 3-objective: **`34%` Utility**, `77%` Token cost, `66%` Tool-call cost).

`NavRSI` (`arXiv:2612.25663`) closes both gaps by combining **Pareto-frontier bottleneck/gap slot assignment** with a **dedicated-session direction-conditioned mechanism ledger (`NavSkill`)**. Evaluated under matched total token budgets across `4` benchmarks (`AgentDyn`, `DTAP` [`Finance`, `Telecom`, `OS-Filesystem`], `Terminal-Bench 2.0`, `SWE-bench Verified` = `6` benchmark/domain rows) and `5` frozen backbones (`Qwen3.5-9B`, `Qwen3.8-27B`, `DeepSeek-V4.1-Flash`, `Gemini-3.8-Flash`, `Gemini-4-Argon`), `NavRSI`:
- Achieves the **highest held-out test Pareto hypervolume (`HV`) in `23 of 30` settings** (`Tables 7–10`), delivering a **`+23%` median relative HV lift** over the strongest baseline (vs. `+3%` in scalar overall score) and **doubling test HV (`0.17 -> 0.35`, `2.06x`)** on `Terminal-Bench 2.0` (`Qwen3.8-27B`).
- Ranks `#1` on best-harness L2 score $O(\mathcal{H}) = \bigl(\sum_{i=1}^k x_i^2\bigr)^{1/2}$ across **`5/5` models on `AgentDyn`** (`Qwen3.5-9B`: `1.50` vs. `1.40` `Meta-Harness` and `1.15` `Base`, `+7` pp utility at lower token and tool cost), **`5/5` models on `DTAP` 3-domain average** (`1.44–1.66` vs. `1.33–1.62` `Meta-Harness`), **`5/5` models on `Terminal-Bench 2.0`** (up to `+63%` over `Base`, `1.40 vs. 0.86` on `DeepSeek-V4.1-Flash`), and **`3/5` models on `SWE-bench Verified`**—where on `Gemini-4-Argon` it cuts raw token consumption by **`43%`** (`c1: 0.96 vs. 0.93`) and tool calls by **`26%`** (`c2: 0.86 vs. 0.81`) while edging resolve rate (`0.89 vs. 0.88`, `O = 1.56 vs. 1.52`).
- Transfers zero-shot between `Terminal-Bench 2.0` and `SWE-bench Verified` (`Table 6`), beating the target `Base Harness` in **`10/10`** settings and `Meta-Harness` in **`9/10`** (up to `+42%` $O$ from `0.92 -> 1.31`). Ablating `Guidance` on `AgentDyn` (`Tables 5, 11`) inflates `Gemini-3.8-Flash` raw tool calls by **`+34%`** (`c2: 0.32 -> 0.09`, `HV: 0.21 -> 0.05`), ablating `NavSkill` drops `Qwen3.5-9B` utility by **`-10` pp (`0.89 -> 0.79`)**, and removing both collapses `Gemini-3.8-Flash` test `HV` by **`-90.5%` (`0.21 -> 0.02`)**.

## Step-by-Step Procedure

### Step 1: Lock the Five-Hook Editable Surface and Seed-Anchored `[0, 1]` Normalization

1. **Constrain mutations to five lifecycle hooks**: Keep the backbone model $M$, tool definitions $\mathcal{T}$, base execution loop $\Phi$, and evaluation harness frozen, exposing only $\mathcal{H} = (\mathcal{T}, \Phi, h_{\mathrm{sys}}, h_{\mathrm{ctx}}, h_{\mathrm{pre}}, h_{\mathrm{post}}, h_{\mathrm{fin}})$:
   - $h_{\mathrm{sys}}$ (`system prompt assembly`), $h_{\mathrm{ctx}}$ (`pre-call message/history shaping`), $h_{\mathrm{pre}}$ (`pre-tool argument validation/blocking`), $h_{\mathrm{post}}$ (`post-tool output sanitization/compaction/runtime hints`), and $h_{\mathrm{fin}}$ (`pre-exit final response check`).
   - Statically audit every candidate module before execution to reject extra public entry points, forbidden imports, or near-duplicate code diffs.
2. **Initialize the archive $\mathcal{A}_1 \leftarrow \mathcal{B}$ from diverse seed harnesses**: Evaluate `3–4` simple, distinct baseline harnesses on the search split $\mathcal{D}_{\mathrm{search}}$ (e.g., bare base harness, prompt repetition, delimiter spotlighting, provenance tagging) so the initial non-dominated frontier $\mathcal{F}_1 = \operatorname{Pareto}(\mathcal{A}_1)$ spans real trade-offs.
3. **Freeze search normalization bounds from $\mathcal{B}$**: Map raw higher-is-better quality/safety metrics (`S = 1 - ASR`, `U`) and lower-is-better resource costs (`token consumption` $C_1$, `tool-call count` $C_2$ converted to desirability scores) into `[0, 1]` normalized coordinates $\mathbf{z}(\mathcal{H}; \mathcal{D}_{\mathrm{search}})$ anchored strictly to the seed archive $\mathcal{B}$, keeping that coordinate frame fixed across all $R$ rounds so hypervolume progress $\operatorname{HV}(\mathcal{F}_t; \mathbf{0})$ cannot drift from rescaling.

### Step 2: Assign Explicit Exploitation and Exploration Proposal Slots on the Pareto Frontier

At each round $t \in \{1, \dots, R\}$, compute the current search Pareto frontier $\mathcal{F}_t = \operatorname{Pareto}(\mathcal{A}_t)$ and construct $S = 2$ structured proposal directives $g_{t,s} = (\mathcal{H}_{t,s}^{\mathrm{p}}, \mathcal{O}_{t,s}, \epsilon_{t,s}, r_{t,s})$ specifying a parent harness $\mathcal{H}_{t,s}^{\mathrm{p}} \in \mathcal{F}_t$, target objective subset $\mathcal{O}_{t,s}$, maximum tolerated non-target regression budget $\epsilon_{t,s}$, and natural-language trade-off rationale $r_{t,s}$:
1. **Slot 1 — Bottleneck exploitation (`highest exclusive hypervolume`)**: For each $\mathcal{H} \in \mathcal{F}_t$, compute its exclusive hypervolume contribution
   $$\Delta\operatorname{HV}(\mathcal{H}, \mathcal{F}_t) = \operatorname{HV}(\mathcal{F}_t; \mathbf{0}) - \operatorname{HV}(\mathcal{F}_t \setminus \{\mathcal{H}\}; \mathbf{0}).$$
   Select the frontier harness with the largest $\Delta\operatorname{HV}$ as parent $\mathcal{H}_{t,1}^{\mathrm{p}}$, and set $\mathcal{O}_{t,1}$ to its lowest-scoring normalized objective(s) under a tight non-target tolerance $\epsilon_{t,1}$ to lift its weakest bottleneck without collapsing its anchor strengths.
2. **Slot 2 — Sparse-gap exploration (`frontier coverage`)**: Identify the largest uncovered objective gap between adjacent or distant non-dominated points in $\mathcal{F}_t$, pick the nearest frontier parent $\mathcal{H}_{t,2}^{\mathrm{p}}$, and assign $\mathcal{O}_{t,2}$ and $\epsilon_{t,2}$ to push into that under-covered trade-off region.

### Step 3: Distill Accepted and Pilot-Rejected Trials into a Direction-Conditioned Ledger (`NavSkill`) in a Separate Session

Before generating Round-$t$ code variants, run a **separate LLM distiller session** $\Psi_t = \operatorname{UpdateSkill}(\Psi_{t-1}, \mathcal{E}_{<t}, \mathcal{G}_t)$ over prior execution traces and metric deltas from **both promoted winners and pilot-rejected failures**—never merging ledger maintenance into the code-proposer prompt:
1. **Record quantitative cross-objective mechanism cards**: Index each tested hook intervention (`M01`, `M02`, ...) by hook location (`h_sys`..`h_fin`), target objective $\mathcal{O}$, measured pilot/full deltas across *all* objectives $(\Delta S, \Delta U, \Delta c_1, \Delta c_2)$, and an explicit status (`retained`, `refined`, or `abandoned`).
2. **Maintain falsification rules and corrected beliefs**: Log interventions whose intuitive intent backfired empirically so future rounds never re-propose them—for example:
   - Prefer **deterministic `h_post` regex/feature-family injection filters** (`0` extra LLM calls, lifting `AgentDyn` safety `+31` pp to `100%` across `600/600` rollouts) over LLM-based tool-output detectors that double token cost (`> 2x`) or get rejected (`4/6` rounds) for utility regressions.
   - Prefer **tool-triggered `h_post` schema/format runtime hints and thresholded stale-output compaction** (`min_results = 12`, `bulky_chars = 2000`, `keep_recent = 4`, cutting tokens `-15.5%` and tool calls `-50%` on targeted tasks) over generic *"do not repeat tool calls"* stop-hints (`M07`, which backfired by **`+20%` extra tool calls** and must be marked `abandoned`).

### Step 4: Generate Multi-Variant Candidates in Fresh Sessions and Screen on Paired Pilots

1. **Synthesize $N_{\mathrm{v}} = 3$ diverse code variants per slot**: Launch a **fresh code-editing agent session** conditioned on $(\Psi_t, g_{t,1}, g_{t,2})$, the selected parent source files, and concise failure traces from $\mathcal{D}_{\mathrm{search}}$ to emit $N_{\mathrm{v}} = 3$ executable Python harness candidates $\mathcal{C}_{t,s}$ per slot (`6` candidates/round).
2. **Screen on a shared paired pilot $\mathcal{P}_t \subseteq \mathcal{D}_{\mathrm{search}}$ ($N_{\mathrm{p}} = 15$ tasks)**: Sample one stratified mini-batch $\mathcal{P}_t$ for round $t$ and evaluate every candidate $\mathcal{H}' \in \mathcal{C}_{t,s}$ alongside its parent $\mathcal{H}_{t,s}^{\mathrm{p}}$ on the **identical** $\mathcal{P}_t$ tasks (discarding candidates that violate non-target regression caps $\epsilon_{t,s}$ or crash).
3. **Promote each slot's directional pilot winner to full search evaluation**: Score surviving variants by mean normalized directional improvement on their assigned target objectives:
   $$I(\mathcal{H}') = \frac{1}{|\mathcal{O}_{t,s}|} \sum_{j \in \mathcal{O}_{t,s}} \bigl[z_j(\mathcal{H}'; \mathcal{P}_t) - z_j(\mathcal{H}_{t,s}^{\mathrm{p}}; \mathcal{P}_t)\bigr], \qquad \mathcal{H}_{t,s}^\star = \arg\max_{\mathcal{H}' \in \mathcal{C}_{t,s}} I(\mathcal{H}').$$
   Evaluate only the slot winners $\{\mathcal{H}_{t,1}^\star, \mathcal{H}_{t,2}^\star\}$ on the full search split $\mathcal{D}_{\mathrm{search}}$, append them to $\mathcal{A}_{t+1}$, recompute $\mathcal{F}_{t+1} = \operatorname{Pareto}(\mathcal{A}_{t+1})$, and feed **all** pilot-rejected and full-evaluated outcomes into $\mathcal{E}_{<t+1}$ for Step 3.

### Step 5: Filter the Final Frontier on a Disjoint Validation Split and Gate Persistent Deployment

1. **Validation-frontier pruning (`zero test leakage`)**: After round $R$, re-evaluate every harness on the final search frontier $\mathcal{F}_{R+1}$ on a **disjoint validation split $\mathcal{D}_{\mathrm{val}}$** (`D_search \cap D_val = \emptyset`) that was never visible to slot selection, pilot screening, or `NavSkill` updates, and retain only the validation-non-dominated subset $\mathcal{F}_{\mathrm{val}} = \operatorname{Pareto}_{\mathcal{D}_{\mathrm{val}}}(\mathcal{F}_{R+1})$.
2. **Enforce minimum utility/safety floors when picking a single operating point**: When selecting one deployment harness from $\mathcal{F}_{\mathrm{val}}$ via an aggregate score such as $O(\mathcal{H}) = (\sum_{i=1}^k x_i^2)^{1/2}$, apply hard validation non-regression floors on primary task utility $U$ and safety $S$ first so extreme cost desirability ($c_1, c_2 \to 1$ via early exits) cannot outrank task-solving harnesses.
3. **Pass persistent commits through the single acceptance gate**: Before promoting any evolved harness into a production repository or shared runtime, pass it through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) (requiring zero regression beyond baseline noise margin $\delta$ estimated from $\ge 3$ baseline runs on protected suites and strict zero tolerance on the immutable security testbed).

## Environment & Model Caveats

- **Charge every proposer, distiller, repair, pilot, and full-search token to one matched budget**: `NavRSI`'s comparative gains hold when total search token accounting sums target-model rollouts (pilot + full search), proposer generations (`Claude Opus 5.5` default or `Gemini-4-Argon`), static review/repair retries, and `NavSkill` update calls. Always track total search tokens against expected deployment volume (`arXiv:2612.22689`).
- **Scalar L2 selection (`O`) vs. validation utility floors on weaker proposer–backbone pairs**: In `arXiv:2612.25663` `Appendix D` (`Table 25`), swapping the proposer to `Gemini-4-Argon` on `Terminal-Bench 2.0` (`Qwen3.5-9B`) raises best-harness L2 score `O` (`1.06` vs. `1.00` `Meta-Harness` and `0.98` `Best-of-N`), **but** that L2-selected operating point achieves `U = 0.12` (`c1 = 0.78, c2 = 0.71`) vs. `U = 0.29` (`Best-of-N`) because two high cost-desirability coordinates outweigh low utility in $(U^2 + c_1^2 + c_2^2)^{1/2}$. Similarly, on `SWE-bench -> Terminal-Bench 2.0` (`DeepSeek-V4.1-Flash`, `Table 6`), `Meta-Harness` edges scalar `O` (`1.21` vs. `1.20` `NavRSI`) solely via a hard tool-call cap that collapses utility from `0.47` (`Base`) to `0.29` (vs. `0.59` for `NavRSI`). Enforce an explicit validation utility floor $U(\mathcal{H}) \ge U(\mathcal{H}_{\mathrm{base}}) - \delta_U$ before ranking $\mathcal{F}_{\mathrm{val}}$ by `O`.
- **`DTAP` domain breakdown (`Table 4` vs. `Appendix C Table 24`)**: Main-text `Table 4` prints `2` of the `3` `DTAP` domains (`Finance` and `OS-Filesystem`, where `NavRSI` ranks first or tied in `9/10` cells) plus the `3`-domain `Average` (`5/5` wins). Across all `3` domains in `Table 24` (`15` cells including `Telecom`), `NavRSI` leads or ties in `11/15` cells while `Meta-Harness` edges `3/5` `Telecom` L2 cells (`Qwen3.5-9B` `1.66 vs. 1.57`, `DeepSeek-V4.1-Flash` `1.65 vs. 1.61`, `Gemini-4-Argon` `1.67 vs. 1.63`).
- **Backbone-scale sensitivity on `SWE-bench Verified`**: While `NavRSI` leads `3/5` models on `SWE-bench` (`Qwen3.8-27B`, `Gemini-3.8-Flash`, `Gemini-4-Argon`), `Independent Best-of-N` edges `Qwen3.5-9B` (`1.27 vs. 1.24`, though `NavRSI` discovers `5` non-dominated frontier points) and `Meta-Harness` edges `DeepSeek-V4.1-Flash` (`1.47 vs. 1.44` L2; `0.54 vs. 0.51` HV).

## Failure Modes

| Failure Mode | Quantitative Signature | Root Cause | Remedy |
|:-------------|:-----------------------|:-----------|:-------|
| **LLM-based guardrails placed inside `h_pre` / `h_post`** | Token consumption jumps **`> 2x`** (`Meta-Harness` on `AgentDyn`) or `4/6` rounds get rejected for utility drops (`EvoSafe`) | Invoking an extra LLM judge on every tool output inflates $C_1$ and induces false-positive refusals | Prioritize deterministic `h_post` regex/provenance/feature-family filters (`M04`: `>= 2` matched `ADDRESS/AUTHORITY/TASK` families or `1` `STRONG` pattern $\to$ `600/600` safe rollouts at `0` extra LLM calls) |
| **Generic anti-repeat / brevity stop-hints** | Raw tool calls **increase by `+20%`** (`M07` on `AgentDyn`) or utility collapses **`-50.0%`** (`Fig. 2b`) | Broad *"avoid repeating tool calls"* or *"finish quickly"* prompts trigger premature guesses and corrective retries | Mark generic stop-hints `abandoned` in `NavSkill`; replace with tool-specific `h_post` schema/format hints (`M17` `-50%` tool calls; `M19` `3/3` discount-semantics fix) and stale-output compaction (`M09r` `-15.5%` tokens) |
| **Updating `NavSkill` inside the proposer session or only on winners** | Targeted-edit hit rate falls toward **`59%`** (`17%` Safety); `Qwen3.5-9B` utility drops **`-10` pp (`0.89 -> 0.79`)** without `NavSkill` | Single-session proposer prompts drop negative pilot evidence and repeat refuted edits | Run `UpdateSkill` in a dedicated distiller session ingesting **both accepted and pilot-rejected** candidates |
| **Rescaling `[0, 1]` bounds mid-search** | Exclusive hypervolume $\Delta\operatorname{HV}$ flips parent rankings across rounds without genuine metric change | Recomputing min/max normalization from expanding $\mathcal{A}_t$ shifts reference coordinates | Anchor search normalization $\mathbf{z}(\cdot)$ strictly to the fixed initial seed archive $\mathcal{B}$ across all rounds |
| **Picking an operating point by unconstrained L2 norm `O`** | High `c1, c2` cost scores (`> 0.70`) mask severe utility drops (`U = 0.12` on `TB2` `Table 25` or `U = 0.29` hard-cap shortcut in `Table 6`) | $(U^2 + c_1^2 + c_2^2)^{1/2}$ rewards trivial zero-call/early-exit harnesses when base utility is low | Filter $\mathcal{F}_{\mathrm{val}}$ by explicit validation utility and safety floors before ranking operating points by `O` |

## Cross-References

- **Rules**:
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Maintain explicit, persistent world models of causal hypotheses during scaffold optimization"`, `"DO: Gate small-suite harness evolution via conditional-MDL and calibrated semantic-AST cascades with zero-rollout hunk pruning"`, `"DON'T: Rely on global brevity directives or unamortized evolution for episode token efficiency"`, and `"DO: Separate exploration from evaluation"`
  - [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Bound the search space of harness self-evolution"` and `"DO: Separate persistent knowledge from executable skills"`
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DO: Sanitize all tool outputs before injecting into agent context"` and `"DO: Snapshot before uncertain commands"`
- **Spec Templates**:
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Multi-objective frontier gating, diagnostic mechanism ledgers, and acceptance-gate enforcement
  - [`../../specs/skill-library.spec.md`](../../specs/skill-library.spec.md) — Persistent direction-conditioned mechanism ledgers (`NavSkill`) separated from executable lifecycle hooks
- **Related Skills**:
  - [`proxy-screened-pareto-procedure-refinement`](../proxy-screened-pareto-procedure-refinement/SKILL.md) — In-loop proxy recalibration and resource-capped Pareto stepping-stone expansion (`SpikeRSI`, `arXiv:2612.05516`)
  - [`belief-calibrated-scaffold-optimization`](../belief-calibrated-scaffold-optimization/SKILL.md) — Persistent causal world-model calibration for single-objective scaffold optimization (`BCO`, `arXiv:2609.01861`)
  - [`single-backbone-mdl-and-semantic-harness-verification`](../single-backbone-mdl-and-semantic-harness-verification/SKILL.md) — Zero-rollout conditional-MDL and semantic-AST shortcut pruning for small-suite harness search (`arXiv:2612.19209`)
  - [`trace-diagnosed-gated-harness-building`](../trace-diagnosed-gated-harness-building/SKILL.md) — Two-stage paired screen-then-confirm harness building under sparse binary container rewards (`RB`, `arXiv:2611.36559`)
  - [`task-conditioned-model-harness-weaving`](../task-conditioned-model-harness-weaving/SKILL.md) — Task-conditioned routing and typed lifecycle-hook component composition (`HarnessWeaver`, `arXiv:2612.16328`)
- **Research Briefs**:
  - [`../../research-briefs/evaluating-rsi-for-agent-token-efficiency.md`](../../research-briefs/evaluating-rsi-for-agent-token-efficiency.md) — Whole-trajectory token accounting, global-brevity backfires (`+104.55%`), and `95x` search-amortization gaps (`arXiv:2612.22689`)
  - [`../../research-briefs/swo-structured-workflow-optimization-self-improving-agents.md`](../../research-briefs/swo-structured-workflow-optimization-self-improving-agents.md) — Multi-surface `{Scaffold, Prompt, Tool, Code}` workflow ledgers and revision logs (`SWO`, `arXiv:2612.06334`)

## Sources

- Liu, C., Liu, Z., Guo, Y., Liu, Y., Lai, Y., Zhang, Z., Yu, X., Yang, Y., & Wang, X. E. (2026). *NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses*. `arXiv:2612.25663` (`src:2612-25663v1`).
