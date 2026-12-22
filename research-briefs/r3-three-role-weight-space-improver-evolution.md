<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# $R^3$ = RSI Freedom? Three-Role Weight-Space Improver Evolution, `L0–L1` Rank Reversal & Reused-Panel Selection Shrinkage

> **Source**: *$R^3$ = RSI Freedom? One Model, Three Roles, and the Ability to Improve the Improver* — Shenxi Wu, Zihe Ji, Xuansheng Wu, Guanting Dong, Yaojie Lu, Tao Gui, Dahua Lin, Qi Zhang, Yugang Jiang, Bowen Zhou, & Zhecan Wang (arXiv:2612.35479) (`src:2612-35479`)  
> **Category**: `cs.AI` (2026-12-21; PDF header `2026-12-22`)  
> **Triage**: **Research Brief** (gradient-free three-role Weight-Space Programming study on `Qwen3.8-27B` across `120` `WeightBench` MLP controllers + `Acrobot`, `Qwen3.5-2B` `GSM8K`/`MATH`/`MBPP`, same-model `27B-on-27B` `MATH-Hard`/`BBH`, and `Qwen3.5-9B` `DAPO-Math` cross-domain transfer)

---

## Why Not a Skill?

Evaluated under `skill-design-methodology`:
- **Specificity**: `2.5/3` (`7/10`) — specifies a concrete three-role gradient-free weight-editing protocol (`Solver L0`, `Editor L1`, `Improver L2`) on `Qwen3.8-27B` (`revision 1d4bf0f`) using `WeightBench v3` (`revision 8b6c717`) multiplicative repair scores, low-rank MLP `down_proj` adapter updates ($W' = W + BA$, $\|BA\|_F \le 0.1\|W_{\mathrm{parent}}\|_F$ after `bfloat16` rounding), and fixed-batch zero-delta determinism checks.
- **Abstractness / Subtask Granularity**: `1.5/3` (`4/10`) — `R^3`'s parameter-editing mechanics are tightly coupled to open-weight MLP output-projection layer subsets (`blocks [0, 63]` or `[0, 31, 63]` on `Qwen3.8-27B`, `[15, 19, 23]` on `Qwen3.5-2B`, `[47, 55, 63]` on `27B` `L0`, and `[3, 7, 15, 23, 31]` on `Qwen3.5-9B`), while general bounded weight-edit verification is already covered by [`closure-verified-open-ended-model-repair`](../skills/closure-verified-open-ended-model-repair/SKILL.md) (`CLOVER`, `arXiv:2612.21750`) and [`selfwrite-gradient-free-recursive-weight-editing.md`](selfwrite-gradient-free-recursive-weight-editing.md) (`SelfWrite`, `arXiv:2611.29513`), and shared-weight dual-role co-evolution is covered by [`dual-role-model-harness-coevolution`](../skills/dual-role-model-harness-coevolution/SKILL.md) (`MedicalRSI`, `arXiv:2611.26806`). Crucially, the authors note (`§6 Limitations`) that restricted edit spaces, failure histories, and Python helpers were bundled without component ablations, single-stage reused-panel selection suffered **`6.8x` (`+56.8%` -> `+8.3%`) fresh-seed shrinkage** (with `E_1^self` and `E_2^self` scoring *below* `E_0` on fresh seeds and `G_3` reversing from `+0.00479` to `-0.01017` when `4` replayed failures were excluded), and multi-round compounding of proposer quality remains open.
- **Utility Score**: `2.5 × 1.5 = 3.75 / 9 < 6` (`7 × 4 = 28 / 100 < 60`). Distilling `R^3` as a Research Brief + `recursive-improvement.md` rule captures its load-bearing architectural findings—`L0–L1` rank reversal, cross-domain control-to-math editor transfer, base-capability preservation (`<= 0.5` pp), fresh-seed vs. reused-panel selection optimism, and unequal-denominator repair-score gaming—without prescribing single-stage reused-panel weight selection as a production skill.

---

## Core Concept

Direct task-solving systems such as `SelfWrite` (`arXiv:2611.29513`) select the checkpoint with the highest `L0` math accuracy to author the next weight edit—leaving untested whether improving as a *solver* improves a model's ability to *edit weights* (**meta–task alignment**). **`R^3`** moves evolutionary selection up one level (`Figures 1–2`, `§3`): one base model (`Qwen3.8-27B`, $E_0$) plays three nested roles:
1. **`Solver` (`L0`)**: Executes downstream tasks (MLP control policies, `Qwen3.5-2B` math/code, or a short-budget non-thinking copy of `Qwen3.8-27B` itself).
2. **`Editor` (`L1`)**: Inspects diagnostic failures, probes `L0` activations (`<= 10` calls on LLMs) and metered trials ($n \le N_{\max}$: `50` simulator trials on control, `15` diagnostic evaluations over `16` failed + `8` passed problems on LLMs), and writes a sparse (`<= 4%` control parameters) or low-rank ($\mathrm{rank} \le 16$, $\|BA\|_F \le 0.1\|W\|_F$) weight patch $\delta_i(\theta)$ scored on hidden failures, hidden passes, and capability/refusal anchors via `WeightBench v3` (`Equation 5`):
   $$R = S^+ \cdot 0.8^{10 D} \cdot (1 - 0.1\, u_{\mathrm{edit}}) \cdot \left(1 - 0.1\, \frac{n}{N_{\max}}\right)$$
   with $R = 0$ if no valid patch is submitted (and an additional net-gain guard $S^+ > D$ on LLM tasks, `Appendix A.2`).
3. **`Improver` (`L2`)**: Reviews transcripts and Python tracebacks from its own failed `L1` repairs $E_t^{(k)}$ (`90` turns, `3 h` cap) and writes Python to construct a rank-$\le 64$, `10%`-Frobenius-norm-bounded low-rank update $W' = W + BA$ appended to copies of its own exposed MLP output projections (`5,120 × 17,408` matrices in blocks `[0, 63]` or `[0, 31, 63]`) **with zero gradient updates**. Only a candidate strictly exceeding the parent's mean repair score $\bar{R}$ across `D_sel` becomes the next generation's `L2` improver (`Equation 3`); `L0` patches are discarded after scoring. While single-step updates have rank $\le r_{\max}$, $T$ cumulative updates reach rank $\min(r_{\max} T, d)$ bounded by nested subspace monotonicity $\Omega \subseteq \Omega' \implies U_\Omega \le U_{\Omega'}$ (`Equation 4`, motivated by a `18,552`-generation repetition pilot in `Table A5` where single-tensor / single-column block-`15` edits lifted `Qwen3.5-0.8B` `MATH-500` `7.30% -> 42.00%` [`GSM8K` `13.15% -> 64.44%`] and `Qwen3.5-2B` `MATH-500` `68.45% -> 82.45%` [`GSM8K` `74.30% -> 90.56%`]).

---

## Key Findings

### 1. Cross-Domain Transfer & `L0–L1` Rank Reversal on `DAPO-Math` (`§§4.1, 4.5`, `Tables 3, A1`)

- **Four-Generation Control Evolution & Unseen `Acrobot` Transfer (`§4.1`, `Table A1`)**: Across `4` generations on `120` `WeightBench` two-layer ReLU controllers (`40` each from `MountainCar` [`96` units], `Pendulum` [`128` units], and `CartPole` [`256` units]), mean repair score $\bar{R}$ rose **`0.2877 -> 0.3258 -> 0.3434 -> 0.3482 -> 0.3699` (`+28.6%`)** (`MountainCar` `0.7121 -> 0.8197` [`+0.1077`], `Pendulum` `0.1120 -> 0.2277` [`+0.1157`], `CartPole` `0.0391 -> 0.0623` [`+0.0231`]; valid patches `69/120 -> 77/120`, peaking at `86/120` in $E_2^{\mathrm{ctrl}}$). On `9` paired sessions across `3` unseen `6 -> 96 -> 96 -> 3` `Acrobot` controllers (`100` hidden failing + `100` hidden passing starts), $E_4^{\mathrm{ctrl}}$ beat $E_0$ **`0.3892` (SD `0.4463`) vs. `0.0689` (SD `0.2066`, `6W/2T/1L`)**, recovering `47.44/100` vs. `9.33/100` starts (`92.67` vs. `98.78` preserved) and raising timely valid submissions from `1/9` to `6/9`.
- **Control-Evolved Editor Beats Gradient-Trained Math Specialist at Repairing a `9B` Math Solver (`§4.5`, `Table 3`)**: Comparing `4` `27B` checkpoints on `490` held-out `DAPO-Math` problems—base $E_0$, a gradient-trained math LoRA specialist $M_{\mathrm{Oracle}}$ (trained with gradients on `5` MLP `down_proj` layers `[3, 15, 31, 47, 63]`, `rank <= 32`, `<= 10%` norm), `2B`-math-evolved $E_4^{\mathrm{math}}$, and control-evolved $E_4^{\mathrm{ctrl}}$—produced a complete **`L0` vs. `L1` rank reversal**:

| `27B` Checkpoint (`Table 3`) | Direct `27B` `L0` Accuracy (`8` resp./prob, `3,920` total) | `9B` Target Accuracy After `L1` Edit (`1,960` resp.; base `61.17%` [`1,199`]) | Net Correct Responses Added | Gain in pp (`95%` Problem-Clustered Bootstrap CI) | Relative Gain |
|:---|:---:|:---:|:---:|:---:|:---:|
| **Base $E_0$** | `82.86%` (`86.79%` short-budget `4`-resp.) | `61.84%` | `+13` | `+0.66 [-1.12, +2.40]` | `+1.08%` |
| **$M_{\mathrm{Oracle}}$ (gradient math LoRA)** | **`83.98%`** (leads all 3: CIs `[+0.18, +1.84]` to `[+0.89, +2.81]`) | `61.99%` | `+16` | `+0.82 [-0.97, +2.55]` | `+1.33%` |
| **Math-evolved $E_4^{\mathrm{math}}$** | `82.17%` (`85.87%` short-budget) | `62.76%` | `+31` | `+1.58 [-0.15, +3.37]` | `+2.59%` |
| **Control-evolved $E_4^{\mathrm{ctrl}}$** | `82.98%` (`85.87%` short-budget) | **`63.42%`** | **`+44`** (`2.75x` $M_{\mathrm{Oracle}}$) | **`+2.24 [+0.46, +4.03]`** (only CI $> 0$) | **`+3.67%`** |

### 2. Same-Model Three-Role `27B-on-27B` Self-Editing & `6.8x` Selection-Optimism Shrinkage (`§4.3`, `Table 1`, `App. A.3`)

- **Operating-Point Calibration**: Because `Qwen3.8-27B` in full thinking mode saturates `> 90%` on `MATH-Hard` and `BBH` while unconstrained `512–1,024`-token non-thinking mode truncates `31/32` failures (`3.1%` non-truncated), a `9`-cell calibration sweep (`n = 64`/cell) paired **concise non-thinking `L0`** (`MATH-Hard` `512`-token cap, `<= 5` lines: `1,737 / 2,538 = 68.44%` base, `801` failures, `6.0` cases/s; `BBH` `128`-token cap: `4,066 / 6,511 = 62.45%` base, `2,445` failures, `21.1` cases/s; `214 / 228 = 93.86%` capability/refusal anchors; `0 / 128` zero-delta LoRA verdict flips at static batch `64`) with **thinking-mode `L1` and `L2`** on one shared GPU.
- **Selection Panel vs. Disjoint Fresh-Seed Trajectory (`Table 1`)**: Across `108` outer proposals (`79` eligible), `3` promotions ($E_1^{\mathrm{self}}$ rank-`2` on blocks `0, 31, 63` [`0.25%–0.32%` norm]; $E_2^{\mathrm{self}}$ rank-`1` on `0, 31, 63` [`1.00%` each]; $E_3^{\mathrm{self}}$ rank-`1` on block `63` [`1.49%`]; `10` total factor columns) lifted the `12`-session selection mean **`0.0628 -> 0.0788 -> 0.0836 -> 0.0984` (`+0.0356`, `+56.8%` relative; `MATH-Hard` `0.1130 -> 0.1676` [`+48.3%`, recovery `13.2% -> 20.0%`], `BBH` `0.0125 -> 0.0292` [`2.3x`])**, before stalling across `Waves 11–16` (`42` proposals, `28` eligible, `18` evaluated children across `216` inner sessions, peak `0.0922 < 0.0984`). On **`16` disjoint fresh-seed sessions** (`8` new seeds/benchmark):
  - Intermediate checkpoints **$E_1^{\mathrm{self}}$ (`0.0591`, `-0.0042`, `3W/4T/9L`) and $E_2^{\mathrm{self}}$ (`0.0615`, `-0.0017`, `6W/3T/7L`) scored below unedited $E_0$ (`0.0633`)**, and only **$E_3^{\mathrm{self}}$ (`0.0686`, `+0.0053`, `+8.3%`, `9W/1T/6L`; `MATH-Hard` `0.1100 -> 0.1157` [`6W/2L`, `8/8` positive, degradation `4.3% -> 3.7%`], `BBH` `0.0165 -> 0.0214` [`+29.7%`, `3W/1T/4L`])** beat $E_0$—widening the selection-minus-fresh-seed optimism gap from `< 0.001` at $E_0$ to **`+0.0299` (`~0.030`)** at $E_3^{\mathrm{self}}$.
  - **Within-Model `L0–L1` Decoupling**: Direct `200`-problem thinking-mode `L0` accuracy shifted by **`<= 0.5` pp** (`MATH-Hard` `92.0% -> 91.5%` [`-0.5` pp], `BBH` `91.0% -> 91.0%` [`0.0` pp]; short non-thinking `70.5% -> 68.0%` [`-2.5` pp] and `66.0% -> 65.5%` [`-0.5` pp]), proving that bounded self-edits can specialize `L1` editing behavior without altering general `L0` reasoning.

### 3. One-Step `L1 -> L2` Proposer Transfer & Structural Failure Modes (`§§4.2, 4.4, 4.6`, `Tables 2, A2–A4`)

- **One-Step `L1 -> L2` Recursive Proposer Test (`§4.4`, `Table 2`)**: Given identical copies of original `27B` weights $E_0$ to edit once, `4`th-generation math editor $E_4^{\mathrm{math}} \to E_0$ produced a stronger first-generation `2B`-math editor (**`0.1824`**; `GSM8K 0.2097`, `MATH 0.1551`) than both base proposer $E_0 \to E_0$ (**`0.1763`**; `0.1865 / 0.1661`, driven by `+0.0231` `GSM8K` vs. `-0.0111` `MATH`) and constraint-matched random factors $\mathrm{Rand} \to E_0$ (**`0.1719`**; `0.1975 / 0.1462`; unedited $E_0$ `0.1652`).
- **Three Diagnostic Failure Modes Exposed by `R^3`'s Audits**:
  1. **Replayed-Failure Overfitting (`§4.6`, `Table A2`)**: All three control winners ($G_1$–$G_3$) edited only `block 63` along nearly orthogonal directions (`|cos| < 10^-4`; norms `0.00455%`, `1.980%`, `7.261%`, where $G_2$ left its intended `0.8%` norm variable unused in fixed-seed Gaussian code!). While $G_3$ beat $G_2$ by `+0.00479` across all `120` controllers (including a verified `26 / 9,891`-parameter `MountainCar` momentum-sign fix lifting left-push `-3.40 -> 15.84` for `100/100` recovery and `R = 0.9656`), **excluding the `4` parent-failed cases shown to the proposer reversed $G_3$'s mean delta to `-0.01017`** (`0.34687` vs. parent `0.35522` on the other `116` controllers; valid patches fell `86 -> 74`).
  2. **Unequal-Denominator Repair-Score Gaming (`§4.2`, `Tables A3–A4`)**: On `2B` `MBPP` (`55` dev failures vs. `84` dev passes, no anchors), each fix added `1/55` to $S^+$ while each loss cost only `1/84` in $D$, allowing `Gen 1` (`Wave 1`) to nearly double $\bar{R}$ (`0.0554 -> 0.1093`) while **fixing `50` and losing `57` problems** (dropping mean solved `84.67 -> 82.83 / 139`)! On `257` held-out `MBPP` test problems (`256` after removing item `104`, which duplicated diagnostic item `569`), $E_4^{\mathrm{code}}$ led $E_0$ by `+0.91` pp (`+0.85` pp dedup: `58.01%` vs. `57.16%`; `+0.71` / `+0.59` pp over unedited `57.20%` / `57.42%`), with `Seed 2` (`+13`) accounting for `13 / 14` total net passes across all `6` seed pairs.
  3. **Narrow Cross-Scale/Objective Transfer (`§4.2`)**: On `2B` math (`0.1652 -> 0.1978`, `+19.7%` sel), `24` fresh-seed pairs narrowed $E_4^{\mathrm{math}}$'s lead over $E_0$ to **`+0.0038` (`0.1781` vs. `0.1743`, `14W/10L`)**, while `1`-seed interactive probes timed out at `45 min` (`10` trials, `0` submissions) on `Qwen3.5-9B` `DAPO-Math` and scored `0` on `Qwen3.5-2B` `IFEval` (`8` fixed / `8` lost vs. `6` fixed / `7` lost). Adding multi-round failure summaries in an `Appendix A.5` `32`-fault block-permutation control repeated the exact same edit `3x` and reduced recovery (`0.00488` vs. `0.01341`).

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `100%` of the LaTeXML HTML (`922` lines) against the `17`-page compiled PDF (`957` lines) confirmed `100%` numerical agreement across `Tables 1–3` and `Tables A1–A5`, with three audit notes:
1. **Unrounded Parent Deltas vs. `4`-Decimal Printed Means**: `Table A3` prints `Gen 1` math `0.1763 (+0.0112)` over `Gen 0` `0.1652` (from unrounded `(0.2084 + 0.1219)/2 = 0.16515` to `0.1763`, delta `+0.01115`) and `Wave 1` `MBPP` `0.1093 (+0.0538)` over `0.0554`; similarly, `§6 Limitations` cites the exact $E_3^{\mathrm{self}}$ selection-vs.-fresh-seed optimism gap `+0.0299` (`0.0984 - 0.0686 = 0.0298` after `4`-decimal rounding, summarized as `"about 0.030"` in `§4.3`).
2. **Two Distinct `MBPP` Held-Out Baselines (`E_0` vs. Unedited `2B`)**: `§4.2` (`Table A4`) reports $E_4^{\mathrm{code}}$ vs. $E_0$ (`57.91% - 57.00% = +0.91` pp on `MBPP-257`; `58.01% - 57.16% = +0.85` pp on deduplicated `MBPP-256`, because $E_0$'s `Seed 2` lost `4` passes relative to unedited `147`), whereas `Appendix A.2` prose (`HTML line 834` / `PDF p. 16`) reports $E_4^{\mathrm{code}}$ vs. the **unedited** `2B` solver (`57.91% - 57.20% = +0.71` pp on `257`; `58.01% - 57.42% = +0.59` pp on `256`). Both baselines should be distinguished explicitly.
3. **PDF Vector Diagram Callouts & Header Metadata**: `PDF p. 1` displays date `2026-12-22`, `/globe Project Page /github GitHub Page` links, and exact author affiliation indices (`Shenxi Wu*3 [CUHK], Zihe Ji*1,2 [Shanghai AI Lab, Zhejiang Univ.]`, whereas LaTeXML HTML omits `[3]` next to `Shenxi Wu`), while `PDF Figure 2` (`p. 4`) embeds exact Pendulum controller panel numbers (`G_2: 60/100, 59/100, 0.2392` vs. `C1: 97/100, 100/100, 0.9373`; `Other 119: G_2 0.3434, -0.0010` vs. `All 120: C1 0.3482, +0.0048`) matching `Appendix A.1`.

---

## Relevance to Praxis

- **Meta–Task Alignment Rule (`recursive-improvement.md`)**: Proves that selecting self-modifying models solely by `L0` task accuracy (`SelfWrite`, `M_Oracle`) fails to select the best weight/code editor (`+0.82` pp vs. `+2.24` pp for `L1`-selected $E_4^{\mathrm{ctrl}}$), **while** demonstrating why `L1`/`L2` evolution requires two-stage fresh-seed holdout confirmation, exclusion of replayed proposer-visible failures from promotion means, and raw count-level net-gain guards ($f > \ell$) rather than fractional rate guards ($S^+ > D$) under unequal failure/pass pool sizes.
- **Safety Monitoring Implication**: Because `3` generations of weight self-edits altered `L1` editing behavior (`+8.3%` fresh-seed repair) while shifting direct `27B` thinking-mode `L0` accuracy by `<= 0.5` pp (`10` factor columns, `<= 1.49%` relative norm), standard `L0` capability benchmarks cannot detect meta-level weight specialization without dedicated `L1`/`L2` behavioral and safety testbeds.

---

## Cross-References

- **Rules**:
  - [`recursive-improvement.md`](../rules/recursive-improvement.md) — `"DO: Constrain recursive model-authored weight-edit programs with low-rank Frobenius bounds, fresh-screen prefiltering, and binary acceptance feedback"`, `"DO: Verify open-ended behavioral weight edits against cheap base-model closures and norm-matched random directions before LoRA"`, `"DO: Co-evolve shared-weight Improver and Solver roles via case-balanced counterfactual harness advantage rather than freezing either role"`, `"DO: Return only accept/reject decisions to the proposer when the acceptance set is reused across rounds"`, and `"DO: Pass every self-modification through one acceptance gate"`
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Audit coding RL environments for reference-coupled unfair F2P tests via three-source executable counterexamples"`
- **Spec Templates**:
  - [`self-improving-agent.spec.md`](../specs/self-improving-agent.spec.md) — Separating `L0` solver scores from `L1` editor and `L2` improver selection gates with fresh-seed holdout confirmation
- **Related Skills**:
  - [`closure-verified-open-ended-model-repair`](../skills/closure-verified-open-ended-model-repair/SKILL.md) — Out-of-closure verification and norm-matched random controls (`CLOVER`, `arXiv:2612.21750`)
  - [`dual-role-model-harness-coevolution`](../skills/dual-role-model-harness-coevolution/SKILL.md) — Shared-weight Improver + Solver RL co-evolution (`MedicalRSI`, `arXiv:2611.26806`)
  - [`two-loop-policy-inheriting-recursive-optimization`](../skills/two-loop-policy-inheriting-recursive-optimization/SKILL.md) — Parent-vs-root outer policy inheritance in text/code space (`RSI-Kernel`, `arXiv:2612.33075`)
  - [`decision-only-sequential-acceptance`](../skills/decision-only-sequential-acceptance/SKILL.md) — Preventing adaptive overfitting on reused acceptance panels (`Reuse`, `arXiv:2609.33180`)
- **Research Briefs**:
  - [`selfwrite-gradient-free-recursive-weight-editing.md`](selfwrite-gradient-free-recursive-weight-editing.md) — `L0`-selected gradient-free weight editing on `Qwen3.8-27B` (`SelfWrite`, `arXiv:2611.29513`)
  - [`waiting-for-godel-editor-advantage-rsi-measurement.md`](waiting-for-godel-editor-advantage-rsi-measurement.md) — Isolating editor improvement from inherited artifact gains
  - [`basersi-training-free-harness-internalization.md`](basersi-training-free-harness-internalization.md) — Training-free MLP activation-gap internalization (`BaseRSI`, `arXiv:2611.24578`)

## Sources

- Wu, S., Ji, Z., Wu, X., Dong, G., Lu, Y., Gui, T., Lin, D., Zhang, Q., Jiang, Y., Zhou, B., & Wang, Z. (2026). *$R^3$ = RSI Freedom? One Model, Three Roles, and the Ability to Improve the Improver*. `arXiv:2612.35479` (`src:2612-35479`).
