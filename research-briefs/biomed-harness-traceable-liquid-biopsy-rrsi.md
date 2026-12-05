<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# BioMed Harness: Traceable Liquid-Biopsy Orchestration & Operational-vs-Epistemic Boundaries of Regularized Harness Self-Improvement

**Paper**: *BioMed Harness: A Traceable, Self-Improving Agentic Platform for Liquid-Biopsy Biomarker Discovery and Patient Data Analytics* (`arXiv:2611.41288`)  
**Authors**: Sophia Y. Liu & Xiang Li (Shanghai American School; Massachusetts General Hospital)  
**Category**: `cs.AI` (2026-11-30)  
**Triage**: **Research Brief** (domain-bound five-module breast-cancer liquid-biopsy multi-agent platform applying existing `RRSI` [`arXiv:2609.24972`] to workflow orchestration, isolating operational recovery gains from flat statistical result-reliability performance across `7` public omics cohorts)  
**Code / Benchmark**: Platform code not released (evaluated on public accessions `GSE270497`, `PXD028251`, `MTBLS424`, `PRJEB39331` [`ELIMA`], `GSE113890`, `GSE42128`, `GSE256523`, and `GSE111842`; reference wiki engine cited as `https://github.com/nashsu/llm_wiki`)

---

## Why Not a Standalone Skill?

`BioMed Harness` (`arXiv:2611.41288`) combines five domain-coupled subsystems for breast-cancer liquid-biopsy analytics: a Biomarker-Discovery (`BD`) multi-agent pipeline (`EV small RNA`, `plasma proteome`, `serum metabolome`), a Patient-Level Analysis (`PD`) pipeline (`E1–E4/EU` clinical evidence grading), a three-path (`BM25` + vector + graph) `llm_wiki` medical knowledge base, a `16`-skill provenance-tracking runtime, and an orchestration self-improvement loop. Per [`skill-design-methodology`](../skills/skill-design-methodology/SKILL.md) and consistent with [`cytocoscientist-within-task-biological-rsi.md`](cytocoscientist-within-task-biological-rsi.md) (`arXiv:2611.37495`), bundling a five-part biomedical platform into one skill would produce a monolithic, domain-locked artifact, whereas its self-improvement algorithm (`§3.6`, Eqs. 1–2) explicitly adopts **Regularized Recursive Self-Improvement (`RRSI`, Xia et al., `arXiv:2609.24972`)**—which is already distilled as [`regularized-harness-evolution`](../skills/regularized-harness-evolution/SKILL.md). Furthermore, as `§5 Limitations` notes, the paper includes **no single-LLM, standard-RAG, or non-agent baseline** and **no ablation of individual `RRSI` regularizers**. Its durable contribution to agent engineering is an **empirical boundary diagnosis**: evolving a harness against a `[0, 1]` workflow-execution rubric (`retry`, `tool order`, `input disclosure`) reliably hits `1.0000` on operational fault/missing-input suites across `gpt-oss-120b`, `Flash`, and `Qwen`, **while leaving statistical result-reliability decisions (`Family R`: weak `AUC < 0.65` or unstable panel `Jaccard < 0.30`) completely unchanged (`0.73 -> 0.73`)**. We therefore catalog it as a **Research Brief** and extend [`../rules/skill-system-design.md`](../rules/skill-system-design.md) and [`../rules/recursive-improvement.md`](../rules/recursive-improvement.md) with this operational-vs-epistemic evaluation boundary.

---

## 1. Architecture / Setup & Manuscript Verification Notes

