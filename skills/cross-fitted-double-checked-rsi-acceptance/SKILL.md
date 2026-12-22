---
name: cross-fitted-double-checked-rsi-acceptance
description: >
  Eliminate Winner's Curse confirmation bias and cut confirmation MSE by
  `28%–51%` at zero extra validation executions when selecting among K
  candidate scaffold edits by partitioning each validation batch into two
  disjoint halves, selecting per-half paired-gain winners, and gating on
  swapped out-of-fold confirmation scores via `Consensus` or sign-checked
  `Argmax` (`Double-Checked Acceptance`).
source: "arXiv:2612.35155"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Cross-Fitted Double-Checked Candidate Selection for Multi-Proposal RSI (`Double-CF`)

## When to Use

Use this procedure at each search/selection step $t$ of an iterative **self-improving code or harness agent** when:
- Parent scaffold $a_t$ proposes **$K \ge 2$ candidate edits** $a_{t,1}, \dots, a_{t,K}$ (prompts, navigation tools, test-generation logic, error-recovery code) evaluated on a finite validation batch $D$ of even size $m \ge 16$ (`m \in [16, 128]`) with binary pass/fail task indicators $y(a, x) \in \{0, 1\}$.
- Reusing $D$ to both pick $k_{\mathrm{G}}^\star = \arg\max_k \hat{\Delta}_k$ and certify $\hat{\Delta}_{k_{\mathrm{G}}^\star} \ge \tau$ (`Pooled Greedy`, as in standard `AIDE`/Gödel-machine loops) induces **Winner's Curse confirmation bias** $\Theta(\sigma\sqrt{\ln K / m})$ (`+3.90` to `+4.37` pp/step at $K = 8$, climbing from `+1.95` pp at $K = 2$ to `+5.33` pp at $K = 16$ and causing **decoy takeover** where held-out solve rate drops `-2.48` to `-2.83` pp below the unmodified base scaffold, `Tables 1–2, 4`), while a `50/50` `Single-Split Holdout` wastes half the validation sample's confirmation precision ($\mathrm{MSE}_{\mathrm{Split}} = 2\sigma^2 / m$).

**Do NOT use when:**
- The same validation tasks $D$ are **re-partitioned across adaptive steps without fresh data or outer holdout gating**: `Theorem 1`'s exact zero pre-gate bias requires $(D_A, \pi_A)$ and $(D_B, \pi_B)$ to be fresh i.i.d. draws conditional on $a_t$ and $\{a_{t,k}\}$ (`Assumption 1`, `§2`, `§6`). Once $a_{t+1}$ depends on step-$t$ scores on $D$, re-splitting $D$ reduces within-step maximization bias empirically (`Tables 1–5`) but does **not** restore strict statistical independence across rounds—always defer final commit decisions to `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) (and pair reused acceptance sets with [`decision-only-sequential-acceptance`](../decision-only-sequential-acceptance/SKILL.md) or [`online-fer-statistical-acceptance`](../online-fer-statistical-acceptance/SKILL.md)).
- Only **$K = 1$ candidate** is proposed per step (use paired-flip wake/sleep gating in [`complementary-wake-sleep-harness-self-improvement`](../complementary-wake-sleep-harness-self-improvement/SKILL.md), `arXiv:2612.35114`), or validation batches are ultra-small ($m < 16$) under `Consensus` (`m = 16 \implies m/2 = 8` causes discrete grid ties `2/m = 0.25` that make `Consensus` overly conservative at `41.41%` vs. `Argmax` `45.70%` and `Split` `42.27%`, `Appendix C`).

## Core Insight

