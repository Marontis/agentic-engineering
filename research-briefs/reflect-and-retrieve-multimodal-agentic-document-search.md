<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Reflect and Retrieve: Staged Multimodal Page-Description Indexing, Visual Sufficiency Reflection & Query-Decomposition Trade-Offs

> **Source**: *Reflect and Retrieve: Multimodal Agentic Retrieval with Reflection and Query Agents for Document Search* — Tryambak Gangopadhyay, Md Sirajus Salekin, Yiyue Qian, Nkechinyere Agu, Shinan Zhang, & Rinne Han (arXiv:2612.27276) (`src:2612-27276v1`)  
> **Category**: `cs.IR` / `cs.AI` (EMNLP 2026 DocInsights Workshop; Amazon Web Services)  
> **Triage**: **Research Brief** (three-stage empirical ablation across `3,145` queries on `MMDocIR` and `ViDoRe V3` quantifying page-representation indexing gains, VLM visual page-sufficiency reflection, uncalibrated multi-query cosine fusion pitfalls, and upfront query-decomposition regressions)

---

## Why Not a Skill?

Evaluated under `skill-design-methodology`:
- **Specificity**: `2.5/3` (`7/10`) — concrete `3`-stage retrieval ablation (`Image-Only` vs. `5`-section `<= 1,600`-token `Desc.-Only` vs. `Image+Desc.` `1,024-d` `Amazon Nova Multimodal Embeddings` over `OpenSearch Serverless` `HNSW`, followed by a `<= 2`-call VLM `Visual Reflection` loop and a `<= 2`-sub-query `Query Agent`) across `MMDocIR` (`1,658` questions, `313` docs) and `ViDoRe V3` English (`1,487` queries, `96` docs, `12,968`–`12,969` pages).
- **Abstractness / Subtask Granularity**: `1.5/3` (`4/10`) — the pipeline is a straightforward AWS `Strands Agents` + `OpenSearch` multimodal RAG architecture whose general agentic subtasks—distinguishing insufficient from conflicting retrieved evidence ([`rag-evidence-triage`](../skills/rag-evidence-triage/SKILL.md)) and inspecting rendered visual document pages ([`visual-evidence-workspace`](../skills/visual-evidence-workspace/SKILL.md))—are already covered as standalone skills, while its raw cosine-concatenation multi-query fusion actually **degrades rank-aware metrics (`NDCG@N`, `MAP`, `MRR`) below single-step baseline** on multi-page corpora (`Table 2`).
- **Utility Score**: `2.5 × 1.5 = 3.75 / 9 < 6` (`7 × 4 = 28 / 100 < 60`). Its lasting engineering value is a **quantitative ordering rule** for multimodal document retrieval in [`skill-system-design.md`](../rules/skill-system-design.md): fix the page representation first (`+16.7` to `+19.7` Recall pts, avoiding naive image+text vector averaging), add visual page-sufficiency reflection second (`+3.4` to `+7.9` pts across all VLMs, paired with rank-calibrated fusion), and gate upfront query decomposition strictly to multi-page synthesis workloads.

---

## Core Concept

Complex enterprise PDFs interleave prose, multi-column tables, charts, diagrams, and spatial callouts. Teams building agentic RAG over visually rich documents frequently jump straight to multi-agent query-decomposition planners while indexing raw page screenshots (`Image-Only`) or naively averaging image and text embeddings (`Image+Desc.`).

Gangopadhyay et al. evaluate a modular **two-agent multimodal retrieval pipeline** (`Amazon Nova Multimodal Embeddings` `1,024-d`, cosine `HNSW`, $k = 10$ per retrieval call, concatenating multi-call hits sorted by raw cosine similarity and deduplicated by page ID) across **two structurally opposite benchmarks**:
- **`MMDocIR`**: `1,658` questions across `313` documents (`10` domains, `65.1` avg pages/doc) dominated by **single-page evidence (`81%` single ground-truth page, mean `1.27` GT pages/query)**.
- **`ViDoRe V3` (English subset)**: `1,487` queries across `96` documents (`12,968` pages in `§4.1` / `12,969` sum in `Table 6`, `5` enterprise domains, `135.1` avg pages/doc) requiring **multi-page synthesis (mean `5.09` GT pages/query, only `25%` single-page)**.

