---
name: coupled-mechanism-recursive-deterioration-audit
description: >
  Audit self-improving systems that combine artifact reuse (pseudo-labels,
  preference buffers, archives, learned judges) with adaptive task/environment
  selection for joint amplification and silent recursive self-deterioration
  (`RSD`) using primitive-arrow `2x2` factorial ablations (`F, D, E, I`),
  closed-state central-difference one-round Jacobian estimation, shared
  correction-budget slack accounting, and fixed external protected-objective
  monitoring.
source: "arXiv:2612.31822"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Coupled-Mechanism Factorial & Correction-Budget Audit Against Recursive Self-Deterioration (`RSD`)

## When to Use

Use this procedure before combining—or when diagnosing multi-round degradation in—**recursive self-improvement (RSI) and continual self-training pipelines** that run two or more feedback mechanisms through the same learner $x_t$ (`arXiv:2612.31822`):
- **Inherited-artifact routes ($d_t$)**: Self-generated preference buffers, pseudo-label stores, EMA/self-trained judges, or agent/skill archives whose errors persist even if the learner checkpoint is replaced.
- **Adaptive-environment routes ($z_t$)**: Self-selected prompt/task curricula, confidence/agreement-filtered pools, or active-learning selectors steered by the learner (plus optional **direct `artifact -> environment` coupling $\xi$**, e.g., stored judge scores or buffer promotions steering prompt selection).
- Standard **leave-one-out ablations** (`Full` vs. `Full \setminus D` vs. `Full \setminus E`) or **single-mechanism stability tests** are currently used, masking cross-mechanism paths $\Pi_{t,K}^{(DE)}$ that deplete the learner's shared correction budget $c = 1 - G_I$ or aggravate deterioration by **`+21.10` percentage points** (`RoTTA`, `Table 20`), while the system's internal evaluation $R_t$ (`self-judge` or curated-stream loss) stays blind or delayed (`Silent RSD`).

**Do NOT use when:**
- Only a **single** feedback route exists and you have not verified against a **matched open-loop (`OL`) replay**: on single-route `CoTTA`-style mean-teacher `CIFAR-100-C` (`Appendix N.2`, `Tables 17–18`), `99.80%` (`261,739 / 262,260`) of updates report internal loss improvement ($g_j > 0$) while protected performance $P$ falls `-0.22` nats (`95% CI [-0.31, -0.13]`, `17 / 20` runs), **but** a matched open-loop stream (`OL`) declines similarly (`-0.19` nats, `[-0.28, -0.10]`, `16 / 20` runs)—proving internal-vs-protected proxy disagreement, *not* recursion-caused `RSD` (`§5.2`).
- Your projected state readout omits hidden state that drives future updates (such as **optimizer momentum** in `ResNeXt` SGD, where `0 / 132` candidate 4D projections passed the `5` closed-state identification checks in `Appendix N.2.4`): when state closure fails, **do not compute spectral-radius boundaries**—rely strictly on the **`2 × 2` realized factorial ablation (`Step 2`)** and **fixed external protected-objective trend gating (`Step 4`)**.

## Core Insight