Every rule observes the **exact same $m \times (K + 1)$ pass/fail matrix** $\{y(a_{t,k}, x)\}$ (`0` extra test executions). Partitioning $D$ uniformly into disjoint halves $D_A, D_B$ of size $m / 2$, selecting half-winners $k_A^\star = \arg\max_{k \in [K]} \hat{\Delta}_k^{(A)}$ and $k_B^\star = \arg\max_{k \in [K]} \hat{\Delta}_k^{(B)}$, and averaging their **swapped out-of-fold confirmation scores** $S_A = \hat{\Delta}_{k_A^\star}^{(B)}$ and $S_B = \hat{\Delta}_{k_B^\star}^{(A)}$ into $\hat{\Delta}_{\mathrm{CF}} = \frac{1}{2}(S_A + S_B)$ (`Eq. 2`) yields three provable guarantees (`§4`, `Appendix B`):
1. **Distribution-Free Pre-Gate Unbiasedness & Strict MSE Reduction (`Theorem 1(i)`, `Proposition 1`)**: For target $\bar{\Delta}_{\mathrm{CF}} = \frac{1}{2}(\Delta_{k_A^\star} + \Delta_{k_B^\star})$, $\mathcal{B}_{\mathrm{CF}} = 0$ and $\mathrm{MSE}_{\mathrm{CF}} = \mathrm{MSE}_{\mathrm{Split}} - \frac{1}{4}\mathbb{E}[(U_A - U_B)^2]$. Under Gaussian noise (`Assumption 2`), cross-selection covariance $\|M(\bm{\Delta})\|_F^2 \in (0, 2\sigma^2/m)$ strictly sandwiches confirmation MSE:
   $$\frac{\sigma^2}{m} < \mathrm{MSE}_{\mathrm{CF}}(\bm{\Delta}; K, m) = \frac{\sigma^2}{m} + \frac{1}{2}\|M(\bm{\Delta})\|_F^2 < \frac{2\sigma^2}{m} = \mathrm{MSE}_{\mathrm{Split}}$$
   On homogeneous pools ($\bm{\Delta} = \delta\mathbf{1}_K$), $\mathrm{MSE}_{\mathrm{CF}} / \mathrm{MSE}_{\mathrm{Split}} = \frac{1}{2}\big(1 + \frac{c_K^2}{K - 1}\big)$ equals **`0.659` ($K=2$), `0.677` ($K=4$), `0.645` ($K=8$), and `0.604` ($K=16$)**—matching the **`0.619` empirical mean ratio** (`range [0.451, 0.840]`) across all `32` experimental cells (`Appendix C`, `Table 4`).
