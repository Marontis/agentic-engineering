<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Unlabeled Prompt Optimization (UPO): Multi-Agent Trajectory Clustering into Typed Behavioral Insights

**Paper**: *Unlabeled Prompt Optimization Through Multi-Agent Clustering of Execution Trajectories* (`arXiv:2612.06387`)  
**Authors**: Sean Paul Bergeron, Evgeny Livshits, & Konstantin Berlin (Cisco AI Defense)  
**Category**: `cs.AI` (2026-12-03)  
**Triage**: **Research Brief** (4-agent `SKILL.md` + `MCP` SQLite meta-prompting architecture shifting alignment supervision from sample-level labels to `6–11` trajectory-clustered behavioral insights, evaluated across `6` classification, generation, and agentic tool-use benchmarks under a constitution-referenced simulated reviewer)  
**Code / Benchmark**: Four full `SKILL.md` prompts (`orchestrator`, `investigation`, `reader`, `revision`), constitution templates, and simulated reviewer prompts published in `Appendices F–I` (built against the `Agent Skills` and `Agent Plugins 1.0.0` / `MCP` specifications; no separate external repository URL stated)

---

## Why Not a Standalone Skill?

`UPO` (`arXiv:2612.06387`) packages an end-to-end **four-agent meta-prompting workflow** (`Orchestrator`, `Investigation`, `Reader` $\times N$, and `Revision` $\times N$ communicating over an `8`-tool local SQLite `MCP` server) rather than a single subtask-level procedure (`skill-design-methodology`), and sits alongside existing Praxis prompt-optimization skills already organized by data regime in `"DO: Choose the prompt optimizer by data regime, then gate the result"` ([`../rules/recursive-improvement.md`](../rules/recursive-improvement.md)): [`error-structured-prompt-optimization`](../skills/error-structured-prompt-optimization/SKILL.md) (`ESPO`), [`iterative-instruction-refinement`](../skills/iterative-instruction-refinement/SKILL.md) (`NPO`), and [`corpus-scale-prompt-distillation`](../skills/corpus-scale-prompt-distillation/SKILL.md) (`CASD`; see also [`reapo-react-prompt-optimization-sufficiency-and-saturation.md`](reapo-react-prompt-optimization-sufficiency-and-saturation.md) and [`skill-infinity-recursive-meta-skill-optimization.md`](skill-infinity-recursive-meta-skill-optimization.md)). Moreover, two evaluation boundaries prevent adopting `UPO`'s promotion loop unmediated: (1) all reported experiments use a **simulated `Claude Opus 4.8` reviewer** consulting a hidden frontier-authored **task constitution** (with zero live human-annotator trials, and with `CodeXGLUE` and `AEGIS 2.0` splits relabeled by that constitution), and (2) without ground-truth validation gating, **multi-round `UPO` oscillates across rounds (`Table V`)**—dropping mean `GPT-5.6 Luna` validation score from `70.4` (Round 1) to `66.5` (Round 2) and from `71.9` (Round 3) to `67.5` (Round 5), with `OfficeQA` swinging `50.0 -> 33.3 -> 50.0 -> 29.2 -> 25.0` and `IFBench` falling below the `90.4` seed (`88.1` / `89.6`)—falling short of `"DO: Pass every self-modification through one acceptance gate"`. Its durable contributions are its **zero-sample-label data-regime tradeoffs (`6–11` reviewed insights vs. `74–1,171` labeled samples), its direction-committed `4`-type insight contract (`Corrective`, `Preserve`, `Reformat`, `Recalibrate`), and its insight-derived judge calibration protocol**, which we record here and integrate into our self-improvement and human-interaction rules.

---

## 1. Architecture / Setup & Manuscript Verification Notes