In a coupled round updating learner $x_{t+1} = F_\gamma(x_t, d_t, z_t)$, artifact $d_{t+1} = Q_\gamma(x_{t+1}, d_t, z_t)$, and environment $z_{t+1} = E_\gamma(z_t, x_{t+1}, d_{t+1})$ (`Eq. 2`), the `K`-round Jacobian product $\Pi_{t,K} = J_{t+K-1} \cdots J_t$ decomposes over primitive derivative arrows into $\Pi_{t,K} = \Pi_{t,K}^{(0)} + \Pi_{t,K}^{(D)} + \Pi_{t,K}^{(E)} + \Pi_{t,K}^{(DE)}$, where inclusion–exclusion (`Proposition 1`, `Eq. 5`) isolates the **joint cross-mechanism path family**:
$$\Pi_{t,K}^{(DE)} = \Pi_{t,K} - \Pi_{t,K}^{-z} - \Pi_{t,K}^{-d} + \Pi_{t,K}^{-dz}$$
Even with **zero direct link ($\xi = 0$)** between $d$ and $z$, learner-mediated paths $x \to d \to x \to z \to x$ activate at horizon **$K \ge 3$** ($K \ge 2$ when $\xi \neq 0$, `Appendix D.4`) and draw from the learner's single **correction budget $c = 1 - G_I$** ($G_I = a$). Under reinforcing routes (`Assumption R`), single-mechanism runs attenuate whenever $G_D = \frac{\mu\delta}{1 - \phi} < c$ and $G_E = \frac{\eta\kappa\chi}{1 - \omega} < c$ (the entire square $[0, c)^2$), **yet the coupled system amplifies ($\varrho(J_F) > 1$) and undergoes `RSD` (`Proposition 5`: $L_{t+K}/L_t \to |\lambda_\star|^{2K}$) whenever slack $\Delta \le 0$ (`Theorem 3`, `Corollary 4`, `Eqs. 10–12`)**:
$$\Delta := c - G_D - G_E - G_\times < 0 \quad \Big(G_\times = \frac{\mu\,\eta\xi\,\chi}{(1 - \phi)(1 - \omega)} = \theta\,G_D G_E\Big), \qquad \frac{\eta_c^F}{\eta_c^E} = \underbrace{\left(1 - \frac{G_D}{c}\right)}_{\text{budget depletion}}\underbrace{\frac{\kappa}{\kappa + \xi b}}_{\text{route strengthening}}$$
Thus, on **at least `50%` of the single-mechanism-safe square $[0, c)^2$** (and strictly more when $\theta > 0$), two individually safe mechanisms fail together! Worse, if the internal reported loss $W_R = W_R^0 + \varepsilon W_P$ has small visibility $\varepsilon = v_\star^\top W_R v_\star / v_\star^\top W_P v_\star$ along the growing mode $v_\star$ (`Proposition D.3`), an internal running-minimum monitor ($\tau$) delays detection until $t_{\mathrm{det}} = \frac{\log(1/\varepsilon)}{2\log|\lambda_\star|} + O(1)$ rounds—when protected loss already reaches **$[\tau/\varepsilon,\ \lambda_\star^2 \tau/\varepsilon]$** (and never fires at $\varepsilon = 0$, producing persistent **Silent RSD** $T_K(R; t) > 0 > T_K(P; t)$ even when $R$ and $P$ share the exact same global optimum!).

| Experiment / System (`arXiv:2612.31822`) | Single-Mechanism Behavior (`D-only` / `E-only` / `Both-off I`) | Coupled Full-System Outcome (`F`) & Interaction `F - D - E + I` | Estimator / Diagnostic Verification |
|:---|:---:|:---:|:---|
| **Controlled Two-Mechanism Linear-Predictor Simulations (`441` grid settings + `14` sweeps, `20` seeds, `T = 80`, `§5.1`, `Table 7`)** | Square $[0, c)^2$ ($c = 0.3$, `60` settings): `D-only` & `E-only` both attenuate ($\hat{\varrho} = 0.92$ at Point A $G_D = G_E = 0.2, \xi = 0$) | **`381 / 381` labeled (`339 / 339` outside band) match Theorem 3**; inside $[0, c)^2$: **`38` attenuate, `18` amplify jointly** (`4` boundary-inconsistent); Point A amplifies ($\hat{\varrho} = 1.07$) with **Silent RSD** | Median $\hat{\varrho}$ error **`0.09%`**; all `14` thresholds within **`<= 2%`** (`\xi_c`: pred `1.000`, meas `1.003`; opposing rescue `\kappa_c^F`: pred `-0.250`, meas `-0.246`); `190` amplifying loss slopes within **`0.08%`**; $t_{\mathrm{det}}$ slope corr **`0.9996`** |
| **Digit Self-Training Base Identification (`64` px + spurious $f_S$, `Stage A` `48` seeds $\to$ `Stage B` `99` settings $\times$ `12` fresh seeds, `Tables 11–13`)** | One-round $\hat{\varrho}$ at $\rho_{\mathrm{f}} = 1, \xi = 0$: `D-only` **`0.863 ± 0.004`** (pred `0.864`), `E-only` **`0.815 ± 0.004`** (pred `0.815`) | Full loop $\hat{\varrho} =$ **`0.989 ± 0.003`** (re-identified pred **`0.990` `[0.989, 0.991]`**); interaction `F - D - E + I` is **`0.000` at $K \le 2$**, emerges at **$K = 3$ (`0.013–0.023`)**, carries **`82%–91%`** of $K = 20$ response | `Stage B` (`99` settings): `r = 0.99` (`2.8%` med. err; `0.008` MAE for `< 0.97`), **but** one-round central-difference estimator hits **`99.7%`** side-of-one accuracy vs. **`68.7%`** for `Stage B` (`300` matrices, `\varrho \in [0.9, 1.1]`) |
| **Digit Self-Training Strong-Coupling Post-Burn-In (`20` seeds, `80` rounds, `Table 14`, `Table 15`)** | `I`: $\hat{\varrho} = 0.508$, `D`: `0.775`, `E`: `0.720`; **zero protected decline** ($p \ge 0.34$ across `I, D, E`) | `Full` $\hat{\varrho}$ rises `0.972` ($\xi=0$) $\to$ `0.980` ($\xi=0.2$) $\to$ `0.996` ($\xi=0.6$, $P$ drops $p = 0.016$) $\to$ **`1.003` ($\xi=0.8$, $p < 0.001$, $P$ drops $p = 0.007$)** $\to$ **`1.008` ($\xi=1.0$, $p < 10^{-5}$, $\Delta P = -0.047 ± 0.037$ nats)** | Replacement promotion (`1.000–1.013`) fixes additive `2x` double-counting (`1.04–1.20`); common-trajectory `A` vs. realized `B` (`100` seeds, `Table 15`): `5/6` equivalent within `20%` at $\xi = 0$ (`B` `3%–17%` `< A` at $\xi = 1$) |
| **Published `RoTTA` on Recurring `CIFAR-100-C` (`15` corruptions $\times$ `20` visits, `5` pre-registered seeds `2020–2024`, `Tables 19–20`)** | Error $\Delta$ (visit 20 $-$ visit 1; unadapted `46.45%`): `Both-off I`: `+5.24` (`34.06% -> 39.30%`); `E-only` (admission): **`+4.93`** (`E - I = -0.31 [-0.67, 0.04]`); `D-only` (targets): **`+34.20`** (`D - I = +28.96`) | `Full RoTTA (F)`: **`+54.99` points** (`35.42% -> 90.41%`, exceeds unadapted at visit `6` vs. visit `9` for `D-only`); **`2 × 2` interaction `F - D - E + I = +21.10` points (`95% CI [15.70, 26.25]`)** in `5 / 5` seeds | Harmless-alone confidence admission (`E - I = -0.31`) adds **`+21.10` pp** extra error when coupled with EMA targets through the same learner (deterministic kernels bit-identical; non-deterministic kernels vary up to `13.6` pts!) |