2. **Global-Null False-Commit Bound & Decoy-Takeover Protection (`Theorem 1(iii)`, `Theorem 2`)**: Under $\bm{\Delta} = \mathbf{0}$, `Pooled Greedy` false-commits with probability $1 - \Phi(\sqrt{m}\tau/\sigma)^K \to 1$ as $K \to \infty$, whereas `Consensus` (`k_A^\star = k_B^\star`) caps global-null false commits at **$\le 1 / K$** (`Theorem 1(iii)`) and enforces the large-$K$ drift hierarchy $\lim_{K \to \infty} \mathcal{D}_{\mathrm{CF\text{-}cons}}(K) = 0 > \lim \mathcal{D}_{\mathrm{Split}}(K) = -\eta\beta_{\mathrm{dec}} > \lim \mathcal{D}_{\mathrm{G}}(K) = -\eta$ (`Eq. 9`), with strictly positive finite-pool drift whenever per-half above-threshold signal win probability $b > \sqrt{\eta} / (\sqrt{\Delta_+} + \sqrt{\eta})$ (`Theorem 2(iv)`).
3. **Full-Sample Recovery on Agreement (`§3`, `Proposition 1(iii)`)**: Whenever $k_A^\star = k_B^\star = k^\star$, $\hat{\Delta}_{\mathrm{CF}} = \frac{1}{2}(\hat{\Delta}_{k^\star}^{(B)} + \hat{\Delta}_{k^\star}^{(A)}) = \hat{\Delta}_{k^\star}$ recovers the **full-$m$-task pooled precision** ($\Phi(\sqrt{m}(\Delta_1 - \tau)/\sigma)$ vs. `Split`'s $\Phi(\sqrt{m}(\Delta_1 - \tau)/(\sqrt{2}\sigma))$). *(Note: conditioning on agreement or $\hat{\Delta}_{\mathrm{CF}} \ge \tau$ reintroduces post-gate selection shift—e.g., $\mathbb{E}[\hat{\Delta}_{\mathrm{CF}} \mid k_A^\star = k_B^\star] = \sigma_H c_K > 0$ under the null, and heterogeneous pools $(0, -L, \dots, -L)$ can agree with probability $\sum_i p_i^2 \to 1$, committing at rate $\to 1/2 > 1/K$, `Appendix B.3`.)*

| Setting (`m = 64, T = 15, N = 12` runs, `arXiv:2612.35155`) | Base `a_0` Held-Out SR | `Pooled Greedy (AIDE2)` (`SR` / `KP` / `Bias`) | `Single-Split Holdout (50/50)` (`SR` / `KP` / `Bias`) | `Double-CF (Argmax)` (`SR` / `KP` / `Bias`) | `Double-CF (Consensus)` (`SR` / `KP` / `Bias`) |
|:---|:---:|:---:|:---:|:---:|:---:|
| **`HumanEval+` / `Claude Sonnet 4` (`K = 8`, `N_HO = 100`, `Table 1`)** | `79.92 ± 2.39%` (`132/164` full) | `79.00 ± 6.95%` / `44.7%` / `+4.24 pp` (`Val 95.2%`, `+16.2 pp` gap) | `81.17 ± 5.31%` / `45.7%` / `+0.08 pp` (`MSE 2.62e-3`) | `86.17 ± 3.74%` / `79.0%` / `-0.09 pp` (`MSE 2.20e-3`) | **`87.08 ± 3.48%`** / **`84.4%`** / **`+0.06 pp`** (`MSE 1.77e-3`, `+8.08 pp` vs. Greedy $p=0.00049$; `+5.92 pp` vs. Split $p=0.00244$) |
| **`HumanEval+` / `GPT-4o` (`K = 8`, `N_HO = 100`, `Table 1`)** | `77.42 ± 2.47%` (`126/164` full) | `75.67 ± 7.15%` / `42.3%` / `+3.90 pp` (`MSE 3.39e-3`) | `77.50 ± 6.16%` / `47.8%` / `+0.11 pp` (`MSE 3.66e-3`) | **`84.00 ± 3.54%`** / **`81.1%`** / `-0.21 pp` (`MSE 1.81e-3`, `+8.33 pp` vs. Greedy $p=0.00439$; `+6.50 pp` vs. Split $p=0.00146$) | `82.25 ± 5.58%` / `64.3%` / **`-0.03 pp`** (`MSE 2.11e-3`, `+6.58 pp` vs. Greedy $p=0.01953$; `+4.75 pp` vs. Split $p_W=0.03906$) |
| **`Polyglot` / `Claude Sonnet 4` (`K = 8`, `N_HO = 161`, `Table 1`)** | `45.08 ± 1.62%` (`102/225` full) | `46.07 ± 6.81%` / `44.0%` / `+4.37 pp` (`MSE 3.55e-3`) | `49.90 ± 5.86%` / `55.7%` / `+0.08 pp` (`MSE 3.02e-3`) | `52.95 ± 6.04%` / `69.0%` / **`-0.05 pp`** (`MSE 1.90e-3`, `+6.88 pp` vs. Greedy $p=0.00342$) | **`54.24 ± 7.74%`** / `71.9%` (`73.5%` at $\tau=0$) / `+0.07 pp` (`MSE 2.18e-3`, `+8.18 pp` vs. Greedy $p=0.01074$) |
| **`Polyglot` / `GPT-4o` (`K = 8`, `N_HO = 161`, `Table 1`)** | `23.34 ± 1.55%` (`52/225` full) | `22.67 ± 8.70%` / `42.7%` / `+4.32 pp` (`MSE 4.02e-3`) | `27.17 ± 5.98%` / `58.0%` / `-0.10 pp` (`MSE 3.85e-3`) | `30.33 ± 5.07%` / `67.9%` / `+0.23 pp` (`MSE 2.11e-3`, `+7.66 pp` vs. Greedy $p=0.00098$) | **`31.47 ± 6.47%`** / **`77.7%`** / `-0.54 pp` (`MSE 1.90e-3`, `+8.80 pp` vs. Greedy $p=0.00342$) |
| **Fan-Out Scaling `K = 16` (`Tables 2, 4–5`)** | Same `4` pairs | Decoy takeover: `-2.83`, `-2.67`, `-2.48`, `+1.14 pp` $\Delta\mathrm{SR}$ (`Bias +5.33 pp` on `HE+/Claude`) | `+4.92`, `+0.67`, `+3.42`, `+4.92 pp` $\Delta\mathrm{SR}$ | **`+7.33`** (`96.7%` KP), `+5.58`, **`+9.73`** (`91.0%` KP), `+9.89 pp` $\Delta\mathrm{SR}$ | `+6.42` (`93.5%` KP), **`+6.33`** (`85.4%` KP), `+7.92`, **`+10.71 pp`** (`89.3%` KP) $\Delta\mathrm{SR}$ |

*(Also outperforms `Reusable Holdout` [$\tau_{\mathrm{Lad}}$: `82.42% / 78.33% / 50.98% / 27.02%`, bias `+3.16` to `+3.63` pp] and `CS-Gate` [`83.83% / 80.08% / 50.57% / 27.64%`, bias `+2.61` to `+3.48` pp], `Table 1`. Manuscript verification note: `100%` of `Tables 1–6` [including exact per-seed integer task counts summing to `948 / 974 / 1,034 / 1,045` on `HE+/Claude`, `Table 6`], theorems, proofs [`Appendix B.1–B.5`], and prose match verbatim between the `1,681`-line LaTeXML HTML and `23`-page [`2,119`-line] PDF across `\approx 2.5 \times 10^7` sandboxed unit-test executions; `PDF Figures 1–3` [`pp. 2, 4, 9`] supply visual annotations `c_8 ≈ 1.42`, `35.5% less variance than Split`, and `16--42% MSE reduction`.)*

## Step-by-Step Procedure

### Step 1: Compute Paired Per-Instance Gains and Draw Disjoint Validation Halves + Tie-Breaking Permutations

At step $t$ with parent scaffold $a_t$, candidate fan-out $K \ge 2$, and even validation batch $D$ of size $m$ (`Algorithm 1 lines 1–3`):
1. **Evaluate paired binary differences on identical task instances (`Definition 1`)**: Run $a_t$ and every candidate $a_{t,k}$ ($k \in \{1, \dots, K\}$) on $x \in D$ to record $d_k(x) = y(a_{t,k}, x) - y(a_t, x) \in \{-1, 0, +1\}$. Pairing cancels shared baseline task difficulty across candidates.
2. **Partition `D` uniformly at random into disjoint halves `D_A, D_B` (`|D_A| = |D_B| = m/2`)**: Draw a fresh uniform partition $(D_A, D_B)$ independent of outcomes, plus **two mutually independent uniform random permutations $\pi_A, \pi_B$ of $\{1, \dots, K\}$** (`Appendix A`). Because discrete half-means lie on a coarse grid of spacing $2 / m$, deterministic index-order tie-breaking biases selection toward Candidate `1`; breaking ties by taking the first maximizer in $\pi_h$ guarantees exact exchangeability and the $\le 1 / K$ null agreement bound (`Theorem 1(iii)`).

### Step 2: Select Within-Half Winners and Compute Swapped Out-of-Fold Confirmation Scores

Decouple candidate selection from score certification across the two folds (`Definition 2`, `Algorithm 1 lines 3–5`):
1. **Compute half-split empirical gains**:
   $$\hat{\Delta}_k^{(A)} = \frac{2}{m}\sum_{x \in D_A} d_k(x), \qquad \hat{\Delta}_k^{(B)} = \frac{2}{m}\sum_{x \in D_B} d_k(x)$$
2. **Select within-half winners**: Pick $k_A^\star = \arg\max_{k \in [K]} \hat{\Delta}_k^{(A)}$ (ties broken via $\pi_A$) and $k_B^\star = \arg\max_{k \in [K]} \hat{\Delta}_k^{(B)}$ (ties broken via $\pi_B$).
3. **Evaluate each half's winner strictly on the opposite half**:
   $$S_A = \hat{\Delta}_{k_A^\star}^{(B)}, \qquad S_B = \hat{\Delta}_{k_B^\star}^{(A)}, \qquad \hat{\Delta}_{\mathrm{CF}} = \frac{1}{2}(S_A + S_B)$$

### Step 3: Apply the `Consensus` or Sign-Checked `Argmax` Rule With Minimum One-Task Margin `\tau = 1/m`

Choose the commit rule matching your pool size $m$, candidate diversity, and risk tolerance (`Definition 2(c–d)`, `Figure 2`, `Algorithm 1 lines 6–10`), setting $\tau \ge 1 / m$ (at least one net validation task improvement; $\tau = 1/64$ default vs. $\tau = 0$, which lowers `HE+/Claude` SR from `86.17%–87.08%` to `82.75%` and KP from `79.0%–84.4%` to `62.5%`, `Table 1`):
- **Mode A — `Double-CF (Consensus)` (strictest decoy suppression for noisy or large-$K$ pools with $m \ge 32$)**:
  - Require **both** half-winners to agree **and** the cross-fitted mean to clear $\tau$:
    $$k_{\mathrm{CF\text{-}cons}} = k_A^\star \cdot \mathbb{I}\{k_A^\star = k_B^\star\} \cdot \mathbb{I}\{\hat{\Delta}_{\mathrm{CF}} \ge \tau\}$$
  - Use when harmful decoys dominate and false commits degrade multi-step trajectories (`+4.83` pp pooled over `Single-Split` across `48` runs at $K = 8$, $t = 4.52$, `36 / 48` positive; `84.4%` KP on `HE+/Claude` and `77.7%` on `Polyglot/GPT-4o`).
- **Mode B — `Double-CF (Argmax)` (retains progress when multiple distinct beneficial edits compete or $m = 16$)**:
  - Select $k_{\mathrm{CF}}^\star = k_A^\star$ if $S_A \ge S_B$ else $k_B^\star$ (ties favor $k_A^\star$), and commit **only** if the cross-fitted mean clears $\tau$ **and neither out-of-fold confirmation score is negative**:
    $$k_{\mathrm{CF}} = k_{\mathrm{CF}}^\star \cdot \mathbb{I}\{\hat{\Delta}_{\mathrm{CF}} \ge \tau\} \cdot \mathbb{I}\{\min(S_A, S_B) \ge 0\}$$
  - The dual-nonnegativity guard $\min(S_A, S_B) \ge 0$ prevents an extreme noisy score on one half (e.g., $(S_A, S_B)/\tau = (-1, 4)$, mean $1.5\tau$ in `Figure 2`) from carrying a negatively confirmed edit (`+4.43` pp pooled over `Single-Split` across `48` runs at $K = 8$, $t = 5.38$, `37 / 48` positive; `96.7%` KP at $K = 16$ on `HE+/Claude`).
- If the chosen condition fails, retain $a_{t+1} \leftarrow a_t$.

### Step 4: Defer Persistent Self-Modifications to the Frozen Outer Acceptance Gate

Because `Double-CF` is a **search-time within-batch selector** whose post-gate conditional expectation shifts upward ($\mathbb{E}[\hat{\Delta}_{\mathrm{CF}} \mid k_A^\star = k_B^\star] > 0$) and whose adaptive reuse of a fixed validation pool $D$ across $T$ rounds accumulates cross-step dependence (`§4`, `§6`):
1. **Pass every retained candidate through `"DO: Pass every self-modification through one acceptance gate"`** in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md): verify zero regression beyond calibrated baseline noise $\delta$ on previously-correct cases and a **disjoint frozen held-out suite** never exposed to `Double-CF` selection, plus strict zero-tolerance clearance on the immutable negative security testbed.

