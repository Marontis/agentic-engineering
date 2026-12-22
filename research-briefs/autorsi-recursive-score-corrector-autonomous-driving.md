<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# AutoRSI: Selection-Error-Weighted Recursive Score Correction & Future-Motion Experience Retrieval for End-to-End Autonomous Driving

> **Source**: *AutoRSI: Recursive Self-Improvement for End-to-End Autonomous Driving* — Jiwei Yang, Zhengxian Chen, Pengyi Xiao, Chaosheng Huang, & Jun Li (arXiv:2612.34776) (`src:2612-34776`)  
> **Category**: `cs.RO` (2026-12-21)  
> **Triage**: **Research Brief** (fixed-log trajectory-planning RSI loop over `NAVSIM` `85,109` training / `12,146` `NAVTEST` scenes combining `V-JEPA 2.1` future-motion retrieval with `2x`-selection-error-weighted `Recursive Score Corrector` ensembles across `3` frozen planners; contributes candidate-selection-error corrector rules to [`recursive-improvement.md`](../rules/recursive-improvement.md))  
> **Code**: `https://github.com/NoctYang/AutoRSI`

---

## Why Not a Skill?

Evaluated under `skill-design-methodology`:
- **Specificity**: `3/3` (`8/10`) — exact kinematic and neural formulations (`Eqs. 1–18`) for cross-log trajectory pairing ($d_{ij} \le 0.5\text{ m}$), `4`-camera `V-JEPA 2.1` `Future Motion Encoder` (`FME`, `768-D`), conservative `2`-scorer initial perturbation ($G(\tau, r) = \min_{m \in \{\mathrm{DR}, \mathrm{CF}\}}[S_m(\tau) - S_m(r)]$), bounded pose-interpolation search centers ($\alpha_j = \min(1, 1.25\text{ m}/d_j^p, 0.075\text{ rad}/d_j^\theta)$, `144` samples/center), and `65`-token `2`-layer Transformer `Recursive Score Correctors` (`RSC`, $E_{0:k}$) trained with `2x` selection-error scene weights.
- **Abstractness / Subtask Granularity**: `1.5/3` (`4/10`) — `AutoRSI` is specialized to `4`-second (`T = 8` poses at `0.5 s`) `NAVSIM` ego-frame vehicle trajectory generation and `3`-model (`DrivoR-Scale`, `ChainFlow-VLA`, `DriveSTA-Scale S2`) `6`-subscore (`NC`, `DAC`, `TTC`, `EP`, `Comf.`, `DDC`) `PDMS` rescoring. Meanwhile, the general LLM/agent procedures for retrospective verifier distillation and listwise reranking are already captured in [`retrospective-verifier-distillation`](../skills/retrospective-verifier-distillation/SKILL.md) (`RVD`, `arXiv:2612.12902`) and [`prior-preserving-listwise-reranking`](../skills/prior-preserving-listwise-reranking/SKILL.md) (`AgentCR`, `arXiv:2612.11277`).
- **Utility Score**: `3 × 1.5 = 4.5 / 9 < 6` (`32 / 100 < 60`). `AutoRSI`'s high-leverage architectural insight—**separating full-pool discovery memory from final-list selection-error residual correctors with transitive source-log exclusion**—is distilled here and in [`recursive-improvement.md`](../rules/recursive-improvement.md).

---

## Core Concept

Expanding candidate search in a generate-and-rank planner (`Best-of-N` or retrieval-guided trajectory sampling) frequently uncovers superior plans that the learned scorer **fails to select**: across all `85,109` `NAVSIM` training scenes (`64` native proposals/scene), **`DriveSTA-Scale S2` rejected a higher-simulated-`PDMS` candidate in `26,127` scenes (`30.7%`)**, while `ChainFlow-VLA` and `DrivoR-Scale` missed better native candidates in **`32,172` (`37.8%`)** and **`32,332` (`38.0%`)** scenes, respectively (`§1`, `§3.3`).