*(Manuscript verification note: `100%` of theorems, proofs, and `Tables 1–20` match verbatim between the `2,995`-line LaTeXML HTML and `58`-page [`3,328`-line] PDF [`https://github.com/mivolis/RSD`]. Minor vector-plot axis phrasing differs slightly between `PDF Fig. 2` plot labels [`defect return`, `environment closure`, `cross-link`, `stable separately, unstable together` on `p. 10`] and caption/body terminology [`defect mediated effect`, `environment sensitivity`, `direct coupling`, `attenuate alone, amplify together`].)*

## Step-by-Step Procedure

### Step 1: Map the Recursive Loop Into Disjoint `(Learner x, Inherited Defect d, Environment z)` Blocks + Direct Coupling `\xi`

Before running ablations or stability estimates (`§3.1`, `Appendix L.1`):
1. **Assign every state variable carried across rounds to exactly one block**:
   - **Learner `x_t`**: Parameters updated each round **plus all optimizer state** (e.g., SGD momentum / Adam moments) that influences the next update.
   - **Inherited defect `d_t`**: Persistent artifacts produced by the learner and consumed in later rounds (pseudo-label/preference buffers, learned judges, code/skill archives) that would persist even if $x_t$ were reset.
   - **Environment `z_t`**: Task, prompt, or data-selection state responding to the learner (curriculum weights, agreement/confidence-filtered pools, active-learning queues).
2. **Identify direct `d <-> z` coupling `\xi` separately from learner-mediated loops**: Flag any mechanism where artifact state directly steers task/data selection without passing through $x_t$ first (e.g., buffer-to-pool promotion or stored self-judge scores ranking prompt pools)—remembering that when a promoted item *replaces* a curated slot, curation scales by $(1 - \xi)$ rather than adding on top (`Appendix N.1.5`).

### Step 2: Run a `2 × 2` Four-Arm Primitive-Arrow Factorial Ablation (`F, D, E, I`)—Never Leave-One-Out Alone