## Environment Caveats

- **Validation batch size $m$ vs. discrete tie grid (`Appendix C`)**: On `Polyglot` / `Claude Sonnet 4` ($K = 8$, $N_{\mathrm{HO}} = 97$), cross-fitting cuts confirmation MSE ($\times 10^{-3}$) relative to `Single-Split` across every pool size: **`10.57 -> 7.44` (`-29.6%`) at $m = 16$**, **`5.82 -> 4.97` (`-14.6%`) at $m = 32$**, **`3.22 -> 2.12` (`-34.2%`) at $m = 64$**, and **`1.61 -> 1.10` (`-31.7%`) at $m = 128$**. However, at $m = 16$ ($m/2 = 8$ tasks/fold), random tie-breaking on the `0.125` grid lowers `Consensus` agreement (`41.41%` SR vs. `42.27%` `Split`), whereas **`Argmax` still improves to `45.70%`** (vs. `36.68%` `Pooled Greedy`). Prefer `Argmax` when $m < 32$, and `Consensus` (or `Argmax`) when $m \ge 32$.
- **Post-gate heterogeneity caveat (`§4`, `Appendix B.3`)**: `Consensus`'s $\le 1 / K$ false-commit bound assumes exchangeable null scores. If $K - 1$ candidates are strongly deleterious ($-L$) and `1` candidate is neutral (`0`), both halves pick the neutral candidate with probability $\to 1$, so `Consensus` reduces to thresholding that candidate's pooled score (`false-commit rate -> 1/2 > 1/K` at $\tau = 0$). Setting $\tau \ge 1 / m$ and enforcing the outer acceptance gate (`Step 4`) mitigates neutral-winner drift.
- **Large-$K$ abstention under `Consensus` (`Theorem 2(iii)`)**: When `1` genuine edit competes against $K - 1$ noisy decoys at fixed $m$, `Consensus` drives decoy commits down at rate $O(1 / K)$ (`\le 1/(K-1)`), protecting drift from going negative ($\lim_{K\to\infty} \mathcal{D}_{\mathrm{CF\text{-}cons}} = 0$), **but** signal-agreement probability $O(K^{-4/3})$ vanishes faster, lowering commit frequency (`4.50` commits at $K = 8 \to 3.25$ at $K = 16$ on `HE+/Claude`, `Table 2`). Keep $K \in \{4, 8, 16\}$ matched to half-batch size $m / 2 \ge 16$, or switch to `Argmax` when multiple distinct valid fixes frequently split the two folds.

