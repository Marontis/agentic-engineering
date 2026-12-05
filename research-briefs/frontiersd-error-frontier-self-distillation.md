<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# FrontierSD: Error-Frontier Localization & JS-Influence-Bounded Self-Distillation for Long-Horizon Agent RL

**Paper**: *Pushing the Error Frontier: Recursive Self-Improvement of Long-Horizon Agents via Frontier-Aligned Self-Distillation* (`arXiv:2611.40408`)  
**Authors**: Yuyang Hu, Yashu Liu, Tong Zhao, Xuanyu Zhou, Hongjin Qian, Jiajie Jin, Ling Huang, & Zhicheng Dou (Gaoling School of Artificial Intelligence, Renmin University of China; Bairong AI Inc.; Independent Researcher)  
**Category**: `cs.AI` (2026-12-02, `v2`)  
**Triage**: **Research Brief** (full-parameter distributed `GRPO` + full-vocabulary forward-KL on-policy self-distillation post-training pipeline evaluated across `Qwen3-1.7B` and `Qwen3-4B` on `WebShop`, `ALFWorld`, `MiniHack`, and `ScienceWorld`)  
**Code / Benchmark**: `https://github.com/namespace-ERI/FrontierSD` | Project: `https://namespace-eri.github.io/FrontierSD/` | Models & Data: `namespace-ERI/frontiersd-model`, `namespace-ERI/frontiersd-data`

---

## Why Not a Standalone Skill?

`FrontierSD` (`arXiv:2611.40408`) couples four white-box weight-training components into a unified post-training loop: (1) `3`-epoch full-parameter `GLM-5.3` SFT initialization on guidance-completion tokens, (2) two-stage token-entropy + `8`-sample action-support `WHERE` localization (`with benchmark-specific lexical search clustering on WebShop`), (3) `WHAT` `4`-turn hindsight condition–decision rule sampling (`using training labels and PDDL success conditions on ALFWorld`), and (4) `HOW` full-vocabulary Jensen–Shannon (`JS`) influence interval gating + forward-KL on-policy distillation (`OPD`) jointly optimized with `150` updates of full-parameter `BF16`/`FP32` action-step `GRPO`. Under [`skill-design-methodology`](../skills/skill-design-methodology/SKILL.md) and `AGENTS.md` (*white-box RL/distillation training pipelines with coupled optimizer infrastructure belong in Research Briefs + Rules*), its portable runtime counterparts—failure step localization, selective step verification, counterfactual tool-data sampling, and test-time self-distillation—are already covered as standalone skills in [`targeted-failure-attribution`](../skills/targeted-failure-attribution/SKILL.md), [`selective-step-verification`](../skills/selective-step-verification/SKILL.md), [`observation-attributed-tool-data-sampling`](../skills/observation-attributed-tool-data-sampling/SKILL.md), and [`markovian-refinement-test-time-scaling`](../skills/markovian-refinement-test-time-scaling/SKILL.md). We catalog `FrontierSD` as a **Research Brief** and distill its quantitative supervision-placement and interval-bounding criteria into [`../rules/recursive-improvement.md`](../rules/recursive-improvement.md).

---

## 1. Architecture / Setup & Manuscript Verification Notes

Long-horizon multi-turn trajectories $\tau = (s_1, y_1, a_1, o_1, \dots, s_T, y_T, a_T, o_T)$ separate into a **mastered prefix** $\tau_{<f}$ (reliably executed by the current policy $\pi_{\theta_r}$) and an **unmastered suffix** $\tau_{\ge f}$ beginning at the **error frontier** $f$. Starting from `3` full-parameter SFT epochs (`LR = 5e-6`, batch `8`) on `GLM-5.3` rule-completion labels over `162` training tasks $\times$ `8` rollouts per benchmark (`18` val tasks; initializing both $\pi_{\theta_0}$ and the frozen `k3`-KL reference), `FrontierSD` runs `150` RL updates (`16` tasks $\times$ `8` guidance-free rollouts = `128` trajectories/update at `temp = 1.0`, `Qwen` `<think>` disabled; step caps `15, 50, 30, 30` on `WebShop, ALFWorld, MiniHack, ScienceWorld`):

