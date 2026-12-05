<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# MAS4BE: Hybrid Bounded-State Multi-Agent Ecosystem Simulation for B2B Resource Allocation

**Paper**: *MAS4BE: An LLM-Driven Multi-Agent Sandbox for B2B Ecosystem Simulation* (`arXiv:2611.36894`)  
**Authors**: Zeyu Wang, Yao Zhao, & Tengyue Ma (Zhejiang University & Alibaba Group)  
**Category**: `cs.AI` (2026-11-27; KDD '27)  
**Triage**: **Research Brief** (domain-bound B2B e-commerce merchant–sales ecosystem simulation across `~20,000` merchants, `30` sales representatives, and `4` homologous paid services in one business unit, paired with transferable bounded-state transition, temporal-leakage, and hybrid ML-ranker coupling lessons)  
**Code / Benchmark**: Authors state code, evaluation scripts, figure data, and a synthetic schema-compatible generator will be released for functional reproduction (no repository URL in `v1`).

---

## Why Not a Standalone Skill?

Although the automated title classifier flagged *"Sandbox"* under execution security, `MAS4BE` (`arXiv:2611.36894`) uses the term *sandbox* in the agent-based modeling sense (`§6`)—an offline daily behavioral simulator where `~20,000` stateful merchant agents and `30` portfolio-assigned sales agents co-evolve over `46` development days and a `28`-day planning cycle on Alibaba/Taobao B2B paid memberships and advertising (`Products A–D`). Per `skill-design-methodology` and `AGENTS.md`, a full-stack domain simulation spanning CRM data adapters, sales-pitch selection, `4`-mechanism Bass/ABM diffusion, prefix-fitted product calibration, and GBDT feature augmentation is a **task-level, domain-bound system** evaluated within a single platform and region rather than one portable subtask procedure—and its core replay/state-isolation primitives overlap existing KB procedures such as [`sealed-replayable-agent-audit-log`](../skills/sealed-replayable-agent-audit-log/SKILL.md) and [`world-model-trust-gating`](../skills/world-model-trust-gating/SKILL.md). However, its **strict division of labor across LLMs, deterministic transition clamps, and tabular GBDT rankers**, its **negative prototype result on LLM-initiated peer chatter**, and its **`19.6%` post-evaluation tier-drift leakage audit** provide high-signal quantitative guardrails for multi-agent simulation and evaluation rules.

---

## 1. Architecture / Setup & Manuscript Verification Notes

`MAS4BE` advances persistent joint ecosystem state $\mathbf{Z}_D \to \mathbf{Z}_{D+1}$ in daily ticks (`Algorithm 1`) under strict temporal truncation at $D - 1$ (target-day $y_{m,P,D}$ and all future conversions are hidden from agent prompts, hashed identifiers and allowlisted summaries strip raw CRM PII, and `10` concurrent workers run disjoint sales portfolios in `2–3` minutes per product-day, averaging `1,238` `Qwen3.7-Max` calls / `~1.6M` tokens / `< $25`/day across all `4` products):
- **Hybrid Merchant–Sales Interaction (`§3.3`)**: On each capacity-constrained contact ($|\mathcal{C}_s(P,D; u_D)| \le K_s(D)$), the sales LLM selects a whitelisted action + anonymous social proof, and the merchant LLM (`4` bounded memory layers + allowlisted readiness/belief/relationship/risk state) returns schema-constrained objections, commitment, propensity $q$, and proposed state deltas $\Delta_j \in [-0.5, 0.5]$. Free-form text never writes to state; deterministic code applies saturating clamps $s_j \leftarrow \operatorname{clamp}(s_j + g_j(s_j, \Delta_j), 0, 1)$ where $g_j(s, \Delta) = \Delta(1 - s)$ for $\Delta \ge 0$ and $\lambda_j \Delta s$ ($\lambda_j > 1$) for $\Delta < 0$, blends purchase intent $s_{\mathrm{intent}} \leftarrow (1 - \alpha)\widetilde{s}_{\mathrm{intent}} + \alpha q$ ($\alpha = 0.7$), computes calibrated outcome probability $P(o) = \sigma(\kappa(z_o - \theta_o)) d_{\mathrm{fatigue}} d_{\mathrm{repeat}}$ (`Eq. 2`) against a deterministic `(merchant, day, seed)` hash threshold, and routes `< 1%` JSON-parse failures to deterministic fallbacks.
- **Order-Invariant Snapshot Population Dynamics (`§3.4`)**: All `4` background mechanisms read pre-update day-$D$ snapshots and write to $D + 1$ so results never depend on within-day iteration order: (1) **temporal decay/fatigue**; (2) **clipped batch peer mean-reversion** $s_{m,d} \leftarrow s_{m,d} + \gamma_d (\bar{s}_{g(m),d} - s_{m,d})$ ($|\gamma_d| \le 0.05$; prototyping LLM-driven peer-to-peer exchanges gave **zero measurable fidelity gain** while multiplying LLM calls and batch cost); (3) **start-of-day snapshotted simulation-only social proof** (real purchase labels never enter the bank; within-day outcomes append only at end-of-day sync); and (4) **calibration-frozen market-heat / product-activity indices**.
- **Causally Separated Downstream Interface (`§3.5`, `§4.1`)**: Chronological split of `46` development days (evolving `Products A & B`) followed by a frozen `28`-day holdout across `Products A–D`, where `Products C & D` enter cold-start at evaluation time with prompts, schemas, and transition logic frozen from `A/B` (using only aggregate product-level threshold/market calibration). Sandbox population signals $\mathbf{g}(u)$ feed downstream `52`-feature merchant `GBDT` rankers **one-way** without feedback into the generating trajectory.

**Manuscript Verification & Cross-Check Notes (`_html.txt` vs. `_pdf.txt`)**:
1. **HTML math-token drop on sub-sampling convergence (`§4.1`)**: In `2611.36894_html.txt` (line 169), the visible HTML math span renders as `r = → → 0.82` before the raw LaTeX alt string, dropping the two intermediate sub-sample correlations; `2611.36894_pdf.txt` (line 433) confirms the exact sequence **`r = 0.72 -> 0.77 -> 0.82`** converging above `1,000` merchants.
2. **Unrounded `Δr` vs. rounded column differences (`Table 1` bottom)**: On `Product A` (`46`-day dev, `LLM-Small`), `Full sandbox` is `0.643`, while `w/o social proof` (`0.632`), `w/o initial memory` (`0.632`), and `w/o all population dynamics` (`0.625`) list `Δr = -0.012`, `-0.012`, and `-0.019` (differing by `0.001` from rounded subtraction `-0.011` and `-0.018`, as noted in the `Table 1` footnote). Individual drops (`-0.007` to `-0.012`) also sit inside cross-seed `SD = 0.014` (`directional` only).
3. **Uncalibrated `Table 2` base flow (`~29/day`) exceeding observed `Product A` conversions (`~24/day`)**: `Table 2` (`5`-day single-seed budget sweep) reports `35.4 -> 40.6` simulated conversions/day, while `§4.3` notes that the uncalibrated non-contact base flow (`~29/day`) already exceeds `Product A`'s observed total (`~24/day`), making the implied `~18%–29%` contact-attributable share non-identifiable in absolute count terms.
4. **Non-comparable signal definitions across `Table 3` `Panel A` vs. `Panel B`**: Both panels share the `28`-day holdout and happen to report `+0.020` macro `ΔAUC`, yet per-product gains diverge (`Product A`: `+0.017` in `Panel A` vs. `+0.030` in `Panel B`; `Product D`: **`+0.047`** in `Panel A` vs. **`+0.013`** in `Panel B`) because `Panel A` adds the **deployed single industry-day scalar**, whereas `Panel B` evaluates a **richer multi-component sandbox signal** that overfits sparse-label `Product D` relative to the single scalar.
5. **Unrounded `31.2%` online lift & cluster-underpowered MDE (`Table 4`, `§4.5`)**: Displayed `ITT` rates `2.43% / 1.85%` yield `+31.35%` (`31.4%`), whereas `31.2%` is computed from unrounded rates (`Table 4` note). Pre-registered simple binomial `80%`-power MDE was `0.55` pp (`< +0.58` pp), but `30`-representative clustering (`design effect ≈ 1.5`, `SE ≈ 0.24` pp) raises true MDE to **`~0.68` pp (`> +0.58` pp)**.

---

## 2. Core Empirical Findings

### Finding 1: Hybrid Stateful Simulation Doubles Explained Trajectory Variance Over Same-Information Supervised `GBDT` (`Table 1`)
Across the `28`-day holdout (`~20,000` at-risk merchants, daily observed first-purchase rates `~0.02%–0.12%`, `400` paired bootstrap resamples, `10,000` permutation draws $p < 0.01$):

| Method | Prod. A (Dev) | Prod. B (Dev) | Prod. C (Cold-Start) | Prod. D (Cold-Start) | Macro Pearson $r$ |
|:---|:---:|:---:|:---:|:---:|:---:|
| `GBDT aggregate` (daily refreshed merchant ranker mean) | `0.12` | `0.22` | `0.08` | `0.05` | `0.12` |
| `Persistence` ($D - 1$ observed rate) | `0.32` | `0.28` | `0.17` | `0.12` | `0.22` |
| `Prophet` / `ARIMA(1,1,1)` (rolling-origin fit on 46d prefix) | `0.33` / `0.38` | `0.48` / `0.45` | `0.27` / `0.31` | `0.18` / `0.22` | `0.32` / `0.34` |
| `Det. sandbox` (legacy rule simulation) | `0.42` | `0.69` | `0.51` | `0.43` | `0.51` |
| `Exogenous-feature GBDT` (same calendar/market/penetration/contact inputs) | `0.65` | `0.61` | `0.57` | `0.52` | `0.59` |
| `MAS4BE – Rules only` (bounded state + CRM memory + 4 dynamics, no LLM) | `0.67` | `0.81` | `0.69` | `0.63` | `0.70` |
| `MAS4BE – LLM-Small` / `LLM-Medium` | `0.71` / `0.78` | `0.81` / `0.83` | `0.72` / `0.77` | `0.70` / `0.73` | `0.74` / `0.78` |
| **`MAS4BE – LLM-Large` (`Qwen3.7-Max`, primary)** | **`0.82`** `[0.61, 0.93]` | **`0.89`** `[0.74, 0.96]` | **`0.85`** `[0.66, 0.94]` | **`0.80`** `[0.58, 0.91]` | **`0.84`** |

- **Doubling explained variance beyond shared exogenous inputs**: `MAS4BE – Rules only` already lifts macro $r$ from `0.51` (`Det. sandbox`) and `0.59` (`Exogenous-feature GBDT`) to **`0.70`** (`+37%` over legacy sandbox), and `LLM-Large` reaches **`0.84`** ($r^2 \approx 0.35 \to 0.71$), beating `Rules only` by paired **`Δr = +0.14` (`95% CI [0.09, 0.19]`)** overall (`+22%, +10%, +23%, +27%` relative across `A–D`; `Product D` paired `+0.17`, `CI [0.05, 0.29]`; `Small` vs. `Rules` `+0.04` is directional only at $p = 0.089$).
- **Zero-retraining cross-product transfer (`Products C & D`)**: Frozen `A/B` prompts and schemas reach **`r = 0.85` (`C`) and `0.80` (`D`)**, with product-specific residual correlation **`0.71` macro** vs. `0.61` predictable from homologous peer-product trajectories alone, and industry-cohort rank correlation Spearman **`ρ = 0.83`** (vs. `0.73` from initialized state alone across the `10` largest `Product A` industries).

### Finding 2: Contact-Budget Saturation (`Table 2`) & LLM-Specific Downstream `GBDT` Transfer (`Table 3`)
- **What-if contact saturation (`Table 2`, `Product A`, `5` days)**: Raising per-rep daily cap $K \in \{3, 5, 10, 20\}$ grows team contacts/day `78.2 -> 106.4 -> 140.0 -> 146.0` (far below nominal `30 × 20 = 600` due to eligibility/fatigue/score filtering in $\pi_D$) and plateaus simulated conversions at **`K = 10` (`+14.7%`, `35.4 -> 40.6`/day)** with **`0%` additional gain at `K = 20` (`40.6`/day)**.
- **LLM simulation carries individual ranking signal that `Rules only` misses (`Table 3`)**: Appending the lagged ($D - 1$) sandbox industry-day scalar to a `52`-feature merchant `GBDT` lifts `28`-day holdout `AUC-ROC` across all `4` products (`A`: `0.770 -> 0.787` [`+0.017`]; `B`: `0.802 -> 0.810` [`+0.008`]; `C`: `0.731 -> 0.739` [`+0.008`]; `D`: **`0.684 -> 0.731` [`+0.047`, `CI [0.032, 0.062]`]**; **Macro `0.747 -> 0.767`, `+0.020` [`CI [0.015, 0.026]`]**; macro `AUC-PR +0.013`, `Precision@K +0.007`, `Recall@K +0.027`). Under matched source ablation (`Panel B`), LLM-generated propensities recover **`88%` (`95% CI [79%, 98%]`, `+0.020 / +0.023`)** of real trailing `28`-day industry conversion history, whereas **rule-generated propensities (`Rules only`) add no measurable `AUC`** despite achieving `r = 0.70` aggregate trajectory correlation.
- **`19.6%` post-evaluation grouping leakage caught during auditing (`§5`)**: Merchant tier/group classifications changed for **`19.6%` of merchants** over the `28`-day evaluation window; joining a post-evaluation grouping snapshot artificially inflated apparent gains across all `4` products until pre-evaluation industry membership was frozen.

### Finding 3: Three-Arm Randomized Field Experiment Isolates Sandbox Signal From Workflow Novelty (`Table 4`)
Across **`n = 29,526` merchants** randomized `1:1:1` (`9,842` per arm) within product and sales-rep portfolio (`30` reps retaining human discretion, `28` days):
- **Primary `ITT` first-purchase lift**: `MAS4BE (full)` reached **`2.43%` vs. `1.85%` `Control`** (**`+0.58` pp**, `31.2%` relative lift; cluster-robust `95% CI [0.10, 1.05]`, **`p = 0.018`**; covariate-adjusted `+0.57` pp, `p = 0.013`; randomization inference `p = 0.021`; small-cluster $t_{29}$ `CI [0.07, 1.09]`, `p = 0.027`; descriptive per-protocol `+1.31` pp, `p = 0.009`), with unchanged contact completion (`23.1%` vs. `22.4%`, `+0.7` pp, `CI [-0.5, 1.9]`) and `92.6%` vs. `90.8%` assignment compliance.
- **No-sandbox workflow ablation (`Panel C`)**: Stripping only the sandbox-derived scalar and persistent agent state while keeping the rest of the workflow (`MAS4BE no sandbox`) collapsed conversion to **`1.89%` (`+0.04` pp vs. `Control`, `CI [-0.42, 0.51]`, `p = 0.86`)**, yielding a **`+0.54` pp (`CI [0.07, 1.01]`, `p = 0.024`)** full-vs-no-sandbox contrast that attributes the online lift directly to population simulation.

---

## 3. Practical Implications for Agent Engineering

1. **Assign tabular ML, deterministic code, and LLMs to complementary roles**: Keep sub-second `GBDT` models on real-time individual entity ranking (where direct LLM scoring underperforms), enforce capacity/schema/saturating-clamp state transitions (`Δ_j ∈ [-0.5, 0.5]`) and calibrated sigmoid outcome firing in deterministic code (`< 1%` parse failures routed to fallback), and reserve LLM calls for context-sensitive interaction responses (`+0.14` macro $r$ and `88%` real-history `AUC` recovery where `Rules only` adds `0` `AUC`).
2. **Use start-of-day snapshot batch updates instead of LLM-to-LLM peer chatter for background diffusion**: Apply peer mean-reversion ($|\gamma_d| \le 0.05$) and anonymous social-proof lookups against frozen pre-tick snapshots so daily runs are strictly order-invariant and cheap (`1,238` calls / `< $25` across `4 × 20,000` merchant-days); skip agent-initiated peer dialogues when deterministic group diffusion matches trajectory fidelity.
3. **Freeze pre-evaluation cohort memberships and keep simulator-to-ranker feature flow strictly one-way**: Never join post-hoc entity tier/segment snapshots during longitudinal replay (`19.6%` merchant tier drift creates ubiquitous lookahead leakage), prefer parsimonious single-scalar segment forecasts over multi-component features on sparse cold-start targets (`+0.047` vs. `+0.013` `ΔAUC` on `Product D`), and never feed enhanced ranker outputs back into the generating sandbox trajectory.
4. **Separate correlation fidelity ($r$) from level calibration before reading counterfactual counts**: High Pearson $r$ (`0.82–0.89`) validates temporal co-movement and relative saturation points (`K = 10` plateau), not raw event baselines (`~29/day` uncalibrated vs. `~24/day` observed).

---

## Cross-References

- **Rules**:
  - [`multi-agent-coordination.md`](../rules/multi-agent-coordination.md) — `"DO: Use deterministic scripts for supervision polling, not LLM calls"` and `"DO: Bound multi-agent routing diameter to two hops and preflight parallel tool-call batching and active-parameter floors before deploying peer relays"`
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Grade deterministic agent replay across output, pre-oracle database state, and RNG/session state while isolating test oracles from export trackers"`
  - [`adk-workflow-architecture.md`](../rules/adk-workflow-architecture.md) — `"DO: Evaluate deterministic policy checks BEFORE invoking generative models"`
  - [`recursive-improvement.md`](../rules/recursive-improvement.md) — `"DO: Pair sub-second System-1 action scorers with past-present-future harness modules, consecutive-loss quarantine, and audited asynchronous System-2 synthesis volume"`
- **Spec Templates**:
  - [`adk-multi-agent-a2a.spec.md`](../specs/adk-multi-agent-a2a.spec.md) — Layered bipartite/cohort multi-agent topologies and order-invariant state synchronization
  - [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Pre-evaluation cohort-membership freezing, temporal `$D-1$` cutoffs, and cluster-adjusted field-trial power checks
- **Related Skills**:
  - [`sealed-replayable-agent-audit-log`](../skills/sealed-replayable-agent-audit-log/SKILL.md) — Seed-controlled, append-only event traces for paired counterfactual replay
  - [`world-model-trust-gating`](../skills/world-model-trust-gating/SKILL.md) — Calibrating and gating model-predicted trajectories before downstream decision use
  - [`asynchronous-system1-harness-evolution`](../skills/asynchronous-system1-harness-evolution/SKILL.md) — Decoupling offline/batch LLM simulation from sub-second online scoring paths
- **Research Briefs**:
  - [`frontier-autolab-org-simulation-pitfalls.md`](frontier-autolab-org-simulation-pitfalls.md) — Temporal/hindsight leakage and uncalibrated dynamics in longitudinal multi-agent firm simulations (`arXiv:2609.36739`)
  - [`lilo-multi-agent-conversational-sandbox-study.md`](lilo-multi-agent-conversational-sandbox-study.md) — Orchestrator-mediated context boundaries and advisory human-in-the-loop deployment in behavioral sandboxes (`arXiv:2611.14260`)
  - [`appworld-replay-fidelity-hidden-state-oracles.md`](appworld-replay-fidelity-hidden-state-oracles.md) — Deterministic PRNG hashing and state-snapshot isolation for paired agent replays (`arXiv:2611.11216`)
  - [`cyphermas-multi-agent-routing-reliability-benchmark.md`](cyphermas-multi-agent-routing-reliability-benchmark.md) — Cost and reliability advantages of bipartite/hub topologies over peer-to-peer message chains (`arXiv:2611.33242`)

## Sources

- Wang, Z., Zhao, Y., & Ma, T. (2026). *MAS4BE: An LLM-Driven Multi-Agent Sandbox for B2B Ecosystem Simulation*. `arXiv:2611.36894` (`src:2611-36894v1`).