## Failure Modes

| Failure Mode | Symptom / Root Cause | Mitigation |
|:---|:---|:---|
| **Pooled greedy selection + acceptance on the same batch `D`** | Validation score climbs `81.4% -> 95.2%` while held-out stalls at `79.00%` (`+16.2` pp gap) and $K = 16$ regresses `-2.48` to `-2.83` pp (`Tables 1–2, 4`) | Partition $D$ into disjoint halves $D_A, D_B$ and certify each half's winner strictly on the opposite half (Steps 1–2) |
| **Subtracting analytical `\lambda_t \hat{\sigma}_k \sqrt{\ln K / m}` penalties from pooled scores (`Reusable Holdout` / `CS-Gate`)** | Residual confirmation bias remains `+2.61` to `+3.63` pp (`Table 1`), trailing `Double-CF` by `+2.34` to `+4.45` pp held-out SR | Use exact out-of-fold cross-fitting (`\hat{\mathcal{B}}_{\mathrm{CF}} \in [-0.54, +0.23]` pp) rather than Gaussian penalty approximations on in-sample maxima |
| **Deterministic index-order tie-breaking on discrete half-split means** | Grid spacing $2 / m$ concentrates ties on low-index candidates, violating exchangeability and inflating `Consensus` agreement | Break ties in $D_A$ and $D_B$ using independent uniform random permutations $\pi_A, \pi_B$ drawn fresh per step (Step 1) |
| **Omitting `\min(S_A, S_B) >= 0` in `Argmax` or setting `\tau = 0`** | One lucky fold score overrides a negative confirmation on the other fold (`Fig. 2a`), or zero-margin ties lower KP `79.0% -> 62.5%` (`Table 1`) | Enforce $\min(S_A, S_B) \ge 0$ in `Argmax` and require $\tau \ge 1 / m$ across both `Argmax` and `Consensus` (Step 3) |
| **Treating re-partitioned validation folds as an outer acceptance gate across rounds** | Multi-step trajectory conditioning leaks validation information into $a_t$ across rounds (`§6`) | Defer final commit persistence to a disjoint frozen held-out suite and strict security testbed per `"DO: Pass every self-modification through one acceptance gate"` (Step 4) |