`UPO` optimizes a target prompt or `SKILL.md` instruction set for economical executor models (`Claude Haiku 4.5` at medium reasoning / `10,000`-token thinking budget, `temp = 1.0`, `16,384` max tokens; `GPT-5.6 Luna` at medium reasoning, `16,384` max tokens) using `Claude Opus 4.8` (`High`, adaptive thinking, `64,000` max tokens) for all four optimizer agent roles and `Claude Sonnet 4.6` (`Medium`, `3,072`-token thinking budget, `temp = 1.0`, `4,096` max tokens) for the `judge` tool (`Table III`):
- **`8` `MCP` SQLite Tools (`§IV-A`, `Fig. 1`)**: `query` (read-only SQL across all 4 roles), `execute` (runs executor and logs trajectories), `judge` (`Investigation` only; binary rubric pass/fail conditioned on target instructions + `judging_instructions`), `evaluate` (aggregates full-split judge counts), `publish` (`Investigation` publishes up to `11` ordinary insights + `1` output-format insight; `Orchestrator` activates winning draft), `read`, `draft` (exact-string edits), and `delegation`.
- **Context-Budgeted Investigation & `4`-Type Insight Contract (`§III-B`, `§IV-C`, `Appendices A, I-B, I-C`)**: `Investigation` reserves `~500,000` tokens of its `1,000,000`-token window for broad sample/trajectory reading across `TP/TN/FP/FN` and `incorrect_to_correct` / `correct_to_incorrect` judgment-flip cohorts; when `estimated_total_tokens >> 500,000`, it dispatches batches of `<= 3` concurrent `Reader` subagents (`~100,000` sample-reading tokens inside a `200,000`-token window) over disjoint `LIMIT/OFFSET` slices and unions `metadata.source_candidate_ids` via `publish`. Every insight must commit to an actionable direction across four types (`Table II`): **`Corrective`** (prompt-substance defect), **`Preserve`** (working/borderline cluster to protect against judge drift), **`Reformat`** (instruction present in prompt but dropped by executor), and **`Recalibrate`** (opposing outcomes on similar paths requiring boundary sharpening without majority-vote erasure), while abstracting raw safety-sensitive or prompt-injectable literals.
- **Tri-State Review, Judge Calibration & Sequential Spot-Checked Revision (`§III-C`, `§IV-B`, `§IV-D`, `Appendix I-A, I-D`)**: The reviewer marks each insight `Agree`, `Disagree`, or `Dismiss` with an optional `<= 18`-word scope comment (`mean 11` words on `60%` of insights; simulated by `Claude Opus 4.8` with `Reasoning: None` against a hidden constitution + post-run leakage audit). `Orchestrator` compiles `Agree`/`Disagree` history into a `judging_instructions` calibration block for all subsequent calls and spawns parallel `Revision` agents that apply sequential one-edit-at-a-time patches verified via `execute` spot-checks on current and prior-round insight `sample_ids` (treating `ground_truth_count == 0` aggregate judge scores strictly as advisory tie-breakers alongside minimal edit diff).

**Verified Manuscript Notes (`_html.txt` and `_pdf.txt` cross-checked)**:
1. **HTML vs. PDF Broken Table Cross-References (`§VII-A` & `§VII-B`)**: In `_html.txt`, LaTeXML renders broken table references in `§VII-A` (`L301`) as **`"Table C in Appendix C"`** and in `§VII-B` (`L303`) as **`"Table D in Appendix D"`**, whereas `_pdf.txt` (`L734`, `L747`) and the actual table headers in both HTML (`L649`, `L719`) and PDF (`L1097`, `L1113`) correctly number them **`Table V`** and **`Table VI`**.
2. **Three Distinct Review-Unit Reduction Multipliers (`195x` vs. `68x` vs. `73x`)**: Abstract/`§I` cite **`"up to 195× fewer review units"`** (the single-cell maximum on `CodeXGLUE` + `GPT-5.6 Luna`: `1,171 / 6 = 195.17x`; single-cell minimum is `OfficeQA` + `GPT-5.6 Luna`: `74 / 9 = 8.22x`); `§VI` (`L295`) cites **`"about 68 times fewer review units in total"`** (pooled across all `12` runs: `6,810 / 100 = 68.10x`, with `3,405 / 48 = 70.94x` on `Haiku 4.5` and `3,405 / 52 = 65.48x` on `GPT-5.6 Luna`); and `§VIII` (`L309`) cites **`"an average factor of 73"`** (unweighted arithmetic mean of the `12` per-cell ratios: `73.05x`), while mean `UPO` review units per run (`100 / 12 = 8.33`) is rounded to `8` in `§VI` (`L294`).
3. **`Table VI` Token Subtotal Rounding & `OfficeQA` `"$21"` Prose Comparison**: Summing the `6` printed 1-decimal benchmark rows in `Table VI` gives `344.3M` vs. printed `344.2M` (`SkillOpt` executor), `79.2M` vs. printed `79.4M` (`SkillOpt` reasoning), and `115.3M` vs. printed `115.4M` (`UPO` reasoning) from unrounded sub-`0.1M` summation, while all USD totals sum exactly (`$52.6`, `$523.0`, `$332.3`). In `§VII-B` (`L303`), `"UPO's reasoning cost ... exceeding [SkillOpt's] by at most $21 on OfficeQA"` compares reasoning-role spend (`$45.5 - $24.7 = $20.8`, whereas total `OfficeQA` spend is `$47.0` vs. `$28.0`, `+$19.0`).

