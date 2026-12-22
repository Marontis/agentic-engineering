<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Cell-RSI: Constrained Executor–Verifier–Monitor Self-Improvement & Post-Refit Lineage-Diversity Guards for Virtual Embryo Modeling

> **Source**: *Cell-RSI: Recursive Self-Improvement Agents for Cell State Evolution in Embryo Development* — Yang Liu, He Wang, Qianqian Xu, Peisong Wen, Siran Dai, & Qingming Huang (arXiv:2612.32220) (`src:2612-32220`)  
> **Category**: `cs.AI` (2026-12-19)  
> **Triage**: **Research Brief** (`1st`-place NeurIPS 2026 Virtual Embryo Challenge Phase 3 Agent Track system [`238.34` weighted composite] pairing `5`-seed matched SNR validation with post-refit distributional & subpopulation-preservation gates across `4` developmental biology tasks; contributes scalar-vs-distributional RSI gating rules to [`recursive-improvement.md`](../rules/recursive-improvement.md))

---

## Why Not a Skill?

Evaluated under `skill-design-methodology`:
- **Specificity**: `3/3` (`8/10`) — concrete `Executor -> Verifier -> Monitor` autonomous coding loop (`Algorithm 1`, `Eq. 2`: $\Delta v > 0.50\sigma \land (\forall k,\,\Delta v_k \ge -1.50) \land \mathcal{C}(M') = \mathrm{PASS}$) combined with domain-specific pushforward cell-state operators $(\pi_R \circ T_\theta)_*\,\mathcal{P}_{\mathrm{src}}^w$ (`Eqs. 3–6`: entropic unbalanced optimal transport + tapered SVD Runge–Kutta velocity ensembles, `10`/`20`-sweep linear spatial assignment, and `Mesp1`-compartment `CP10K` fold-scaling priors).
- **Abstractness / Subtask Granularity**: `1.5/3` (`4.5/10`) — the mathematical operators (`Eqs. 3–6`) and biological invariant thresholds (`variance >= 575`, cardiomyocyte share, `CP10K` detected-gene bounds) are tightly bound to single-cell/spatial transcriptomic (`scRNA-seq`, `MERFISH`) mouse embryogenesis (`E6.75–E12.5`), while the generic coding-agent loop structure (`AIDE` / `AlphaEvolve`-style single-mechanism edit + multi-seed acceptance gate + failure-history feedback) is already covered by [`recursive-self-improvement-loop`](../skills/recursive-self-improvement-loop/SKILL.md), [`decision-only-sequential-acceptance`](../skills/decision-only-sequential-acceptance/SKILL.md), and `"DO: Pass every self-modification through one acceptance gate"` in [`recursive-improvement.md`](../rules/recursive-improvement.md).
- **Utility Score**: `3 × 1.5 = 4.5 / 9 < 6` (`36 / 100 < 60`). `Cell-RSI`'s critical transferable lesson—**why local scalar validation gains actively collapse subpopulation/lineage diversity upon target-horizon refitting unless paired with post-refit distributional invariants logged back to the proposer**—is captured here and as a generalizable rule in [`recursive-improvement.md`](../rules/recursive-improvement.md).

---

## Core Concept

In scientific and distributional extrapolation tasks (temporal forecasting, spatial morphogenesis, unseen perturbation prediction), models are selected on an **intermediate observed validation horizon** (e.g., `E9.5 -> E10.5`) and **refitted on all observed stages to extrapolate to an unobserved target horizon** (e.g., `-> E12.5`). Optimizing a scalar local validation score alone creates a severe failure mode: an edit that aggressively tilts toward dominant late-stage averages can score highest on local validation while **depleting major subpopulations and collapsing variance** once refitted to the further target horizon.

**`Cell-RSI`** (`arXiv:2612.32220`) runs a locked, zero-human-intervention autonomous loop (`Antigravity Autonomous Coding Agent` with `Gemini 4 Neon` [`gemini-4-neon-xhigh`], `6.6 h`, `407` steps, fixed policy/toolset/evaluator/constraint suite) where one agent alternates among three roles over constrained pushforward predictors $\widehat{\mathcal{P}} = (\pi_R \circ T_\theta)_*\,\mathcal{P}_{\mathrm{src}}^w \in \mathcal{C}_{\mathrm{bio}}$:

1. **`Executor` (Single-Mechanism Hypothesis Generation)**: Reads incumbent predictor $M_r$ and structured failure memory $\mathcal{H}_r$ to propose $K$ focused candidate edits $\{M'_{r,j}\}_{j=1}^K$, each isolating **one** mechanism (e.g., SVD spectrum tapering, nonzero-expression covariance masking, germ-layer global mean synchronization, lineage-quota donor weighting, or local spatial neighbor imputation).
2. **`Verifier` (Coupled `5`-Seed Paired Local Validation + Target-Stage Post-Refit Invariant Check)**:
   - *Stage A — Matched-seed local validation*: Evaluates $M'_{r,j}$ vs. $M_r$ (and `Starter` $M_0$) across **`5` identical random seeds** controlling subsampling, calibration, and depth-matching (plus leave-one-knockout averaging the two `E8.75 Gata4` replicates equally against `E9.5 Mab21l2` on `T3`), computing mean gain $\Delta v_{r,j}$, paired SD $\sigma_{r,j}$, and per-component metric shifts $\{\Delta v_{r,j,k}\}$ across `DES`, `DCS`, `MMD`, `CSS`, `SDD`, `ODS`, `TSR`, `NFS`, and `PSS`.
   - *Stage B — Post-refit distributional & biological check $\mathcal{C}(M'_{r,j})$*: Every score-passing candidate is **immediately refitted on the full training + opt-in dataset for the held-out target stage** (`E12.5`, `E7.75`, or `E8.75 Ctnnb1 KO`) and verified against task-specific distributional bounds in $\mathcal{C}_{\mathrm{bio}}$: mean expression shift $\|\mu(\widehat{\mathcal{P}}) - \mu_{\mathrm{ref}}\|_2$, total transcriptomic variance $\operatorname{tr}\Sigma(\widehat{\mathcal{P}})$, mean detected genes/cell $\bar{d}(\widehat{\mathcal{P}})$, and subpopulation/lineage proportions $\rho(\widehat{\mathcal{P}})$.
3. **`Monitor` (SNR + Per-Metric Non-Regression + Post-Refit Gate & Failure Feedback)**:
   $$\mathrm{Accept}(M', M_r) \iff \Delta v > \tau_v \sigma \;\land\; \big(\forall k,\; \Delta v_k \ge -\delta_k\big) \;\land\; \mathcal{C}(M') = \mathrm{PASS}$$
   with $\tau_v = 0.50$ and $\delta_k = 1.50$. When multiple edits in $A_r$ pass independently, the `Monitor` combines compatible edits and **re-verifies both criteria** (including whole-heart and leave-one-knockout checks to curb adaptive holdout overfitting), promoting $M_{r+1}$ on pass and logging exact failed refit invariants into $\mathcal{H}_{r+1}$ on rejection so the next `Executor` round repairs the structural cause.

---

## Key Findings

### 1. Catching the `+13.9%` Local-Winner / Target-Collapse Trap (`§4.2`, `Figure 2`)

Across the `6.6`-hour (`407`-step) autonomous run, `5`-seed local validation composite rose **`+5.4%` (`181.81 -> 184.30 [Cycle 1] -> 190.80 [Cycle 2] -> 191.62 [Final]`)**:

| Task & Target Stage | Winning Autonomous Mechanism Progression | `5`-Seed Local Gain | Critical Rejected Candidate / Diagnostic Lesson |
|:---|:---|:---:|:---|
| **`T1` Cardiac scRNA-seq (`E8.5–E10.5 -> E12.5`)** | Filtered public-atlas maturation directions + nonzero-masked (`1{x_i > 0}`) entropic unbalanced OT flow matching + `1/[1+(k/k_0)^2]` SVD tapering + residual gene-mean sync | **`+7.4%` (`+4.48` pts)** | Sharpened endothelial vs. mesenchymal `Postn` boundary (`0.83 -> 0.44` ectopic endothelial `Postn`, `0.69 -> 0.75` non-endothelial) while keeping whole-heart mean constant (`0.71 -> 0.69`) |
| **`T2` 3D Embryo Interpolation (`E6.75–E8.0 -> E7.75`)** | Fixed 3D scaffold + `4` joint-SVD germ-layer groups + **global gene-mean synchronization** + `10`-sweep linear assignment | **`+0.7%` (`+0.50` pts)** | Adjusting `6` clusters independently **lowered accuracy** until global gene-mean synchronization reversed the drop (`Fig. 2b`) |
| **`T2` 3D Heart Extrapolation (`E8.25–E10.5 -> E12.5`)** | **Lineage-stratified donor retention quotas** + two-stage linear `CP10K` maturation + `20`-sweep local-block spatial assignment | **`+11.5%` (`+6.29` pts; `+8.8%` whole-heart)** | **Unconstrained `Global tilt` achieved the highest local crop gain (`+13.9%`)**, **but collapsed `E12.5` cardiomyocytes to `23.4%` and total variance `< 575` upon refit**; rejected & logged $\to$ `Lineage quotas` preserved **`43.3%` cardiomyocytes** and **`581.2` variance** |
| **`T3` `E8.75` Mesodermal `Ctnnb1` Knockout** | Cross-stage label harmonization + arrest stage/KO mixing (`Mab21l2`, `Gata4`) + **same-lineage spatial neighbor `MERFISH` imputation** + `3`-strength (`\eta`, incl. `\eta = 0`) Wnt/`Mesp1` mixture | **`+3.2%` (`+1.94` pts)** | Removing `E9.5` degraded validation; local neighbor count imputation beat stage mixing alone and separated `Tbx5+Wnt2+` (`48.84%` vs. `5.61%`) from impaired `Tbx1+Fgf8+` SHF (`28.68%` vs. `6.41%`) |

### 2. NeurIPS 2026 Virtual Embryo Challenge Phase 3 Leaderboard (`Table 1`) & Multi-Metric Divergence

Team `MR-CAS` ranked **1st place** on the official Phase 3 Agent Track held-out test leaderboard (`weighted composite = 238.34` under $S_{\mathrm{total}} = S_{\mathrm{T1}} + \frac{1}{2}S_{\mathrm{T2e}} + \frac{1}{2}S_{\mathrm{T2h}} + S_{\mathrm{T3}}$):

| Task (`Table 1`) | `DES` | `DCS` | `MMD` | `CSS` | `SDD` | `ODS` | `TSR` | `NFS` | `PSS` | Task Score |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **`T1` Cardiac (`5,118` cells)** | `75.75` | `85.51` | `85.20` | `82.55` | — | — | — | — | — | **`82.38`** |
| **`T2` Embryo (`5,000` cells)** | `66.90` | `73.24` | `79.82` | `69.47` | `98.01` | `100.00` | `100.00` | `81.47` | — | **`81.64`** |
| **`T2` Heart (`25,179` cells)** | `68.66` | `74.48` | `75.34` | `81.62` | `90.05` | **`50.95`** | **`100.00`** | `78.69` | — | **`77.11`** |
| **`T3` `Ctnnb1` KO (`7,449` cells)** | `67.52` | `75.05` | **`64.74`** | `70.24` | — | — | — | — | **`96.67`** | **`76.57`** |

- **Aggregate/Scale Metrics Mask Local Placement & Heterogeneity Errors (`§4.3`)**: On `T2 Heart`, tissue scale ratio hit **`100.00` (`TSR`)** and `SDD` hit `90.05` (`k = 15` 3D same-lineage enrichment: `1.81x` cardiomyocytes, `2.71x` endocardial, `2.23x` epicardial across `25,179` cells, `Fig. 4b`), yet local occupancy distribution (`ODS`) scored **`50.95`** (vs. `100.00` on `T2 Embryo`). Likewise on `T3`, perturbation severity (`PSS`) hit **`96.67`** while single-cell distribution `MMD` scored **`64.74`** (`51.06%` `Tbx5` vs. `3.55%` `Tbx1` among the `n = 282` cells expressing `>= 4` contractile markers vs. `6.05%` and `20.32%` in marker-negative cells, `Fig. 5b`)—reinforcing why `Monitor` gates must enforce per-metric non-regression floors ($\Delta v_k \ge -\delta_k$) rather than composite means alone.

---

## HTML-vs-PDF & Manuscript Audit Notes

1. **Exact Text & Table Parity With Additional Vector-Plot Numbers in PDF (`Figures 2–4`, `pp. 6–8`)**: Prose, `Algorithm 1`, `Eqs. 1–6`, and `Table 1` match `100%` between LaTeXML HTML (`1,281` lines) and the `14`-page PDF (`834` lines). The compiled PDF vector figures additionally supply intermediate cycle composite checkpoints (`181.81 -> 184.30 -> 190.80 -> 191.62`, `Fig. 2a`), exact `E12.5` `T1` Starter-vs-Final lineage cell counts across `5,118` cells (`1,087 -> 1,073` cardiomyocytes, `1,519 -> 1,550` endothelium, `1,509 -> 1,451` epicardial/mesenchymal, `442 -> 483` SHF progenitors, `561 -> 561` blood/immune, plus `52.11%` `Tnnt2+Myh7+` and `19.28%` `Hand2+Isl1+` co-detection, `Fig. 3`), and full `k = 5..200` 3D neighborhood enrichment curves (`Fig. 4b`).
2. **Single-Run Observational Trajectory Without Multi-Run Agent Ablations**: Because `Cell-RSI` documents one locked `6.6`-hour (`407`-step) competition trajectory (`Gemini 4 Neon`) and Phase 3 leaderboard evaluation (`Table 1` omits rival teams' scores), the causal necessity of post-refit gating is established by within-run candidate counterfactuals (`Global tilt` `+13.9%` local gain rejected for `23.4%` cardiomyocyte / `< 575` variance collapse vs. `Lineage quotas` `+11.5%` / `43.3%` / `581.2`) rather than multi-run agent-level A/B sweeps.

---

## Relevance to Praxis

- **Post-Refit Distributional & Subpopulation Invariants in RSI Acceptance Gates (`recursive-improvement.md`)**: Extends `"DON'T: Accept modifications based on aggregate metrics alone"` and `"DO: Pass every self-modification through one acceptance gate"` to **horizon-extrapolating and refitted predictors**: whenever local validation selects a model on an earlier/subset split that is subsequently refitted for an unobserved target regime, run unlabeled **post-refit distributional sanity gates** (total variance floor, subpopulation/class-proportion bounds, mean-shift ceilings) *inside* the acceptance check and log failed invariant names to steer the next proposal toward stratified/constrained formulations.

---

## Cross-References

- **Rules**:
  - [`recursive-improvement.md`](../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DON'T: Accept modifications based on aggregate metrics alone"`, `"DO: Move K-fold cross-validated verifiers and exhaustive inactive-candidate sweeps inside sparse-model RSI, and attach permutation and shuffled-train leakage probes to sealed holdouts"`, and `"DO: Pair active-acquisition research harnesses with staged label queries, post-acquisition baseline refits, fixed-improver L3 controls, and orthogonal domain-validity audits"`
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — Multi-metric per-dimension drop floors ($\Delta v_k \ge -\delta_k$) over weighted scalar composites
- **Spec Templates**:
  - [`self-improving-agent.spec.md`](../specs/self-improving-agent.spec.md) — `Executor -> Verifier -> Monitor` role separation, matched-seed SNR thresholds, and post-refit unlabeled distributional invariants
- **Related Skills**:
  - [`recursive-self-improvement-loop`](../skills/recursive-self-improvement-loop/SKILL.md) — Autonomous research/code RSI iteration (`AIDE^2`, `arXiv:2609.26457`)
  - [`decision-only-sequential-acceptance`](../skills/decision-only-sequential-acceptance/SKILL.md) — Guarding against adaptive overfitting on reused validation splits (`Reuse`, `arXiv:2609.33180`)
  - [`pareto-guided-multi-objective-harness-evolution`](../skills/pareto-guided-multi-objective-harness-evolution/SKILL.md) — Multi-metric non-regression and failure-ledger steering (`NavRSI`, `arXiv:2612.25663`)
- **Research Briefs**:
  - [`first-principles-verifier-gated-virtual-organ-rsi.md`](first-principles-verifier-gated-virtual-organ-rsi.md) — Mechanistic physiological closure RSI with in-loop `5`-fold CV and domain-prior audits (`Virtual Organ Atlas`, `arXiv:2612.29735`)
  - [`cytocoscientist-within-task-biological-rsi.md`](cytocoscientist-within-task-biological-rsi.md) — Methodological admissibility gates (`R0–R3`) in biological agent RSI (`CytoCoScientist`)

## Sources

- Liu, Y., Wang, H., Xu, Q., Wen, P., Dai, S., & Huang, Q. (2026). *Cell-RSI: Recursive Self-Improvement Agents for Cell State Evolution in Embryo Development*. `arXiv:2612.32220` (`src:2612-32220`).
