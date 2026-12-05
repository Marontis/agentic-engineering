---
name: proxy-screened-pareto-procedure-refinement
description: >
  Optimize executable models, kernels, or multi-stage workflows under hard per-seed
  resource caps or soft accuracy-cost trade-offs within a fixed evaluation budget by
  diagnosing per-component cost telemetry, screening structural redesigns on training
  sub-splits, branching from cheaper Pareto-front stepping stones, and refining the
  screening protocol and cap margins in-loop whenever full evaluations invert proxy
  rankings or breach per-seed limits.
source: "arXiv:2612.05516"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Proxy-Screened Pareto Search and Within-Run Procedure Refinement

## When to Use

Use this procedure when an autonomous coding or research agent optimizes an executable program or model artifact $M$ under an **explicit quality-versus-resource trade-off** and a **bounded budget $N$ of expensive multi-seed evaluations** (`N <= 100`), such as:
- **Edge, neuromorphic, or quantized neural architecture synthesis**: Co-designing full model code (input encoding, operators, activation/quantization levels, temporal/stage routing, and readout) to maximize accuracy $A(M)$ under a hard per-seed compute/operations ceiling $S(M) \le C$ or a soft power-law cost objective (`SpikeRSI`, `arXiv:2612.05516`).
- **GPU kernel, compiler pass, or data-pipeline optimization**: Balancing throughput, FLOPs, memory footprint, or p99 latency against numerical fidelity or recall, where short micro-benchmarks screen variants before full multi-seed validation suites.
- **Cost-bounded LLM workflow, router, or retrieval-pipeline search**: Trading task solve rate against per-episode token/API/latency spend, where small dev-slice screening runs filter candidate restructurings before full benchmark evaluation.

**Do NOT use when:**
- Zero-LLM trivial structural baselines or `1D` deterministic selectors have not yet been checked (`CYC*_val` explained `100%` of `TS-RSI-Code` gains in [`../../research-briefs/ts-rsi-trivial-competitor-program-vs-structure-search.md`](../../research-briefs/ts-rsi-trivial-competitor-program-vs-structure-search.md)): enforce `"DO: Benchmark code-evolving and optimizer loops against non-LLM trivial structural competitors, fit stacked heads at the deployment gap, and keep LLM structure search low-dimensional"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) first.
- You are optimizing a **single scalar metric** over a branching search tree without an operational cost axis or mutable proxy screen: use [`slot-credited-hypothesis-branch-search`](../slot-credited-hypothesis-branch-search/SKILL.md) (`MESH`, `arXiv:2612.00733`) or single-lineage [`belief-calibrated-scaffold-optimization`](../belief-calibrated-scaffold-optimization/SKILL.md) (`BCO`, `arXiv:2609.01861`) instead.
- Only a single frozen benchmark split exists without separate training (diagnostic/screening), validation (archive selection), and unseen test splits: never expose test evaluators or hidden rubric predicates to the search procedure (`"DO: Separate exploration from evaluation"` and `"DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md)).

## Core Insight

Fixed evolutionary program-search loops (`FunSearch`, `EoH`, `OpenArchEvo`) use an LLM strictly as a blind variation operator while freezing parent selection, candidate testing, and budget allocation in advance—leaving `5%–71%` of hard resource caps unspent or stalling at suboptimal cost-accuracy trade-offs when fixed short screens misrank structural redesigns.