## Cross-References

- **Rules**:
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Measure acceptance-gate errors in both directions"`, `"DO: Return only accept/reject decisions to the proposer when the acceptance set is reused across rounds"`, and `"DON'T: Register self-generated capabilities on their discovery gain"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — Paired per-instance binary evaluation and finite-holdout variance correction
- **Spec Templates**:
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Multi-candidate search selection vs. outer acceptance gating and fan-out $K$ vs. batch-size $m$ sizing
- **Related Skills**:
  - [`complementary-wake-sleep-harness-self-improvement`](../complementary-wake-sleep-harness-self-improvement/SKILL.md) — Two-speed paired-flip wake admission and held-out sleep consolidation (`CLS-RSI`, `arXiv:2612.35114`)
  - [`decision-only-sequential-acceptance`](../decision-only-sequential-acceptance/SKILL.md) — Decision-only feedback when an outer acceptance set is reused across sequential rounds (`arXiv:2609.33180`)
  - [`online-fer-statistical-acceptance`](../online-fer-statistical-acceptance/SKILL.md) — Overlap-adjusted betting e-values and online False Evolution Proportion control (`PESCO-RSI` / `SAFFRON`)
  - [`regularized-harness-evolution`](../regularized-harness-evolution/SKILL.md) — Repeated-baseline noise margin $\delta$ calibration (`RRSI`, `arXiv:2609.24972`)
  - [`rolling-verified-stream-self-improvement`](../rolling-verified-stream-self-improvement/SKILL.md) — Out-of-source rolling paired verification on noisy streams (`RoVeRSI`, `arXiv:2612.25282`)
  - [`single-backbone-mdl-and-semantic-harness-verification`](../single-backbone-mdl-and-semantic-harness-verification/SKILL.md) — Zero-rollout conditional-MDL prefiltering and `LOHO` hunk pruning (`arXiv:2612.19209`)
- **Research Briefs**:
  - [`../../research-briefs/reliable-self-evolution-two-gate.md`](../../research-briefs/reliable-self-evolution-two-gate.md) — Two-Gate admission vs. retained-task preservation bounds (`arXiv:2609.08175`)
  - [`../../research-briefs/pesco-rsi-constitutional-multi-order-gating.md`](../../research-briefs/pesco-rsi-constitutional-multi-order-gating.md) — Multi-order statistical acceptance gating for autonomous code modifications

## Sources

- Darzi, E., & Demir, B. (2026). *The Winner's Curse in Recursive Self-Improvement*. `arXiv:2612.35155` (`src:2612-35155`).
