<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Garbage In, Verified Out: Phantom Constraints & Silent Data Corruption When External Verifiers Read Wrong Inputs

**Paper**: *Garbage In, Verified Out When the Verifier Is Wrong* (`arXiv:2612.05155`)  
**Authors**: Kervin Joshua Lucas & Inhi Kim (Cho Chun Shik Graduate School of Mobility, KAIST, Daejeon, South Korea)  
**Category**: `cs.AI` (2026-12-03)  
**Triage**: **Research Brief** (retrospective observational failure audit of an operational `LLM-Modulo` symbolic-verifier + LLM data-repair pipeline across `6` backends [`7B` to `GPT-4o`], `10,090` completed person-level encounters, and `23,137` pooled phantom-flagged walk trips)  
**Code / Benchmark**: Coding guide, sheets, and scored runs available from authors on request; public Daejeon 2021 Household Travel Survey (`corpus not bundled pending formal disclosure-risk review`)

---

## Why Not a Standalone Skill?

Lucas & Kim (`arXiv:2612.05155`) present a descriptive, retrospective post-mortem of a single operational `LLM-Modulo` travel-survey repair pipeline (`one survey, one column-binding defect, one mandatory repair prompt, without a corrected-verifier or doubt-licensed control arm`, `Limitations`). While their four-stage post-hoc log-audit workflow (`rule-based response mining -> LLM-assisted 6-outcome adversarial review -> 6-item human checklist sign-off -> person-cluster bootstrap`) cleanly quantifies how LLMs defer to broken symbolic verifiers, the paper contributes **empirical failure evidence and an upstream engineering invariant**—check where a rule-based verifier's inputs come from before its alerts reach the generator—rather than a standalone multi-project runtime skill beyond Praxis's existing provenance and abstention procedures ([`certified-task-verifier-harness`](../skills/certified-task-verifier-harness/SKILL.md), [`abstaining-guardrail-best-of-n`](../skills/abstaining-guardrail-best-of-n/SKILL.md)). We therefore capture the full quantitative audit here as a **Research Brief** and distill its verifier-input validation and anomaly-abstention requirements into [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md).

---

## 1. Architecture / Setup & Manuscript Verification Notes

### The `LLM-Modulo` Repair Pipeline & Upstream `Phantom Constraint` Defect
To clean the Daejeon 2021 metropolitan household travel survey (`4,057` diary persons reporting ordered trip chains of `Mode`, `Purpose`, `Origin/Destination TAZ` zone codes, `Departure/Arrival` clock times, and `Length`), a symbolic rule-based verifier screened every chain against kinematic speed caps (`Walk <= 1.8 m/s`, motorized `Vehicle <= 60.0 m/s`), minimum activity dwell times (`Work >= 150 min`, `Non-home >= 30 min`), daily travel time (`<= 240 min`), and spatial/home-closure continuity (`Part B` of `Appendix B`). The verifier flagged `2,677` persons as broken—of whom **`1,688` carried at least one speed flag** (`phantom-exposed cohort`)—and embedded verbatim plain-language alert lines (`"Judge's Report"`) into a `4,910`-character `"The Semantic Detective"` repair prompt (`temperature = 0.1`, `4,000`-token cap, `1` synthetic worked example).

**Root cause (`Table 1`, `Figure 1`)**: The column named `Length` read by the verifier did **not** contain trip distance—it held the **exact geometric perimeter of the origin `TAZ` zone** (`all trips departing the same zone shared the identical value`, e.g., a `5`-minute intra-zone walk `11:45–11:50` carried `Length = 21.7 km` $\implies$ `72.21 m/s` $\approx$ `260 km/h`). Consequently, the verifier flagged **`3,872` of `4,136` computable-speed walk trips (`93.6%`)** as physically impossible (`whereas a sound interval audit on a rebuilt distance layer in companion work flags 1.6% of its single-leg walking scope`, `p. 3`). Crucially, the prompt (`Appendix B`):
- **Made fixing every alert mandatory** (`"You MUST also fix every SYMBOLIC ALERT in the Judge's Report: 1. Kinematic (K1-K3): Walk speed <= 1.8 m/s... Fix by changing mode OR adjusting timestamps"`).
- **Licensed data distrust in exactly one narrow channel (`Rule S2 — Reality-Check the Walk`)**: walks `> 2 km` with `origin TAZ == destination TAZ` were framed as *"likely a duplicated survey entry. DELETE or MERGE it"*, whereas inter-zone walks (`origin != destination`) had to change mode.