In `SpikeRSI` (`arXiv:2612.05516`), pairing **component-telemetry sighted search** and **Pareto stepping-stone parent selection** with **within-run self-improvement of the search procedure ($\Pi_t \to \Pi_{t+1}$)** under an identical `GPT-6.1 Sol` (`Codex CLI`) backbone, seed model $M_0$, and $N = 100$-candidate budget outperformed `EoH`, `FunSearch`, and `OpenArchEvo` across **all `8` main settings** (`4` datasets $\times$ `2` constraints, `Table 1`):
- **Hard resource cap ($S(M) \le C$ on every seed)**: Improved test accuracy over $M_0$ by **`+6.5` to `+19.7` percentage points** (`81.74% -> 90.07%` on `DVS128 Gesture`, `61.00% -> 67.50%` on `CIFAR10-DVS`, `79.81% -> 90.05%` on `CIFAR-10`, and **`47.39% -> 67.12%` on `CIFAR-100`**—beating the strongest baseline `FunSearch` at `60.31%` by **`+6.81` pp** and `+2.30` to `+6.81` pp across all four datasets) while actively reallocating **`87%–99%`** of the allowed operation cap (vs. `22%–95%` for baselines), and gained **`+4.3` to `+12.1` pp** on `6M–11M`-parameter residual and transformer seeds (`SEW-ResNet-18`, `MS-ResNet-18`, `SpikingResformer`, `Meta-SpikeFormer`, `Table 3`).
- **Soft resource trade-off ($R(M) = A(M)(S(M)/C)^{-0.07}$)**: Ranked **1st in $R$ on all four datasets**, slashing operational cost (`SynOps`) to **`6%–13%` of $M_0$** (`7%` `DVS128`, `6%` `CIFAR10-DVS`, `13%` `CIFAR-10`, `10%` `CIFAR-100`, where accuracy simultaneously rose **`+10.90` pp** from `47.39%` to `58.29%`). Crucially, **`5 of 6` new best validation scores** after Step `1` on `CIFAR-100` (`Fig. 3`, `Table 6`) descended from **cheaper Pareto-front stepping-stone parents** that initially scored *below* the scalar incumbent.
- **Controlled ablation of procedure RSI (`Table 7`, `Appendix D.4`)**: Keeping the identical sighted search, `GPT-6.1 Sol` agent, and Pareto archive $\mathcal{H}_t$ while **resetting $\Pi_t \leftarrow \Pi_0$ before each iteration** dropped `CIFAR10-DVS` hard-cap test accuracy from **`67.50%` to `65.93%` (`-1.57` pp)** and degraded soft-constraint score from **`72.23` at `6%` cost to `70.52` at `17%` cost (`2.8x` higher operations)**—proving that inheriting repaired screening schedules, worst-seed cap margins (`7/62 -> 0/38` violations on `DVS128`; `0/56` on `CIFAR-10`), retired design rules, and equivalence checks compounds directly into superior final artifacts.

## Step-by-Step Procedure

### Step 1: Compile Resource-Aware Objectives, Split Roles, and Deterministic Structural Invariants

Before starting search from seed artifact $M_0$ under budget $N$:
1. **Partition data strictly by epistemic role**:
   - **Training split**: Readable by the agent for input/weight inspection, per-stage telemetry profiling, and cheap scratch screening runs (partitioned internally into screen-train and group-matched screen-holdout folds).
   - **Validation split**: Locked inside the external `evaluate` harness; returns only multi-seed aggregate validation quality $A(M)$, per-stage/total resource cost $S(M)$, and deterministic contract violations.
   - **Test split**: Strictly unseen until the single validation-best candidate $M^\star$ is selected after budget $N$ terminates.
2. **Encode explicit resource semantics (`MnasNet` power law vs. per-seed hard ceiling)**:
   $$R(M) = A(M)\left(\frac{S(M)}{C}\right)^w, \qquad w = \begin{cases} \alpha, & S(M) \le C \\ \beta, & S(M) > C \end{cases}$$
   - For **soft trade-offs**, set $C = S(M_0)$ and $\alpha = \beta = w < 0$ calibrated to your deployment exchange rate (e.g., $w_0 = -0.07$ values a `2x` cost reduction at `~5%` relative quality; sweeping $w \in [0.25 w_0, 2 w_0]$ smoothly shifts selected designs from `+3.5–3.8` pp accuracy at `14%–51%` cost to `5%–8%` cost in `Table 2`).
   - For **hard caps**, set $\alpha = 0, \beta \to -\infty$ and require **`max(0, S(M_s) - C) == 0` on every individual evaluation seed $s$**—not merely the cross-seed mean—so high-variance seeds cannot breach hardware limits.
3. **Enforce non-bypassable structural contracts in `evaluate`**: Validate deterministic representation invariants (e.g., input/output tensor shapes, state-reset idempotence on fresh `state_dict` reloads, library allowlists, and disallowing uncounted side-channel operations between counted stages as in `Appendix F` `model_contract.md`), marking any violating candidate `invalid` immediately.

### Step 2: Diagnose the Parent via Component-Level Cost and Fit Telemetry (`Sighted Search`)