**`AutoRSI`** (`arXiv:2612.34776`) extracts **two complementary supervision signals** from fixed offline logs without collecting new driving data, updating base planner weights, or running simulation at test time ($\pi_k = (\Phi, \mathcal{F}, \mathcal{M}_k, E_{0:k})$):

1. **Frozen `Future Motion Encoder` (`FME`, $\mathcal{F}$) for Cross-Log Intent Matching (`§3.2`, `Figure 3`)**:
   - Pairs `84,069` training anchor scenes across *distinct* driving logs sharing navigation command and human-trajectory distance $d_{ij} = \frac{1}{8}\sum_{t=1}^8 \|p_t - p'_t\|_2 \le 0.5\text{ m}$ (minimizing $d_{ij} + \|v_i - v_j\|_2 + 0.5\|a_i - a_j\|_2$; `778` unmatched anchors retain command-matched weak pairs).
   - Pools `4` camera views $\times$ `4` frames (`832 × 480`) through a frozen `V-JEPA 2.1 ViT-B/16` backbone (`3,120 × 768` tokens/view) + `3`-layer per-view/cross-view attention and an `11-D` ego-state query into $h \in \mathbb{R}^{768}$ (trained for `7` epochs via $\mathcal{L}_{\mathrm{FME}} = \mathcal{L}_{\mathrm{align}} + 0.20\mathcal{L}_{\mathrm{NCE}} + 0.10\mathcal{L}_{\mathrm{rank}} + 0.03\mathcal{L}_{\mathrm{SIGReg}} + 0.01\mathcal{L}_{\mathrm{supply}}$ and **frozen across all RSI rounds** so memory keys remain stationary).