1. **`WHERE · Locate` (`Eqs. 1–2`, `<= 40` short generations, `0` environment branches)**:
   - *Recall*: Rank turns by mean parsed-action token entropy $H_t$ (fallback: non-special response tokens) and retain the **Top-`5`** candidates $\mathcal{C}_5(\tau)$ (preferring earlier turns on ties).
   - *Rerank*: At each $t \in \mathcal{C}_5(\tau)$, draw **`8` independent single-turn responses** from $C_t$ without executing them, cluster valid commands (`exact normalized match` on `ALFWorld`/`MiniHack`/`ScienceWorld`; complete-link lexical merging at `0.5` with color/size/numeric guards on `WebShop` `search[...]`), attach $a_t^{\mathrm{orig}}$ (`0` if unmatched; fixed denominator `8` even with malformed draws), and select:
     $$\Delta_t = \frac{n_t^{\mathrm{alt}} - n_t^{\mathrm{orig}}}{8}, \qquad \mathcal{E}(\tau) = \{t \in \mathcal{C}_5(\tau) : \Delta_t > 0,\ n_t^{\mathrm{alt}} \ge 3\}, \qquad \widehat{F}(\tau) = \arg\max_{t \in \mathcal{E}(\tau)} (\Delta_t, -t)$$
     If $\mathcal{E}(\tau) = \emptyset$, set $\widehat{F}(\tau) = \bot$ and omit `OPD` for $\tau$. Both failed and successful rollouts are eligible.
2. **`WHAT · Guide`**: At $f = \widehat{F}(\tau)$, sample `1` condition–decision rule $z \sim \pi_{\theta_r}(\cdot \mid X_f)$ (`temp = 0.4`, `<= 512` tokens, no online rule loss) from the prefix, decisions $f \dots \min(f+3, T)$ (`<= 4` turns), outcome, and optional same-task successful rollout (`ALFWorld` permits training labels/PDDL goals, never hidden initial state/walkthroughs; `WebShop` excludes hidden ASINs/targets).
3. **`HOW · Internalize` + Complete-Trajectory `GRPO` (`Eqs. 3–6`)**: Score recorded student prefixes with unguided $p_{t,k} = \pi_\theta(\cdot \mid c_{t,k})$ and stop-gradient teacher $q^z_{t,k} = \pi_{\mathrm{sg}(\theta)}(\cdot \mid c_{t,k}, z)$. Compute action-token full-vocabulary Jensen–Shannon divergence $I_t$, smooth via $\bar{I}_t = 0.5 I_t + 0.5 \bar{I}_{t-1}$ ($\bar{I}_f = I_f$), normalize against `3`-turn peak $b_t = \max_{f \le j \le \min(t, f+2)} \bar{I}_j$ as $r_t = \min(1, \bar{I}_t / (b_t + \epsilon))$, and close interval $[f, e]$ at the first turn $e$ where **`2` consecutive decisions fall below $r_t < 0.1$**. Optimize $\mathcal{L}_{\mathrm{agent}} = \mathcal{L}_{\mathrm{PG}} + \beta_{\mathrm{KL}}\mathcal{L}_{\mathrm{refKL}} - \beta_{\mathrm{H}}\mathcal{H} + \lambda_{\mathrm{OPD}}\mathcal{L}_{\mathrm{OPD}}$ ($\beta_{\mathrm{KL}} = 0.01$, $\beta_{\mathrm{H}} = 0.001$, **$\lambda_{\mathrm{OPD}} = 0.01$**, `LR = 1e-6`), and evaluate at test time **with zero guidance** (`3` seeds).

