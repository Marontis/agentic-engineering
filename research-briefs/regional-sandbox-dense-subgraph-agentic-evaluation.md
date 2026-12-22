<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Regional Sandbox for Autonomous RecSys Research: Dense Subgraph Isolation vs. Random Traffic Subsampling & Shared-Journal Multi-Evaluator Loops

> **Source**: *Fast, Cheap, and Faithful: A Regional Sandbox for Autonomous RecSys Research* — Yi Wu, Klemen Kloboves, Ruixiao Sun, Daokun Jiang, Mengyu Fu, Yujie Zhou, Libo Wang, Yincheng Mao, Zhenrui Yue, Bhaswati Das Gupta, Sagar Savla, Xiaojie Dai, Liang Liu, & Hong Yan (Google & Google DeepMind, arXiv:2612.30146) (`src:2612-30146`)  
> **Category**: `cs.IR` / `cs.AI` / `cs.LG` (2026-12-18)  
> **Triage**: **Research Brief** (industrial production evaluation study on a major short-form video ranking platform comparing `~4%` dense regional subgraph isolation against `~4%` random traffic subsampling across live A/B traffic, `24` A/A noise runs, `29` historical production changes, and a `4`-tier shared-journal multi-evaluator LLM-agent loop)

---

## Why Not a Skill?

Evaluated under `skill-design-methodology`:
- **Specificity**: `2.5/3` (`7/10`) — reports crisp production ratios and evaluation metrics (`~4%` data slice, `0.04x` [`25x` fewer] daily steps, `4x` learning rate for `+0.5%` AUC, `0.5x` accelerator chips, `0.25x` online / `none` offline CPU preprocessing RAM, `~10x` online and `~90x` [`~1 h`] offline speedups, `-5%` live A/B satisfied user engagement loss under random `4%` subsampling vs. neutral `Regional Sandbox`, `-40%` pooled A/A noise [`0.95` vs. `1.60 bps` across `24` runs], `24 / 29` [`83%`] vs. `19 / 29` [`66%`] directional parity and `10 / 12` vs. `6 / 12` on `< 3 bps` changes). However, the authors explicitly note (`§7`, `§9`) that `Algorithm 1` (`8`-line multi-evaluator loop) is *"intentionally kept high-level: our focus here is the evaluation environment and multi-evaluator loop rather than a specific agent design"*, and absolute dataset sizes, model internals, `agent.plan` heuristics, and automated graph-partitioning criteria are omitted.
- **Abstractness / Subtask Granularity**: `1.5/3` (`5/10`) — `Regional Sandbox` relies on single-pass chronological streaming bipartite user–item graphs exhibiting strong geographic consumption locality (`1` hand-picked self-contained region), while multi-fidelity surrogate-to-oracle promotion and benchmark pruning procedures are already covered by standalone skills ([`trajectory-aware-eval-pruning`](../skills/trajectory-aware-eval-pruning/SKILL.md) and [`behavior-aware-verification`](../skills/behavior-aware-verification/SKILL.md)).
- **Utility Score**: `2.5 × 1.5 = 3.75 / 9 < 6` (`7 × 5 = 35 / 100 < 60`). Its transferable evaluation design principle—preserving dense local interaction subgraphs and full model capacity rather than shrinking model size or randomly subsampling edges, materializing parsed snapshots onto accelerator hosts for `90x` offline screening, and logging failed proxy-to-production transfers in a single shared multi-evaluator journal—is captured here and in [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md).

---

## Core Concept

LLM coding and ML agents can now implement novel ranking architectures, optimizers, and embedding schemes in hours, shifting the iteration bottleneck in industrial recommender systems from **ideation to evaluation** (where a single `3`-day global streaming offline replay takes days of accelerator + CPU preprocessing RAM, and a warmed-up live A/B test takes weeks to months).

Standard proxy shortcuts break evaluation faithfulness on graph-structured workloads (`§§1–3`):
- **Small Model Sandboxes** alter architecture–scale interactions, changing which modeling ideas work at production capacity.
- **Small Data Sandboxes (Random Traffic Subsampling)** keep the unchanged production architecture, **but thin out the bipartite user–item interaction graph** (`Figure 1`): a sampled user retains a watch history, yet individual items lose most of their co-viewers, preventing collaborative co-watch representations from forming.