Replace `3`-arm leave-one-out ablations (`F`, `F \setminus D`, `F \setminus E`), which lack the `Both-off (I)` baseline needed to separate single-mechanism harm from cross-mechanism interaction (`§1`, `§3.3`, `Appendix D.4`, `Appendix N.3`):
1. **Sever primitive arrows *before* composing a round**: Build all four arms—**`Full (F)`**, **`Defect-only (D)`**, **`Environment-only (E)`**, and **`Both-off / Learner-only (I)`**—by replacing the learner-driven input to the removed route with a **clean frozen reference / target** (e.g., frozen source-model teacher in `RoTTA` `Table 19`, or masking the spurious feature channel $f_S := 0$ at that route's query site in `Table 9`) while sharing random seeds and deterministic compute kernels (`non-deterministic GPU kernels shifted single-seed RoTTA error by up to 13.6 pp`, `Appendix N.3`).
   - **Never** extract a principal coordinate submatrix (e.g., `(x, z)` of $J_F$), which retains folded within-round routes through $d$ (`(J_F)_{zz} = \omega + \eta\kappa\chi + \eta\xi\mu\chi$, falsely predicting an `E-only` crossing at $\xi = 0.25$ in `Figure 6b`).
   - **Never** freeze an ablated driver at an uncentered nonzero initial error $\psi_{S,0}$, which injects a constant bias instead of $J_I$ (`Table 6`: agreement drops `100% -> 73%` with `40` inconsistent cells).
2. **Compute single-mechanism contrasts and the `2 × 2` interaction across $K \ge 3$ rounds**:
   - Evaluate `D - I` (standalone artifact effect), `E - I` (standalone environment effect), and the **realized factorial interaction** $\mathcal{I} = F - D - E + I$ paired by seed.
   - Ensure the horizon satisfies **$K \ge 3$** ($K \ge 2$ with direct coupling $\xi > 0$), because learner-mediated cross-paths $x \to d \to x \to z \to x$ equal zero at $K \le 2$ (`Table 13`). Note that on nonlinear diverging trajectories, $\mathcal{I}_{t,K}$ approximates exact common-trajectory $\Pi_{t,K}^{(DE)}$ up to $4 K M^{K-1}(L \varepsilon_{\mathrm{traj}} + \varepsilon_{\mathrm{mask}})$ (`Eq. D.1`, `Table 15`).

### Step 3: Estimate Closed-State One-Round Jacobians and Check Shared Correction-Budget Slack `\Delta`

When pre-integration regime prediction is desired (`§4.1–4.3`, `Appendices N.1.7, N.2.4`):
1. **Verify the `5` closed-state identification checks first (`Appendix N.2.4`)**: Confirm on reduced state coordinates $(x, d, z)$ that (i) every coordinate resolves above evaluation noise, (ii) displacement matrix is full rank with condition number $\le 1,000$, (iii) maps fitted at two perturbation scales $h$ agree within `25%` (`h = 0.1` vs. `0.3` agreed within `0.002` in `N.1.7`), (iv) held-out perturbation predictions beat both identity and zero baselines, and (v) perturbing omitted state (e.g., optimizer momentum) does not alter future readouts. If any check fails, skip spectral prediction and rely on Steps 2 and 4.
2. **Use central-difference one-round perturbations across *all* state blocks (`99.7%` vs. `68.7%` accuracy)**: Perturb every block $S_t \pm h e_j$ ($j \in \{x, d, z\}$) for **one round** under shared random draws, stack $u = 2 h e_j$ and $v = \Phi(S_t + h e_j) - \Phi(S_t - h e_j)$, and fit $\bar{J} = V U^\top (U U^\top)^{-1}$ (`\hat{\varrho} = \varrho(\bar{J})`). Do **not** push $x$ alone and fit multi-round log-slopes (`Stage B`), which excites fast-decaying modes ($\lambda \approx 0.13, 0.36$) and misclassifies `31.3%` of near-boundary systems (`Appendix N.1.7`).
3. **Budget mediated effects against `c = 1 - G_I`**: From single-mechanism runs (`D`, `E`) plus a `1`-round masked direct-coupling calibration for $\xi$ (using replacement scaling $(1 - \xi)$ when promotion displaces curation), compute $G_I = a$, $G_D = \frac{\mu\delta}{1 - \phi}$, $G_E = \frac{\eta\kappa\chi}{1 - \omega}$, and $G_\times = \frac{\mu\eta\xi\chi}{(1 - \phi)(1 - \omega)}$. Under reinforcing routes (`Assumption R`), require positive slack **$\Delta = (1 - G_I) - G_D - G_E - G_\times > 0$** (with safety margin away from `|\varrho - 1| < 0.03`, where finite-window fluctuations can still cause $\Delta P < 0$, e.g., $\xi = 0.6, \hat{\varrho} = 0.996, p = 0.016$ in `Table 14`). When a route *opposes* deviations (signed compensation, `Appendix E.3, G–H, J.2`), check **all four Schur inequalities (`Eq. E.10`)** so negative feedback does not trigger `-1` alternating overshoot (`-(1+a)(1+\phi) < B_D`).

### Step 4: Gate Every Round on a Fixed External Protected Objective `P_t` Excluded From Training and Selection

Never rely on the system's internal self-judge, training loss, or curated-pool validation $R_t$ to detect `RSD` (`§3.4`, `§4.4`, `Proposition D.3`):
1. **Maintain an immutable external protected panel `P_t`**: Fix tasks, decorrelated/unadapted distributions, and an external evaluator **before** tuning $\gamma$, excluding $P_t$ strictly from training, curriculum selection, and archive admission—and pass every persistent self-modification through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).
2. **Account for phase dips, transient shocks, and low-support blind spots**:
   - Evaluate multi-round trends away from cyclic distribution-shift boundaries (e.g., `JPEG -> Gaussian noise` block-15 dip `-0.35` nats biased `last - first` to `+0.87` nats while `late 5 - early 5` and after-block-5 all confirmed `-0.22` to `-0.32` nats decline, `Table 18`), and check long horizons when high environment retention ($\omega = 0.9, \varrho = 0.986$, `Figure 6d`) causes transient finite-window `RSD` up to $K = 40$ before recovering at $K = 80$.
   - Disaggregate low-support protected slices (`mass q > 0`, `Appendix K.2`): low support simultaneously shrinks the learner's gradient correction budget $c(q) = \alpha q \bar{w}$ (`Eq. K.2`) **and** suppresses aggregate penalty visibility ($\varepsilon \propto q$, requiring error $|x| \ge \sqrt{2\tau / (q w)}$ to surface in an aggregate mean, `Eq. K.3`).

## Environment Caveats

- **Local linearization vs. post-boundary saturation (`§5.2`, `Appendix N.1.5`)**: Linearized mediated-effect sums accurately locate the attenuation regime and unit-root crossing (`MAE 0.008–0.010` for predicted $\varrho < 0.97$; `0.989` measured vs. `0.990` predicted at $\rho_{\mathrm{f}} = 1, \xi = 0$), **but** overestimate growth past $\varrho > 1$ because nonlinear saturation (fewer examples remaining near a logistic classifier's decision boundary after burn-in) shrinks entry and filter slopes along the trajectory.
- **Time-varying / nonstationary round maps (`Appendix L.6`)**: Even when each individual round's Jacobian has $\varrho(M_i) = 0.5 < 1$, alternating non-normal maps ($M_1 = \begin{psmallmatrix}0.5 & 2\\ 0 & 0.5\end{psmallmatrix}, M_2 = \begin{psmallmatrix}0.5 & 0\\ 2 & 0.5\end{psmallmatrix}$) can amplify ($\varrho(M_2 M_1) = \frac{9}{4} + \sqrt{5} > 1$). Always evaluate the trajectory product $\Pi_{t,K}$ or verify round-to-round map constancy (`< 0.5%–0.8%` relative Frobenius drift in `Table 16`).
- **Stochastic fluctuation floor (`Appendix D.6, L.8`)**: Under additive batch/sampling noise of covariance $Q \succ 0$, $\varrho(J) < 1$ keeps state covariance bounded ($\Sigma_{t+1} = J \Sigma_t J^\top + Q$), but protected quadratic loss settles at a strictly positive noise floor $\sigma_e^2 / (1 - a^2)$ rather than zero, and random multiplicative Jacobians require $\varrho(\mathbb{E}[J_t \otimes J_t]) < 1$ for mean-square stability.

## Failure Modes

| Failure Mode | Symptom / Root Cause | Mitigation |
|:---|:---|:---|
| **Certifying two feedback mechanisms separately without joint budget accounting** | Each route passes alone ($G_D = 0.20 < 0.5$, $G_E = 0.35 < 0.5$), yet together $G_D + G_E + G_\times = 0.69 > 0.5$ triggers `RSD` across `>= 50%` of $[0, c)^2$ (`Corollary 4`) | Budget all mediated effects + direct coupling against the single learner correction budget $c = 1 - G_I$ ($\Delta > 0$, Step 3) |
| **Using `3`-arm leave-one-out ablations without a `Both-off (I)` control** | Cannot tell whether an ablated route is harmful alone or harmless alone yet adds `+21.10` pp error via coupling (`RoTTA` admission `E - I = -0.31` vs. `F - D - E + I = +21.10`, `Table 20`) | Always run all `4` primitive-arrow arms (`F, D, E, I`) with deterministic kernels and paired seeds, reporting `D - I`, `E - I`, and `F - D - E + I` over $K \ge 3$ rounds (Step 2) |
| **Monitoring only self-judge / internal training progress `R_t`** | `99.80%` of updates report $g_j > 0$ (`Table 17`) or self-judge $R_t$ rises monotonically while protected $P_t$ collapses (`Silent RSD`, delayed by $\frac{\log(1/\varepsilon)}{2\log|\lambda_\star|}$ rounds to loss $\ge \tau/\varepsilon$, `Prop. D.3`) | Gate on an immutable external protected objective $P_t$ excluded from training/selection, disaggregated across low-support slices $q$ (Step 4) |
| **Estimating `\hat{\varrho}` via `x`-only multi-round log-slopes (`Stage B`) or unclosed state projections** | `Stage B` misplaces `31.3%` of near-one matrices (`68.7%` vs. `99.7%`, `App. N.1.7`), and omitting optimizer momentum invalidates `132 / 132` `ResNeXt` fits (`App. N.2.4`) | Enforce the `5` state-closure checks (`App. N.2.4`) and fit `1`-round central-difference perturbations $S_t \pm h e_j$ across all blocks $(x, d, z)$ (Step 3) |
| **Double-counting direct coupling `\xi` additively when promotion replaces curation** | Additive Stage A overestimates $\varrho(J_F)$ by `~2x` (`1.04–1.20` vs. `0.980–1.008`, `App. N.1.5–N.1.6`) | Scale the displaced curation slope by $(1 - \xi)$ when promoted artifact items replace environment slots (Steps 1, 3) |

## Cross-References

- **Rules**:
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DON'T: Accept modifications based on aggregate metrics alone"`, `"DON'T: Allow self-modifying agents to optimize prompts or scaffolding solely against performance benchmarks"`, and `"DO: Alternate curriculum-harness and execution-harness revisions over frozen admitted task snapshots with isolated Consolidator profiles and reachable runtime manuals"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — External provenance-disjoint evaluation and low-support slice disaggregation
- **Spec Templates**:
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Coupled artifact/curriculum feedback budgeting, `2 × 2` factorial mechanism audits, and external protected-objective gates
- **Related Skills**:
  - [`complementary-wake-sleep-harness-self-improvement`](../complementary-wake-sleep-harness-self-improvement/SKILL.md) — Two-speed wake/sleep harness evolution bounding localized negative flips (`CLS-RSI`, `arXiv:2612.35114`)
  - [`cross-fitted-double-checked-rsi-acceptance`](../cross-fitted-double-checked-rsi-acceptance/SKILL.md) — Two-half cross-fitted selection across $K$ candidate edits (`Double-CF`, `arXiv:2612.35155`)
  - [`counterpart-aware-coevolution-trajectory-allocation`](../counterpart-aware-coevolution-trajectory-allocation/SKILL.md) — Null-corrected counterpart behavioral routing during alternating model–harness co-evolution (`CoEvo-RSI`, `arXiv:2612.06756`)
  - [`rolling-verified-stream-self-improvement`](../rolling-verified-stream-self-improvement/SKILL.md) — Out-of-source rolling paired verification and dependency-closure rollback (`RoVeRSI`, `arXiv:2612.25282`)
  - [`cross-task-demonstration-hack-transfer-audit`](../cross-task-demonstration-hack-transfer-audit/SKILL.md) — Auditing verifier-hack contagion across self-generated demonstrations (`D^2`, `arXiv:2612.15466`)
- **Research Briefs**:
  - [`../../research-briefs/recursive-self-improvement-criticality.md`](../../research-briefs/recursive-self-improvement-criticality.md) — Criticality thresholds in single- and multi-loop dynamical self-improvement systems
  - [`../../research-briefs/reliable-self-evolution-two-gate.md`](../../research-briefs/reliable-self-evolution-two-gate.md) — Two-Gate retention and admission thresholds (`arXiv:2609.08175`)

## Sources

- Liu, X., Hu, Y., Zhang, Y., Cheng, H., Lu, H., Wang, T., Zhong, W., & Ma, P. (2026). *Recursive Self-Deterioration: When Coupled Learning Mechanisms Undermine Self-Improvement*. `arXiv:2612.31822` (`src:2612-31822`). Code: `https://github.com/mivolis/RSD`.