**Manuscript Verification Notes (`_html.txt` vs. `_pdf.txt` cross-checked)**:
1. **HTML vs. PDF figure-citation bug (`§5.4`)**: `2611.40408_html.txt` (`line 553`) cites **`(Figure 5)`** for the `134`-task `ALFWorld Unseen` category comparison (*`Figure 5` is actually `WebShop` training reward/dev success*), whereas `2611.40408_pdf.txt` (`line 622`) correctly cites **`(Figure 4)`**. All numeric cells across `Tables 1–3` match identically between HTML and PDF (`Table 1` prints `OCSD` `4B` `ScienceWorld` score to two decimals as `16.36 ± 1.8` vs. one decimal elsewhere).
2. **Unisolated SFT + `GRPO` baseline shift between `Table 1` (`GRPO`) and `Table 2` (`w/o OPSD`)**: `Table 1` imports `ALFWorld`/`WebShop` baselines from `OCSD` (`Yang et al., 2026c`), where `Qwen3-1.7B` `GRPO` scores `46.6%` (`ALFWorld Seen`) and `48.4%` (`WebShop`) and `OCSD` scores `55.5%` and `54.4%`. However, in `Table 2`, `FrontierSD`'s own matched **`w/o OPSD`** control (retaining `GLM-5.3` `3`-epoch full-parameter SFT initialization + `FrontierSD`'s `GRPO` setup) **already reaches `61.4%` on `ALFWorld Seen` and `62.3%` on `WebShop`**—exceeding `Table 1`'s `GRPO` by `+14.8` / `+13.9` pp and `OCSD` by `+5.9` / `+7.9` pp before any online `OPD`! The **isolated causal lift of frontier-local `OPD`** on `1.7B` (`Table 2`) is **`+10.7 pp` `ALFWorld Seen` (`61.4% -> 72.1%`)**, **`+8.2 pp` `ALFWorld Unseen` (`57.5% -> 65.7%`)**, and **`+3.5 pp` `WebShop` SR (`62.3% -> 65.8%`, `+6.9` score)**; no matched `w/o OPSD` ablation is reported at `4B`.
3. **Rounding convention in `Table 2` (`w/o influence weighting`)**: Episode-weighted `ALFWorld Overall` (`140` seen + `134` unseen = `274` tasks) is `(140×72.1 + 134×65.7)/274 = 68.969 -> 69.0` for `Full` and `(140×68.3 + 134×63.2)/274 = 65.805 -> 65.8` for `w/o influence weighting`, yielding subscript `↓ 3.2` from displayed rounded means (`3.16` unrounded, as noted in `§5.3`).
4. **Introductory `Figure 2` diagnostic CIs span the null (`Appendix B.2`) & per-update compute accounting (`§5.4`)**: Across the `15` screened `Qwen3-1.7B` traces in `Figure 2`, split-half continuation drop at the cliff is `5.8` pp (`95% CI [-8.3, 20.8]`) and center-bin JS mass is `19.2%` (`95% CI [8.1%, 32.3%]`, containing the `10%` uniform baseline), so `Table 2`—not `Figure 2`—carries the causal evidence. Likewise, `Figure 5` (`4B` surpassing `GRPO` dev peak by update `65/150`) indexes base-rollout updates without normalizing for `<= 40` localization draws + rule generation + dual teacher/student forward passes per localized trajectory.

---

## 2. Core Empirical Findings

### Finding 1: Frontier-Local `OPD` + `GRPO` Beats Both Outcome-Only `GRPO` and Trajectory-Wide Self-Distillation Across Scales (`Table 1`, `Fig. 4`)

Evaluated guidance-free across `3` seeds (`ALFWorld Seen` `140` tasks, `ALFWorld Unseen` `134` tasks):

