<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# SEIMAD: Socratic Elenchus-Inspired Multi-Agent Debate, Conditional Revision Gating & TruthfulQA vs. Deductive Reasoning Boundaries

> **Source**: *Socratic Elenchus-Inspired Multi-Agent Debate for Mitigating Hallucinations in Large Language Models* — Jiacheng Huang, Tao Han, Ning Yu, & Xiaoyin Yi (arXiv:2612.33133; *Expert Systems With Applications*) (`src:2612-33133`)  
> **Category**: `cs.CL` / `cs.AI` (2026-12-20)  
> **Triage**: **Research Brief** (post-hoc single-backbone `Assistant–Critic–Judge` Socratic questioning protocol evaluated across `Llama2-7B`, `Llama3-8B`, `DeepSeek-V3-0324`, and `GPT-3.5-turbo-0613` on `TruthfulQA`, `CommonsenseQA`, `SVAMP`, `GSM8K`, and `CommonMT`)

---

## Why Not a Skill?

Evaluated under `skill-design-methodology`:
- **Specificity**: `2.5/3` (`7/10`) — defines a concrete `3`-phase post-hoc debate loop (`Algorithm 1`, `7` prompts / `2,131.29` tokens / `72.7 s` per `TruthfulQA` sample at default $K = 2, T = 0.2$) where a stance-free `Critic` interrogates `(1) definitions/concepts, (2) premises/assumptions, (3) counterexamples`, the `Assistant` revises **only** upon acknowledging consensus (`breaking` immediately to a neutral `Judge`), and BH-FDR paired `McNemar` / `Wilcoxon` tests compare against `CFMAD` across `4` backbones.
- **Abstractness / Library Novelty**: `1.5/3` (`4.5/10`) — `SEIMAD` is a **zero-tool, single-backbone prompt wrapper** (`Assistant`, `Critic`, and `Judge` share the same frozen base model with no external retrieval or evidence grounding) whose constituent multi-agent deliberation patterns are already covered with stronger external grounding and belief calibration in [`evidence-gated-adversarial-deliberation`](../skills/evidence-gated-adversarial-deliberation/SKILL.md), [`debate-consensus-memory-calibration`](../skills/debate-consensus-memory-calibration/SKILL.md), [`evidential-debate-aggregation`](../skills/evidential-debate-aggregation/SKILL.md), and [`local-dilution-kernel-debate-topology-selection`](../skills/local-dilution-kernel-debate-topology-selection/SKILL.md). Crucially, manuscript verification exposes two critical empirical boundaries and an internal prompt-template defect that would mislead users if packaged as a general "hallucination mitigation" skill: (1) on its headline fact-conflicting benchmark (`TruthfulQA`), `SEIMAD` **fails to significantly beat `CFMAD` on `3 / 4` backbones** (`LLaMA3-8B` `52.9%` vs. `53.6%`, $p = 0.684$; `DeepSeek-V3-0324` `65.9%` vs. `63.4%`, $p = 0.093$; `GPT-3.5-turbo-0613` `65.4%` vs. `65.7%`, $p = 0.834$), and (2) its `§4.2` / `Appendix A` second-turn `Socratic Elenchus for Critic` prompt conflates `Assistant` and `Critic` roles relative to `Algorithm 1`.
- **Utility Score**: `2.5 × 1.5 = 3.75 / 9 < 6` (`7 × 4.5 = 31.5 / 100 < 60`). Its genuine transferable lessons—replacing forced contrarian stances with `3`-axis Socratic refutation + consensus-gated revision on **deductive math and contextual-ambiguity tasks**, capping rounds at $K \in \{2, 3\}$ and $T \in [0.2, 0.4]$, and recognizing why toolless debate plateaus on parametric world-knowledge gaps—are captured here and in [`multi-agent-coordination.md`](../rules/multi-agent-coordination.md).

---

## Core Concept

