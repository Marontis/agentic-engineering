---
name: pre-implementation-rubric-tree-search-synthesis
description: >
  Accelerate sample-efficient evolutionary algorithm and architecture synthesis
  by decoupling hypothesis-and-plan generation from sandbox coding via a
  pre-implementation three-axis review gate, proposal-embedding Pareto-MMR
  selection, and asynchronous Branch-Global Memory with discrepancy-calibrated
  review rubrics (`MUSEA`).
source: "arXiv:2612.32345"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Pre-Implementation Rubric Screening and Branch–Global Memory Tree Search for Sample-Efficient Algorithm Synthesis (`MUSEA`)

## When to Use

Use this procedure (`MUSEA`, `arXiv:2612.32345`) for **automated algorithm discovery, heuristic optimization, and neural architecture synthesis** when:
- Each sandboxed candidate evaluation is **expensive** (e.g., `1B`-token model pretraining taking `~1.9` GPU-hours/candidate across `16` GPU-days, nonlinear solver basin-hopping, or multi-instance combinatorial benchmarks) so spending full implementation and evaluation cycles on unpromising, redundant, or contract-violating code mutations wastes `7.5x–100x` of your sample budget.
- You have a **fixed, ground-truth executable evaluator** $\mathcal{E}$ returning scalar performance scores and error diagnostics, and want the discovery harness to become a better proposer *and* pre-execution judge online without leaking raw historical code trajectories into prompts.
- You need a **single-tree multi-role search loop** (`Proposer -> Reviewer -> Pareto-MMR Selector -> Sandbox Developer -> Async Summarizer`) that balances exploitation of top nodes with cross-branch pitfall avoidance and late-stage regression protection.

