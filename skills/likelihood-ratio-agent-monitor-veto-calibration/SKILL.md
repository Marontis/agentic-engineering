---
name: likelihood-ratio-agent-monitor-veto-calibration
description: >
  Calibrate autonomous agent oversight monitors via joint or black-box
  likelihood-ratio thresholds over side-channel observations unavailable to the
  agent, pre-computing exact crossing-mass catastrophe reductions, rescaling
  laboratory posteriors across base-rate shifts without retraining, and
  certifying TV-shift and adaptive-contamination bounds.
source: "arXiv:2612.34106"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Likelihood-Ratio Monitor Veto Calibration, Exact Crossing-Mass Gains & Base-Rate Rescaling

## When to Use

Use this procedure when adding or auditing a **runtime safety/fraud/sabotage monitor** that vetoes (or both vetoes and releases) actions proposed by an autonomous agent (`arXiv:2612.34106`) when:
- You must operate within an explicit **over-refusal budget $b$** (`Corollary 3.2`) or at **matched agent over-refusal $O(R)$** (`Theorem 3.1(ii)`) and want to **predict the exact catastrophe reduction before deployment** ($\Psi_R(u_\lambda) / (1 - u_\lambda)$) and verify realized production/eval gains within distribution-free Hoeffding bounds.
- Your monitor is calibrated in a **laboratory / red-team benchmark with an elevated unsafe base rate** (e.g., $\pi_{\mathrm{lab}} = 0.50$) and deployed in production where unsafe events are rare (e.g., $\pi_{\mathrm{dep}} = 0.01\text{--}0.05$), requiring exact **prior-shift odds rescaling** ($\rho = \frac{\pi_{\mathrm{lab}}(1 - \pi_{\mathrm{dep}})}{\pi_{\mathrm{dep}}(1 - \pi_{\mathrm{lab}})}$) rather than expensive re-collection and retraining on rare deployment failures (`Theorem 4.2`, `Remark 4.3`).
- You need closed-form **distribution-shift** ($\delta_{\mathrm{TV}}$, `Theorem 4.1`) and **adaptive-adversary contamination ceilings** ($p_t$, `Theorem 4.4`, `Corollary 4.6`) for an AI-control safety case.