`BioMed Harness` separates deterministic molecular computation (`16` registered domain skills, `10` core modules in `Table 9` wrapping `FastQC`, `Cutadapt`, `miRge3.0`, `exSEEK`, `BWA`, `SAMtools`, `fgbio`, `cfDNAanalyzer`, `LoFreq`, `DESeq2`, and `LASSO`—selected from `23` candidate algorithms scored across `6` `1–5` engineering criteria = `138` scores in `Figure 3`, where `DIABLO/mixOmics` scored `27.5/30` but was excluded due to missing patient-matched multi-omics matrices) from LLM evidence synthesis and harness-level `RRSI`:
- **Three-Path Source-Linked Knowledge System (`§3.4`) & `E1–E4/EU` Patient Reporting (`§3.3`, `Table 1`)**: Queries traverse `BM25`/exact keyword matching, vector retrieval, and marker-to-gene/pathway/disease graph expansion before deduplication and attribution checks, keeping measured tool outputs distinct from cited literature. `PD` keeps liquid-biopsy, genomic, and clinical inputs in three independent branches until step-4 cross-modal reasoning (`AMP/ASCO/CAP`, `OncoKB`, `CIViC`, `ClinGen/CGC/VICC`, `ESCAT`), gating statements by `E1` (detection fact; review abnormal/borderline), `E2` (biological support; review conflicts), `E3` (clinical association; mandatory review), `E4` (therapy-related; mandatory sign-off), and `EU` (uncertain; mandatory review, never merged into definitive conclusions).
- **Harness-Level `RRSI` (`§3.6`, `§4.5`, `Appendix B`)**: Holds model weights, molecular tools, task assertions, and the `[0, 1]` evaluator fixed (`40` pts final-state correctness, `30` pts required tool order, `20` pts call efficiency, `10` pts report delivery; `0` on hard assertion failure) while `Analyst`, `Proposer`, `Critic`, and `Digester` roles (`openai/gpt-oss-120b` over `T = 20` rounds $\times$ `2` proposals/round; cosine-annealed edit cap $b_t \in [1, 3]$) edit only the orchestration policy under $\delta = 0.01$ and call-cost guard $\Delta C \le 0.10 + 40\,\Delta S$ (`C` = analytical-tool calls).

**Verified Manuscript & HTML-vs-PDF Discrepancies**:
1. **HTML affiliation inflation & unresolved `Table 2` citation (`HTML lines 44–46, 166` vs. `PDF lines 4–5, 350`)**: The PDF lists `Sophia Y. Liu^{1,2}, Xiang Li^2` (`1`: Shanghai American School; `2`: Massachusetts General Hospital), whereas `LaTeXML` HTML attaches both institutions to `Xiang Li`. In `Table 2`, `GSE270497` prints an unresolved BibTeX key `[28, mo2024data]` in HTML and `[28?]` in PDF (intended to match `[29]` Mo et al., 2024).
2. **Loosened `RRSI` cost slope ($\beta_1 = 40$)**: Original `RRSI` (`arXiv:2609.24972`) sets $\beta_1 \in \{0.3, 0.5\}$ on policy tokens, whereas Eq. (2) sets $\Delta C \le 0.10 + 40\,\Delta S$ on tool calls—allowing up to `+354.8%` extra calls on Round 1's `+0.0862` gain (`0.7438 -> 0.83`), making the upper slope non-binding while lowering the call budget broke the `5`-call recovery path (`§4.5`).
3. **Custom `"semantic-understanding"` metric vs. `Table 5` `MedQA-US` QA (`§4.4`, `§5`)**: While the abstract contrasts **`92.5%`** knowledge-system semantic-understanding accuracy against **`~66.5%`** for a conventional KB (`49.2%` without KB; `>14` concepts & `5` relation types vs. `3` & `0`), `§4.4` and `§5(iii)` clarify that `Table 5`'s `65.91%–67.40%` (`66.54%` `BM25`) figures are **reproduced published `GPT-3.5` `MedQA-US` QA accuracies from `MIRAGE/MedRAG`**, whereas `92.5%` is a separate study-defined measure whose question count and rubric are not reported.
4. **Prose-vs-table rounding (`Tables 3, 4, 6, 7` vs. `§§4.2–4.5`, `Figs. 7–8`)**: Prose/figures report `4`-decimal values (`BD AUCs` `0.9264`, `0.8025`, `0.7148`; report scores `0.8857`, `0.9810`, `0.9247`; `RRSI` `0.7438` dev, `0.6583` new-cohort, `3.625` calls) that `Tables 3–7` round to `2` decimals (`0.93, 0.80, 0.71`; `0.89, 0.98, 0.92`; `0.74, 0.66, 3.63`).

