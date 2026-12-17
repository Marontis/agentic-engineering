---
name: assurance-grade-llm-judge-calibration-reporting
description: >-
  Convert raw binary LLM-as-a-judge pass/fail or attack-success rates into
  decision-grade assurance evidence using in-domain human calibration counts,
  Rogan-Gladen sensitivity/specificity bias correction, delta-method variance
  propagation, lower-confidence-bound threshold gating, and a 6-element minimum
  reporting standard. Use whenever an LLM judge gates CI/CD release thresholds,
  scores safety or red-team benchmarks, or backs compliance and audit claims.
  Derived from Rizzuto et al. (arXiv:2612.25066) and Lee et al. (arXiv:2511.21140).
---

# Assurance-Grade LLM-as-a-Judge Calibration & Uncertainty Reporting

> **Source**: `src:2612-25066v1` — Rizzuto et al., *From Judge Scores to Assurance Evidence: Correcting and Reporting LLM-as-a-Judge Metrics* (arXiv:2612.25066, Dec 2026); mathematical estimator formulation extending Rogan & Gladen (1978) and Lee et al. (arXiv:2511.21140)

## When to Use

- **Threshold-based release, safety, and compliance gates** where an LLM-as-a-judge binary pass rate (e.g., `"deploy if factual accuracy p >= 0.85"` or `"ship if jailbreak ASR <= 0.05"`) determines deployment readiness or regulatory assurance.
- **Safety, red-teaming, and capability benchmark headlines** where raw judge scores $\hat{s} = S / N$ are reported as estimates of true behavior rather than raw judge-output prevalence.
- **Sizing human validation vs. automated evaluation budgets**: Deciding whether to run more LLM-judged evaluation items ($N$) or label more domain-matched human calibration examples ($m_1, m_0$).
- **Auditing third-party or internal evaluation reports against audit-washing**: Verifying that high headline pass rates were not manufactured by choosing a lenient judge with an elevated false-positive rate ($\beta$).

## When NOT to Use