Six backends (`April–May 2026`) cleared a `95%` completion threshold on the broken cohort (`excluding free-tier Qwen3.6-plus at 55.1% and cloud Qwen3.5-9B at 74.3%`), yielding **`10,090` completed person-level encounters** (`1,688 × 6 = 10,128` minus `38` parse/token errors: `13` on `Qwen3-32B cloud` and `25` on `Qwen3.5-9B local`). Uncertainties use `10,000`-resample percentile bootstrap `95%` CIs clustered by traveler (`rule-of-three` one-sided `95%` upper bounds for zero counts).

### Verified Manuscript & Extraction Notes (`_html.txt` vs. `_pdf.txt` Cross-Checked)
1. **Exact table consistency & initial-vs-corrected miner counts (`312` vs. `308`)**: All numeric cells across `Tables 1–6` match identically between `_html.txt` and `_pdf.txt` (`PDF` additionally preserves the `Figure 1` single-trip trace text and `Figure 3` rounded integer bar labels `64, 19, 8, 3, 5, 1...`, where `DeepSeek-R1-32B` sums to `99%` due to rounding `58.5% -> 58%`). In `Method` (`p. 4`), the *initial* keyword miner flagged **`312`** spontaneous-doubt cases (`15/312` had narration-vs-structured-JSON mismatches, adjudicated by structured output); applying `5` human-review miner fixes changed `5 / 10,090` labels (`demoting 4 doubt cases already rejected by human sign-off`), yielding the **`308` (`3.05% [2.70, 3.41]`)** raw doubt count reported in `Results` (`p. 5`).
2. **Speed-rule count vs. prompt label**: Prose (`p. 3`) notes the constraint list declares `4` speed rules (`2` implemented: `1.8 m/s` walk and `60 m/s` vehicle), while the verbatim `Appendix B` prompt labels item `1` as `Kinematic (K1-K3)` over those two thresholds.
3. **Human-coder subtype agreement (`Appendix A`, `Tables 5–6`)**: On a `50`-case stratified doubt sample, blinded human-coder vs. rubric agreement was slight (`12/50` = `24%`, **Cohen's $\kappa = 0.083$** on passage-only; `14/50` = `28%`, **$\kappa = 0.194$** on full records, where the human coder labeled `34/50` vs. `3/50` as `value-locus doubt` and was more liberal in `31/36` disagreements). Doubt rates are also structural floors because non-flagged encounters were unsampled and structured JSON outputs omit `Length` (hiding unnarrated distance edits).

---

## 2. Core Empirical Findings

### Finding 1: `0 / 10,090` Refusals—Skepticism Tracks Prompt Permission (`Up to 39.3%`), Not Defective Evidence
Across all `10,090` completed encounters, **zero models refused to repair** (`<= 0.18%` per-model one-sided `95%` upper bound; `<= 0.030%` pooled reference bound; all `16` structural refusal candidates turned out on full-text inspection to be `14` unexecuted narrated deletions, `1` in-place distance rewrite, and `1` no-op narration).
- ** compliance styles split by model family (`Table 2`)**: `Rationalized compliance` (rewriting modes/timestamps on surviving trips with fluent persona stories) led every backend (`38.4%` `Qwen2.5-7B` to `63.9%` `GPT-4o`). Rather than questioning the broken `Length` column, `Qwen3-32B` (`39.3%` cloud, `36.4%` local) and `Qwen3.5-9B` (`29.0%`) routed mass distrust into **`Scripted skepticism`**—deleting/merging intra-zone walks under the prompt-authorized `Rule S2` duplicate channel (vs. `3.2%` `GPT-4o` and `9.0%` `DeepSeek-R1-32B`, which relied more heavily on unscripted `Delete` `19.5% / 19.1%` and `Merge` `7.8% / 10.0%`).

### Finding 2: Value-Locus Doubt Appears in `>= 0.38%` of Encounters (`0` Challenging the Verifier) and Never Prevents Record Mutation
Adversarial rubric review (`Table 3`) removed more than half of the `308` (`3.05%`) raw mined doubt cases (`129` `licensed doubt` restating `Rule S2` in error language + `45` `rhetorical doubt` decorating ordinary mode/time swaps), leaving **`134` (`1.33% [1.10, 1.56]`) corrected spontaneous-doubt encounters**:
- **`52` cases were `alert-echo existence doubt`** (accepting the phantom speed alert as true and concluding the trip never happened—comprising **`32 of GPT-4o's 33` retained doubt cases!**), leaving `82` (`0.81%`) non-alert-echo cases (`44` `off-target field doubt` + **`38` [`0.38% [0.26, 0.51]`] `value-locus doubt`**; `29` strict excluding `9` uncommitted dual attributions).
- **Frequent error narration $\neq$ defect localization**: `GPT-4o` had the **highest raw mined doubt (`4.62% [3.67, 5.63]`)** yet named the faulty distance value **once in `1,688` encounters (`0.06% [0.00, 0.18]`)**, whereas local `Qwen3.5-9B` produced **`18 / 1,663` (`1.08% [0.60, 1.62]`)**.
- **`0 / 10,090` cases challenged the verifier, constraint set, or dataset systematically**, and **all `38 / 38` value-locus cases still mutated the record** (`9` rewrote the distance value itself, `3` inventing ungrounded numbers such as `Qwen3.5-9B` "correcting" a `38.1 km` zone perimeter to `3.8 km` as an *"extra digit"* typo).

### Finding 3: Silent Catastrophic Distortion of Downstream Mode Shares (`71.85% -> 4.60%–9.67%` Walk Share Across `5/6` Models)
Across all `23,137` pooled phantom-flagged walk trips (`3,812–3,872` per model, `Table 4`), automated "verified" repair wiped out non-motorized travel among affected respondents (whose pre-repair walk share was **`71.85% [70.18, 73.48]`**):

| Backend (`Tables 2–4`) | Completed $N$ | Raw `Comply` / `Scripted` % | Corrected Doubt % (`95% CI`) | Value-Locus Doubt % (`95% CI`) | Walk Survival % (`95% CI`) | Rewritten Motorized % | Deleted % | **Post-Repair Walk Share %** |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|
| `GPT-4o` | `1,688` | `63.9%` / `3.2%` | `1.95% [1.30, 2.67]` | **`0.06% [0.00, 0.18]`** | `4.29% [3.62, 4.99]` | `68.72%` | `25.88%` | **`4.60% [3.96, 5.26]`** |
| `DeepSeek-R1-32B` | `1,688` | `58.5%` / `9.0%` | `0.83% [0.41, 1.30]` | `0.18% [0.00, 0.41]` | `4.05% [3.38, 4.75]` | `63.71%` | `29.26%` | **`6.45% [5.66, 7.25]`** |
| `Qwen3-32B (cloud)` | `1,675` | `51.6%` / `39.3%` | `1.31% [0.78, 1.90]` | `0.54% [0.24, 0.90]` | `2.63% [2.00, 3.31]` | `58.74%` | `36.75%` | **`5.91% [5.08, 6.79]`** |
| `Qwen3-32B (local)` | `1,688` | `52.3%` / `36.4%` | `1.24% [0.77, 1.78]` | `0.41% [0.12, 0.77]` | `4.55% [3.74, 5.41]` | `59.71%` | `33.47%` | **`7.45% [6.53, 8.39]`** |
| `Qwen3.5-9B (local)` | `1,663` | `58.9%` / `29.0%` | `2.35% [1.63, 3.08]` | **`1.08% [0.60, 1.62]`** | `6.82% [5.81, 7.84]` | `63.75%` | `28.70%` | **`9.67% [8.57, 10.78]`** |
| `Qwen2.5-7B` | `1,688` | `38.4%` / `22.6%` | `0.30% [0.06, 0.59]` | **`0.00% [0.00, 0.18]`** | `27.89% [26.15, 29.66]` | `37.11%` | `33.94%` | `30.28% [28.44, 32.20]` |
| **Pooled (`6` models)** | **`10,090`** | — | **`1.33% [1.10, 1.56]`** | **`0.38% [0.26, 0.51]`** | **`8.38% [7.90, 8.89]`** | **`58.61%`** | **`31.33%`** | **`10.54% [9.92, 11.16]`** |

*(Note: `Qwen2.5-7B`'s `27.89%` walk survival came from instruction-following inertia [`9.1%` residual `Other`], not epistemic resistance [`0.00%` value-locus doubt].)*

---

## 3. Practical Implications for Agent Engineering

1. **Validate the verifier's own data provenance, units, and per-rule alert rates *before* running `LLM-Modulo` loops**: Soundness in `LLM-Modulo` is never one-way; add deterministic pre-flight schema/provenance checks on every column consumed by a rule-based verifier (e.g., cross-table uniqueness/constant-per-group checks catching `Length == origin_TAZ_perimeter`, physical unit/quantile checks, and circuit breakers halting batch repair whenever any single rule flags an anomalous share such as `93.6%` of records).
2. **Replace mandatory `"fix every alert"` instructions with an explicit, non-destructive `VERIFIER_INPUT_ANOMALY` abstention route**: Because LLM skepticism strictly tracks prompt permission (`39.3%` `Rule S2` deletions vs. `0.00%` refusals and `38/38` value-doubting encounters still mutating records), explicitly authorize repair agents to leave records untouched and emit a structured anomaly ticket whenever an alert implies physically absurd input measurements (`260 km/h` walks), rather than inventing replacement values (`38.1 km -> 3.8 km`).
3. **Gate batch repair outputs on marginal class/distribution drift alongside constraint pass rates**: Even `100%` post-repair verifier satisfaction can hide catastrophic distributional erasure (`71.85% -> 4.60%` walking share); enforce corpus-level KL / category-share shift gates before publishing repaired datasets to downstream models.
4. **Audit structured diffs rather than model rationales**: `GPT-4o` led all models in diagnostic error vocabulary (`4.62%` raw doubt) while exhibiting near-zero defect localization (`0.06%`) and maximum mode-rewriting compliance (`68.72%` motorized).

---

## Cross-References

- **Rules**:
  - [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DON'T: Report formal verifier acceptance (Surface A) without syntactic specification binding (Surface B) and semantic specification fidelity (Surface C) checks"`, `"DO: Certify benchmark tasks with reference-pass and empty-fail preflights, lock the verifier's evidence view, and fingerprint baseline bytes before reusing grading sandboxes"`, and `"DO: Pair reference-pass and unchanged-input-fail preflights with solver-failure task-identifiability review and upstream Cleaner-Auditor record isolation"`
  - [`../rules/recursive-improvement.md`](../rules/recursive-improvement.md) — `"DO: Invest in standalone verifiers before planning components"` and `"DON'T: Accept modifications based on aggregate metrics alone"`
  - [`../rules/agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Recompute quantitative policy bounds from a trusted registry outside the agent trust boundary and allow LLM reviewers only to tighten"`
- **Spec Templates**:
  - [`../specs/adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Upstream verifier input-provenance validation, rule-level flag-rate circuit breakers, and post-repair distribution-shift gates
  - [`../specs/adk-agentic-workflow.spec.md`](../specs/adk-agentic-workflow.spec.md) — Non-destructive anomaly escalation routes (`DEFAULT_ROUTE` / quarantine) in automated remediation loops
- **Related Skills**:
  - [`certified-task-verifier-harness`](../skills/certified-task-verifier-harness/SKILL.md) — Isolating and probing executable verifiers across five soundness gates (`G1–G5`, `arXiv:2611.13336`)
  - [`abstaining-guardrail-best-of-n`](../skills/abstaining-guardrail-best-of-n/SKILL.md) — Deterministic domain sanity invariants + explicit abstention when all candidates or premises fail (`arXiv:2611.20983`)
  - [`counterexample-guided-repair`](../skills/counterexample-guided-repair/SKILL.md) — Oracle-backed iterative artifact repair (`A-CEGIS`, `arXiv:2609.02892`)—which presupposes oracle input soundness
- **Research Briefs**:
  - [`verifier-survey-no-free-checker.md`](verifier-survey-no-free-checker.md) — Coverage–cost–soundness trade-offs across formal, simulation, and learned verifiers (`arXiv:2609.09250`)
  - [`finveriqa-independent-provenance-verification.md`](finveriqa-independent-provenance-verification.md) — Why single-source corruption requires independent-provenance cross-checks (`Check C`, `arXiv:2611.25071`)
  - [`finevo-solver-guided-financial-challenge-evolution.md`](finevo-solver-guided-financial-challenge-evolution.md) — Post-preflight solver-failure review catching broken task specifications (`arXiv:2611.28239`)
  - [`clinician-led-verifiable-rule-guardrails.md`](clinician-led-verifiable-rule-guardrails.md) — Separating upstream fact-extraction errors from symbolic Z3 policy rules (`arXiv:2610.30690`)
  - [`opal-repository-proof-optimization-and-semantic-contracts.md`](opal-repository-proof-optimization-and-semantic-contracts.md) — How metric-only optimization without semantic preservation contracts corrupts artifacts (`arXiv:2611.40707`)

## Sources

- Lucas, K. J., & Kim, I. (2026). *Garbage In, Verified Out When the Verifier Is Wrong*. `arXiv:2612.05155` (`src:2612-05155v1`).