---

## Key Findings

### 1. Stage 1 — Structured VLM Page Descriptions Dominate Indexing, While Vector Averaging Hurts (`§5.1`, `Tables 1, 7–9`)

| `1,024-d` Page Indexing Modality (`k = 10`) | `MMDocIR` `Recall@10` / `NDCG@10` / `MRR@10` | `ViDoRe V3` `Recall@10` / `NDCG@10` / `MRR@10` | Key Takeaway |
|:---|:---:|:---:|:---|
| **`Image-Only`** (direct page screenshot embedding) | `0.461` / `0.342` / `0.317` | `0.369` / `0.321` / `0.417` | Misses fine-grained cell values, axis ticks, and dense text |
| **`Image+Desc.` Mean Vector** (`Claude Sonnet 4.5`) | `0.598` / `0.478` / `0.462` | `0.519` / `0.468` / `0.587` | **Drops `-3.0` (`MMDocIR`) and `-4.7` (`ViDoRe V3`) Recall pts vs. `Desc.-Only`**! |
| **`Desc.-Only` (`Qwen3-VL 235B-A22B`)** | `0.591` / `0.470` / `0.453` | `0.516` / `0.463` / `0.576` | Identical `5`-section prompt (`~500` words, `<= 1,600` output tokens) |
| **`Desc.-Only` (`Claude Sonnet 4.5`)** | **`0.628` / `0.505` / `0.486`** | **`0.566` / `0.511` / `0.624`** | **`+16.7` (`MMDocIR`) and `+19.7` (`ViDoRe V3`) Recall pts over `Image-Only`** (`+3.7` / `+5.0` over `Qwen3-VL`) |

- **Two non-obvious indexing lessons**: (1) Structured `5`-section VLM page transcription (`Document Type & Topic`, `Text Content`, `Tables & Structured Data`, `Visual Elements`, `Layout & References`) delivers **`2.1x–5.8x` larger Recall lift** than any downstream agentic loop; and (2) **unweighted arithmetic averaging of normalized image and text-description embeddings dilutes lexical/numeric specificity**, losing `3.0–4.7` Recall points everywhere (`Tables 8–9`).

### 2. Stage 2 — Visual Page-Sufficiency Reflection Helps Every VLM, But Raw Cosine Concatenation Hurts Multi-Page Ranking (`§5.2`, `Tables 2, 13–15`)

Holding a lightweight `Claude Haiku 4.5` orchestrator fixed and varying the VLM backing the `visual_reflection` tool (which inspects rendered page PNGs of retrieved top-$k$ pages, returns `ADEQUATE` vs. `NOT ADEQUATE` + specific missing information, and triggers up to `2` targeted follow-up retrievals):

| Reflection VLM (`Desc.-Only` Index, `k = 10`/call) | `MMDocIR` `Recall@N` / `NDCG@N` (`Fused N`, `US$/q`, `Lat.`) | `ViDoRe V3` `Recall@N` / `NDCG@N` / `MRR@N` (`Fused N`, `US$/q`, `Lat.`) | Cost–Quality & Rank-Fusion Diagnostic |
|:---|:---:|:---:|:---|
| **Single-Step Baseline (`No Agents`)** | `0.628` / `0.505` (`N = 10.00`, `~0`, `<1 s`) | `0.566` / **`0.511`** / **`0.624`** (`N = 10.00`) | Top-rank precision benchmark (`MAP = 0.399`) |
| **`Claude Haiku 4.5`** | `0.650` / `0.513` (`12.30`, `\$0.048`, `24.1 s`) | `0.601` / `0.495` / `0.588` (`16.90`, `\$0.036`, `22.0 s`) | Lowest cost/latency; still beats single-step Recall on both suites |
| **`Qwen3-VL 235B`** | `0.653` / `0.515` (`13.68`, **`\$0.044`**, `27.7 s`) | **`0.632`** / `0.499` / `0.579` (`18.12`, **`\$0.039`**, `34.1 s`) | Captures **`85%` of `Opus 4.8`'s `ViDoRe V3` Recall gain at half the cost (`\$0.039` vs. `\$0.080`)** |
| **`Claude Sonnet 4.6`** | **`0.663` / `0.521`** (`13.25`, `\$0.076`, `30.3 s`) | `0.608` / `0.490` / `0.568` (`18.18`, `\$0.055`, `36.0 s`) | Best `MMDocIR` (`+3.4` pts text / `+3.5` 3-dp; beats single-step `k = 13` `0.648` at matched `N`) |
| **`Claude Opus 4.8`** | `0.659` / `0.518` (`13.38`, `\$0.093`, `33.5 s`) | **`0.644`** / `0.503` / `0.596` (`18.73`, `\$0.080`, `37.7 s`) | **`+7.9` pts (`+0.078` 3-dp) `ViDoRe V3` Recall**; persists at `k = 30` (`0.7075 -> 0.7756`, `+6.81` pts, `Table 15`) |

