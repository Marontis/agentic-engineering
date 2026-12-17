# C-Vis: Targeted Self-Evolution of Vision-Language Models via Autonomous Curriculum Synthesis

> **Source**: [arXiv:2612.15338](https://arxiv.org/abs/2612.15338) (`src:2612-15338v1`)  
> **Authors**: Shenglang Zhang, Xiang Ding, Zhongjian Qiao, Yaoyu Chang, Junxi Huang, Linghua Zhang, Lingfeng Li, Yan Huang, Shuang Qiu (City University of Hong Kong, Nagoya University, USTC, CASIA, Five Ages)  
> **Praxis Tier**: Research Brief + Rule Contribution (`recursive-improvement.md`, `self-improving-agent.spec.md`)  
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

---

## Core Question & Scope

Can an `8B–9B` Vision-Language Model (`Qwen3.5-9B`, `Qwen3-VL-8B-Instruct`) improve its own multimodal mathematical, chart, tabular, and visual-puzzle reasoning **without massive human-curated image–question datasets** (`4k–600k` labels) or external online teacher labeling during RL—and why do standard static ZPD curricula and text-proposer pseudo-labels break down in multimodal self-play?

`C-Vis` introduces a `4`-round (`B = 640` accepted tasks/round, `20` `GRPO` updates/round on `8 × H20` GPUs via `ms-swift`, `~56` H20 GPU-hours) programmatic visual curriculum loop driven by a tiny fixed **`N = 240` offline diagnostic probe (`D_V`)** (`4` renderable categories $\times$ `3` difficulty tiers `{easy, medium, hard}` $\times$ `20` items, synthesized once via `GPT-6 Sol`) and a `1,000`-triplet LoRA-warm-started (`r = 16`) text `Proposer` sharing the VLM's own backbone.

---

## Architecture & Methodology

1. **Probe-Guided Dynamic Topic × Difficulty Budget Scheduler (`LargestRemainder`, `B = 640`)**:
   - Before each round $t \in \{1, \dots, 4\}$, evaluate the current `Solver` $\pi_{\theta_{t-1}}$ (`Avg@8`) on the fixed `240`-item probe $D_V$ to obtain topic accuracy $a_c^t$ and cell accuracy $a_{c,d}^t$ across `4` topics (`Tabular`, `Statistical chart`, `Function plot`, `Perception & puzzles`) and `3` tiers (`easy`, `medium`, `hard`).
   - **Topic budget (`epsilon = 0.2` exploration floor)**:
     $$p(c) = \frac{\epsilon}{|\mathcal{C}|} + (1 - \epsilon)\frac{1 - a_c^t}{\sum_i (1 - a_i^t)}$$
   - **Cross-round progress-tilted difficulty budget (`load-bearing anti-trap fix`)**: Combining static topic error $(1 - a_c^t)$ with static Bernoulli variance $p(d \mid c) \propto a_{c,d}^t(1 - a_{c,d}^t)$ creates an **anti-synergy trap**: weak topics have low $a_{c,\text{medium}}$ and $a_{c,\text{hard}}$, so $a(1-a)$ peaks on `easy` and concentrates the enlarged topic quota on trivial problems. `C-Vis` multiplies static uncertainty by an exponential cross-round progress tilt using $\Delta a_c^t = a_c^t - a_c^{t-1}$ and tier logits $l = (-5, 0, +5)$ for `(easy, medium, hard)`:
     $$\tilde{p}(d \mid c) \propto a_{c,d}^t(1 - a_{c,d}^t)\exp\!\big(l_d \, \Delta a_c^t\big)$$
     shifting quota toward `hard` whenever a topic improves ($\Delta a_c^t > 0$) and temporarily easing back toward `easy` if a topic regresses ($\Delta a_c^t < 0$), then converts continuous shares $B \cdot p(c)\tilde{p}(d \mid c)$ into exact integer quotas via `LargestRemainder`.
2. **Decoupled Warm-Started `Proposer` $\to$ Question-Blind Sandboxed `Coder` $\to$ Image-Grounded `Solver` Relabeling**:
   - **Frozen warm-started `Proposer`**: Generates structured `<plan>`, `<question>`, and draft `<answer>` conditioned on `(topic c, difficulty d)` (requires a `1,000`-triplet `GPT-6 Sol` LoRA `r = 16` warm-start; kept **frozen** across rounds to avoid reward-hacking drift).
   - **Question- and answer-blind `Coder` + `Coder repair`**: The frozen unadapted VLM backbone receives **only `<plan>`** (withholding `<question>` and `<answer>` so target answers or derived totals cannot be printed onto the figure) and executes Python (`Pillow`, `Matplotlib` `Agg`, `NumPy`) inside an isolated subprocess sandbox to render a single RGB PNG $I$. Failed scripts pass through `1` repair pass that treats Python tracebacks strictly as untrusted data.
   - **Rendered-image `Solver` majority-vote relabeling & ZPD filtering**: Discard the Proposer's blind text `<answer>` (`81.4%` error rate!) and instead run $m = 10$ stochastic rollouts of the **current `Solver` on the rendered `(I, q)` pair** to assign visual majority-vote pseudo-label $\tilde{y}$ and empirical agreement $\hat{a}$, retaining items inside $|\hat{a} - 0.5| \le \Delta = 0.3$ (`\hat{a} \in [0.2, 0.8]`) for `GRPO` (`G = 8`, `lr = 1e-6`, `\beta_{\mathrm{KL}} = 0.01`).

---

## Quantitative Findings

### 1. Seven-Benchmark Multimodal Reasoning Gains vs. `4k–600k` Human-Labeled & Zero-Seed Baselines (`Tables 3–4, 8`)

| Backbone & Method | Supervision / Compute | `MathVision` | `MathVista` | `MathVerse` | `MMMU` | `MMStar` | `VisualPuzzles` | `VisNum` | **7-Bench Avg.** |
|:------------------|:----------------------|:------------:|:-----------:|:-----------:|:------:|:--------:|:---------------:|:--------:|:----------------:|
| **`Qwen3-VL-8B-Instruct` Base** | — | `30.9` | `75.8` | `57.3` | `61.3` | `70.5` | `39.8` | `51.0` | `55.2` |
| `+ GRPO (4k human labels)` | `4k` real labels | `33.6` | `76.0` | `57.5` | `61.7` | `70.3` | `37.6` | `51.7` | `55.5` |
| `+ DPE` (teacher-assisted) | `1k` seed + external teacher | `34.9` | `75.7` | `59.0` | `62.4` | `71.2` | `41.1` | `52.4` | `56.7` |
| `+ MM-Zero` (`arXiv:2605.17284`) | `0` seed (plateaus after R2) | `35.2` | `76.7` | `56.8` | `59.6` | `71.2` | `42.7` | `55.9` | `56.9` |
| `+ PEARL` (supervised upper ref.) | `~39k` real labeled images | `41.4` | `80.1` | `63.7` | `64.8` | `73.1` | `42.6` | `58.0` | `60.5` |
| **`+ C-Vis (Ours, 8B)`** | **`1k` warm-start + `240` probe** | **`41.1` (`+10.2`)** | **`77.3` (`+1.5`)** | **`59.4` (`+2.1`)** | **`61.6` (`+0.3`)** | **`70.9` (`+0.4`)** | **`41.7` (`+1.9`)** | **`59.0` (`+8.0`)** | **`58.7` (`+3.5`)** |
| **`Qwen3.5-9B` Base** | — | `47.4` | `80.9` | `69.4` | `67.7` | `74.7` | `44.7` | `61.3` | `63.7` |
| `+ GRPO (4k human labels)` | `4k` labels (`~44` H20 h) | `49.3` | `82.2` | `69.1` | `70.1` | `75.2` | `44.5` | `60.3` | `64.4` |
| `+ Vision-OPD-9B` | `6.2k` labels (`~110` H20 h) | `48.0` | `82.4` | `68.7` | `66.8` | `73.3` | `45.9` | `57.4` | `63.2` |
| `+ Vero-Qwen35-9B` | `600k` labels (`>> 200` H20 h) | `44.7` | `81.6` | `67.4` | `65.6` | `75.4` | `35.3` | `71.5` | `63.1` |
| `Deepseek-v4.1-Flash` (API ref.) | Proprietary API (`GPT-6 Sol`: `72.2`, `Gemini 3.8-flash`: `88.3`) | `49.3` | `80.3` | `70.7` | `76.3` | `74.7` | `48.7` | `64.4` | `66.4` |
| **`+ C-Vis (Ours, 9B)`** | **`1k` warm-start + `240` probe (`~56` H20 h)** | **`55.9` (`+8.5`)** | **`83.4` (`+2.5`)** | **`73.1` (`+3.7`)** | **`70.6` (`+2.9`)** | **`75.9` (`+1.2`)** | **`48.4` (`+3.7`)** | **`63.8` (`+2.5`)** | **`67.3` (`+3.6`)** |

`C-Vis` improved **all `7/7` benchmarks** over the base model on both `Qwen3-VL-8B-Instruct` (`Math Avg.` `54.7 -> 59.3` [`+4.6`]; `Overall` `55.2 -> 58.7` [`+3.5`]) and `Qwen3.5-9B` (`Math Avg.` `65.9 -> 70.8` [`+4.9`]; `Overall` `63.7 -> 67.3` [`+3.6`]). On `Qwen3.5-9B` `VisualPuzzles`, gains scaled monotonically with tier difficulty: `easy` `+3.0` pp (`52.7% -> 55.7%`), `medium` `+4.0` pp (`43.1% -> 47.1%`), and **`hard` `+5.4` pp (`24.7% -> 30.1%`)**; across rounds `R1 -> R4`, `C-Vis` climbed steadily (`+10.2%` `MathVision` / `+8.0%` `VisNum` on `8B`) whereas curriculum-free `MM-Zero` saturated after Round `2` (`+4.3%` / `+4.9%`).

### 2. Three Critical Ablations (`Tables 5, 6, 7, 11, 12`, `Qwen3.5-9B`)

| Ablation Axis & Variant | Valid Render Rate | True Label Acc. | `MathVerse` | `MMStar` | `VisualPuzzles` | `MathVision` | Key Mechanism / Pitfall |
|:------------------------|:-----------------:|:---------------:|:-----------:|:--------:|:---------------:|:------------:|:------------------------|
| **Curriculum (`Tables 5 & 11`)**: `Qwen3.5-9B Base` | — | — | `69.4` | `74.7` | `44.7` | `47.4` | Pre-evolution starting checkpoint |
| `Uniform (w/o His. & Topic & Diff.)` | — | — | `72.7` | `75.4` | `47.1` | — | Unweighted uniform sampling across `(c, d)` |
| `Topic-only (w/o History & Difficulty)` | — | — | `70.8` | `75.7` | `48.2` | — | Targets weak topics $(1 - a_c)$ without easy-tier trap |
| `Difficulty-only (w/o History & Topic)` | — | — | `71.3` | `75.3` | `47.7` | — | Static $a_{c,d}(1 - a_{c,d})$ uncertainty alone |
| **`Static Topic + Static Diff. (w/o History)`** | — | — | **`70.4`** | **`75.2`** | **`46.8`** | — | **Anti-synergy: underperforms `Uniform`, `Topic-only`, and `Diff-only`!** |
| **`Full C-Vis (+ cross-round \Delta a_c^t tilt)`** | **`25.9%`** | **`51.7%`** | **`73.1`** | **`75.9`** | **`48.4`** | **`55.9`** | Progress tilt $l = (-5, 0, +5), \epsilon = 0.2$ escapes easy-tier trap |
| **Synthesis (`Table 6`)**: `Cold-start Proposer` (no `1k` LoRA) | **`0.0%`** | — | — | — | — | — | Base `9B` fails executable `<plan><question><answer>` schema `100%` of the time |
| `Single-pass Coupled Proposer & Coder` | **`3.6%`** | — | — | — | — | `54.6` | Joint planning + plotting collapses valid execution `7.2x` (`3.6%` vs. `25.9%`) |
| `External Deepseek-v4.1-Flash Proposer` | `13.1%` | — | — | — | — | `53.3` | Off-policy teacher mismatches `9B` solver ZPD (`-2.6` pp `MathVision`) |
| `Fixed image pool` (no Coder synthesis) | `20.2%` | — | — | — | — | `52.3` | New programmatic figures (`+3.6` pp `MathVision`) beat re-questioning static images |
| **Pseudo-Labeling (`Table 7`)**: `Text Proposer <answer>` | `25.9%` | **`18.6%`** | — | — | `45.6` | `52.6` | **`81.4%` label error** from unrendered blind text arithmetic/geometry |
| **`Rendered-Image Solver Vote (m = 10)`** | **`25.9%`** | **`51.7%`** | — | — | **`48.4`** | **`55.9`** | **`2.8x` higher label accuracy (`+3.3` `MV` / `+2.8` `VP` pp)**, within **`0.7` pp** of `100%`-accurate `GPT` oracle labels (`56.6` `MV` / `49.1` `VP`) |

*HTML-vs-PDF manuscript verification note*: Cross-checking the LaTeXML HTML against the compiled PDF caught **three LaTeXML cross-reference shifts**: `_html.txt` (`lines 1412, 3400`) prints `"Table 6"` for the curriculum ablation and `"Table 8"` (`line 1541`) for the labeling ablation, whereas `_pdf.txt` (`pp. 9–10`, `lines 4436, 4520, 4920`) prints the **true `Table 5` and `Table 7`**; similarly, `Algorithm 1` / `§3.1` cite `Eq. (4)` and `Eq. (5)` because two intermediate scheduler equations in `§3.1` were left unnumbered in LaTeX.

---

## Limitations & Residual Failure Modes

- **Upfront frontier teacher dependency (`0.0%` cold-start)**: `C-Vis` is **not** zero-seed—without `1,000` `GPT-6 Sol` SFT triplets for LoRA proposer warm-start (`0.0%` valid rate cold) and `240` `GPT-6 Sol` diagnostic probe items, the loop cannot bootstrap.
- **2D Matplotlib/Pillow domain ceiling**: Programmatic rendering covers only `2D` structured diagrams (`tables`, `charts`, `function plots`, `grid puzzles`); natural photographs, 3D multi-view geometry, OCR-in-the-wild, and physical scenes cannot be synthesized by `Agg` scripts (reflected in smaller `+0.3` to `+0.4` pp gains on general `MMMU`/`MMStar` on `8B` versus `+10.2` pp on `MathVision` and `+8.0` pp on `VisNum`).
- **Unsolvable geometry consensus (`Figure 7`)**: Even at `51.7%` visual majority-vote accuracy (`48.3%` wrong labels), `m = 10` solver consensus still hallucinates confident majority answers on **mathematically impossible synthesized puzzles** (e.g., asking how to tile an `8`-cell region using `3`-cell L-trominoes where $3 \nmid 8$).

---

## Why Not a Standalone Skill?

Per [`skill-design-methodology`](../skills/skill-design-methodology/SKILL.md), post-training `GRPO` weight-optimization recipes tied to a specific modality toolchain (`8 × H20` VLM RL over `Matplotlib/Pillow` 2D plots with a mandatory `1,000`-item frontier-teacher LoRA warm-start) lack 3+-project-type runtime portability as an on-demand agent skill. Instead, its two sharpest quantitative discoveries—the **static topic × static ZPD difficulty anti-synergy** and **question-blind rendering + visual solver relabeling (`18.6% -> 51.7%` label accuracy)**—are captured directly as decision rules in [`recursive-improvement.md`](../rules/recursive-improvement.md) and [`self-improving-agent.spec.md`](../specs/self-improving-agent.spec.md).

---

## Takeaways for Agentic Engineering

1. **Never multiply static topic-weakness weights by static $a(1-a)$ difficulty weights without a cross-round progress tilt**: When allocating synthetic practice or eval-expansion budgets across `(topic, difficulty)` cells, static $(1 - a_c) \cdot a_{c,d}(1 - a_{c,d})$ performs **worse than uniform sampling** (`70.4 / 75.2 / 46.8` vs. `72.7 / 75.4 / 47.1` on `MathVerse / MMStar / VisualPuzzles`) because low-accuracy topics concentrate $a(1-a)$ mass on `easy` items. Tilt difficulty logits by cross-round topic progress $\Delta a_c^t = a_c^t - a_c^{t-1}$.
2. **Decouple visual planning from question-blind code rendering and discard text-only proposer labels**: When synthesizing executable chart, UI, or diagram tasks, keep the `Coder` blind to `<question>` and `<answer>` (`7.2x` higher valid render rate `3.6% -> 25.9%`, zero answer-in-plot leakage) and relabel rendered artifacts with image-grounded solver voting (`18.6% -> 51.7%` label accuracy) plus invariant feasibility assertions (e.g., area/divisibility checks) before training.