**Do NOT use when:**
- Candidate evaluation is sub-second and your primary bottleneck is **LLM orchestration overhead per candidate** under a multi-hundred-million token cap across `9–16` parallel workers: use [`directive-divergence-selective-convergence-discovery`](../directive-divergence-selective-convergence-discovery/SKILL.md) (`Polyphonic Agents`, `arXiv:2612.30761`) to run lightweight `Monophonic` tracks (`~0.2M` tokens/candidate) with upfront zero-candidate directives and scheduled `10%/25%` migrations (or compose `MUSEA`'s pre-implementation rubric gate only on expensive GPU/simulation tasks).
- There is **no trustworthy automated evaluator $\mathcal{E}$** (or the evaluator is editable by the agent): `MUSEA`'s rubric calibration relies on comparing pre-execution reviewer predictions against a **strictly fixed external evaluator** (`§1`, `Appendix C.1`)—never calibrate the review rubric against self-reported scores.
- Your backbone LLM lacks reliable planning and coding competence: on weaker backbones (`Qwen3-Max` vs. `Qwen3.7-Max` / `Gemini-3.8-Flash` / `DeepSeek-V4.1-Flash` in `Figure 5b`), convergence slows markedly with wide cross-run variance.

## Core Insight

Stateless LLM code-mutation loops (`FunSearch`, `EoH`, `OpenEvolve`, `ReEvo`, `ShinkaEvolve`) burn `150` to `10,000` sandbox evaluations because (1) translating ideas straight into code hides flawed causal rationales until *after* costly execution, and (2) storing raw program archives informs *which parent is kept* without refining *how future edits are proposed or screened* (`static review rubrics degrade below random ranking in mid/late search: AUC = 0.424 and 0.431`).

**`MUSEA`** (`arXiv:2612.32345`) separates **algorithmic hypothesis-and-plan formulation** from **sandboxed code implementation** on an explicit discovery tree, screening batches of $N_{\text{gen}} = 8$ structured proposals $(h_i, \pi_i)$ down to $K = 4$ diverse, contract-compliant plans via a `3`-axis `Reviewer` + `(quality, proposal-embedding novelty)` `Pareto-MMR` filter before invoking the `Developer` sandbox, while **Branch–Global Memory (`BGM`)** asynchronously distills compact local/global search lessons and **recalibrates the reviewer's rubric every `2` rounds (`<= 6` rules)** from observed review-vs-outcome discrepancies (`lifting late-stage regression AUC from 0.431 to 0.793`).

| Benchmark / Controlled Ablation (`arXiv:2612.32345`) | `MUSEA` Verified Result & Sample Count | Prior Framework / Control Baseline | Sample-Efficiency / Calibration Delta |
|:---|:---:|:---:|:---|
| **`26`-Circle Packing in $[0,1]^2$ (`Table 1`, `Fig. 3`, strict `0`-overlap verifier)** | **`2.6359831` in `< 20` samples** (`2.635983062918` @ `#16`; `2.635983084918` @ `#58`; reproduced on `Qwen3.7-Max`, `Gemini-3.8-Flash`, `DeepSeek-V4.1-Flash` at `low` effort) | `ShinkaEvolve` `2.6359777` (`150`), `OpenEvolve` `2.6359773` (`206`, $10^{-6}$ tol.), `FM Agent` `2.6359740` (`~150`), `LLM4AD` `2.6359372` (`~10^4`), `AlphaEvolve` `2.6358625` | **New SOTA (`+5.4e-6`) with `>= 7.5x` (`9.38x` at `#16`) fewer evaluated samples** |
| **Online Bin Packing (`OBP`, `3` runs, bins $\downarrow$, `Table 2`)** | **`2002.8 ± 5.0` @ `100`**, **`1999.9 ± 0.4` @ `200`**, **`1998.7 ± 0.7` (`1997.6` best) @ `2,000`** | At `2,000` samples: `ReEvo` `2002.5 ± 25.1` (`1998.6`), `FunSearch` `2003.3 ± 0.7`, `EoH` `2005.9 ± 2.7`, `OpenEvolve` `2017.4 ± 293.9` | **Matches best `2,000`-sample baseline at `100` (`20x`) and beats all at `200` (`10x` efficiency, `62x` lower var. than `ReEvo`)** |
| **Constructive `TSP` (`3` runs, tour length $\downarrow$, `Table 2`)** | **`5.84 ± 0.0033` (`5.76` best) @ `20`**, `5.79 ± 0.0026` @ `100`, **`5.76 ± 0.0000` @ `2,000`** | At `2,000` samples: `EoH` `5.93 ± 0.0077` (`5.81`), `ReEvo` `6.01 ± 0.0253` (`5.78`), `FunSearch` `6.14`, `OpenEvolve` `6.41` | **Beats every `2,000`-sample baseline in `20` samples (`100x` efficiency) and converges to `0.0000` variance** |
| **Linear-Attention ML Architecture Discovery (`20M -> 340M`, `1B` FineWeb-Edu tokens, `16` H20 GPU-days, `Table 3`, `Fig. 4`)** | Search (`200` archs): `37.03% -> 40.29%` (**`+3.26` pp** @ `#34`); Expanded `340M` (`49/50` strictly causal): **`49 / 49` beat `DeltaNet`**, best `Query-Scaled Read` **`44.40%` (`+2.78` pp)**, `Static Channel Decay` `44.07%` (`+2.45` pp) | `DeltaNet` `41.62%` (`37.0286%` search), `Gated DeltaNet` `42.10%` across `7` full-split zero-shot benchmarks | **`100%` (`49/49`) positive scale transfer (`8L/256d -> 24L/1024d`)**; beats human-designed `Gated DeltaNet` by **`+2.30` pp** |
| **Progressive Component Ablation (`Circle Packing`, `100` samples $\times$ `3` runs, `Table 4`)** | Full `MUSEA`: **`2.635983085 ± 3.2e-12`** (`N_gen = 8` default beats `N_gen = 16` `2.635417538 ± 9.8e-4`, `Table 5`) | `No Retrieval` `2.625323788 ± 1.9e-2`; `w/o BGM` `2.634565447 ± 2.5e-3`; `No Selection` `2.632723414`; `No Review` `2.628709665` (best `2.633098437`); `No Proposal Gen` `2.626714149` (best `2.629868052`) | Every stage is load-bearing: hybrid retrieval prevents `1.9e-2` variance blowup; pre-eval review + planning unlock the `2.635983` optimum |
| **Controlled Evolving vs. Static Rubric (`2 × 100` all-8-executed `DeepSeek-V4.1-Flash` runs, `App. C.1`, `Fig. 8`)** | Calib. gap `0.223 -> 0.046 -> 0.042`; Brier `0.322 -> 0.288 -> 0.276`; Late Regression **`AUC = 0.793`** (`0.689 -> 0.468 -> 0.793`) | Static `v_0` rubric (`Early -> Mid -> Late`): Calib. gap `0.081 -> 0.247 -> 0.112`; Brier `0.263 -> 0.340 -> 0.336`; Mid/Late **`AUC = 0.424 / 0.431`** (`< 0.5` random) | **`+0.362` Late Regression AUC**, **`2.67x` smaller late calibration gap**, and **`-0.060` lower late Brier error** |

*(Manuscript verification note: Cross-checking LaTeXML HTML [`1,208` lines] against the `22`-page compiled PDF [`1,356` lines] revealed that LaTeXML abruptly truncated the `4`-step `Node 72` cross-branch BGM trace at the end of `Appendix C.2` [`HTML line 1168` vs. `PDF p. 22`] and omitted embedded figure text from `Figures 3–4, 7–9` [`PDF pp. 8, 10, 20–22`], including the static rubric's `Early` numbers [`0.081` gap, `0.263` Brier, `0.525` AUC]. Also note two minor authorial inconsistencies present in both HTML and PDF: `§3` prose says "coordinates three agents" while `Figures 1–2` depict all `4` agents [`Proposer`, `Reviewer`, `Developer`, `Summarizer`], and `Table 4` mislabels the `BGM = ✗` ablation row `"Enforce BGM"` while `§4.4.1` correctly describes it as `"Removing BGM"`.)*

## Step-by-Step Procedure

### Step 1: Initialize the Discovery Tree and Sample Parents via Moderate Rank Weighting (`\beta = 1`)

Maintain an explicit node pool $\mathcal{P}$ where each evaluated node $n_i$ stores `(proposal, code, execution_trajectory, verified_score, branch_memory)` (`§3.1`, `Algorithm 1`):
1. **Bootstrap the root node `n_0` from seed `c_0`**: Run an initial sibling-aware expansion round of $B_0$ proposals under $n_0$ in parallel until at least one valid candidate attaches to $\mathcal{P}$, and initialize `BGM` $\mathcal{M}$ and generic `3`-axis review rubric $\mathcal{R}_0$ (`Appendix A.2`).
2. **Sample the next parent via power-law score rank $P(n_i) \propto \rho_i^{-\beta}$**: Rank $\mathcal{P}$ by verified score ($\rho_i = 1$ for best) and set **$\beta = 1$** (`default`). Avoid $\beta = 0$ (uniform sampling, slow early progress) and $\beta = 10$ (near-greedy selection, which traps search in local optima with wider variance in `Figure 5a`), and soft-prune saturated parents.

### Step 2: Generate Parallel Structured `(Hypothesis, Plan)` Proposals With Hybrid Retrieval (`N_gen = 8`)

Decouple algorithmic reasoning from raw code editing (`§3.2`, `Table 5`):
1. **Spawn $N_{\text{gen}} = 8$ parallel `Proposer` calls** (`doubling to N_gen = 16 raises LLM cost while slightly degrading stability from 3.2e-12 to 9.8e-4 std`, `Table 5`), feeding each: task specification, parent `(code, proposal)`, `BGM` compact snapshot `(parent_branch_memory, global_summary)` (**never** raw historical code archives), and **two mandatory retrieval tools** (`disabling retrieval causes the largest mean drop 2.635983 -> 2.625324`, `Table 4`):
   - *Hybrid hypothesis search*: `0.5 * BM25 + 0.5 * cosine_similarity` over past evaluated hypotheses, returning the top-1 relevant node and its score.
   - *Reference implementation fetch*: returns either the pool-best implementation or a rank-weighted sample among top-scoring nodes.
2. **Require structured tuple output $p_i = (h_i, \pi_i)$**: $h_i$ must state the explicit causal mechanism addressing a bottleneck in the parent (or fixing why a similar prior attempt failed), and $\pi_i$ must give an ordered modification plan (`supporting both targeted Diff edits and architectural Full rewrites`, `Figure 3b`).

### Step 3: Screen Proposals Pre-Implementation With the Calibrated Three-Axis `Reviewer`

Filter contract violations and score causal quality *before* writing or executing code (`§3.3`, `Appendix A.2`):
1. **Score each proposal `1–5` on three grounded axes under current rubric $\mathcal{R}$**:
   - `expected_impact` ($c_i^{\mathrm{imp}} \in \{1..5\}$): plausible causal path above the parent's score (`1` = no-op or repeats an unfixed prior failure; `5` = targets a real parent bottleneck or fixes a prior failure's root cause).
   - `feasibility` ($c_i^{\mathrm{fea}} \in \{1..5\}$): implementable within runtime, memory, and output constraints (`1` = vague, references non-existent parent code, or breaches resource caps).
   - `validity_risk` ($c_i^{\mathrm{vr}} \in \{1..5\}$, larger = safer): compliance with hard constraints and output contracts (`1` = almost certain hard-constraint violation with no safeguard).
   - Require every score rationale to cite concrete evidence from the parent's code, task specification, or retrieved prior nodes.
2. **Apply conservative deterministic validity gating**: Reject a proposal outright **if and only if $c_i^{\mathrm{vr}} = 1$**. Keep candidates with $c_i^{\mathrm{vr}} > 1$ eligible so novel high-upside ideas are not prematurely censored by early reviewer pessimism, and compute normalized quality $q_i = (c_i^{\mathrm{imp}} + c_i^{\mathrm{fea}}) / 10 \in [0.2, 1.0]$.

### Step 4: Select `K` Diverse Plans via Non-Dominated `(Quality, Proposal-Novelty)` Pareto-MMR

Prevent duplicate proposals from consuming sandbox slots without needing code execution (`§3.4`):
1. **Compute pre-implementation proposal novelty $\nu_i$**: Embed concatenated text $e_i = \operatorname{Emb}(h_i \parallel \pi_i)$, define rescaled similarity $\operatorname{sim}_{\mathrm{prop}}(p_i, p_j) = \frac{1}{2}\bigl(1 + \frac{e_i^\top e_j}{\|e_i\|\|e_j\|}\bigr) \in [0, 1]$, and measure novelty against the archive $\mathcal{H}$ of previously evaluated proposals:
   $$\nu_i = 1 - \max_{p_j \in \mathcal{H}} \operatorname{sim}_{\mathrm{prop}}(p_i, p_j)$$
2. **Sort $(q_i, \nu_i)$ into non-dominated Pareto fronts and break boundary ties with MMR**: Admit complete Pareto fronts in order up to budget $K$ (e.g., $K = 4$ of $8$). Within the first front exceeding remaining slots, iteratively pick the candidate maximizing:
   $$r_i = \alpha q_i + (1 - \alpha)\nu_i - \max_{p_j \in \mathcal{S}} \operatorname{sim}_{\mathrm{prop}}(p_i, p_j)$$
   relative to candidates $\mathcal{S}$ already chosen from that boundary front.

### Step 5: Execute Bounded Sandbox Repair and Asynchronously Update `BGM` + Review Rubric

Translate retained plans into verified code and compound search intelligence (`§3.5–3.6`, `Appendix C`):
1. **Run isolated `Developer` implementation + bounded repair ($\le E$ retries)**: Initialize a clean workspace from the parent code, apply file `read/write/patch/search` tools, run the fixed strict sandbox evaluator $\mathcal{E}$ (plus domain invariants such as strict causal masking verification on ML architectures, `§4.3`), and loop exception/diagnostic feedback within the same `Developer` context up to repair cap $E$. Attach valid implementations as new child nodes in $\mathcal{P}$.
2. **Update `BGM` asynchronously from *all* evaluated attempts (valid, regressed, and invalid)**:
   - *Parent Branch Memory*: bounded local ledger separating productive parent refinements from degrading/invalid edits and their constraint diagnoses.
   - *Cross-Branch Global Memory*: distills current best algorithm family, quantitative low-yield anti-patterns to avoid (`e.g., "coefficient 6.0 -> mean gain -79.2", "hard roomy_exists switch -> mean gain -71.2"`, `Appendix C.2`), and coarse strategy coverage gaps—injecting compact text snapshots rather than raw code.
3. **Recalibrate the `Review Rubric` $\mathcal{R}$ every `2` rounds (`<= 6` compact rules) against fixed $\mathcal{E}$**:
   - Collect prominent reviewer-vs-evaluator discrepancies: **over-optimistic false positives** (high $c^{\mathrm{imp}}/c^{\mathrm{fea}}$ that regressed or timed out, e.g., replacing `_slsqp_pack` joint polish regressing `-0.006` to `-0.04`) and **underestimated false negatives** (low-scored micro-fixes that yielded real near-incumbent gains, e.g., removing `radii*(1-1e-9)` shrink gaining `+5.3e-9`).
   - Update $\mathcal{R}$ (`<= 6` rules) to calibrate realistic improvement margins, feasibility hazards, and late-stage solver invariants while keeping $\mathcal{E}$ untouched. Monitor calibration gap $|\bar{\hat{p}} - \bar{y}|$, quality Brier score, and regression discrimination $\mathrm{AUC}$. When promoting any discovered algorithm, kernel, or rubric into a persistent production codebase or agent harness, gate final acceptance through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).