At iteration $t$, inspect archive $\mathcal{H}_t$, remaining budget $N - |\mathcal{H}_t|$, and selected parent $M_t$ using current procedure $\Pi_t$:
1. **Map resource hotspots directly to source code and counting rules**: Read the per-component/per-layer table of $S(M_t)$ alongside activation/invocation rates and execution multiplicity (e.g., spotting in `Table 6` Step `1` that `conv1` spent `67%` of total operations recomputing `4` identical static-image steps, or in Step `2` that `conv2` consumed `56%` of operations at a `49%` input rate). Identify how the same information can traverse the contract with fewer counted operations.
2. **Separate training-split fit from generalization**: Inspect training curves, per-class accuracy, and confusion matrices on the training split strictly as diagnostics of **optimization fit** (underfitting vs. saturation), never as proof of validation generalization.
3. **Audit prior children and run zero-quota training probes**: Compare predictions vs. validation outcomes across $M_t$'s earlier children to avoid repeating refuted edits. When telemetry leaves a mechanistic question open, inspect saved training weights/inputs or run a short diagnostic script on the training split *before* spending a full candidate slot.

### Step 3: Formulate Falsifiable Proposals and Screen Mandatory Redesigns in Scratch

Decide dynamically how many candidates to allocate in iteration $t$ within the remaining budget:
1. **Include at least one structural redesign alongside targeted edits every iteration**: Pair single-mechanism or supported compound edits with $\ge 1$ holistic **redesign** that rebuilds architecture, representation levels, temporal/stage routing, and readout around all accumulated evidence—preventing local-edit hill-climbing traps.
2. **Pre-screen redesign variants on an internal training split**: In a scratch workspace outside the $N$-candidate quota, train the proposed redesign and a small set of variants on a shortened schedule over a subset of the training split, score them on the held-out remainder of the training split (preserving group/subject boundaries such as person-disjoint folds), and promote only the strongest variant into a formal candidate.
3. **Target effects exceeding seed-noise tolerance $\sigma(M_0)$ and write `proposal.json`**: Estimate objective noise tolerances from $M_0$'s cross-seed validation standard deviation; treat differences within tolerance as **ties** rather than progress. Before calling `evaluate`, record a machine-readable `proposal.json` per candidate containing:
   - `supporting_observation` (exact per-stage telemetry or screen evidence),
   - `change` (architectural/code diff summary),
   - `predicted_effect` (directional and magnitude prediction on both $A$ and $S$), and
   - `falsifying_outcome` (concrete validation/telemetry result that refutes the hypothesis).

### Step 4: Branch Across the Noise-Tolerant Pareto Front Using Cheaper Stepping Stones

After evaluating iteration $t$'s candidates in parallel and appending them to $\mathcal{H}_{t+1}$:
1. **Maintain the noise-gated $(A, S)$ Pareto front**: Admit a candidate to the seed-beating set only if it matches or exceeds $M_0$ on every objective and beats $M_0$ on at least one objective **beyond noise tolerance $\sigma(M_0)$**; define the active front as the non-dominated subset over $(A, S)$ (under a hard cap, tracking `synops_excess = max(0, S - C)` collapses the in-cap front to the highest-accuracy feasible models).
2. **Sample cheaper stepping-stone parents, not just the top scalar score $R$**: Under soft or multi-objective trade-offs, intentionally alternate parent selection across diverse regions of the Pareto front—specifically including **the lowest-cost node on the front even when its scalar score $R$ trails the current incumbent** (`5 of 6` post-Step-1 breakthroughs on `CIFAR-100` came from cheaper Pareto parents whose temporary `-1` to `-2` pp accuracy dip was recovered by subsequent capacity reallocation).

### Step 5: Refine the Search Procedure ($\Pi_t \to \Pi_{t+1}$) From Evaluation Discrepancies and Gate Promotion

Treat every completed full evaluation batch as an empirical test of $\Pi_t$ itself (`§3.4`, `Appendix D.3`), updating the workspace procedure/skill files and scratch tooling into $\Pi_{t+1}$ for iteration $t + 1$:
1. **Repair proxy-screen rank inversions**: Whenever full multi-seed training reverses the ranking of your scratch screening run (e.g., `Fig. 2`: a `16`-epoch screen favored the parent over a shared-projection redesign because the redesign fit training data less tightly yet beat the parent by **`+2.8` pp** at `100` epochs; `DVS128` hard: a `1`-fold screen overestimated a redesign by `+6.8` pp), explicitly **treat screening as a noisy filter rather than proof**—lengthen screen schedules (`16 -> 30 -> 40` epochs), add group-disjoint folds and paired optimization seeds, use exact final candidate constructors, and save intermediate screen checkpoints to diagnose early-epoch activity spikes (`Step 6`, `Table 6`).
2. **Calibrate worst-seed hard-cap safety margins**: When a candidate whose screen or mean cost lay below $C$ fails the evaluator because a single training seed exceeded $C$ (`positive-part excess` is computed per seed before averaging), update $\Pi_{t+1}$ to scale projected screen cost against **the most expensive parent training seed plus an explicit per-seed margin** (`eliminating cap overflows from 7/62 down to 0/38 on DVS128 Gesture and to 0/56 on CIFAR-10`, `Appendix D.3`).
3. **Retire refuted design rules and canonicalize functional duplicates**: When a structural heuristic repeatedly fails to recover parent quality (`e.g., full-channel grouped middle replacements on CIFAR-10`), record an explicit negative rule in $\Pi_{t+1}$ retiring that neighbor family (`0/52` wasted follow-ups). Whenever two evaluated candidates turn out to be functionally equivalent (`CIFAR10-DVS` soft), add an automated equivalence/canonicalization pre-check to scratch screening so duplicate programs never consume another candidate slot.
4. **Select validation-best $M^\star$ and gate persistent promotion**: At budget $N$ (or early stop when the front saturates), select $M^\star = \arg\max_{M \in \mathcal{H}_N} R_{\mathrm{val}}(M)$. Before promoting $M^\star$ or persisting an evolved $\Pi^\star$ into a shared repository or skill library, pass it through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) (verifying zero regression beyond baseline noise margin $\delta$ from $\ge 3$ baseline runs on held-out tasks and strict zero tolerance on your immutable negative security testbed).