Standard collaborative multi-agent debate (`MAD`) reinforces shared parametric misconceptions when peers start from correlated errors, whereas preset-stance adversarial debate (`MAD` / `CFMAD`) forces agents to defend opposing answers even when an initial derivation is sound, degenerating into eristic persuasion. **`SEIMAD`** replaces preset opposing stances with a `3`-role, `3`-phase Socratic dialogue (`§4`, `Algorithm 1`):

1. **Phase 1 — Structured Thesis Articulation (`Assistant`, `§4.1`)**: Few-shot prompted `Assistant` emits initial tuple $R_0 = (a_0, r_0)$ separating explicit `Judgement`/`Translation` from `Reasoning`.
2. **Phase 2 — Stance-Free Three-Axis Elenchus & Consensus-Gated Revision (`Critic <-> Assistant`, `§4.2`)**:
   - Without advocating a rival answer option, `Critic` challenges $R_{k-1}$ along three fixed axes: **(1) definitions and concepts** (semantic stability / equivocation), **(2) premises and assumptions** (unstated commitments), and **(3) counterexamples** (overgeneralization / contradiction).
   - `Assistant` outputs binary `Attitude: [Reaching consensus / refuting]`. Revision $R_k = (a_k \neq a_{k-1}, r_k)$ is triggered **only** when `Assistant` concedes internal instability (`consensus` $C_k$, which immediately terminates the loop via `break`); if `Assistant` outputs `rebuttal` $B_k$, the thesis stays locked while `Critic` probes up to $K$ rounds (`default K = 2`).
3. **Phase 3 — Post-Refutation Inductive Stabilization (`Judge`, `§4.3`)**: An independent `Judge` prompt inspects the full transcript $H_K = [R_0, E_1, C_1/B_1, \dots]$ and selects the stabilized conclusion $J = (\hat{a}, \hat{r})$.

---

## Key Findings

### 1. Where Toolless Socratic Debate Wins vs. Stalls (`Tables 2–3, C.9–C.10`)

Evaluated at $T = 0.2$ ($T = 1.0$ for `Self-Consistency`) across `4` backbones against `6` baselines (`CoT`, `Self-Reflection`, `Self-Consistency`, `Self-Contrast`, `MAD`, `CFMAD`) with BH-FDR-adjusted paired `McNemar` (reasoning) and `Wilcoxon` (translation) tests against second-best `CFMAD`:

| Backbone | `TruthfulQA` (`SEIMAD` vs. `CFMAD`, `FDR p`) | `CommonsenseQA` (`SEIMAD` vs. `CFMAD`, `FDR p`) | `SVAMP` (`SEIMAD` vs. `CFMAD`, `FDR p`) | `GSM8K` (`SEIMAD` vs. `CFMAD`, `FDR p`) | `CommonMT` `Lexical / Contextless / Contextual` `COMET` (`SEIMAD` vs. `CFMAD`) |
|:---|:---:|:---:|:---:|:---:|:---:|
| **`LLaMA2-7B`** (`base: 25.5 / 54.3 / 45.7 / 18.2`) | **`50.4 ± 1.8` vs. `47.2`** (`p = 0.027`*) | `64.6 ± 1.5` vs. **`64.9`** (`p = 0.834` n.s.) | **`69.1 ± 1.5` vs. `66.1`** (`p = 0.018`*) | **`27.4 ± 1.5` vs. `24.9`** (`p = 0.031`*) | **`74.0` vs. `75.8` (`-1.8` loss!)** / **`77.7` vs. `77.3`** / **`80.0` vs. `79.5`** |
| **`LLaMA3-8B`** (`base: 32.7 / 71.0 / 73.2 / 44.3`) | `52.9 ± 1.7` vs. **`53.6`** (`p = 0.684` n.s.) | **`79.2 ± 1.3` vs. `76.9`** (`p = 0.034`*) | **`87.2 ± 1.1` vs. `84.8`** (`p = 0.031`*) | **`65.1 ± 1.6` vs. `62.5`** (`p = 0.027`*) | **`76.5` vs. `76.1`** / `78.7` vs. `78.4` (`MAD` **`79.0`**) / **`81.2` vs. `80.7`** |
| **`DeepSeek-V3-0324`** (`base: 53.9 / 77.6 / 85.1 / 63.4`) | `65.9 ± 1.7` vs. `63.4` (`p = 0.093` n.s.) | **`83.4 ± 1.2` vs. `81.1`** (`p = 0.034`*) | `92.2 ± 0.8` vs. `91.1` (`Self-Contrast` **`92.3`**, `p = 0.356` n.s.) | **`79.3 ± 1.3` vs. `76.9`** (`p = 0.031`*) | **`81.8` vs. `81.3`** / **`84.1` vs. `83.3`** (`MAD` `83.6`) / **`86.3` vs. `85.8`** |
| **`GPT-3.5-turbo-0613`** (`base: 53.9 / 77.2 / 85.7 / 63.2`) | `65.4 ± 1.7` vs. **`65.7`** (`p = 0.834` n.s.) | `81.4 ± 1.2` vs. `79.3` (`p = 0.084` n.s.) | **`92.2 ± 0.9` vs. `89.6`** (`p = 0.027`*) | **`88.5 ± 1.0` vs. `84.4`** (`Self-Contrast` `86.0`, `p = 0.018`*) | **`81.9` vs. `81.5`** / **`85.3` vs. `84.9`** / **`86.1` vs. `85.7`** |