## Environment Caveats

- **Strict vs. tolerant verifiers & post-search causality audits (`§§4.1, 4.3`)**: Relaxed tolerances (such as `OpenEvolve`'s $10^{-6}$ circle-overlap allowance) admit degenerate solutions; enforce exact constraint checking in $\mathcal{E}$, and run a dedicated post-search structural audit on top candidates (`1 / 50` top `DeltaNet` search architectures failed strict causality verification before `340M` retraining).
- **Composite search proxy vs. held-out scale transfer (`Appendix B.1`)**: When full-scale evaluation is too costly in-loop (`20M` search vs. `340M` target), combine normalized loss and multi-task accuracy gains with a bounded complexity/novelty term (`Equation 4`), then re-verify top candidates on full zero-shot benchmarks at the target scale.
- **Asynchronous `BGM` execution (`§3.6`)**: Run `Summarizer` memory consolidation and rubric updates asynchronously so tree expansions never stall on LLM summarization latency, while ensuring each batch is scored strictly with the pre-execution rubric snapshot.

## Failure Modes

| Failure Mode | Symptom / Root Cause | Mitigation |
|:---|:---|:---|
| **Direct code mutation without `(hypothesis, plan)` or pre-eval review** | Unpromising or contract-breaking ideas consume full sandbox runs; `Circle Packing` best drops `2.635983 -> 2.629868` (`Table 4`) | Require structured $(h_i, \pi_i)$ proposals and `3`-axis `Reviewer` screening before `Developer` execution (Steps 2–3) |
| **Freezing a generic static review rubric across search phases** | Static rubric over-rewards ambitious rewrites that break converged solvers; Mid/Late regression `AUC` collapses to `0.424 / 0.431` (`< 0.5`, `Fig. 8c`) | Update the rubric every `2` rounds (`<= 6` compact rules) from observed FP/FN review-vs-evaluator discrepancies (Step 5) |
| **Disabling hybrid retrieval tools during proposal generation** | Proposer loses proven solver scaffolds and repeats unstable edits; variance explodes `6 orders of magnitude` (`3.2e-12 -> 1.9e-2`, `Table 4`) | Keep `50/50` BM25+embedding hypothesis search and top/rank-weighted reference code tools active alongside `BGM` (Step 2) |
| **Over-greedy parent selection (`\beta = 10`) or oversized batches (`N_gen = 16`)** | Search traps in an early local basin (`Fig. 5a`) or spends `2x` proposal tokens for slightly worse stability (`Table 5`) | Default to moderate rank pressure $\beta = 1$ and $N_{\text{gen}} = 8$ proposals pruned via Pareto-MMR (Steps 1, 4) |
| **Injecting raw historical code archives into proposer context** | Context bloat and surface imitation bias suppress cross-branch structural synthesis (`§1`, `§3.6`) | Feed compact `[Branch]` + `[Global]` outcome/anti-pattern summaries in prompt and fetch reference code on demand via tool (Steps 2, 5) |

## Cross-References

- **Rules**:
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Direct artifact discovery search via slot-credited working hypotheses, multi-step branch commitment, and joint diagnostic revision"`, `"DO: Consolidate verifier-settled episodes into role-parameterized relational anchors and reverse-ground a conflict-bounded subset per task"`, `"DO: Refine proxy screening protocols and worst-seed resource margins within Pareto stepping-stone search"`, and `"DO: Use bilevel surrogate rubrics with rank-correlation calibration for prompt and skill evolution"`
  - [`../../rules/multi-agent-coordination.md`](../../rules/multi-agent-coordination.md) — `"DO: Isolate lightweight discovery tracks along upfront hierarchical directives and cross-pollinate via scheduled direction-aware ignore-combine-adopt migrations"`
  - [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Consolidate raw execution traces into a persistent knowledge layer separate from skills"`
- **Spec Templates**:
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Pre-execution proposal gating, fixed ground-truth verifiers, and discrepancy-calibrated rubric evolution
  - [`../../specs/skill-library.spec.md`](../../specs/skill-library.spec.md) — Two-tier branch-local vs. cross-branch global experience distillation without raw code bloat
- **Related Skills**:
  - [`directive-divergence-selective-convergence-discovery`](../directive-divergence-selective-convergence-discovery/SKILL.md) — Multi-track upfront directive divergence and scheduled `10%/25%` migrations when evaluation is cheap and token-budget width dominates (`Polyphonic Agents`, `arXiv:2612.30761`)
  - [`relational-anchor-consolidation-and-reverse-grounding`](../relational-anchor-consolidation-and-reverse-grounding/SKILL.md) — Verifier-settled cross-task `Experience Anchors` (`BoRSI`, `arXiv:2612.24958`)
  - [`mcts-full-harness-optimization`](../mcts-full-harness-optimization/SKILL.md) — Execution-driven MCTS over multi-file agent harnesses
  - [`fast-tree-search-self-improvement`](../fast-tree-search-self-improvement/SKILL.md) — Fast tree-search self-improvement loops
  - [`dense-rubric-skill-evolution`](../dense-rubric-skill-evolution/SKILL.md) — Rubric-guided skill evolution
  - [`falsification-gated-memory-evolution`](../falsification-gated-memory-evolution/SKILL.md) — Falsifiable hypothesis memory updates with violation eviction
- **Research Briefs**:
  - [`../../research-briefs/algoevo-agentic-algorithm-discovery.md`](../../research-briefs/algoevo-agentic-algorithm-discovery.md) — Hierarchical experience trees and skill hubs in agentic algorithm discovery
  - [`../../research-briefs/first-principles-verifier-gated-virtual-organ-rsi.md`](../../research-briefs/first-principles-verifier-gated-virtual-organ-rsi.md) — In-loop CV verifiers and leakage probes for sparse scientific closure discovery (`arXiv:2612.29735`)
  - [`../../research-briefs/rubric-artifact-bias-in-llm-judges.md`](../../research-briefs/rubric-artifact-bias-in-llm-judges.md) — Why uncalibrated static LLM rubrics suffer artifact bias

## Sources

- Zhang, R., Feng, C., Cui, J., Dai, C., Zhang, J., & Zhu, H. (2026). *MUSEA: Towards Sample-Efficient Recursive Self-Improvement in Algorithm Synthesis*. `arXiv:2612.32345` (`src:2612-32345`).