- **Critical Rank-Aware Fusion Pitfall (`Table 2`)**: On multi-page `ViDoRe V3`, although **all `4` Reflection VLMs lift `Recall@N` (`0.566 -> 0.601–0.644`)**, sorting unioned results across different follow-up sub-queries by **raw uncalibrated cosine similarity degrades `NDCG@N` (`0.511 -> 0.490–0.503`), `MAP@N` (`0.399 -> 0.361–0.379`), and `MRR@N` (`0.624 -> 0.568–0.596`) below single-step retrieval** because narrower follow-up queries produce higher raw cosine scores on secondary pages than the broad original query did on primary pages! Multi-call agentic retrieval must use rank-calibrated fusion (`Reciprocal Rank Fusion` or cross-query reranking) whenever downstream readers truncate top ranks.

### 3. Stage 3 — Upfront Query Decomposition Degrades Single-Page Search and Rarely Beats Reflection (`§5.3`, `Tables 3–4, 10–12`)

- **Standalone `Query Agent` (`<= 2` sub-queries before seeing any pages, `Table 4`)**:
  - On single-page-dominant **`MMDocIR` (`81%` 1-page GT)**, **`0 / 5` models improved over `0.628`**, and Recall fell monotonically with decomposition frequency: conservative `Qwen3-Next 80B` (`0.06%` decomposed) and `Qwen3-VL 235B` (`0.12%`) preserved `0.628`, whereas `Claude Opus 4.8` (`9.83%` decomposed $\to$ `0.620`), `Haiku 4.5` (`3.38%` $\to$ `0.610`), and aggressive `Sonnet 4.6` (`22.62%` decomposed $\to$ **`0.610`, `-1.8` pts**) split cohesive single-page lookups into diluted sub-queries.
  - On multi-page **`ViDoRe V3` (`mean 5.09` GT pages)**, **only `Claude Opus 4.8` (`41.36%` decomposed $\to$ `0.585`, `+1.9`–`2.0` pts)** beat `0.566`; `Sonnet 4.6` (`54.40%` decomposed $\to$ `0.562`) over-decomposed and `Haiku 4.5` (`14.93%` $\to$ `0.547`) degraded Recall by `-1.9` pts.