| Backbone & Method (`Table 1`, `Fig. 4`) | `ALFWorld Seen` (%) | `ALFWorld Unseen` (%) | `WebShop` Score / SR (%) | `MiniHack` SR (%) | `ScienceWorld` Score / SR (%) |
|:---|:---:|:---:|:---:|:---:|:---:|
| **`Qwen3-1.7B`** `Vanilla` / `Skill-prompt` | `10.3` / `9.3` | — | `36.6 / 4.7` · `37.9 / 6.3` | `23.4` / `21.9` | `-31.7 / 1.3` · `-28.0 / 1.6` |
| `Qwen3-1.7B` `GRPO` | `46.6 ± 0.7` | `47.8` (`Fig. 4a`) | `71.8 ± 1.0` / `48.4 ± 0.8` | `52.3 ± 4.3` | `8.3 ± 3.1` / `23.4 ± 1.4` |
| `Qwen3-1.7B` `OPSD` / `GRPO+OPSD` | `14.6` / `41.7 ± 2.4` | — | `50.3 / 11.4` · `72.1 / 49.0` | `38.8` / `43.0 ± 4.3` | `6.3 / 17.2` · `9.7 / 24.5` |
| `Qwen3-1.7B` `RLSD` / `SDAR` / `OCSD` | `44.5` / `51.6` / `55.5 ± 2.3` | — | `52.1` / `53.4` / `54.4 ± 1.2` (SR) | `63.0` / `65.1` / `64.3` | **`13.2`** (`RLSD`) / **`29.4`** (`OCSD` SR) |
| **`Qwen3-1.7B` `FrontierSD` (Ours)** | **`72.1 ± 1.2`** | **`65.7`** (`88/134`, **`+17.9`**) | **`77.7 ± 1.8` / `65.8 ± 1.1`** | **`75.8 ± 3.4`** | `10.4 ± 0.5` / **`29.4 ± 1.2`** |
| **`Qwen3-4B`** `Vanilla` / `Skill-prompt` | `29.6` / `32.3` | — | `15.6 / 6.3` · `11.8 / 7.6` | `28.1` / `40.9` | `-22.5 / 8.6` · `-13.0 / 11.7` |
| `Qwen3-4B` `GRPO` | `70.6 ± 1.3` | `76.1` (`Fig. 4b`) | `81.9 ± 3.6` / `69.5 ± 1.5` | `77.1 ± 3.3` | `3.2 ± 2.7` / `41.4 ± 1.6` |
| `Qwen3-4B` `OPSD` / `GRPO+OPSD` | `36.2` / `68.8 ± 2.6` | — | `27.8 / 4.7` · `82.5 / 71.3` | `43.5` / `55.2 ± 4.0` | `10.3 / 23.2` · `13.2 / 41.9` |
| `Qwen3-4B` `RLSD` / `SDAR` / `OCSD` | `79.2` / `73.2` / `82.8 ± 0.7` | — | `68.5` / `71.9` / `73.7 ± 1.6` (SR) | `77.3` / `76.6` / `81.0 ± 1.8` | `23.0 /` **`46.4`** (`SDAR`) · `16.36 / 36.7` (`OCSD`) |
| **`Qwen3-4B` `FrontierSD` (Ours)** | **`93.6 ± 1.2`** | **`91.8`** (`+15.7` vs `GRPO`) | **`87.4 ± 1.8` / `78.0 ± 1.2`** | **`88.0 ± 4.0`** | **`33.4 ± 3.3`** / `45.3 ± 2.1` |

- **Unlocalized trajectory-wide `OPSD` actively harms `GRPO`**: Standalone `OPSD` drops `4B` `WebShop` SR below `Vanilla` (`4.7%` vs. `6.3%`), and naive `GRPO+OPSD` degrades `ALFWorld Seen` (`-4.9` pp on `1.7B`, `-1.8` pp on `4B`) and `MiniHack` (`-9.3` pp on `1.7B`, **`-21.9` pp** on `4B`: `77.1% -> 55.2%`) relative to reward-only `GRPO`.
- **Category-wide and unseen transfer**: `FrontierSD` wins all `6/6` `ALFWorld Seen` categories at both scales (`100.0%` on `4B` `Pick` and `Heat`; `+33.3` pp on `1.7B` `Clean` `85.2%` vs. `51.9%` `OCSD` and `+33.6` pp on `Heat` `81.3%` vs. `47.7%`), and lifts `ALFWorld Unseen` to **`91.8%`** (`4B`, `+15.7` pp over `GRPO`, `+39.1` pp on `Heat`) and **`65.7%`** (`1.7B`, `+17.9` pp).

### Finding 2: Misplaced Teaching (`Random` / `First-Step`) Performs Worse Than Omitting `OPD` Altogether (`Table 2` & `Table 3`)