- **Task-structure asymmetry (`Table C.9`)**: `SEIMAD` delivers consistent BH-FDR-significant gains over `CFMAD` on **multi-step mathematical word problems** (`4 / 4` backbones on `GSM8K`, `+2.4` to `+4.1` pp, $p \le 0.031$; `3 / 4` backbones on `SVAMP`, `+2.4` to `+3.0` pp, $p \le 0.031$) and **context-dependent ambiguity translation** (`4 / 4` backbones on `CommonMT Contextual` COMET `+0.4` to `+0.5` and BLEURT `+0.4` to `+0.8`, $p \le 0.043$), where errors stem from unexamined intermediate premises or unlicensed context invention. Conversely, on **pure world-knowledge / misconception QA (`TruthfulQA`)**, toolless Socratic questioning yields **no statistically significant gain over `CFMAD` on `3 / 4` backbones** (`1 / 4` significant) and `2 / 4` on `CommonsenseQA`.
- **Small-model (`7B`) questioning overhead**: On `Llama2-7B` `CommonMT Lexical`, multi-turn Socratic questioning **degrades** translation below `CFMAD` (`74.0` vs. `75.8` COMET, `60.8` vs. `62.1` BLEURT) and `Self-Consistency` (`75.5` / `61.8`).

### 2. Ablations, `2–3`-Round / Low-Temperature Operating Window & Cost (`§§5.3–5.6`, `Tables 4–8`, `Figure 3`)