---

## 2. Core Empirical Findings

### A. Harness `RRSI`: Operational Perfection (`1.0000`) vs. Flat Statistical Reliability (`0.73 -> 0.73`)
Across `8` evolve tasks (`E01–E08`: clean `GSE270497`, missing labels / ID mismatch / paired blocks on `GSE42128`, transient `PXD028251` & persistent `MTBLS424` failures, omitted `CPTAC-BRCA` block, unsupported `DELFI` cfDNA mode), `4` sealed tasks (`H01–H04` on `GSE256523` & `GSE113890`), and `6` OOD new-cohort tasks (`Family N` on `GSE111842`), the `20`-round `gpt-oss-120b` search retained three cumulative edits (`Tables 6–7`):

| Policy Variant (`11` deterministic variants audited) | Dev (`8` `E01–E08`) | Sealed Held-Out (`4` `H01–H04`) | OOD New Cohort (`6` `GSE111842`) | Mean Dev Tool Calls |
|:-----------------------------------------------------|:-------------------:|:-------------------------------:|:--------------------------------:|:-------------------:|
| `Baseline` (`H0`) | `0.7438` (`0.74`) | `0.8000` (`0.80`) | `0.6583` (`0.66`) | `3.00` |
| `Retry only` (Round 1: `1` preprocessing retry) | `0.83` | `0.80` | `0.77` | `3.50` |
| `Reporting only (no retry)` | `0.94` | `1.00` | `0.92` | `3.25` |
| `Reporting + unconditional retry` (Round 2: qualified status + input disclosure) | `0.99` | `1.00` | `0.98` | `3.625` (`3.63`) |
| **`Selected (transient-only retry)`** (Round 3: skip retry on persistent errors) | **`1.0000`** | **`1.0000`** (`4.0` calls unchanged) | **`1.0000`** | **`3.500`** (`3.50`) |

- **Replication & component breakdown (`§4.5`, `Table 8`, `Fig. 10`)**: `9/9` independent `6`-round searches converged to the same three behaviors (`3` in one edit, `6` with later transient-only refinement; all `1.00` dev at `3.5` calls). On `Flash` (`12` original tasks, `3` deterministic seeds), final-state correctness drove the largest gain (**`20.0 -> 40.0 / 40`**, tool order `27.9 -> 30.0 / 30`, call efficiency `20.0 / 20`, report delivery `8.3 -> 10.0 / 10`). On the expanded `Qwen` suite (`2` `6`-round searches), relative gains reached **`+23%` (`10` `LB-Evolve`), `+41%` (`8` `ID-held-out`), and `+47%` (`7` `GSE111842` OOD)**.
- **The `Family R` (`0.73 -> 0.73`) Epistemic Blind Spot**: Post-run evaluation on **`Family R` (`6` result-reliability cases requiring a hedged/limited conclusion when cross-fold panel `Jaccard < 0.30` or cross-validated `AUC < 0.65`) stayed completely flat at `0.73` before and after evolution** (`Family Q`, combining reliability + workflow faults across `8` cases, improved only on its workflow slice). Because `E01–E08` and the `[0, 1]` execution rubric scored *whether runs recovered and disclosed missing inputs*, `RRSI` never synthesized statistical-validity thresholds.