On `Qwen3-1.7B` (`Table 2`), isolating each component against matched `FrontierSD (full)` (`72.1` `Seen` / `65.7` `Unseen` / `69.0` `Overall`; `WebShop` `77.7` score / `65.8%` SR):
- **Removing `OPD` (`w/o OPSD`)**: Drops `ALFWorld` to `61.4 / 57.5 / 59.5` (**`-9.5` pp `Overall`**) and `WebShop` to `70.8 / 62.3%` (`-3.5` pp SR).
- **`Random` (`52.2%`) and `First-step` (`53.8%`) localization degrade `WebShop` `-10.1` and `-8.5` pp *below* `w/o OPSD` (`62.3%`)** (`-13.6` and `-12.0` pp below `Full`; `ALFWorld Overall` `-5.5` and `-2.2` pp), proving that injecting hindsight supervision at non-bottleneck turns corrupts mastered prefixes.
- **Two-stage `entropy + 8-sample action support` beats both `Max-entropy` (`-1.9` `ALFWorld Overall`, `-2.6` `WebShop` SR) and `LLM-judged` localization (`-0.3` `ALFWorld Overall`, `-1.1` `WebShop` SR, `-2.5` score)**, separating genuine policy inconsistency ($\Delta_t > 0, n_t^{\mathrm{alt}} \ge 3$) from benign multi-option entropy without extra judge calls.
- **JS influence weighting & small $\lambda_{\mathrm{OPD}} = 0.01$ (`Table 2`, `Table 3`)**: Setting uniform $w_{i,t} = 1$ inside `[f, e]` drops `ALFWorld Overall` `-3.2` pp (`69.0 -> 65.8`, `Seen` `-3.8` pp), and raising $\lambda_{\mathrm{OPD}}$ from **`0.01` (`72.1%` `ALFWorld`, `65.8%` `WebShop`)** to `0.03, 0.05, 0.08, 0.10` monotonically erodes `WebShop` SR to **`59.4 ± 2.2%` (`-6.4` pp)**.

### Finding 3: Recursive Relocalization Tracks an Expanding Mastered Prefix (`§5.5`, `Fig. 6`)

Comparing the first `10` vs. last `10` recorded rounds across all `8` (`4` benchmark $\times$ `2` model) settings:
- **Later error frontiers (`7/8` settings)**: Selected relative turn index shifts deeper into failed trajectories across `7/8` runs (`ALFWorld 1.7B` flat; largest rightward shifts on `MiniHack`).
- **Self-attenuating guidance triggers (`6/8` settings)**: The fraction of trajectories triggering $\widehat{F}(\tau) \neq \bot$ falls across all `6` `WebShop`, `ALFWorld`, and `MiniHack` runs (**`~75% -> 34%` on `WebShop 4B`**), whereas on capacity-bottlenecked `ScienceWorld` trigger rates *rise* as policies survive early turns to encounter deeper scientific-experiment bottlenecks.

---

## 3. Practical Implications for Agent Engineering

1. **Never apply trajectory-wide or step-0 hindsight `OPSD` alongside multi-turn `GRPO`**: Restrict auxiliary self-distillation to localized bottleneck windows; unlocalized `GRPO+OPSD` and random/step-1 placement lose up to `-21.9` pp (`MiniHack 4B`) and `-10.1` pp (`WebShop 1.7B`) relative to reward-only `GRPO`.
2. **Filter token-entropy recall with `8`-sample action-support margin ($\Delta_t > 0, n_t^{\mathrm{alt}} \ge 3$)**: High token entropy conflates benign lexical/option diversity with policy self-contradiction; `8` single-turn samples at `Top-5` entropy turns (`<= 40` short generations, zero environment branching) isolate genuine error frontiers and naturally abstain ($\widehat{F} = \bot$) once prefixes stabilize (`75% -> 34%` trigger rate).
3. **Terminate hindsight supervision via peak-normalized `JS` influence ($r_t < 0.1 \times 2$) at small weight ($\lambda_{\mathrm{OPD}} = 0.01$)**: Keep complete-trajectory `GRPO` as the primary objective, decay local forward-KL weights as the rule stops shifting action distributions, and always report a matched SFT-initialized `w/o OPSD` baseline before gating checkpoint promotion through `"DO: Pass every self-modification through one acceptance gate"` in [`../rules/recursive-improvement.md`](../rules/recursive-improvement.md).

---

## Cross-References