## Environment Caveats

- **Prompt-cache and scratch-compute accounting (`Table 5`, `Appendix C`)**: While `SpikeRSI` matches `EoH`, `FunSearch`, and `OpenArchEvo` at $N = 100$ full evaluator trainings (and uses fewer uncached input `3.0–7.8M` and output `0.97–2.3M` tokens than `OpenArchEvo`'s `10–12M` / `7.1–8.4M`), running `20–50` interactive `Codex CLI` outer iterations consumes **`294M–1,052M` cached input tokens** (`vs. 0.23–0.64M` for `EoH`/`FunSearch`) plus uncounted GPU epochs inside scratch screening runs. Deploy on an API/serving stack with prefix KV-cache billing (`../../rules/skill-system-design.md`, `"DO: Maintain byte-identical prefix ordering for static skills and tools"`) and cap total scratch-screening GPU hours explicitly alongside $N$.
- **Within-search adaptation vs. cross-task meta-skill transfer**: In `SpikeRSI`, $\Pi_t$ resets to $\Pi_0$ at the start of each new dataset/constraint search (`§3.4`) because optimal screen lengths (`16` vs. `40` epochs) and structural rules invert between `DVS128 Gesture` ($719$ train samples) and `CIFAR-100` ($45\text{k}$ train samples) and between hard vs. soft caps. Persist *meta-level* safeguards (worst-seed cap scaling, paired-seed/group-fold screen templates, equivalence checks) across tasks, not dataset-specific architectural heuristics.
- **Manuscript verification notes (`arXiv:2612.05516v1`, `_html.txt` vs. `_pdf.txt`)**:
  1. **`LaTeXML` omission of `Appendix F` in HTML**: `2612.05516_html.txt` (`lines 1357–1368`) truncates `Appendix F` at `"Experimental support, please view the build logs"`, omitting all three verbatim specification artifacts (`SKILL.md initial procedure`, `model_contract.md`, and `task_card.md`), which are fully intact on pages `16–17` (`lines 1376–1588`) of `2612.05516_pdf.txt`.
  2. **`Table 1` `Initial model` SD differences (`±1.31` vs. `±1.25`, `±0.36` vs. `±0.39`, `±0.78` vs. `±0.80`)**: Mean initial test accuracies are identical across the upper (`Hard`) and lower (`Soft`) blocks (`81.74%`, `61.00%`, `79.81%`, `47.39%`), while the lower block reports the cross-seed SD of $R(M_{0,s}) = A(M_{0,s})(S(M_{0,s})/C)^{-0.07}$, which incorporates per-seed `SynOps` variation around mean $C$. Each setting runs `1` outer search (`3` training seeds/candidate, `5` on `DVS128 Gesture`).

## Failure Modes

- **Treating short screening runs as ground-truth proof (`Fig. 2`, `Appendix D.3`)**: Freezing a fast `16`-epoch or `1`-fold screen systematically rejects slower-converging, better-generalizing architectures (`missing a +2.8 pp full-training gain on CIFAR-100 and accepting a -6.8 pp reversal on DVS128`). Always audit screen predictions against full `evaluate` outcomes and lengthen/widen screens upon rank inversion.
- **Checking mean cost instead of worst-seed cost under hard caps**: Because $\frac{1}{K}\sum_s \max(0, S_s - C) > 0$ whenever *any* seed exceeds $C$, screening only mean cost wasted `7/62` (`11.3%`) of full candidate trainings on `DVS128` until $\Pi_{10}$ anchored margins on the costliest parent seed.
- **Greedy scalar-score parent selection (`ignoring cheaper Pareto stepping stones`)**: Expanding only $\arg\max R(M)$ strands search near the seed's cost tier; `5/6` late-run `CIFAR-100` soft-constraint breakthroughs required branching through lower-$R$, lower-cost Pareto parents first (`22% -> 10%` `SynOps`) before recovering accuracy.
- **Leaving procedure state ephemeral (`Reset to \Pi_0`, `Table 7`)**: Allowing an agent to run ad-hoc checks within one turn without persisting updated screen code, cap margins, and retired rules into $\Pi_{t+1}$ forfeits `+1.57` pp hard-cap accuracy and inflates soft-cap cost `2.8x` (`17%` vs. `6%` `SynOps`).

## Cross-References

- **Rules**:
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Make the improvement mechanism part of the agent's editable source"`, `"DO: Build a diagnostic instrument before acting"`, `"DO: Separate exploration from evaluation"`, and `"DO: Benchmark code-evolving and optimizer loops against non-LLM trivial structural competitors, fit stacked heads at the deployment gap, and keep LLM structure search low-dimensional"`
  - [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Maintain byte-identical prefix ordering for static skills and tools"` and `"DON'T: Assume recursive self-improvement is unbounded"`
- **Spec Templates**:
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Exploration/validation/test separation, within-run procedure calibration, and acceptance gating
  - [`../../specs/skill-library.spec.md`](../../specs/skill-library.spec.md) — Progressive `SKILL.md` procedure packaging and retired-rule hygiene
- **Related Skills**:
  - [`slot-credited-hypothesis-branch-search`](../slot-credited-hypothesis-branch-search/SKILL.md) — Thompson-sampled working-hypothesis slots and $L$-step branch commitment for single-scalar tree search (`MESH`, `arXiv:2612.00733`)
  - [`belief-calibrated-scaffold-optimization`](../belief-calibrated-scaffold-optimization/SKILL.md) — Persistent world-model hypothesis tracking for single-lineage scaffold optimization (`BCO`, `arXiv:2609.01861`)
  - [`algorithmic-design-evaluation`](../algorithmic-design-evaluation/SKILL.md) — Separating exploration, clean replay, and sealed evaluation in autonomous ML loops (`AI4AI-Bench`, `arXiv:2608.20318`)
  - [`verifier-ranked-repair-cross-task-memory`](../verifier-ranked-repair-cross-task-memory/SKILL.md) — Multi-objective lexicographic verifier gating and stagnation restarts (`ChipArc`, `arXiv:2611.37679`)
  - [`falsification-gated-memory-evolution`](../falsification-gated-memory-evolution/SKILL.md) — Explicit falsifier predicates and runtime eviction for persistent hypotheses (`FGSE`, `arXiv:2611.14326`)
- **Research Briefs**:
  - [`../../research-briefs/skill-infinity-recursive-meta-skill-optimization.md`](../../research-briefs/skill-infinity-recursive-meta-skill-optimization.md) — Companion decoupled outer/inner `SKILL.md` meta-skill optimization on `SkillsBench` (`Skill^∞`, `arXiv:2610.35434`)
  - [`../../research-briefs/enzymersi-dual-loop-enzyme-design.md`](../../research-briefs/enzymersi-dual-loop-enzyme-design.md) — Surrogate-vs-full assay rank divergence ($\rho = 0.175$) and zero-quota duplicate pre-checks (`EnzymeRSI`, `arXiv:2611.06321`)
  - [`../../research-briefs/cytocoscientist-within-task-biological-rsi.md`](../../research-briefs/cytocoscientist-within-task-biological-rsi.md) — Within-task scientific RSI accepting temporary score dips for valid structural pivots (`CytoCoScientist`, `arXiv:2611.37495`)
  - [`../../research-briefs/what-improves-who-drives-it-reliable-rsi-roadmap.md`](../../research-briefs/what-improves-who-drives-it-reliable-rsi-roadmap.md) — Distinguishing inner artifact gains ($M_t$) from improver-procedure gains ($\Pi_t$) (`arXiv:2611.37168`)

## Sources

- Tao, W., Yan, Z., Tang, K., & Wong, W.-F. (2026). *SpikeRSI: Recursive Self-Improvement for Spiking Neural Network Design*. `arXiv:2612.05516` (`src:2612-05516v1`).