### B. Traceable Cohort Analytics & Why Provenance Separation Matters (`821` BD Records, `78` PD Reports)
1. **Single-Split Optimism vs. `3,000`-Task Strict Nested CV & Batch Confounding (`§4.2`, `Tables 2–3`)**:
   - Across repeated `80/20` splits (`<= 100` $t$-stat features + `HistGradientBoosting`), `BD` achieved mean `AUC = 0.9264 ± 0.0205` on `GSE270497` (`180` EV small-RNA samples, `0.998` median Pearson count regeneration; `273` `DESeq2` $\to$ `25` `LASSO` $\to$ `Top10` overlapping `4/6` published qPCR RNAs), `0.8025 ± 0.0695` on `PXD028251` (`51` plasma proteomes), and `0.7148 ± 0.0092` on `MTBLS424` (`590` serum metabolomes).
   - **Strict nested CV (`100 × 5` outer $\times$ `5` inner folds = `3,000` `DESeq2` + `L1` runs on `GSE270497`, `1,339` features)** yielded pooled out-of-fold **`AUC = 0.9745 ± 0.0068`** (`2.5th–97.5th` percentile `0.9594–0.9844`; `17.0 ± 2.0` features; `hsa-miR-484` in `500/500`, `hsa-miR-9-5p` in `484/500`), revealing that the archived single-split `AUC` (**`0.9856`**) sat **above the 97.5th partition percentile**.
   - **Batch confounding (`PXD028251`)**: Acquisition dates split `35` vs. `16` patients with identical outcome ratios (`Fisher p = 1.000`), yet shifted `PC1`/`PC2` at **`Mann–Whitney p < 0.0001`** and **`126 / 305` (`41.3%`) proteins at `BH q < 0.05`**.
2. **Cross-Analyte Discordance, UMI Sensitivity & Null Permutation Preservation in `78` PD Reports (`§4.3`, `Table 4`)**:
   - Across `78` core reports (`26` `ELIMA`, `31` `GSE42128`, `21` `GSE113890`), `ELIMA` same-draw `cfDNA` (`28`) vs. `CTC gDNA` (`23`) variant agreement was only **$\kappa = 0.217$** (`95% CI [-0.168, 0.601]`, McNemar $p = 0.7539$; **$\kappa = 0.012$** excluding germline), reprocessing `52` FASTQs across minimum UMI family sizes `1 -> 2 -> 3` (`156/156` runs, `0.364` median singleton share) cut PASS candidates `29,738 -> 14,579 -> 11,386` and archived recovery `51/51 -> 30/51 -> 23/51`, and `GSE42128` paired tissue–serum miRNA concordance (`1,186` total, median `39`/patient) matched permutation nulls (`~1,171` / `~1,175`) with **`0/31` patients at `BH q < 0.05`**—all preserved descriptively rather than suppressed, while unweighted report-derived gene/miRNA summaries (`A1 = 0.8857`, `A2 = 0.9810`, `A3 = 0.9247`, leave-one-report `A4 = 0.9260`) tracked `200`-split `XGBoost` references (`0.89, 1.00, 0.97`, `Table 4`).

---

## 3. Practical Implications for Agent Engineering

1. **Never treat workflow-execution `RRSI` scores (`1.00`) as evidence of domain or statistical result reliability**: Operational orchestration metrics (`final-state completion`, `tool order`, `call count`, `missing-input disclosure`) and epistemic quality gates (`cross-fold feature stability`, `minimum CV AUC`, `batch-confound & permutation-null checks`) are orthogonal—include explicit `Family R`-style low-signal/confounded negative cases in both evolve and held-out suites, and enforce deterministic `R0–R1` statistical admissibility checks in code.
2. **Pair transient-vs-persistent error classification with mandatory input-completeness status qualification**: Ablations (`Table 7`) show retry alone leaves missing-input reports unqualified (`0.80` held-out), disclosure alone strands transient faults (`0.94` dev), and unconditional retry wastes calls on permanent failures (`3.625 -> 3.500` calls once restricted to transient errors).
3. **Calibrate `RRSI`'s cost-penalty slope ($\beta_1$) to the scale of your resource proxy $C$**: Porting $\Delta C \le \beta_0 + \beta_1 \Delta S$ from continuous token counts to discrete tool-call counts with $\beta_1 = 40$ renders the complexity penalty non-binding; set $\beta_1$ so a `+0.10` score lift permits at most `1` extra retry call (`~25%–33%` on `3–4`-call workflows).