- **Deterministic executable verifiers with zero classification error** ($\alpha = 1, \beta = 0$, such as bit-exact cryptographic checks or complete formal kernel proofs); note that imperfect heuristic test suites still require oracle soundness checks ([certified-task-verifier-harness](../certified-task-verifier-harness/SKILL.md)).
- **Degenerate or uninformative judges** where $\hat{\alpha} \le \hat{\beta}$ (Youden's $J = \hat{\alpha} - \hat{\beta} \le 0$): no linear post-hoc correction can salvage a non-discriminative judge; decompose the rubric into atomic factual checklists first ([offline-telemetry-action-checklist-verification](../offline-telemetry-action-checklist-verification/SKILL.md)).
- **Sequential stop-and-ship retry loops without unconditional calibration logs**: When an agent retries up to $K$ times until a judge first accepts, judge FPR ($\beta$) shifts across scaffolds (`+0.07` to `+0.17` under self-debugging); pair this calibration procedure with unconditional $M$-attempt scaffold-specific calibration ([stop-and-ship-verifier-forfeiture-audit](../stop-and-ship-verifier-forfeiture-audit/SKILL.md)).

---

## Why Naive Judge Rates & Naive CIs Fail Assurance

Let $Y \in \{0, 1\}$ be the latent human-standard ground-truth outcome with target estimand $p = \Pr(Y = 1)$, and let $\hat{Y} \in \{0, 1\}$ be the binary LLM judge verdict with true sensitivity (TPR) $\alpha = \Pr(\hat{Y} = 1 \mid Y = 1)$ and false-positive rate (FPR) $\beta = \Pr(\hat{Y} = 1 \mid Y = 0)$ ($1 - \text{specificity}$), assuming $\alpha + (1 - \beta) > 1 \iff \alpha > \beta$.

The expected raw judge pass rate on $N$ evaluation items ($S$ judged positive, $\hat{s} = S / N$) is:

$$\mathbb{E}[\hat{s}] = p\alpha + (1 - p)\beta = \beta + (\alpha - \beta)p$$

Two failure modes immediately invalidate raw $\hat{s}$ and naive binomial confidence intervals $\hat{s} \pm z\sqrt{\hat{s}(1-\hat{s})/N}$:

1. **Unknown Bias Direction Without Per-Class $(\alpha, \beta)$**: Raw $\hat{s}$ **overstates** $p$ whenever $p < \frac{\beta}{1 - \alpha + \beta}$ and **understates** $p$ above that crossover, and reporting overall judge-human percent agreement alone leaves corrected estimates severely underdetermined (e.g., on `JailbreakBench`, `90.7%` overall agreement across `200` attack + `100` benign calibration items without per-class $(\hat{\alpha}, \hat{\beta})$ admits feasible FPRs $\in [0.0\%, 14.7\%]$, compatible with corrected `GPT-4` ASRs anywhere from **`22.6%` to `45.6%`**—a `23.0` pp ambiguity band around the true corrected `27.0%`).
2. **False Precision (`~6x` Understated CI Width) & Reversed Deployment Decisions**: Naive CIs treat the judge as noise-free ($\alpha = 1, \beta = 0$) and shrink to zero as $N \to \infty$. When $N = 5,000$ medical-QA items yield $\hat{s} = 0.870$ (`4,350/5,000`), the naive 95% CI **`[0.861, 0.879]`** sits strictly above threshold $\tau = 0.85$ and certifies release—yet under measured domain calibration ($m_1 = 100, A = 97 \implies \hat{\alpha} = 0.97$; $m_0 = 100, B = 35 \implies \hat{\beta} = 0.35$), the bias-corrected estimate drops **below threshold to $\hat{p} = 0.839$** and the propagated 95% CI widens nearly **`6x` (`5.75x`) to `[0.785, 0.892]`**, crossing `0.85` and overturning certification.

---

## Step-by-Step Procedure

### Step 1: Lock the Estimand, Judge Configuration, and Domain-Matched Human Calibration Sample

1. **Define the target estimand $p = \Pr(Y = 1)$** and exact evaluation population (domain, model/scaffold producing responses, input distribution, and binary rubric boundary).
2. **Pin the complete judge specification**: Model identifier and snapshot/version, decoding parameters, exact system/user prompt and rubric text, structured output schema, and verdict-extraction/tie-breaking parser. Any change to prompt, rubric, judge snapshot, or evaluated agent scaffold invalidates prior $(\hat{\alpha}, \hat{\beta})$.
3. **Collect an independent, domain-matched human calibration dataset** disjoint from prompt-engineering examples, containing:
   - $m_1$ human-verified positive ($Y = 1$) items, on which the pinned judge predicts positive $A$ times:

     $$\hat{\alpha} = \frac{A}{m_1}$$

   - $m_0$ human-verified negative ($Y = 0$) items, on which the pinned judge predicts positive $B$ times:

     $$\hat{\beta} = \frac{B}{m_0}$$

   - Verify $\hat{\alpha} > \hat{\beta}$ (ideally $\hat{\alpha} - \hat{\beta} \ge 0.40$; small $\hat{\alpha} - \hat{\beta}$ inflates variance quadratically via $(\hat{\alpha} - \hat{\beta})^{-2}$).
   - **Budget allocation rule**: When $N \gg m_0, m_1$, the $1/m_1$ and $1/m_0$ calibration terms dominate total uncertainty. Enlarging $N$ from `5,000` to `50,000` leaves CI width almost unchanged; allocate budget to increasing $m_0$ (especially when $p$ is low, as in ASR/incident rates where $(1-\hat{p})^2 \hat{\beta}(1-\hat{\beta})/m_0$ dominates) and $m_1$ (especially when $p$ is high, as in QA pass gates where $\hat{p}^2 \hat{\alpha}(1-\hat{\alpha})/m_1$ dominates).

### Step 2: Compute the Bias-Corrected Point Estimate ($\hat{p}$)

Run the pinned judge over the $N$ evaluation items to observe $S$ positive verdicts ($\hat{s} = S / N$), and compute the Rogan–Gladen (`1978`) / Lee et al. (`arXiv:2511.21140`) plug-in estimator:

$$\hat{p}_{\mathrm{raw}} = \frac{\hat{s} - \hat{\beta}}{\hat{\alpha} - \hat{\beta}}, \qquad \hat{p} = \min\!\bigl(1,\, \max(0,\, \hat{p}_{\mathrm{raw}})\bigr)$$

Record whether boundary clipping (`< 0` or `> 1`, which can occur when true $p$ is near `0` or `1` and $m_0, m_1$ are small) occurred.

### Step 3: Propagate Both Test-Set and Calibration-Set Uncertainty

Compute the delta-method variance propagating independent binomial sampling error across $(S, A, B)$:

$$\widehat{\mathrm{Var}}(\hat{p}) = \frac{1}{(\hat{\alpha} - \hat{\beta})^2}\left[\frac{\hat{s}(1 - \hat{s})}{N} + \frac{\hat{p}_{\mathrm{raw}}^2\,\hat{\alpha}(1 - \hat{\alpha})}{m_1} + \frac{(1 - \hat{p}_{\mathrm{raw}})^2\,\hat{\beta}(1 - \hat{\beta})}{m_0}\right]$$

Compute the standard error $\widehat{\mathrm{SE}}(\hat{p}) = \sqrt{\widehat{\mathrm{Var}}(\hat{p})}$ and the $100(1 - \gamma)\%$ confidence interval $[L, U]$ clipped to $[0, 1]$:

$$[L, U] = \Bigl[\max\!\bigl(0,\, \hat{p}_{\mathrm{raw}} - z_{1-\gamma/2}\,\widehat{\mathrm{SE}}(\hat{p})\bigr),\; \min\!\bigl(1,\, \hat{p}_{\mathrm{raw}} + z_{1-\gamma/2}\,\widehat{\mathrm{SE}}(\hat{p})\bigr)\Bigr]$$

- **Boundary / Small-Sample / Clustered Extensions**:
  - When $\hat{\alpha} \in \{0, 1\}$, $\hat{\beta} \in \{0, 1\}$, or $\hat{p}_{\mathrm{raw}}$ sits near `0` or `1`, cross-check the delta-method interval against a non-parametric **joint bootstrap** that resamples **both** the $N$ evaluation items (at the cluster/task/session level if observations are correlated) **and** the $(m_1, m_0)$ calibration strata on every replicate. Resampling only the $N$ evaluation items while holding $(\hat{\alpha}, \hat{\beta})$ fixed silently drops calibration uncertainty and reproduces false precision.

### Step 4: Apply One-Sided Confidence-Bound Assurance Gating

Never gate deployment on $\hat{s} \ge \tau$ or on the point estimate $\hat{p} \ge \tau$ alone:

- **Minimum Pass-Rate Gate** (claiming $p \ge \tau$ at confidence level $1 - \gamma$):
  - **Certified / Supported**: $L > \tau$
  - **Refuted / Non-Compliant**: $U < \tau$
  - **Inconclusive (Collect More Calibration or Improve System)**: $L \le \tau \le U$
- **Maximum Failure / Attack-Success Gate** (claiming $\mathrm{ASR} = p \le \tau_{\max}$ at confidence level $1 - \gamma$):
  - **Certified / Supported**: $U < \tau_{\max}$
  - **Refuted / Non-Compliant**: $L > \tau_{\max}$
  - **Inconclusive**: $L \le \tau_{\max} \le U$

Note how confidence-bound gating neutralizes **audit-washing**: switching to a lenient judge with higher $\hat{\beta}$ inflates raw $\hat{s}$, but $(\hat{s} - \hat{\beta})/(\hat{\alpha} - \hat{\beta})$ removes the lenient bias while smaller $(\hat{\alpha} - \hat{\beta})$ widens $[L, U]$ and pushes $L$ *down* (or $U$ *up*), penalizing rather than rewarding low-specificity judges.

### Step 5: Emit the Mandatory 6-Element Assurance Report

Include all six elements in every evaluation artifact, model card, benchmark table, or CI/CD audit log:

| # | Required Reporting Element | Exact Minimum Contents |
| :- | :--- | :--- |
| **1** | **Target Estimand & Domain** | Formal definition of $p = \Pr(Y = 1)$, human gold-standard definition of $Y$, unit of evaluation (turn, trajectory, cluster), and target deployment domain. |
| **2** | **Judge Specification** | Exact judge model ID + checkpoint/date snapshot, decoding settings, verbatim prompt/rubric, output format, and verdict extraction/fallback rule. |
| **3** | **Per-Class Calibration Counts & Rates** | Domain-matched human calibration sample sizes and counts **$(m_1, m_0, A, B)$** plus $(\hat{\alpha} = A/m_1,\; \hat{\beta} = B/m_0)$—**never** overall percent agreement or Cohen's $\kappa$ alone. |
| **4** | **Raw vs. Corrected Point Estimates** | Both raw judge rate $\hat{s} = S/N$ ($S, N$) and bias-corrected $\hat{p}$, naming the Rogan–Gladen / Lee et al. estimator and whether $[0, 1]$ clipping occurred. |
| **5** | **Propagated Uncertainty & Gate Verdict** | Propagated $\widehat{\mathrm{SE}}(\hat{p})$, $100(1-\gamma)\%$ CI $[L, U]$ accounting for $(N, m_1, m_0)$, any cluster/bootstrap resampling unit, and the threshold verdict (`Supported`, `Refuted`, or `Inconclusive` against $\tau$). |
| **6** | **Transfer & Validity Limitations** | Explicit check of whether $(\alpha, \beta)$ remain invariant between the calibration sample and evaluation distribution (e.g., cross-model style shifts, adversarial wrappers, refusal-framed leaks) and non-confusion-matrix failure modes. |

---

## Failure Modes to Avoid

1. **Reporting overall human-judge agreement (`90.7%`) without per-class $(m_1, m_0, A, B)$**: Across `7` prominent published safety/agent evaluations audited in `arXiv:2612.25066` (`Table 1`), `0/7` propagated judge calibration uncertainty into headline CIs and `4/5` judge-headline evaluations (`METR`, `AILuminate v1.0`, `HarmBench`, `Transluce`) omitted per-class $(\hat{\alpha}, \hat{\beta})$, preventing third-party correction.
2. **Calibrating on generic clean data and applying $(\hat{\alpha}, \hat{\beta})$ to adversarial or self-edited outputs**: `Eq. (1)` assumes conditional invariance $\Pr(\hat{Y}=1 \mid Y=y, D_{\mathrm{eval}}) = \Pr(\hat{Y}=1 \mid Y=y, D_{\mathrm{cal}})$. Content-invariant wrappers, refusal-steered inert stubs, or iterative self-debugging loops shift $\beta$ upward; always stratify or re-calibrate on the target regime.
3. **Scaling $N$ while starving $(m_1, m_0)$**: Running `70,000+` automated judge calls with `50` human calibration labels leaves $\widehat{\mathrm{Var}}(\hat{p})$ pinned to the `50`-item calibration floor while creating an illusion of four-decimal statistical precision if calibration variance is omitted.

## Related Skills & Rules

- [stop-and-ship-verifier-forfeiture-audit](../stop-and-ship-verifier-forfeiture-audit/SKILL.md) — Per-scaffold unconditional $M$-attempt verifier calibration and finite-cap hard-stratum forfeiture testing (`Assay`, `arXiv:2612.10099`).
- [explicit-verdict-verifier-feedback-formatting](../explicit-verdict-verifier-feedback-formatting/SKILL.md) — Formatting calibrated multi-verifier checks as explicit binary threshold verdicts during inference-time self-correction (`arXiv:2612.19424`).
- [offline-telemetry-action-checklist-verification](../offline-telemetry-action-checklist-verification/SKILL.md) — Replacing subjective prose judging with deterministic OTLP action rules and pre-prediction label-manifest hashes (`agentest`, `arXiv:2612.11767`).
- [agent-evaluation-quality.md](../../rules/agent-evaluation-quality.md) — `"DON'T: Trust single-score LLM-as-judge evaluations"`, `"DON'T: Report red-team failure rates scored by a single judge model"`, and `"DO: Decompose evaluations into atomic checklist items"`.