**`Regional Sandbox`** instead trains the **unchanged production architecture, feature pipeline, and batch size** on **`100%` of interactions from one small, self-contained region** (`~4%` of global data with minimal cross-region consumption, `Table 1`), preserving dense local user–creator–viewer triangles at `0.04x` (`25x` fewer) daily steps with a **`4x` learning-rate multiplier** (`+0.5%` AUC lift under step reduction), across two complementary execution modes:
1. **Online (Streaming) Mode**: Trains continuously on the live regional stream (`0.5x` accelerator chips, `0.25x` CPU preprocessing RAM, **`~10x` faster** [`~0.1x` time, hours vs. days]), keeping weights and embeddings fresh for cheap live A/B experiments directly on regional traffic.
2. **Offline (Materialized Snapshot) Mode**: Pre-parses and materializes the small regional log snapshot to disk **once** and reads directly on accelerator hosts with **`0` CPU preprocessing workers** (`0.5x` accelerator chips, **`none`** preprocessing RAM, **`~90x` faster** [`~0.01x` time, `~1 hour` on `7` days of data]), eliminating live log parsing, batch-streaming stalls, and periodic startup overhead.

---

## Key Findings

### 1. Speed, Resource Footprint, Live A/B Quality & Offline Faithfulness (`§§4–6`, `Tables 1–4`, `Figure 2`)

| Evaluation Dimension | Full Production Trainer | `Small Data Sandbox` (`4%` Random Subsample) | `Regional Sandbox` (`~4%` Self-Contained Region) | Engineering Takeaway |
|:---|:---:|:---:|:---:|:---|
| **Data / Daily Steps / LR (`Table 1`)** | `100%` / `1x` / `1x` | `4%` random / `0.04x` / `4x` | **`~4%` regional / `0.04x` (`25x` fewer) / `4x`** | Raising LR `4x` at fixed batch size gains **`+0.5%` AUC** |
| **`7`-Day Training Time (`Table 2`)** | `1x` (days) | — | **`~0.1x` (`~10x` faster)** online; **`~0.01x` (`~90x` faster, `~1 h`)** offline | Materialized disk reads remove CPU streaming stalls |
| **Chips / Preprocessing RAM (`Table 3`)** | `1x` / `1x` | `0.5x` / — | **`0.5x` chips**; **`0.25x` RAM** (online) / **`none`** (offline) | Halves accelerator footprint; offline drops CPU worker pool |
| **Live Regional A/B Test (`§4`)** | Baseline (`0.0%`) | **`~ -5%` satisfied user engagement** (stat. sig. loss) | **Neutral (`~0%`, matches production)** | Enables safe, cheap live A/B iteration on `~4%` traffic |
| **Pooled A/A Noise (`24` runs: `4` `3`-day windows $\times$ `6` runs, `Table 4`)** | — | **`1.60 bps` SD** (`1.16, 0.81, 1.98, 2.07 bps`) | **`0.95 bps` SD** (`0.26, 0.79, 0.41, 1.66 bps`) | **`~40%` lower run-to-run noise** (`lower in 4 / 4 windows`) |
| **Directional Parity (`29` Prod Changes, `3`-day window / final `12 h` $\Delta\text{AUC}$, `§6.2`)** | Ground truth (`29 / 29`) | **`19 / 29` (`66%`)** overall | **`24 / 29` (`83%`)** overall | `+17 pp` (`+5` changes) overall sign agreement |
| **Large (`> 3 bps`) vs. Small (`< 3 bps`) Production Changes (`§6.2`)** | `17` large + `12` small | `13 / 17` (`> 3 bps`), **`6 / 12` (`50%`, chance!) on `< 3 bps`** | `14 / 17` (`> 3 bps`), **`10 / 12` (`83.3%`) on `< 3 bps`** | Random subsampling collapses to coin-flip on mature `< 3 bps` gains |

### 2. Shared-Journal Multi-Evaluator Agent Loop & Production Adoptions (`§§7–8`, `Algorithm 1`)