---

## 2. Core Empirical Findings

### Finding 1: Competitive Round-1 Test Performance Across `6` Benchmarks at `68x–73x` (`8.2x–195.2x`) Fewer Review Units (`Table I`, `Table IV`)

All main `Table I` `UPO` scores use **`Review rounds = 1`** (`Table IV`, cap `11` ordinary insights), compared against `GEPA 0.1.4` (`DSPy 3.3.1`, `auto: heavy`) and `SkillOpt 0.2.0` (`4` epochs, batch `40`, validation-correctness gate), scored over `3` test-split executor passes (`mean ± SD`):

| Executor & Method | `CodeXGLUE` (Pos. F1) | `AEGIS 2.0` (Exact Match) | `SearchQA` (Exact Match) | `IFBench` (Constraint Sat.) | `OfficeQA` (`24`-turn EM) | `SpreadsheetBench` (Pass Rate) | Total Review Units (`6` Suites) | Mean Error Reduction |
|:------------------|:----------------------|:--------------------------|:-------------------------|:----------------------------|:--------------------------|:-------------------------------|:--------------------------------|:---------------------|
| **`Haiku 4.5` · Seed** | `53.9 ± 0.1` | `58.7 ± 0.3` | `78.1 ± 0.4` | `56.2 ± 1.9` | `32.0 ± 2.9` | `39.4 ± 0.2` | `0` | `0.0%` |
| **`Haiku 4.5` · `GEPA`** | `61.6 ± 1.0` | `60.6 ± 0.5` | **`83.4 ± 0.2`** | **`65.4 ± 0.7`** | **`32.2 ± 2.9`** | `66.3 ± 0.2` | `3,405` (`1,171/840/600/600/74/120`) | `18.53%` |
| **`Haiku 4.5` · `SkillOpt`** | `63.8 ± 0.5` | **`63.5 ± 0.3`** | `82.1 ± 0.3` | `60.3 ± 0.5` | `30.2 ± 2.9` | `63.6 ± 2.2` | `3,405` (`1,171/840/600/600/74/120`) | `16.33%` |
| **`Haiku 4.5` · `UPO` (R1)** | **`64.3 ± 0.1`** | `61.5 ± 0.2` | `81.7 ± 0.5` | `63.6 ± 0.6` | `30.6 ± 1.2` | **`66.7 ± 0.2`** | **`48`** (`7 / 9 / 8 / 10 / 8 / 6`) | **`17.61%`** (`95%` `GEPA` / `108%` `SO`) |
| **`GPT-5.6 Luna` · Seed** | **`66.5 ± 0.8`** | `57.8 ± 0.5` | `72.4 ± 0.2` | `64.0 ± 1.9` | `29.8 ± 2.2` | `35.8 ± 0.4` | `0` | `0.0%` |
| **`GPT-5.6 Luna` · `GEPA`** | `56.5 ± 0.7` | `61.2 ± 0.3` | `81.4 ± 0.2` | `64.9 ± 3.7` | `49.8 ± 2.0` | `75.6 ± 2.5` | `3,405` (`1,171/840/600/600/74/120`) | `17.30%` |
| **`GPT-5.6 Luna` · `SkillOpt`** | `64.8 ± 0.7` | **`64.9 ± 0.8`** | **`82.8 ± 0.4`** | `64.7 ± 1.0` | **`50.6 ± 4.0`** | **`76.1 ± 0.4`** | `3,405` (`1,171/840/600/600/74/120`) | **`23.96%`** |
| **`GPT-5.6 Luna` · `UPO` (R1)** | `65.4 ± 0.6` | `59.8 ± 0.6` | `77.1 ± 0.3` | **`67.3 ± 1.9`** | `45.0 ± 2.4` | `71.5 ± 0.9` | **`52`** (`6 / 11 / 6 / 10 / 9 / 10`) | **`17.49%`** (`101%` `GEPA` / `73%` `SO`) |