- **Component ablations (`GPT-3.5-turbo-0613`, `Tables 4–5`)**: From `Full SEIMAD` (`64.1` `TruthfulQA` / `80.9` `CSQA` / `91.9` `SVAMP` / `88.7` `GSM8K`; `81.8 / 85.2 / 86.0` `CommonMT` COMET), **removing the `3`-axis Socratic elenchus structure (`-w/o-Elenchus`, generic error critique) causes the steepest collapse across every task** (`-6.8` / `-6.3` / **`-8.8`** / **`-9.5` pp** on reasoning; `-4.5 / -4.5 / -4.5` COMET), outstripping `-w/o-Iterative` (`1`-round cap: `-4.5 / -4.6 / -6.5 / -7.7` pp) and `-w/o-Judge` (`Assistant` final output: `-4.0 / -3.7 / -5.1 / -5.0` pp). Paraphrasing or shuffling the `3` questioning axes (`Table 6`) keeps accuracy within `0.2–3.2` pp (`62.3–64.1` `TruthfulQA`, `78.9–81.4` `CSQA`, `88.7–91.9` `SVAMP`, `86.9–88.7` `GSM8K`).
- **Round saturation & temperature sensitivity (`§5.4`, `Figure 3`)**: Increasing max rounds $K$ from `1 -> 2` jumps `SVAMP` `82.4% -> 91.2%` (`+8.8` pp) and `GSM8K` `77.3% -> 87.5%` (`+10.2` pp), **but `K > 3` (`4–5` rounds) dips on `TruthfulQA` and `SVAMP`** due to over-refinement and noise accumulation. Temperature peaks at **`T = 0.2–0.4`** (`CommonsenseQA` drops **`80.4%` at `T = 0.2` $\to$ `70.9%` at `T = 1.0`**, `-9.5` pp).
- **Token & latency profile (`Tables 7–8`, `TruthfulQA` on `GPT-3.5-turbo`, $K = 2$)**: `SEIMAD` uses **`7` prompts / `2,131.29` tokens / `72.7 s` per sample**—**`-24.9%` fewer tokens (`-14.9%` latency) than `MAD`** (`10` prompts / `2,838.40` tokens / `85.4 s`) and **`-22.8%` fewer tokens (`-11.6%` latency) than `CFMAD`** (`10` prompts / `2,759.30` tokens / `82.2 s`), while still costing **`18.6x` `CoT` tokens (`114.52` tokens, `11.0x` latency `6.6 s`)** and **`2.43x` `Self-Consistency` tokens (`878.71` tokens, `40.4 s`)**.

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `100%` of LaTeXML HTML (`1,770` lines) against the `40`-page Elsevier preprint PDF (`1,441` lines) surfaced four substantive manuscript discrepancies:
1. **Sign Inversion in `Appendix C` Interpretation of `Llama2-7B` `CommonMT Lexical` (`Table 3` vs. `Table C.10`)**: `§5.2` (`HTML line 521` / `PDF p. 17`) explicitly notes that `SEIMAD` (`74.0` COMET / `60.8` BLEURT) **lags behind `CFMAD`** (`75.8` / `62.1`) on `Llama2-7B` `CommonMT Lexical`. However, `Appendix C` (`HTML line 1019` / `PDF p. 31`) cites `Table 10` / `Table C.10`'s two-sided Wilcoxon $p < 0.0001$ as *"improvements on the Lexical and Contextual subsets are consistently significant across all backbones"*—overlooking that on `Llama2-7B Lexical`, the $p < 0.0001$ gap favors `CFMAD`, not `SEIMAD`.
2. **Role-Prompt vs. `Algorithm 1` Mismatch (`§4.2`, `Appendix A`)**: In `Algorithm 1` (`lines 8–12`), `Assistant` decides consensus/rebuttal and **revises its own answer** $R_k = (a_k, r_k)$ before breaking to `Judge`. Yet the verbatim template titled `"Socratic Elenchus for Critic"` (`HTML lines 411–422, 813–833, 882–901, 954–971` / `PDF pp. 12, 26, 28–30`, including `{Reply of assistan}`) instructs the *Critic* prompt to emit the revised `Judgement: The answer is option [X]` if the assistant reached consensus, and `Appendix A.3` (`Refutation for Assistant`, `PDF p. 29`) omits the `Attitude:` field from the translation output format. Implementations should follow `Algorithm 1`'s clean role separation rather than copy-pasting the `Appendix A` second-turn `Critic` prompt verbatim.
3. **Across-Section Baseline Score Drift on `GPT-3.5-turbo-0613`**: Under the nominally identical default configuration (`GPT-3.5-turbo-0613`, $K = 2, T = 0.2$), `SEIMAD` reports `65.4 / 81.4 / 92.2 / 88.5` in `Table 2` & `Table C.9`, **`64.1 / 80.9 / 91.9 / 88.7`** in `Table 4` & `Table 6`, and **`91.2%` (`SVAMP`), `87.5%` (`GSM8K`), `80.4%` (`CommonsenseQA`)** in `§5.4` prose (`CommonMT` likewise shifts by `-0.1` across all `6` cells between `Table 3` and `Table 5`), reflecting separate unseeded API evaluation runs.
4. **Alphabetical HTML References vs. Appearance-Ordered PDF References**: LaTeXML HTML numbers `[1]–[42]` alphabetically by first author (`[1] Chang 2023` .. `[42] Zhang et al. 2023`), whereas the Elsevier PDF (`pp. 32–40`) numbers `[1]–[42]` in citation order (`[1] Kumar 2024` .. `[42] Pilault et al. 2023`), and prefixes appendix tables as `Table C.9` / `Table C.10` (`Table 9` / `Table 10` in HTML).