- **Four-Tier Asynchronous Promotion With Cross-Fidelity Negative Feedback (`§7`, `Algorithm 1`)**: Operating under prompt $P$ and accelerator budget $B$, the agent wakes every $\Delta t$ to synchronize a **single `journal` shared across all four evaluators**—`(sandbox, offline)`, `(sandbox, online)`, `(full-size, offline)`, and `(full-size, online)`—stopping unpromising runs and launching `(idea, evaluator)` pairs asynchronously. Because every entry records the diff, baseline, partial trajectory, and final metric across fidelity tiers, **any candidate that improves `(sandbox, offline)` AUC but fails to transfer in `(full-size, offline)` or `(sandbox, online)` writes a negative transfer record into the shared journal that actively steers future sandbox exploration away from proxy-overfit directions**.
- **Production-Verified Discoveries (`§8`)**: Engineers collaborating with the LLM agent discovered and verified in the full production trainer (with several changes adopted in production):
  1. *Hyperparameters & schedules*: Warm-up length, optimizer momentum ($\beta_1$), and LR-schedule shape sweeps $\to$ **up to `+0.1%` (`+10 bps`) production AUC**.
  2. *Sparse embeddings*: Vocabulary size, embedding width, hashing, and sparse-optimizer sweeps $\to$ **up to `+0.08%` (`+8 bps`) production AUC** from larger vocabularies with wider embeddings.
  3. *Backbone architecture & parameter-budgeted search*: New ranking backbone $\to$ **`nearly +19%` training throughput with `+0.04%` (`+4 bps`) production AUC**; targeted search capped at `<= 90%` dense parameters $\to$ **cut `nearly 10%` of dense parameters at equal production AUC**.

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `100%` of the LaTeXML HTML (`411` lines) against the `8`-page compiled PDF (`325` lines) confirmed `100%` verbatim agreement across all prose, `Tables 1–4`, `Algorithm 1`, and metrics (`1 bps = 0.01%` absolute AUC), with two minor rendering differences:
1. **Multi-Citation Bracket Ordering**: Compiled PDF sorts numeric citations inside multi-citation brackets (`[2, 10]` and `[3, 8, 11]` on `PDF pp. 2–3`), whereas LaTeXML HTML preserves raw LaTeX `\cite{...}` argument order (`[10, 2]` and `[8, 3, 11]`).
2. **PDF Vector Figures (`Figures 1–2`, `pp. 3, 6`)**: `PDF p. 3` visually illustrates why `6` sampled watches across `3` users preserve shared-video co-viewer edges in `One region` vs. isolated degree-`1` items in `Random sample`, and `PDF p. 6` plots all `29` historical changes clipped at `±8 bps` (`sandbox \Delta (bps)` vs. `production \Delta (bps)` for `Regional: 24/29` and `Small Data: 19/29`).

---

## Relevance to Praxis

- **Graph-Preserving Proxy Evaluation & Multi-Fidelity Agent Loops (`agent-evaluation-quality.md`)**: Provides direct industrial evidence that uniform random data subsampling destroys evaluation faithfulness on bipartite/relational ML workloads precisely where mature iterative agents operate (`< 3 bps` effect sizes: `6 / 12` chance vs. `10 / 12` regional, `1.60` vs. `0.95 bps` noise, `-5%` live user engagement), and shows how pre-materialized dense-subgraph snapshots (`90x` speedup, `0` CPU workers) should be coupled to full-scale evaluators through a shared negative-transfer journal.

---

## Cross-References

- **Rules**:
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Prune benchmark suites using trajectory-level features"`, `"DO: Select verification tasks based on what each modification changes"`, and `"DO: Certify benchmark tasks with reference-pass and empty-fail preflights, lock the verifier's evidence view, and fingerprint baseline bytes before reusing grading sandboxes"`
  - [`recursive-improvement.md`](../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"` and `"DON'T: Accept modifications based on aggregate metrics alone"`
- **Spec Templates**:
  - [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Multi-fidelity `(sandbox -> full-size, offline -> online)` promotion gates and A/A noise calibration
  - [`self-improving-agent.spec.md`](../specs/self-improving-agent.spec.md) — Shared cross-evaluator experiment journals logging proxy-to-production transfer failures
- **Related Skills**:
  - [`trajectory-aware-eval-pruning`](../skills/trajectory-aware-eval-pruning/SKILL.md) — Cost-pruned evaluation subset selection preserving ranking fidelity (`PTA-IRT`, `arXiv:2609.01603`)
  - [`behavior-aware-verification`](../skills/behavior-aware-verification/SKILL.md) — Modification-targeted verification task selection (`HarnessLens`, `arXiv:2608.27311`)
- **Research Briefs**:
  - [`enzymersi-dual-loop-enzyme-design.md`](enzymersi-dual-loop-enzyme-design.md) — Why fast surrogate search drifts without periodic high-fidelity oracle re-anchoring
  - [`mas4be-b2b-ecosystem-multi-agent-simulation.md`](mas4be-b2b-ecosystem-multi-agent-simulation.md) — Offline simulation-to-live-field-experiment transfer in industrial recommendation/commerce (`arXiv:2611.36894`)
  - [`content-ecosystem-ranking-effects.md`](content-ecosystem-ranking-effects.md) — Ecosystem-level interaction effects in recommender ranking optimization

## Sources

- Wu, Y., Kloboves, K., Sun, R., Jiang, D., Fu, M., Zhou, Y., Wang, L., Mao, Y., Yue, Z., Das Gupta, B., Savla, S., Dai, X., Liu, L., & Yan, H. (2026). *Fast, Cheap, and Faithful: A Regional Sandbox for Autonomous RecSys Research*. `arXiv:2612.30146` (`src:2612-30146`).