2. **Transitive-Log-Excluded Experience Memory ($\mathcal{M}_k$) & Bounded Multi-Center Search (`§§3.3–3.4`, `§3.6`)**:
   - Retrieves `10` nearest scenes by $\|h - h_i\|_2^2$ (`<= 1`/log, same command, $\|v - v_i\|_2 \le 1\text{ m/s}$), picks `3` with smallest $D(P, A_i)$ relative to conservative `2`-scorer initial plan $P$ (`Eq. 9`), and **excludes both the query log and any stored trajectory whose construction transitively depended on the query log in earlier rounds**.
   - Forms bounded search centers $C_j = P + \min(1, 1.25\text{ m}/d_j^p, 0.075\text{ rad}/d_j^\theta)(B_j - P)$ (`144` perturbations/center; $N_k(x) = 32 + 144(1 + L_k(x))$, growing from `608` mean extra samples at $\pi_0$ to `662` at $\pi_4$).
   - Appends at most `1` new trajectory $B_k^*$ per scene per round from the **entire search pool** $\Omega_k(x)$ whenever $R_x(B_k^*) > \rho_k(x) + 10^{-4}$ (entering a new scene only on a selection mistake, or improving an existing scene's stored best up to `100.00`).
3. **Selection-Error-Weighted `Recursive Score Corrector` (`RSC`, $E_{0:k}$, `§3.5`, `Figure 4`)**:
   - On the final `64`-candidate list $\mathcal{C}_k(x)$ (`Y + P + 31 DriveSTA + 31 ChainFlow`), `3` frozen scorers compute base score $b_i = 0.25 S_i^{\mathrm{DR}} + 0.25 S_i^{\mathrm{CF}} + 0.50 S_i^{\mathrm{STA}}$ and `18` subscores.
   - A `2`-layer `8`-head Transformer (`256-D`, `FFN 1,024`) processes `65` tokens (`64` candidate tokens $[24\text{ pose coords} + 18\text{ subscores}] \in \mathbb{R}^{42}$ attending to one another and to `1` projected `FME` context token $h$) to predict residual $r_i = R_x(\tau_i) - b_i$ (`25` epochs/round), **doubling the training weight (`w_k(x) = 2` vs. `1`) on every scene where $\pi_k$'s selected output $\hat{\tau}_k$ trailed the best candidate in $\mathcal{C}_k(x)$** (`Eq. 15`).
   - Ensembles all learned correctors across rounds: $S_{k,i} = b_i + \frac{0.65}{k+1}\sum_{j=0}^k \delta_i^{(j)}$ (overriding search winner $Y$ iff $\max_i S_{k,i} > S_{k,Y} + 10^{-4}$).

---

## Key Findings

### 1. `> 96` `PDMS` Across All Three Planners & `92.4` `EPDMS` on `NAVTEST` (`Table 1`, `Figures 5–6`)

Evaluated across `12,146` `NAVTEST` scenes (`3` search seeds `42, 43, 44`, fixed memory and correctors, zero test-time simulation):

| Base Planner (`4 × Camera`) | Base `PDMS` | Round 0 ($\pi_0$: $\mathcal{M}_0 + E_0$) | Round 4 ($\pi_4$: $\mathcal{M}_4 + E_{0:4}$) | Total Gain ($\Delta$ `PDMS`) | Multi-Round Lift ($\pi_0 \to \pi_4$) |
|:---|:---:|:---:|:---:|:---:|:---:|
| **`DrivoR-Scale`** (`CVPR'26`) | `94.59` (`94.6`) | `96.15` | **`96.28`** | **`+1.69`** | `+0.14` (unrounded) |
| **`ChainFlow-VLA`** (`NeurIPS'26`, `Table 1` main) | `94.85` (`94.8`) | `96.24` | **`96.32`** (`96.3`) | **`+1.47`** | `+0.08` |
| **`DriveSTA-Scale S2`** (`arXiv'26`) | `95.55` (`95.6`) | `96.08` | **`96.17`** | **`+0.62`** | `+0.09` |

- **Sub-metric leadership (`Table 1`, `ChainFlow-VLA` + `AutoRSI`)**: Reaches **`96.3` `PDMS`** (`99.4` `NC`, **`99.6` `DAC`**, `97.8` `TTC`, **`100.0` `Comf.`**, **`94.3` `EP`**), beating `DriveSTA-Scale S2` (`95.6`), `FPD-Drive-Pro` (`95.5`), and `DriveZero-Scale` (`95.3`). Reusing $\mathcal{M}_4$ without retraining on `NAVSIM v2` (`38%` native `ChainFlow` + `62%` search path fusion) reaches **`92.4` `EPDMS`** (`99.4` `NC`, `99.6` `DAC`, `99.8` `DDC`, `99.0` `TTC`, vs. `DriveTTO` `92.3` and `SUV` `91.0`, `Figure 6`).

### 2. Incremental Component Attribution: Score Correction Outweighs Search Alone (`Table 2`)

On `DrivoR-Scale` (`94.59` Base `PDMS`):
1. **`+ Initial Search` (`32` `2`-scorer conservative perturbations)**: `94.59 -> 94.82` (**`+0.22`**).
2. **`+ FME-Guided Search` (`576` retrieved-center samples)**: `94.82 -> 95.41` (**`+0.60`**; beats random retrieval from the identical `32,332`-scene pool `94.99 -> 95.41` by **`+0.42` `PDMS`**, `95%` bootstrap CI **`[0.28, 0.59]`** over `44` logs, cutting `0`-score catastrophic scenes **`196.7 -> 160.7` per seed**).
3. **`+ Recursive Score Corrector` (`E_0`)**: `95.41 -> 96.15` (**`+0.73` — the single largest gain in the pipeline**, accounting for **`43.2%`** of the entire `+1.69` improvement).
4. **`+ 4 Recursive Updates` (`\pi_0 -> \pi_4`, `1 -> 5` correctors, `608 -> 662` mean samples/scene)**: `96.15 -> 96.28` (**`+0.14`**, retaining `96.28` even when sample budget and `5`-corrector count are matched; the authors transparently report that at matched budgets and corrector counts, pure multi-round recursion varies across planners and rounds, `§1, §4.2, §5`).

---

## HTML-vs-PDF & Manuscript Audit Notes

1. **Missing Title Block, Abstract, Code URL, and `Figure 5`/`Figure 6` Values in LaTeXML HTML**:
   - `html.txt` (`898` lines) **completely omits the title, authors, affiliation (`Tsinghua University`), abstract, date (`December 22, 2026`), correspondence email, and code URL (`https://github.com/NoctYang/AutoRSI`)** printed on `PDF p. 1`, starting directly at `Figure 1`.
   - `html.txt` omits the exact numeric bars in **`Figure 5`** (`94.59 -> 96.15 -> 96.28`, `94.85 -> 96.24 -> 96.32`, `95.55 -> 96.08 -> 96.17`, `PDF p. 8`) and omits the entire **`10`-method $\times$ `10`-column `NAVTEST EPDMS` table in `Figure 6`** (`PDF p. 8`).
   - Author-year disambiguation letters swap between HTML and PDF for `Wang et al. (2026b/c)` (`ChainFlow-VLA` vs. `WA-JEPA`) and `Li et al. (2026a/b/c)` (`DriveVLA-W0`, `ReCogDrive`, `Designing Versatile Samples`).
2. **Test-Split Design Disclosure (`Figure 6`, `PDF p. 8`)**: The authors explicitly note in `Figure 6`'s caption that *"Earlier NAVTEST runs informed the design"*—an important benchmark-hygiene caveat when interpreting absolute `NAVTEST` leaderboard margins (`92.4` vs. `92.3` `EPDMS`).

---

## Relevance to Praxis

- **Coupling Candidate-Search Memory With Selection-Error Residual Rerankers (`recursive-improvement.md`)**: Demonstrates quantitatively (`30.7%–38.0%` native selection error rate; `+0.73` from `RSC` vs. `+0.60` from retrieval search) that expanding an agent's candidate generator or experience memory hits a **verifier/scorer ceiling** (`Verification Plateau`, `arXiv:2612.12902`) unless paired with a lightweight cross-candidate residual corrector up-weighted (`2x`) on actual selection mistakes—and that cross-episode retrieval during multi-round training must **exclude transitive source lineage** so an episode never indirectly retrieves from itself.

---

## Cross-References

- **Rules**:
  - [`recursive-improvement.md`](../rules/recursive-improvement.md) — `"DO: Track candidate-pool coverage alongside realized selection accuracy across solver evolution, and route adaptation to claim-level retrospective verifier distillation when headroom and determinability are high"`, `"DO: Enforce listwise Kendall-minimum prior preservation on learned rerankers and verify sequential prompt updates against raw base models"`, and `"DO: Pass every self-modification through one acceptance gate"`
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Gate environmental-cue driving and cyber-physical tools on external hazard corroboration and kinematic envelopes, evaluated on genuine-adversarial twins"`
- **Spec Templates**:
  - [`self-improving-agent.spec.md`](../specs/self-improving-agent.spec.md) — Separating full-pool discovery memory from final-list selection-error residual correctors and transitive source-lineage exclusion
- **Related Skills**:
  - [`retrospective-verifier-distillation`](../skills/retrospective-verifier-distillation/SKILL.md) — Diagnosing `Oracle - Realized` selection gaps (`Verification Plateau`) in Best-of-$k$ pipelines (`RVD`, `arXiv:2612.12902`)
  - [`prior-preserving-listwise-reranking`](../skills/prior-preserving-listwise-reranking/SKILL.md) — Cross-candidate listwise reranking over frozen base scorers (`AgentCR`, `arXiv:2612.11277`)
  - [`abstaining-guardrail-best-of-n`](../skills/abstaining-guardrail-best-of-n/SKILL.md) — Conservative multi-scorer consensus gating before overriding a default candidate (`GRACE`, `arXiv:2611.20983`)
- **Research Briefs**:
  - [`driveinject-tool-hijacking-closed-loop-autonomous-driving.md`](driveinject-tool-hijacking-closed-loop-autonomous-driving.md) — Security and kinematic verification boundaries for closed-loop autonomous driving (`DriveInject`, `arXiv:2612.29683`)

## Sources

- Yang, J., Chen, Z., Xiao, P., Huang, C., & Li, J. (2026). *AutoRSI: Recursive Self-Improvement for End-to-End Autonomous Driving*. `arXiv:2612.34776` (`src:2612-34776`). Code: `https://github.com/NoctYang/AutoRSI`.