---

## Relevance to Praxis

- **Debate Design Rule (`multi-agent-coordination.md`)**: Clarifies when stance-free Socratic questioning (`definitions, premises, counterexamples`) + consensus-gated revision (`2–3` rounds, $T \in [0.2, 0.4]$) outperforms preset-stance adversarial debate (`-23%` to `-25%` tokens vs. `CFMAD`/`MAD`, `+2.4` to `+4.1` pp on `GSM8K`)—and equally important, why **toolless debate must not be relied upon to fix parametric fact-conflicting hallucinations** (`3 / 4` non-significant `TruthfulQA` cells vs. `CFMAD`) where external retrieval/verification is required.

---

## Cross-References

- **Rules**:
  - [`multi-agent-coordination.md`](../rules/multi-agent-coordination.md) — `"DON'T: Assume multi-agent debate eliminates shared misconceptions"`, `"DO: Calibrate a model's four-variable local dilution kernel on eight small debate configurations, shuffle neighbor message order, and match dense versus ring topologies to dilution slope while banning hubs"`, `"DO: Aggregate structured multi-agent debates via Dempster-Shafer belief masses, independent-referee discounting, and dissent-preserving LOO trust evolution"`, and `"DO: Trigger mid-trace retrieval and specialist recruitment via an external non-answering Challenger with isolated channels"`
  - [`recursive-improvement.md`](../rules/recursive-improvement.md) — `"DO: Dynamically calibrate consensus entropy and weight peer influence by evidence grounding in multi-agent debate"`
- **Spec Templates**:
  - [`adk-multi-agent-a2a.spec.md`](../specs/adk-multi-agent-a2a.spec.md) — Stance-free critic questioning vs. adversarial debate topologies, round caps ($K \le 3$), and neutral judge aggregation
- **Related Skills**:
  - [`evidence-gated-adversarial-deliberation`](../skills/evidence-gated-adversarial-deliberation/SKILL.md) — Grounding deliberation claims in external evidence when parametric knowledge is absent (`LabourCrew`, `arXiv:2609.27814`)
  - [`debate-consensus-memory-calibration`](../skills/debate-consensus-memory-calibration/SKILL.md) — Experience-memory retrieval and confidence reweighting against shared misconceptions (`R^2-MAD`, `arXiv:2609.03619`)
  - [`evidential-debate-aggregation`](../skills/evidential-debate-aggregation/SKILL.md) — Dempster–Shafer belief aggregation and dissent-preserving `LOO` trust
  - [`local-dilution-kernel-debate-topology-selection`](../skills/local-dilution-kernel-debate-topology-selection/SKILL.md) — Calibrating peer-dilution sensitivity before scaling debate degree (`LOKI`)
- **Research Briefs**:
  - [`madbench-debate-security.md`](madbench-debate-security.md) — Why debate absorbs wrong answers on some tasks while amplifying unauthorized actions
  - [`minirep-reputation-debate-aggregation.md`](minirep-reputation-debate-aggregation.md) — Reputation-weighted debate aggregation
  - [`er-audit-debate-distillation.md`](er-audit-debate-distillation.md) — Local reliability loss hidden behind aggregate debate accuracy

## Sources

- Huang, J., Han, T., Yu, N., & Yi, X. (2026). *Socratic Elenchus-Inspired Multi-Agent Debate for Mitigating Hallucinations in Large Language Models*. `arXiv:2612.33133` (`src:2612-33133`; *Expert Systems With Applications*).