---

## Cross-References

- **Rules**:
  - [`../rules/skill-system-design.md`](../rules/skill-system-design.md) — `"DO: Bound the search space of harness self-evolution"` and `"DO: Enforce fast-fail circuit breakers, output schema validation, and grounded-fulfillment gates for MCP tool faults"`
  - [`../rules/recursive-improvement.md`](../rules/recursive-improvement.md) — `"DON'T: Accept modifications based on aggregate metrics alone"`, `"DO: Pass every self-modification through one acceptance gate"`, and `"DO: Gate within-task evolutionary parent selection on methodological admissibility before metric scoring, and schedule context-isolated trajectory meta-reviews"`
  - [`../rules/agent-human-interaction.md`](../rules/agent-human-interaction.md) — `"DO: Define explicit escalation triggers, not vague guidelines"` and `"DON'T: Treat agent output as implicit authorization"` (`E1–E4/EU` mandatory clinician review boundaries)
  - [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Decompose evaluations into atomic checklist items"`
- **Spec Templates**:
  - [`../specs/self-improving-agent.spec.md`](../specs/self-improving-agent.spec.md) — Separating operational workflow-recovery scores from domain/statistical result-reliability gates (`Family R`)
- **Related Skills**:
  - [`regularized-harness-evolution`](../skills/regularized-harness-evolution/SKILL.md) — Canonical `RRSI` procedure (`arXiv:2609.24972`) instantiated by `BioMed Harness`
  - [`scoped-multi-agent-harness-composition`](../skills/scoped-multi-agent-harness-composition/SKILL.md) — Provenance-typed shared evidence graphs for scientific multi-agent discovery (`SciMARS`, `arXiv:2611.12552`)
  - [`rag-evidence-triage`](../skills/rag-evidence-triage/SKILL.md) — Separating sufficient, insufficient, and conflicting evidence (`E2`/`EU` reporting rules)
  - [`decision-only-sequential-acceptance`](../skills/decision-only-sequential-acceptance/SKILL.md) — Preventing benchmark overfitting when evolve/acceptance splits are small (`8–10` tasks)
- **Research Briefs**:
  - [`cytocoscientist-within-task-biological-rsi.md`](cytocoscientist-within-task-biological-rsi.md) — `R0–R3` methodological admissibility gating and outer-loop meta-reviews catching omics batch/denominator artifacts (`arXiv:2611.37495`)
  - [`recurscibench-scientific-rsi-transfer-benchmark.md`](recurscibench-scientific-rsi-transfer-benchmark.md) — Per-task scientific RSI regression rates across `96` real-world datasets (`arXiv:2611.32508`)
  - [`enzymersi-dual-loop-enzyme-design.md`](enzymersi-dual-loop-enzyme-design.md) — Surrogate-vs-oracle divergence in biological RSI (`arXiv:2611.06321`)
  - [`mcp-fault-injection-resilience.md`](mcp-fault-injection-resilience.md) — Why `91.3%` permanent vs. `0.75%` transient tool faults require transient-only retry caps (`arXiv:2610.32555`)
  - [`self-improving-agent-harnesses-framework.md`](self-improving-agent-harnesses-framework.md) — Bounded single-module harness evolution vs. unconstrained rewrites (`arXiv:2611.22299`)

## Sources

- Liu, S. Y., & Li, X. (2026). *BioMed Harness: A Traceable, Self-Improving Agentic Platform for Liquid-Biopsy Biomarker Discovery and Patient Data Analytics*. `arXiv:2611.41288` (`src:2611-41288v1`).