- **Full `Query + Reflection` Pipeline (`Table 3`)**: Combining upfront decomposition with visual reflection **hurt `MMDocIR` relative to `Reflection`-alone (`0.663 -> 0.653`, `Fused N = 14.43`)** and added just **`+0.7` Recall points on `ViDoRe V3` (`0.644 -> 0.651`, `Fused N = 20.51`)**—confirming that **post-retrieval visual gap reflection should precede (and usually replace) blind pre-retrieval query splitting**.

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `100%` of LaTeXML `html.txt` (`1,701` lines) against the `18`-page compiled `pdf.txt` (`1,089` lines) identified three discrepancies:
1. **All `4` Appendix Prompt Boxes Missing from LaTeXML `html.txt`**: LaTeXML silently dropped the `tcolorbox` prompt environments in `Appendices A.2` and `A.5` (`html.txt` lines `1205–1215`, `1340–1370`), whereas `pdf.txt` (`pp. 11–12, 14–16`) preserves the exact verbatim `5`-section VLM description prompt (`<= 1,600` tokens, `~500`-word target), `Query Agent` prompt (`<= 2` sub-queries), `Reflection Agent` orchestrator prompt (`<= 2` reflections, `<= 2` follow-ups), and `Visual Reflection` tool prompt (`ADEQUATE` / `NOT ADEQUATE`).
2. **`ViDoRe V3` Total Page Count (`12,968` vs. `12,969`)**: `§4.1` (`p. 5`) reports `12,968` pages across `96` documents, whereas summing the `5` per-domain page counts in `Appendix Table 6` (`3,730 + 2,521 + 2,403 + 2,216 + 2,099`) equals **`12,969`**.
3. **Author Header Mangling & `3`-Decimal Delta Rounding**: LaTeXML `html.txt` collapsed authors `4–6` (`Nkechinyere Agu, Shinan Zhang, Rinne Han`) into an `Affiliation:` metadata string (intact on `PDF p. 1`); prose deltas (`+0.034`, `+0.079`, `3.8`, `+0.020`) reflect unrounded differences behind the `3`-decimal table values (`0.628 -> 0.663`, `0.566 -> 0.644`, `0.591 -> 0.628`, `0.566 -> 0.585`).

---

## Relevance to Praxis

- **Staged Agentic RAG Rule (`skill-system-design.md`)**: Codifies a disciplined `3`-step engineering hierarchy for multimodal document search: (1) index structured `5`-section VLM page descriptions without naive image+text vector averaging, (2) add a bounded (`<= 2`-round) VLM visual page-sufficiency reflection tool with rank-calibrated (`RRF`/reranker) multi-query fusion rather than raw cosine sorting, and (3) skip upfront query-decomposition agents unless the corpus is verified multi-page-dominant and routed to a calibrated frontier decomposer.

---

## Cross-References

- **Rules**:
  - [`skill-system-design.md`](../rules/skill-system-design.md) — `"DO: Distinguish insufficient from conflicting evidence — they need different responses"` and `"DO: Couple sparse topic-basin attractor indexing with dense chunk retrieval via detached KL feedback and softplus fusion"`
  - [`multi-agent-coordination.md`](../rules/multi-agent-coordination.md) — compute-matched single-agent vs. multi-agent sub-query orchestration ([`controlled-single-vs-multi-agent-compute-matched-comparison.md`](controlled-single-vs-multi-agent-compute-matched-comparison.md))
- **Spec Templates**:
  - [`skill-library.spec.md`](../specs/skill-library.spec.md) — Structured multimodal page indexing and rank-calibrated multi-call retrieval fusion
  - [`adk-agentic-workflow.spec.md`](../specs/adk-agentic-workflow.spec.md) — Post-retrieval visual sufficiency reflection tool vs. pre-retrieval query-planner gating
- **Related Skills**:
  - [`rag-evidence-triage`](../skills/rag-evidence-triage/SKILL.md) — Classifying retrieved evidence sufficiency before generation (`arXiv:2608.27661`)
  - [`visual-evidence-workspace`](../skills/visual-evidence-workspace/SKILL.md) — Inspecting native rendered visual pages during agentic reasoning (`VLM-in-Sandbox`, `arXiv:2609.24362`)
  - [`sparse-dense-attractor-memory-retrieval`](../skills/sparse-dense-attractor-memory-retrieval/SKILL.md) — Calibrated multi-signal retrieval fusion (`Nomi-Mem`, `arXiv:2612.06375`)
- **Research Briefs**:
  - [`controlled-single-vs-multi-agent-compute-matched-comparison.md`](controlled-single-vs-multi-agent-compute-matched-comparison.md) — Why adding extra sub-agents without stronger evidence grounding degrades or matches simpler loops (`arXiv:2612.28759`)

## Sources

- Gangopadhyay, T., Salekin, M. S., Qian, Y., Agu, N., Zhang, S., & Han, R. (2026). *Reflect and Retrieve: Multimodal Agentic Retrieval with Reflection and Query Agents for Document Search*. EMNLP 2026 DocInsights Workshop, `arXiv:2612.27276` (`src:2612-27276v1`).