- **Executor capability ceiling & class-imbalance metric mismatch (`§VI`)**: Executing the ground-truth constitution directly on `CodeXGLUE` with `GPT-5.6 Luna` scored **`63.6` F1** (below the `66.5 ± 0.8` seed), confirming a pretraining capability ceiling; meanwhile, `GEPA` plunged `-10.0` F1 points (`56.5 ± 0.7`) because `GEPA` ranked candidates by arithmetic-mean accuracy across a `67%` non-vulnerable majority class rather than positive-class F1.
- **Criticality of rare edge cases & reviewer corrections (`§VII-C`, `Tables VII–VIII`)**: Insights averaged **`6.3` supporting samples**—a small fraction of training splits—and `Disagree`/`Dismiss` verdicts actively blocked harmful model/judge priors (e.g., rejecting `Investigation`'s proposals to keep JSON dict wrappers on `CodeXGLUE` when the constitution required bare lowercase labels, and rejecting safety-refusal rules that `Investigation` tried to preserve on `IFBench`).

### Finding 2: Round `1` Captures `85%` of Peak Gain, While Unlabeled Multi-Round Search Oscillates Without a Labeled Gate (`Table V`)

Offline scoring of `UPO` Rounds `1..5` on `GPT-5.6 Luna` validation splits (`Table V`, `Appendix C`) reveals both rapid Round-1 convergence and severe multi-round instability when no ground-truth gate blocks regressions:
- **6-benchmark validation mean**: `61.7` (Seed) $\to$ **`70.4` (Round 1, `85.3%` of peak `+10.2` gain)** $\to$ **`66.5` (Round 2, `-3.9` pts)** $\to$ **`71.9` (Round 3 peak)** $\to$ `67.9` (Round 4) $\to$ `67.5` (Round 5).
- **Per-benchmark oscillation**: `OfficeQA` (`n = 24`) swung **`25.0 -> 50.0 -> 33.3 -> 50.0 -> 29.2 -> 25.0`** (erasing `100%` of its `+25.0` gain by Round 5); `CodeXGLUE` (`n = 390`) dipped `54.1 -> 60.5 -> 51.9` (`-8.6` pts in Round 2) before recovering to `67.6–68.1` in Rounds 3–5; and `IFBench` (`n = 300`) peaked at Round 1 (`94.4`) before degrading below the `90.4` seed in Rounds 4–5 (`88.1`, `89.6`).

### Finding 3: Agent Compute Substitutes for Human Annotation Hours—Cheaper Than `SkillOpt` on Large Splits, `6.3x` Pricier Than `GEPA` (`Table VI`)

Across all `6` `GPT-5.6 Luna` runs (`Nov 2026` Bedrock/Azure cached list prices, `Table VI`):
- **Total tokens & USD**: `UPO` consumed **`37.6M` executor + `115.4M` reasoning tokens = `$332.3` (`$8.5` + `$323.8`, `~$0.098` per eliminated label across `3,405` labels)**, saving **`36.5%` vs. `SkillOpt` (`344.2M` + `79.4M` = `$523.0`: `$50.4` + `$472.6`)**—nearly halving spend on large classification splits (`CodeXGLUE` `$116.9` vs. `$231.0`; `AEGIS 2.0` `$59.5` vs. `$124.6`; `SearchQA` `$34.2` vs. `$73.3`) while costing more on small agentic splits (`OfficeQA` `$47.0` vs. `$28.0`; `SpreadsheetBench` `$29.7` vs. `$15.1`)—and costing **`6.32x` more than `GEPA` (`142.4M` + `3.4M` = `$52.6`: `$18.4` + `$34.2`)**, whose reflection module consumes `34x` fewer `Opus 4.8` tokens (`3.4M` vs. `115.4M`) once ground-truth labels already exist.

---

## 3. Practical Implications for Agent Engineering

1. **Use `UPO`-style `1`-round trajectory-insight review specifically when sample labels/verifiers do not exist and SME time is the bottleneck**: When `>= 74–1,000+` labeled examples or programmatic verifiers already exist, `GEPA` (`$52.6`, `6.3x` cheaper API cost) or `SkillOpt` (`+6.5` pp higher mean error reduction on `GPT-5.6 Luna`) remains preferable; when inputs are unlabeled and complex (`6–7 min`/sample human annotation), `1` round of `6–11` reviewed trajectory insights captures `~85%` of peak unlabeled lift at `~$0.10`/eliminated label.
2. **Enforce the `4`-type direction-committed insight contract (`Corrective`, `Preserve`, `Reformat`, `Recalibrate`) and dynamic judge calibration**: Never surface directionless *"outputs vary"* observations, never merge missing-rule defects (`Corrective`) with executor compliance drops (`Reformat`), always audit `Preserve` success clusters so uncalibrated LLM judges do not bake in format/refusal biases, fold mixed-outcome clusters into `Recalibrate` boundary edits rather than majority-vote dropping, and compile `Agree`/`Disagree` ratings into a `judging_instructions` block before re-scoring.
3. **Cap unlabeled insight iteration at `1–2` rounds and curate a small (`20–40`-item) labeled acceptance gate before deployment**: Because advisory LLM-judge scores cannot veto regressions (`OfficeQA` `50.0 -> 25.0`, `IFBench` `94.4 -> 88.1` in `Table V`), treat `UPO` outputs strictly as candidates that must clear `"DO: Pass every self-modification through one acceptance gate"` (and an immutable negative security testbed) before production promotion.

---

## Cross-References

- **Rules**:
  - [`../rules/recursive-improvement.md`](../rules/recursive-improvement.md) — `"DO: Choose the prompt optimizer by data regime, then gate the result"`, `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Stop self-evolution loops on sequential evidence, not a fixed round budget"`, and `"DON'T: Rely on unperturbed rubric evaluators without counterfactual verification"`
  - [`../rules/agent-human-interaction.md`](../rules/agent-human-interaction.md) — `"DO: Reserve human review for judgment, not verification"` and `"DON'T: Present all information at once"`
  - [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Include Score-Only saturation baselines, OOD workflow suites, and multi-run bootstrap confidence intervals when evaluating prompt optimizers"`
- **Spec Templates**:
  - [`../specs/self-improving-agent.spec.md`](../specs/self-improving-agent.spec.md) — Unlabeled insight-driven prompt revision and mandatory held-out acceptance gating
  - [`../specs/adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Insight-calibrated rubric judges and `incorrect_to_correct` / `correct_to_incorrect` flip-cohort checks
- **Related Skills**:
  - [`error-structured-prompt-optimization`](../skills/error-structured-prompt-optimization/SKILL.md) — Labeled-error clustering + `B = 20` bootstrap stability selection (`ESPO`, `arXiv:2609.04197`)
  - [`corpus-scale-prompt-distillation`](../skills/corpus-scale-prompt-distillation/SKILL.md) — Zero-human single-pass offline trajectory distillation (`CASD`, `arXiv:2609.26261`)
  - [`iterative-instruction-refinement`](../skills/iterative-instruction-refinement/SKILL.md) — Single-lineage labeled rollout trace refinement (`NPO`, `arXiv:2608.27266`)
  - [`feedback-poisoning-skill-promotion-guard`](../skills/feedback-poisoning-skill-promotion-guard/SKILL.md) — `SkillOpt` promotion guards against poisoned feedback (`arXiv:2611.09348`)
  - [`self-evolution-stopping-rule`](../skills/self-evolution-stopping-rule/SKILL.md) — Sequential plateau stopping to prevent late-round prompt degradation (`arXiv:2610.04756`)
- **Research Briefs**:
  - [`reapo-react-prompt-optimization-sufficiency-and-saturation.md`](reapo-react-prompt-optimization-sufficiency-and-saturation.md) — Single-lineage `ReAct` `MCP` prompt optimization and `Score-Only` benchmark saturation (`arXiv:2611.36061`)
  - [`skill-infinity-recursive-meta-skill-optimization.md`](skill-infinity-recursive-meta-skill-optimization.md) — Packaging skill optimizers as portable `SKILL.md` artifacts (`arXiv:2610.35434`)
  - [`selfop-security-skill-optimization.md`](selfop-security-skill-optimization.md) — Batch-size and consensus-threshold trade-offs in `SKILL.md` error clustering (`arXiv:2609.22792`)
  - [`rubric-artifact-bias-in-llm-judges.md`](rubric-artifact-bias-in-llm-judges.md) — Why uncalibrated LLM rubric judges drift without explicit human-verified anchors

## Sources

- Bergeron, S. P., Livshits, E., & Berlin, K. (2026). *Unlabeled Prompt Optimization Through Multi-Agent Clustering of Execution Trajectories*. `arXiv:2612.06387` (`src:2612-06387v1`).