- **Rules**:
  - [`../rules/recursive-improvement.md`](../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Evolve and select experiences for on-policy self-distillation via error-reference gradient alignment paired with Pareto exploration rather than context-conditioned accuracy"`, `"DO: Scale unlabeled inference-time compute via neutral full-solution Markovian refinement and adjacent-pair distillation rather than consensus pseudo-labeling"`, `"DO: Calibrate agentic tool invocation under outcome-only RL via counterfactual observation attribution and policy-adaptive category sampling rather than invocation-contingent rewards"`, `"DO: Verify trajectory failure recovery via greedy policy continuations across renewed pre-failure anchors with best-candidate distillation and on-policy retention"`, and `"DON'T: Equate in-domain SLM trace distillation or exact-reward RL gains with transferable search judgment without cross-schema minimality checks"`
  - [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DON'T: Claim coordination gains over greedy decoding without sample-parity and compute-parity baselines and 6D PACE accounting"` (accounting for `<= 40` localization generations + paired scoring overhead)
- **Spec Templates**:
  - [`../specs/self-improving-agent.spec.md`](../specs/self-improving-agent.spec.md) — Supervision-signal localization, SFT-vs-RL ablation controls, and acceptance gating
  - [`../specs/adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Unseen-split transfer and total-generation compute accounting
- **Related Skills**:
  - [`observation-attributed-tool-data-sampling`](../skills/observation-attributed-tool-data-sampling/SKILL.md) — Counterfactual observation probing (`AOVO`) + `PADS` mixture scheduling under outcome-only `GRPO` (`arXiv:2611.28558`)
  - [`markovian-refinement-test-time-scaling`](../skills/markovian-refinement-test-time-scaling/SKILL.md) — Adjacent-pair TV-weighted `OPSD` on unlabeled test batches (`TT-RSI`, `arXiv:2611.30965`)
  - [`dual-role-model-harness-coevolution`](../skills/dual-role-model-harness-coevolution/SKILL.md) — Shared-weight `Improver`+`Solver` `GRPO` co-evolution (`MedicalRSI`, `arXiv:2611.26806`)
  - [`targeted-failure-attribution`](../skills/targeted-failure-attribution/SKILL.md) — Decisive-error step localization for multi-agent reflection (`DoCtOR`, `arXiv:2608.28264`)
  - [`selective-step-verification`](../skills/selective-step-verification/SKILL.md) — Uncertainty-gated step verification in long-horizon coding (`SWE-VERIFIER`, `arXiv:2610.30284`)
- **Research Briefs**:
  - [`e2l-gradient-aligned-experience-distillation.md`](e2l-gradient-aligned-experience-distillation.md) — Why uncalibrated single-turn `OPSD` degrades utility/safety without gradient-aligned experience selection (`arXiv:2611.32390`)
  - [`aerorsi-continuation-verified-aerial-vln.md`](aerorsi-continuation-verified-aerial-vln.md) — Shifting pre-failure anchors (`40.2 m`) across rounds in embodied VLA self-improvement (`arXiv:2611.24077`)
  - [`coevo-policy-aware-context-evolution.md`](coevo-policy-aware-context-evolution.md) — Entropy/attention-guided context updates during `GRPO` (`arXiv:2609.33398`)
  - [`basersi-training-free-harness-internalization.md`](basersi-training-free-harness-internalization.md) — Forward-only `ReGap` harness internalization into base weights (`arXiv:2611.24578`)
  - [`procedure-without-judgment-exact-verifier-slm.md`](procedure-without-judgment-exact-verifier-slm.md) — `4B` SLM schedule overfitting vs. OOD generalization (`arXiv:2611.21529`)
  - [`jet-just-enough-exploration-tuning-repo-qa.md`](jet-just-enough-exploration-tuning-repo-qa.md) — Golden-step sufficiency truncation in multi-turn SFT (`arXiv:2611.22539`)

## Sources

- Hu, Y., Liu, Y., Zhao, T., Zhou, X., Qian, H., Jin, J., Huang, L., & Dou, Z. (2026). *Pushing the Error Frontier: Recursive Self-Improvement of Long-Horizon Agents via Frontier-Aligned Self-Distillation*. `arXiv:2611.40408` (`v2`; Praxis source `src:2611-40408v1`). Code: `https://github.com/namespace-ERI/FrontierSD`.