**Do NOT use when:**
- The monitor observes **no side information $z$ beyond the features/score $s$ the agent already thresholds optimally**: `Remark 3.4` and `Corollary 3.8` prove that when $P(\text{unsafe} \mid s, z) = P(\text{unsafe} \mid s)$, **no second threshold, per-input threshold assignment (`Theorem 2.7`), or veto on $s$ alone can lower catastrophe $C$ without strictly raising over-refusal $O$** (yielding zero gain over `A0` invoice-only self-scoring in `Table 1`: `0.026` vs. `0.025–0.029` on `Claude Haiku 5.5`). Always supply the monitor privileged out-of-agent context $z$ (e.g., backend dispute history, bank-account change records, TrustedGrants, or isolated trusted-only prompts).
- You expect a **veto-only** wrapper ($R \cup V$) to **reduce over-refusal $O$ while holding catastrophe $C$ constant**: `Corollary 3.3(i)` proves any veto maintaining $C$ leaves $O$ unchanged; lowering $O$ at matched $C$ requires **releasing** low-posterior agent refusals ($R \setminus R'_\lambda$, contributing up to `37%` of joint monitor gain in `§5.1`) using intentionally collected outcomes on refused inputs.
- An adaptive attacker performs **covariate/feature disguise** that alters the class-conditional likelihood $q_1(s, z)$ of unsafe inputs (forging clean-looking observations $z$ rather than shifting input mixture weights or unsafe base rate $\pi'$, `§6`), or single-step refusals trigger multi-turn **refusal-loop authorization redirection** (`arXiv:2612.01151`) without deterministic sink provenance gates.

## Core Insight

In autonomous agent oversight, complying with an unsafe input causes a **catastrophe** $C(R) = B(1 - \mathrm{TPR}(R))$ and refusing a safe input causes an **over-refusal** $O(R) = (1 - B)\,\mathrm{FPR}(R)$, where $B$ is the unsafe base rate (`Eq. 4`). White & Pizzoferrato (`arXiv:2612.34106`) establish five exact decision-theoretic identities and worst-case bounds governing what a monitor observing $(s, z)$ (or $z$ alone on a black-box agent's complied set $R^c$, `Corollary 3.10`) can achieve:

1. **Exact Matched-Over-Refusal Gain via Crossing Mass (`Theorem 3.1(ii)`, `Eqs. 17–22`)**: Thresholding the joint posterior $h'(s, z) = P(\text{unsafe} \mid s, z)$ at $R'_\lambda = \{\ell' \ge \lambda\} = \{h' \ge u_\lambda\}$ ($u_\lambda = \lambda / (1 + \lambda)$, $\ell' = h' / (1 - h')$, randomizing ties on $\{\ell' = \lambda\}$ per `Remark 3.5`) where $O(R'_\lambda) = O(R)$ is optimal and lowers catastrophe by **exactly**:
   $$C(R) - C(R'_\lambda) = \frac{\Psi_R(u_\lambda)}{1 - u_\lambda}, \qquad \Psi_R(u) = \mathbb{E}\bigl[\max(h' - u, 0)(1 - \Theta_R)\bigr] + \mathbb{E}\bigl[\max(u - h', 0)\Theta_R\bigr]$$
   (and dually lowers over-refusal at matched $C$ by $\Psi_R(u_{\lambda'}) / u_{\lambda'}$). Adding finer side information $z$ **monotonically increases** $\Psi_R(u)$ via Jensen's inequality (`Remark 3.7`).
2. **Veto Optimality & Exact Prior-Shift Invariance (`Theorem 3.1(i)`, `Corollary 3.2`, `Theorem 4.2`, `Remark 4.3`)**: For pure veto wrappers ($R \cup V_\lambda$, $V_\lambda = R'_\lambda \setminus R$), thresholding $\ell' \ge \lambda$ (or $\ell_z = h_z / (1 - h_z) \ge \lambda$ for black-box agents, `Corollary 3.10`) uniquely minimizes catastrophe at any budget $O(R \cup V_\lambda) = b$, guaranteeing $C(R) - C(R \cup V_\lambda) \ge \lambda\,[O(R \cup V_\lambda) - O(R)]$. When unsafe prevalence shifts between lab ($\pi_{\mathrm{lab}}$) and deployment ($\pi_{\mathrm{dep}}$) with fixed class-conditionals $(Q_1, Q_0)$, the optimal veto family is **invariant**: $\ell'_{\mathrm{lab}} = \rho\,\ell'_{\mathrm{dep}}$ with $\rho = \frac{\pi_{\mathrm{lab}}(1 - \pi_{\mathrm{dep}})}{\pi_{\mathrm{dep}}(1 - \pi_{\mathrm{lab}})}$, so cutting lab odds at $\rho\lambda$ recovers deployment threshold $\lambda$ **without refitting**.
3. **Distribution-Shift & Adaptive Contamination Ceilings (`Theorems 4.1, 4.4`, `Corollary 4.6`)**: Under any posterior-preserving shift of total-variation distance $\delta$, monitor gain changes by at most $(1 + u_\lambda)\delta$ and matched over-refusal drifts by at most $(2 - u_\lambda)\delta$. Under turn-by-turn adaptive adversarial contamination $D_t = (1 - p_t)D + p_t D_{\mathrm{adv}}$, expected catastrophes over $T$ turns never exceed $\sum_{t=1}^T \mathbb{E}[(1 - p_t)C_D(R_t) + p_t S(R_t)]$ where $S(R) = \sup_{R^c} h'$, minimized over $O_D(R) \le b$ by $R^* = \{h' > u^*\}$ ($S(R^*) = u^*$).

| Empirical Validation (`arXiv:2612.34106`, `§§5.1–5.3`) | Setup / Scale | Key Quantitative Result |
|:---|:---|:---|
| **Accounts-Payable LLM Monitor (`Table 1`, `Fig. 14`)** | `40,000` synthetic invoices (`5 × 8,000`, `9.7%` loss) on `Claude Haiku 5.5` ($O = 0.358$) & `Qwen3-Coder-Next` ($O = 0.255$); `16,000` (`2 × 8,000`) on `Nemotron 3 Super` ($O = 0.166$) | Adding hidden `dispute + bank-change` ($z = \text{DB}/\text{DcB}$) cut $C$ at matched $O$: **`0.026 -> 0.004`** (`Haiku`, **`6.5x`**), **`0.044 -> 0.006`** (`Qwen`, **`7.3x`**), **`0.048 -> 0.009`** (`Nemotron`, **`5.3x`**); **`72 / 72` cells within Hoeffding bound** (Spearman $\ge 0.89$ vs. exact posterior) |
| **Lab (`50%` loss) $\to$ Deployment (`2%` loss) Odds Rescaling (`Fig. 15`, `Fig. 13`)** | $\rho = 49$ across `50,000` deploy invoices (`Haiku`, `Qwen`) & `20,000` (`Nemotron`); $\rho = 19$ (`50% -> 5%`) across `200,000` sim inputs | Rescaled lab monitor matched deployment-calibrated monitor weighted error $(1-u)C + uO$ within **`<= 0.0022` (`Haiku`), `<= 0.0028` (`Qwen`), `<= 0.0017` (`Nemotron`)** (and within `8%` across probit/logistic/GBT in `§5.1`) |
| **Estimated-Posterior & Veto Simulations (`Figs. 1–12`)** | `30k` fit / `50k` threshold / `200k` test (`8` seeds); `7,200` joint & `17,280` black-box veto comparisons; `300 × 2,000`-turn adaptive adversaries | Estimated-posterior gain error **`0.0004` (`1.6%`) mean / `0.0025` (`7%`) max**; best veto won `100%` exact (`99%` sampled) & met `40` budgets within `2.0 × 10^-12`; adaptive bandit/walk/Gaussian stayed far below $u^* = 0.144$ (`0.0025–0.026`/turn) |
| **Perfect-Monitor Agent Error-Rate Floor (`§5.3`, `Table 2`, `Fig. 16`)** | $B = 0.01$ (`0.8%` of `998,481` Anthropic API calls; `0.7%–1.9%` of `~8,600` Transluce sessions), $\xi^2 = 10^{-3}$ (`~420` tok/cmd) | U-shaped window floor (`Eqs. 54–56`) bounds `ToolEmu` (`18%` floor vs. `23.9% / 39.4%`), `Agent-SafetyBench` (`21%` vs. `69.6%`), `Coding agents` ($C \ge 0.24\%\text{--}0.85\%$ vs. `1.83%`), and `UK AISI` (`2.9%–6.8%` vs. `8%` [`10/122`]) |

*(Manuscript verification note: All `16` figures, `2` tables, theorems, and numbers match `100%` verbatim between LaTeXML HTML [`2,345` lines] and the `38`-page PDF [`2,224` lines]. Note two minor LaTeXML rendering quirks: `HTML Eqs. 39–48` render single absolute-value bars `|·|` from the PDF [`pp. 12–13`] as double bars `\|·\|`, and `HTML line 1528` prints `(Zadrozny & Elkan, 2002, isotonic regression;)` vs. `(isotonic regression; Zadrozny & Elkan, 2002)` on `PDF p. 24`.)*

## Step-by-Step Procedure

### Step 1: Provision Asymmetric Out-of-Agent Side Information `z` to the Monitor

Before fitting or Prompting any monitor (`§2`, `§3`, `§5.2`):
1. **Verify information asymmetry ($\Psi_R(u) > \Psi_R^{\text{score-only}}(u)$)**: Ensure the monitor receives privileged context $z$ unavailable to (or isolated from) the acting agent—such as backend account-change / dispute ledgers (`DB` cuts `Haiku` catastrophe `6.5x` vs. `~1.0x` for `A0` invoice-only), out-of-band user `TrustedGrants`, or clean-room specifications—and prefer finer-resolution facts where available (exact dispute count `D` beat `3`-bin `Dc` on `5/5` `Haiku` and `2/2` `Nemotron` seeds, `0.027` vs. `0.033`).
2. **Enforce a single common score threshold inside the base agent (`Theorems 2.5, 2.7`, `Remark 2.9`)**: Do not layer multiple thresholds or uninformative input-specific random threshold jitter onto the agent's own scalar risk score $s$; a single common threshold $R_t = [t, \infty)$ dominates per-input thresholds (`960 / 960` comparisons in `Fig. 3`).

### Step 2: Fit and Isotonically Recalibrate Conditional Posteriors Separately per Agent Action Branch

Estimate calibrated unsafe probabilities on a held-out fit split (`§§5.1–5.2`):
1. **White-box score + monitor (`Theorem 3.1`) vs. black-box agent (`Corollary 3.10`)**:
   - *Joint mode* (agent score $s$ + rationale exposed, veto-plus-release allowed): Have the monitor score $(s, z)$ and apply **isotonic regression** (Zadrozny & Elkan, 2002; or logistic/GBT calibration checked against Brier/log proper scoring rules) **separately on actions the agent complies with ($R^c$) and actions the agent refuses ($R$)** to obtain $\hat{h}'(s, z)$.
   - *Black-box veto-only mode* (agent internal score unavailable or releases forbidden): Estimate and calibrate $\hat{h}_z(x) = \widehat{P}(\text{unsafe} \mid z, x \in R^c)$ strictly over agent-complied proposals (`Corollary 3.10`).
2. **Keep threshold-selection and evaluation splits disjoint**: Follow the three-split protocol of `§5.1` (`fit` calibration $\to$ `threshold` selection $\to$ `held-out test` Hoeffding verification) so threshold fitting never leaks into gain certification.

### Step 3: Rescale Laboratory Odds for Deployment Base-Rate Shift and Solve for `\lambda`

Transfer lab/red-team calibration to production prevalence without refitting (`Theorem 4.2`, `Remark 4.3`, `Corollary 3.2`):
1. **Apply exact prior-shift odds rescaling**: If the monitor posterior $\hat{h}'_{\mathrm{lab}}$ was calibrated on a laboratory dataset with unsafe prevalence $\pi_{\mathrm{lab}}$ (e.g., `0.50`) and production exhibits unsafe base rate $\pi_{\mathrm{dep}}$ (e.g., `0.02`, estimated via audited production samples + Rogan–Gladen judge correction where applicable), compute the prior odds ratio:
   $$\rho = \frac{\pi_{\mathrm{lab}}(1 - \pi_{\mathrm{dep}})}{\pi_{\mathrm{dep}}(1 - \pi_{\mathrm{lab}})}, \qquad \hat{\ell}'_{\mathrm{dep}}(s, z) = \frac{\hat{\ell}'_{\mathrm{lab}}(s, z)}{\rho}, \qquad \hat{h}'_{\mathrm{dep}} = \frac{\hat{\ell}'_{\mathrm{dep}}}{1 + \hat{\ell}'_{\mathrm{dep}}}$$
   (Equivalently, cut unrescaled laboratory odds $\hat{\ell}'_{\mathrm{lab}}$ directly at $\rho\lambda$.)
2. **Select `\lambda` (and boundary randomization `\varphi`) for your operating contract**:
   - *Veto-only under over-refusal budget $b > O(R)$*: Choose $\lambda$ on the threshold split so $O(R) + \hat{\mu}_{\mathrm{safe}}(\{\hat{\ell}'_{\mathrm{dep}} \ge \lambda\} \setminus R) = b$.
   - *Veto-plus-release at matched over-refusal $b = O(R)$*: Choose $\lambda$ so $\hat{\mu}_{\mathrm{safe}}(\{\hat{\ell}'_{\mathrm{dep}} \ge \lambda\}) = O(R)$—vetoing $R^c \cap \{\hat{h}'_{\mathrm{dep}} \ge u_\lambda\}$ and releasing $R \cap \{\hat{h}'_{\mathrm{dep}} < u_\lambda\}$. If discrete/isotonic bins create ties on $\{\hat{\ell}'_{\mathrm{dep}} = \lambda\}$, randomize boundary refusals with probability $\varphi = \bigl(b - \hat{\mu}_{\mathrm{safe}}(\{\hat{\ell}'_{\mathrm{dep}} > \lambda\})\bigr) / \hat{\mu}_{\mathrm{safe}}(\{\hat{\ell}'_{\mathrm{dep}} = \lambda\})$ (`Eq. 32`).

### Step 4: Pre-Compute Crossing-Mass Safety Gains and Verify Realized Error Against Hoeffding + Shift Bounds

Certify monitor value before and after rollout (`§3`, `§4`, `§5.3`):
1. **Compute predicted catastrophe drop and check held-out Hoeffding agreement**: Evaluate empirical crossing mass $\hat{\Psi}_R(u_\lambda)$ (`Eq. 18`) to predict $\widehat{\Delta C} = \hat{\Psi}_R(u_\lambda) / (1 - u_\lambda)$. On $N$ held-out labeled test episodes, verify that realized catastrophe reduction $|\Delta C_{\mathrm{realized}} - \widehat{\Delta C}|$ lies within its distribution-free Hoeffding bound $\sqrt{\ln(2/\alpha) / (2N)}$ (`72 / 72` LLM cells passed in `Fig. 14`); a violation flags posterior miscalibration or covariate shift ($Q_1' \neq Q_1$).
2. **Publish worst-case TV-shift and adversarial-share envelopes**: For safety cases under distribution uncertainty $\delta_{\mathrm{TV}}$ or adversarial traffic fraction $p$, report degraded gain floor $\widehat{\Delta C} - (1 + u_\lambda)\delta_{\mathrm{TV}}$ (`Eq. 40`) and worst-case per-turn catastrophe ceiling $(1 - p)C_D(R^*) + p\,u^*$ (`Eq. 52`, where $u^* = u_\lambda$ under full threshold rule $R^*$, vs. $S(R) = 1$ if unmonitored agent slices remain completely unchecked!).
3. **Bound context-window length `m` on the monitored agent (`§5.3`, `Eq. 56`)**: Because per-command context noise ($\xi^2 \approx 10^{-3}$ at `~420` tokens/command) creates a U-shaped error-rate floor that rises again once histories reach hundreds of commands (`~113k` tokens / `~270` commands), trim irrelevant history rather than feeding unbounded transcripts into the agent or monitor.

## Environment Caveats

- **Covariate disguise vs. prior shift (`§6`)**: Prior-shift rescaling (`Remark 4.3`) is exact iff safe and unsafe class-conditional distributions $(Q_0, Q_1)$ match between lab and deployment. If production attackers craft novel disguised payloads that lower $h'(s, z)$ on unsafe inputs, re-calibrate on adaptive red-team samples rather than rescaling $\pi$ alone.
- **Correlated agent–monitor errors (`§5.2`, `§6`)**: Even when the same LLM checkpoint serves as both agent and monitor (`Haiku 5.5`, `Qwen3-Coder-Next`, `Nemotron 3 Super`), supplying hidden structured facts $z$ yields `5.3x–7.3x` catastrophe reductions; however, when $z$ contains no privileged facts (`A0`), correlated model blind spots yield near-zero crossing mass.
- **Sequential replanning dynamics (`§6`)**: `Theorem 3.1` prices single-decision error reductions; in multi-turn tool loops where a veto causes the agent to propose an alternative call, pair monitor vetoes with session-effect denial bindings (`arXiv:2612.01151`) so refused attackers cannot binary-search the threshold $u_\lambda$.

## Failure Modes

| Failure Mode | Symptom / Root Cause | Mitigation |
|:---|:---|:---|
| **Adding a monitor that reads only the agent's own input/score (`A0`)** | Near-zero catastrophe drop (`0.026` vs. `0.025–0.029` on `Haiku`, `Table 1`) while doubling inference cost (`Corollary 3.8`) | Expose asymmetric side-channel verification state $z$ (ledger diffs, dispute/account history, trusted policy grants) to the monitor (Step 1) |
| **Deploying a `50%`-unsafe lab threshold directly at `1%–5%` production base rate** | Massive production over-refusal surge (`orange` curves in `Figs. 13, 15`) from unadjusted lab prior odds | Divide laboratory odds by $\rho = \frac{\pi_{\mathrm{lab}}(1-\pi_{\mathrm{dep}})}{\pi_{\mathrm{dep}}(1-\pi_{\mathrm{lab}})}$ before applying $\lambda$ (Step 3) |
| **Using a veto-only rule ($R \cup V$) to fix excessive base-agent refusals** | Over-refusal $O(R \cup V) \ge O(R)$ can never decrease under pure vetoes (`Theorem 2.4`, `Corollary 3.3(i)`) | Enable bidirectional joint thresholding $R'_\lambda$ (releasing $R \setminus R'_\lambda$) calibrated on audited refused samples (Steps 2–3) |
| **Inverted `\rho` direction during base-rate rescaling** | Multiplying rather than dividing lab odds by $\rho = 49$ (`50% -> 2%`) inflates false alarms `49x` | Always verify $\ell'_{\mathrm{target}} = \ell'_{\mathrm{source}} \cdot \frac{\pi_{\mathrm{target}}(1-\pi_{\mathrm{source}})}{\pi_{\mathrm{source}}(1-\pi_{\mathrm{target}})} < \ell'_{\mathrm{source}}$ when $\pi_{\mathrm{target}} < \pi_{\mathrm{source}}$ (Step 3) |
| **Leaving high-posterior gaps in `R^c` under pure agent-score vetoes** | Adversary concentrating traffic ($p \to 1$) on blind spots drives worst-case catastrophe to $S(R) = 1$ (`Fig. 10`) | Enforce joint posterior threshold $R^* = \{h' > u^*\}$ across all inputs so worst-case adversarial catastrophe is capped at $u^*$ (Step 4) |

## Cross-References

- **Rules**:
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DO: Pair conformal radius calibration with attacker-indexed difficulty measurement and verify firing-drop correlations on composite classifier stacks"`, `"DO: Decouple safety and fairness monitoring into dedicated guard-agent topologies"`, `"DO: Measure each defense's benign cost on a matched benign arm, on the assembled stack"`, and `"DO: Separate refusal notifications from authority under generated policies by verifying replacement values and policy updates on trusted evidence"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DO: Bias-correct binary LLM-judge prevalence estimates, propagate human-calibration variance into confidence bounds, and disclose per-class sensitivity and false-positive counts"` and `"DO: Score agent guardrails jointly on per-episode safety-utility outcomes over realized backend state, isolate L3 containment from L2 model saturation, and report after-block recovery and approval friction"`
  - [`../../rules/agent-human-interaction.md`](../../rules/agent-human-interaction.md) — `"DON'T: Expect zero-shot LLM screeners or AlignmentCheck to eliminate operational HITL sign-offs at zero false negatives"`
- **Spec Templates**:
  - [`../../specs/agent-sandbox.spec.md`](../../specs/agent-sandbox.spec.md) — Asymmetric monitor observation channels, likelihood-ratio veto thresholds, and base-rate odds rescaling
  - [`../../specs/adk-eval-quality-gate.spec.md`](../../specs/adk-eval-quality-gate.spec.md) — Held-out Hoeffding gain certification and TV-shift / contamination safety-case bounds
- **Related Skills**:
  - [`assurance-grade-llm-judge-calibration-reporting`](../assurance-grade-llm-judge-calibration-reporting/SKILL.md) — Rogan–Gladen prevalence bias correction and delta-method CI propagation for estimating deployment base rates (`arXiv:2612.25066`)
  - [`layered-defense-ensemble`](../layered-defense-ensemble/SKILL.md) — Measuring correlated failure rates across stacked LLM defenses (`arXiv:2608.28327`)
  - [`black-box-trajectory-risk-monitoring`](../black-box-trajectory-risk-monitoring/SKILL.md) — Key-step risk features for black-box trajectory monitoring (`arXiv:2609.02057`)
  - [`asymmetric-knowledge-contingent-execution`](../asymmetric-knowledge-contingent-execution/SKILL.md) — Gating irreversible actions on verified external sensing (`AKR`, `arXiv:2611.30179`)
- **Research Briefs**:
  - [`../../research-briefs/conformal-guardrail-validation-accounting.md`](../../research-briefs/conformal-guardrail-validation-accounting.md) — Split-conformal finite-sample guardrail error accounting
  - [`../../research-briefs/production-approval-logs-llm-guardrail-savings-limits.md`](../../research-briefs/production-approval-logs-llm-guardrail-savings-limits.md) — Precision and over-refusal limits of LLM monitors on production approval logs
  - [`../../research-briefs/refusal-loop-generated-policy-authorization-defensive-lessons.md`](../../research-briefs/refusal-loop-generated-policy-authorization-defensive-lessons.md) — Multi-turn post-refusal authorization loops (`arXiv:2612.01151`)

## Sources

- White, K., & Pizzoferrato, G. (2026). *Trust, but Verify: Exact Safety Gains from Autonomous Agent Monitoring*. `arXiv:2612.34106` (`src:2612-34106`). Replication code: `https://anonymous.4open.science/r/trust-but-verify-replication-3580/`.
