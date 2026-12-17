# RSI-ICD: Recursive Self-Improvement of Multi-Agent Workflows for Clinical Coding

> **Source**: [arXiv:2612.21618](https://arxiv.org/abs/2612.21618) — Aonan Su\*, Zhonghui Xie\*, Lizhang Yu\*, Lifen Chen\*, Liping Ding, Shixing Liang, Yuanpeng Wu, Shuning Liu, Chong Xue, and Wenjian Liu (City University of Macau, Zhejiang Provincial People's Hospital, Hangzhou Trizen Medical Technology, and Shaoxing Second Hospital, 2026)
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

---

## Core Thesis & Motivation

Automated clinical coding (`ICD-9` and `ICD-10` diagnosis and procedure assignment from long hospital discharge summaries) stresses multi-agent LLM workflows simultaneously on context efficiency and multi-path extraction: discharge notes couple narrative clinical diagnoses with distinct operative/procedural events across thousands of candidate ontology codes. Fixed monolithic workflows (`W0`: `Extract -> BM25 Retrieve -> Rerank -> Assign`) drown small/mid-sized open-weight executors (`qwen3.8-27b`) in bloated retrieval payloads and conflate diagnosis and procedure extraction criteria.

Su et al. (`arXiv:2612.21618`) study **`RSI-ICD`**, an outer recursive workflow-evolution loop where stronger `Codex`-backed meta-agents (`Teacher`, `Execution Verifier`, and optional `Answer-Review Adjudicator`) rewrite an executable Python multi-agent clinical-coding workflow across batch blocks (`30` train + `10` validation records/round over `210` `MIMIC-IV` evolution records, evaluated on `40` validation and `200` held-out test records per coding system, plus `150` surgical transfer records and an in-house Chinese hospital cohort). While `RSI-ICD` achieves substantial end-to-end gains over the unoptimized seed `W0`—lifting mean `(Diagnosis + Procedure) / 2` micro-F1 by **`+6.53` pp on `ICD-9` (`30.31% -> 36.84%`)** and **`+9.90` pp on `ICD-10` (`19.05% -> 28.94%`, doubling Procedure F1 `10.25% -> 21.32%`)** while cutting executor tokens per record by **`-55.2%` (`68,356 -> 30,634`) and `-48.1%` (`78,916 -> 40,968`)**—the paper's **post-hoc diagnostic controls (`§§4.4, 4.6, 4.7`, `Tables 5–12`)** are what make it exceptionally valuable for agent engineering:

1. **`RSI-ICD` ties prompt-only `GEPA` on accuracy while winning `-65%` to `-68%` on executor tokens—and an apparent `+11.42` pp "structural code-edit vs. prompt-only" lead shrinks to `+1.55` pp (`95%` CI `[-0.55, +3.76]`, non-significant) once JSON format-recovery and survivor-subset selection bugs are controlled (`Tables 2, 3, 10, 12`)**: Scoring validation candidates only on shared non-crashing records ($D_v^{\cap}$) allowed prompt-only runs with **`78 / 200` JSON list-vs-object schema crashes (`75` format mismatches; `77 / 100` crashes in `Table 12` yielding `7.54%` vs. `27.04%` F1)** to win validation selection! Equalizing full-cohort zero-imputed validation plus a shared deterministic JSON format-recovery adapter raised prompt-only `ICD-10` F1 from **`17.52% -> 27.42%`** vs. `RSI-ICD`'s **`28.97%` (`+1.55` pp, non-significant)**, while preserving `RSI-ICD`'s **`-48.8%` token reduction (`41,737` vs. `81,561`)**.
2. **Token savings (`-48.3%`) come almost entirely from stripping redundant `BM25` candidate metadata, whereas F1 gains (`+8.07` pp) come from splitting diagnosis vs. procedure paths—and two evolved retry/repair loops were deadweight (`Tables 6, 10`)**: Removing nested `local_source` provenance dictionaries from `BM25` candidate lists (`12.77 -> 6.33 MB`, `-50.4%`) cut `W0` executor tokens by **`-48.3%` (`81,968 -> 42,376`, matching `RSI-ICD`'s `41,911`)** while lifting F1 by only **`+1.42` pp (`18.48% -> 19.90%`)**. Conversely, `RSI-ICD`'s remaining **`+8.07` pp** lift over `Compact W0` (`27.96%` vs. `19.90%`) came from **decoupling diagnosis and procedure extraction/coding paths** (`20 / 24` audited trace divergences originated in extraction [`13`] or evidence handling [`7`]), whereas ablating two meta-agent-added sub-loops—`evidence repair` (triggered on `16/200` cases) and `procedure retrieval retry` (triggered on `35/200` cases)—actually **improved F1 slightly (`28.97% -> 29.28%` and `29.52%`, `-4.5%` tokens)**!
3. **Hidden meta-agent token overhead shifts break-even `3.3x–3.8x` (`764 / 837` $\to$ `2,537 / 3,175` records, `Table 5`)**: Counting only `qwen3.8-27b` executor evolution tokens (`28.80M` `ICD-9`, `31.74M` `ICD-10`) yields break-even at `764` and `837` inference records, **omitting `66.88M` (`ICD-9`) and `88.72M` (`ICD-10`) frontier `Codex` meta-agent tokens** (`95.68M` and `120.46M` total evolution tokens, or **`2,537` and `3,175` records** in raw token parity—more when weighting frontier `Codex` pricing above `27B` open-weight inference).

---

## Why Not a Skill?

Per [`skill-design-methodology`](../skills/skill-design-methodology/SKILL.md), `arXiv:2612.21618` should be recorded as a **Research Brief** plus a **Rule contribution** in [`recursive-improvement.md`](../rules/recursive-improvement.md), **not** a standalone `SKILL.md`:

1. **Ungated inner lineage updates conflict with the KB's monotonic acceptance-gate standard**: In `Algorithm 1` (`§2.4`), `RSI-ICD` unconditionally sets the next round's parent workflow to the latest revision (`W <- W'`) **even when validation F1 regresses** (for example, `ICD-10` Round 2 regressed sharply before Round 3 recovered, `Figure 3`), relying on post-hoc archive selection over $D_v$. Packaging ungated lineage continuation as a reusable skill would contradict `"DO: Pass every self-modification through one acceptance gate"` in [`recursive-improvement.md`](../rules/recursive-improvement.md), whereas gated multi-agent workflow/harness optimization is already covered by [`cross-level-multi-agent-harness-optimization`](../skills/cross-level-multi-agent-harness-optimization/SKILL.md) (`MASH`), [`trace-diagnosed-gated-harness-building`](../skills/trace-diagnosed-gated-harness-building/SKILL.md) (`RB`), [`dual-role-model-harness-coevolution`](../skills/dual-role-model-harness-coevolution/SKILL.md) (`MedicalRSI`), and [`swo-structured-workflow-optimization-self-improving-agents`](swo-structured-workflow-optimization-self-improving-agents.md) (`SWO`).
2. **Its own ablations refute most of its bespoke meta-mechanisms**: Cross-round `5+5` experience memory showed small, mostly non-significant gains (`1/3` `ICD-10` seed CIs excluding `0`; mixed `-3.95, +11.44, -6.78` pp on in-house Chinese records yielding `72.80%` vs. `72.56%` `No exp.`); the LLM `Answer-Review Adjudicator` produced **null gains across `0% / 10% / 30%` synthetic label-noise levels** (`-3.56, +0.38, -1.54` pp, all `95%` CIs crossing `0`); evolved `evidence repair` and `retrieval retry` branches failed leave-one-edit-out pruning; and cross-department transfer regressed `cardiology` (`68.49% -> 64.83%`).

---

## Experimental Architecture & Quantitative Findings

### 1. Primary `MIMIC-IV` Results vs. `W0`, `GEPA`, and `SkillOpt` (`Tables 2–3`, `N = 200` test records/system)

Executor: frozen `qwen3.8-27b` over local `BM25` ICD index (`210` evolution records = `7` rounds $\times$ [`30` train + `10` val], `40`-record model-selection validation set, `200`-record test set, paired bootstrap `95%` CIs). Metric: `Mean F1 = (Diagnosis Micro-F1 + Procedure Micro-F1) / 2`.

| Coding System | Method | Diagnosis Micro-F1 | Procedure Micro-F1 | Mean F1 (`95%` Paired $\Delta$ CI) | Mean Executor Tokens / Record |
|:---|:---|:---:|:---:|:---:|:---:|
| **`ICD-9`** | Seed `W0` | `35.12%` | `25.50%` | `30.31%` (baseline) | `68,356` |
| **`ICD-9`** | `SkillOpt` | `38.63%` | `28.20%` | `33.42%` | `66,184` |
| **`ICD-9`** | `GEPA` (prompt evolution) | **`42.20%`** | `31.81%` | **`37.01%`** (`RSI - GEPA`: `-0.16 [-2.31, +2.06]`) | `94,302` |
| **`ICD-9`** | **`RSI-ICD` (workflow code + prompt)** | `41.55%` | **`32.14%`** | **`36.84%`** (`+6.53 [+3.88, +9.17]` vs. `W0`) | **`30,634` (`-55.2%` vs. `W0`, `-67.5%` vs. `GEPA`)** |
| **`ICD-10`** | Seed `W0` | `27.85%` | `10.25%` | `19.05%` (baseline) | `78,916` |
| **`ICD-10`** | `SkillOpt` | `30.08%` | `14.18%` | `22.13%` | `77,405` |
| **`ICD-10`** | `GEPA` (prompt evolution) | `34.91%` | `18.59%` | `26.75%` (`RSI - GEPA`: `+2.19 [-0.38, +4.86]`) | `117,841` |
| **`ICD-10`** | **`RSI-ICD` (workflow code + prompt)** | **`36.57%`** | **`21.32%`** | **`28.94%`** (`+9.90 [+7.22, +12.74]` vs. `W0`) | **`40,968` (`-48.1%` vs. `W0`, `-65.2%` vs. `GEPA`)** |

- **Early plateau & multi-seed replication (`§4.2–4.3`, `Table 4`)**: Extending evolution from `110` (`3` rounds) to `210` records (`7` rounds) **did not change `RSI-ICD`'s selected workflow on `ICD-10` (Round `3` stayed selected)** while `GEPA` improved by `+5.05` pp with the extra records. Across `3` independent `110`-record `ICD-10` runs, `RSI-ICD` beat `W0` by **`+8.55`, `+9.59`, and `+7.81` pp**, while differing from `GEPA` by **`-0.23`, `+5.90`, and `-0.60` pp** (tying in `2 / 3` runs).

### 2. Three Critical Diagnostic Deconfounding Controls (`§§4.4, 4.6, 4.7`, `Tables 6, 7, 10, 12`)

1. **Candidate-list metadata compaction vs. separated diagnosis/procedure routing (`Table 6`, `Table 7`)**:
   - Inspecting the `RSI-ICD` diff showed the meta-agent stripped verbose `local_source` metadata dictionaries from `BM25` candidate lists before LLM reranking (`12.77 MB -> 6.33 MB`, `-50.4%`).
   - Applying **only** that deterministic payload compaction to `W0` (**`Compact W0` / `De-duplicated W0`**) slashed tokens/record by **`-48.3%` (`81,968 -> 42,376`, matching `RSI-ICD`'s `41,911`)** while raising `ICD-10` Mean F1 by just **`+1.42` pp (`18.48% -> 19.90%`)**.
   - `RSI-ICD` still beat `Compact W0` by **`+8.07` pp (`27.96%` vs. `19.90%`, `95%` CI `[+5.62, +10.58]`)** at identical token cost because it split monolithic clinical extraction into dedicated **Diagnosis** and **Procedure** extraction/retrieval/assignment tracks (`20/24` audited sample divergences traced to extraction [`13`] and evidence handling [`7`]).
2. **Survivor-subset validation ($D_v^{\cap}$) + JSON format-mismatch confound (`Table 10`, `Table 12`)**:
   - In a Naive Prompt-Only ablation under shared-success validation $D_v^{\cap}$ (scoring only validation cases where all candidates returned valid JSON), the selected Round-2 prompt crashed on **`78 / 200` (`39.0%`) test records (`75` due to returning a JSON `list` instead of a JSON `object`)**, yielding **`17.52%` all-`200` F1** vs. `RSI-ICD`'s `28.94%` (`+11.42` pp apparent structural advantage; `+4.90` pp on the `122` shared-success survivors).
   - **Fix 1 — Full-cohort zero-imputed validation**: Scoring crashes as `0` across all validation records switched prompt-only selection from Round `2` to Round `1` (`2/200` crashes), jumping prompt-only F1 to **`25.91%`** (shrinking the gap to `3.03` pp). In the `0%`-noise study (`Table 12`, `100`-record test), `18/30` common-success validation picked a Round-1 workflow with **`77 / 100` list-vs-object crashes (`7.54%` F1)**, whereas full `30 / 30` zero-imputed validation picked Round `3` (`0` crashes, **`27.04%` F1, `+19.50` pp**)!
   - **Fix 2 — Shared deterministic JSON format-recovery adapter**: Wrapping both prompt-only and structural workflows in the same deterministic `list <-> object` JSON parser eliminated interface crashes and lifted prompt-only F1 to **`27.42%` vs. `28.97%` `RSI-ICD` (`+1.55` pp, `95%` CI `[-0.55, +3.76]`, statistically indistinguishable)**, while `RSI-ICD` retained **`-48.8%` token savings (`41,737` vs. `81,561`)**.
3. **Leave-one-component-out pruning of evolved workflow branches (`Table 10B`)**:
   - Removing the evolved **`evidence repair`** step (invoked on `16 / 200` test records) nudged `ICD-10` F1 **`28.97% -> 29.28%` (`+0.31` pp)**; removing **`procedure retrieval retry`** (invoked on `35 / 200` records) nudged F1 **`28.97% -> 29.52%` (`+0.55` pp)** while saving **`-4.5%` tokens**—proving code-evolving meta-agents accumulate ornamental retry branches unless pruned via leave-one-edit-out (`LOEO`) validation.

### 3. Transfer, Memory, Label-Noise Review & Token Amortization (`Tables 5, 8, 9, 11, 12`)

- **Cross-department surgical transfer (`Table 8`, `N = 150`: `50` orthopedics, `50` urology, `50` cardiology)**: Workflow transfer lifted aggregate `150`-record F1 **`58.46% -> 62.89%` (`+4.43` pp)** via gains in `orthopedics` and `urology`, **but regressed `cardiology` (`68.49% -> 64.83%`, `-3.66` pp)**—confirming aggregate transfer gains can mask department-level regressions (cf. `"DON'T: Accept modifications based on aggregate metrics alone"` in [`recursive-improvement.md`](../rules/recursive-improvement.md)).
- **In-house Chinese hospital records & `5+5` experience memory (`Tables 9, 11`)**: Across `3` runs on `ICD-10`, `5+5` cross-round experience memory yielded `+2.55`, `+2.57`, and `+1.57` pp (`1 / 3` CIs excluding `0`); across `3` runs on the in-house Chinese dataset (`Table 9`, `Table 11A`), memory yielded `-3.95`, `+11.44`, and `-6.78` pp (`72.80%` with memory vs. `72.56%` without memory).
- **LLM Answer-Review Adjudicator under `0% / 10% / 30%` synthetic label noise (`Table 12`)**: Adding LLM adjudication to override noisy reference labels during evolution produced **`-3.56`, `+0.38`, and `-1.54` pp** differences across `0%`, `10%`, and `30%` label-corruption regimes (all `95%` CIs spanning `0`).
- **Executor-only vs. total evolution token break-even (`Table 5`)**:
  - **`ICD-9`**: `28.80M` executor evolution tokens + **`66.88M` `Codex` meta-agent tokens** = **`95.68M` total tokens**; saving `37,722` executor tokens/record (`68,356 - 30,634`) requires `764` records to amortize executor tokens alone, but **`2,537` records** to amortize raw total tokens.
  - **`ICD-10`**: `31.74M` executor evolution tokens + **`88.72M` `Codex` meta-agent tokens** = **`120.46M` total tokens**; saving `37,948` executor tokens/record (`78,916 - 40,968`) requires `837` records for executor tokens alone, but **`3,175` records** for raw total tokens.

---

## Manuscript Verification & Methodological Caveats

Cross-checking `100%` of the LaTeXML HTML against the `19`-page typeset PDF (`arXiv:2612.21618v1`) identified five concrete manuscript discrepancies:

1. **HTML alphabetical vs. PDF citation-order bibliography (`[1]–[16]`)**: LaTeXML HTML (`L1599–2043`) numbers references `[1]–[16]` **alphabetically by first author** (`[1] Agrawal et al. / GEPA`, `[16] Yang et al. / SkillOpt`), whereas the typeset PDF (`Pages 18–19`) numbers `[1]–[16]` **in order of citation** (`[1] Dong et al.`, `[10] Agrawal et al. / GEPA`, `[12] Yang et al. / SkillOpt`, `[16] Pollard et al. / PhysioNet`). Cite papers by author/system name rather than raw bracket index `[k]`.
2. **`Algorithm 1` line-number offset (`1..13` HTML vs. `1..12` PDF)**: LaTeXML HTML numbers the `Require:` header as line `1:`, shifting all body steps by `+1` (`1..13`) relative to the PDF (`Require:` unnumbered, body lines `1..12`, where unconditional parent update `W <- W'` is line `9` in PDF / line `10` in HTML).
3. **`Table 11B` post-retry caption (`+1.57` pp) vs. `§4.6` prose (`+1.61` pp)**: `Table 11B` notes that after the prespecified crash-recovery retry on `ICD-10` Run 3, `No experience` rose from `25.25%` to `25.29%` (`26.86 - 25.29 = +1.57` pp), whereas `§4.6` prose (`HTML L1403`, `PDF Page 13`) still quotes the pre-retry difference `+1.61` pp (`26.86 - 25.25`).
4. **Terminology drift (`Compact W0` vs. `De-duplicated W0`)**: `Tables 6` and `7A` label the metadata-stripped baseline `"De-duplicated W0"`, while `Table 7B` and `§§3.3, 4.4` call the exact same run `"Compact W0"` / `"Compact"`.
5. **Unrounded `2`-decimal difference reporting**: `Table 3` prints `ICD-9` `RSI-ICD - GEPA = -0.16` (from unrounded `36.845 - 37.010 = -0.165` vs. rounded `36.84 - 37.01 = -0.17`), and `Table 6` prints `RSI-ICD - Compact W0 = +8.07` (`27.965 - 19.895 = +8.070` vs. rounded `27.96 - 19.90 = +8.06`).

---

## Practical Engineering Takeaways

1. **Never select evolved prompts or workflows on shared-success survivor subsets ($D_v^{\cap}$), and always share deterministic JSON format-recovery adapters across baselines**: Survivor-subset scoring masks `39%–77%` schema crash rates (`7.54%` vs. `27.04%` test F1!) and inflates structural code-evolution claims by `~10` pp over prompt-only baselines (`+11.42` pp $\to$ `+1.55` pp once crashes are zero-imputed and deterministic `list <-> object` coercion is shared).
2. **Compact retrieval tool payloads before running LLM workflow search, and prune evolved branches via `LOEO` ablation**: Strip non-semantic provenance/debug metadata from retrieval candidates (`-48.3%` tokens at zero search cost), test multi-intent path separation (`Diagnosis` vs. `Procedure`) explicitly, and run leave-one-edit-out (`LOEO`) ablations before shipping evolved retry/repair loops (`evidence repair` and `retrieval retry` both slightly hurt F1 and wasted `4.5%` tokens).
3. **Include frontier meta-agent tokens ($O_{\mathrm{exec}} + O_{\mathrm{meta}}$) and price-weighted dollar costs when computing RSI break-even**: Omitting outer-loop `Codex` optimizer tokens understates raw token break-even by `3.3x–3.8x` (`764 -> 2,537` and `837 -> 3,175` records).
