<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# SmartGridBench: Decoupling MCP Transport Overhead, Orchestration Strategy & Evidence-Mitigation Trade-Offs in Industrial Agents

**Paper**: *SmartGridBench: MCP-Based Industrial Agent Benchmarking for Smart Grid Transformer Operations* (`arXiv:2612.00963`)  
**Authors**: Wei Alexander Xin, Akshat Bhandari, Aaron Fan, & Tanisha Rathod (Columbia University; mentored by Dhaval Patel & Shuxin Lin, IBM Research)  
**Category**: `cs.AI` (2026-12-01)  
**Triage**: **Research Brief** (industrial domain extension of `AssetOpsBench` separating `MCP` vs. direct tool-transport latency from `Agent-as-Tool` vs. `Plan-Execute` / `Verified Plan-Execute` / `Self-Ask` orchestration and `4`-tier evidence-mitigation trade-offs across `2,420` judged trajectories)  
**Code / Benchmark**: `https://github.com/HPML6998-S26-Team13/hpml-assetopsbench-smart-grid-mcp` | Artifact (`d606d10765e1ec97e97e3683f6a3794ecf64bb17`): `https://huggingface.co/datasets/garn-garn/smartgridbench-review-artifact`

---

## Why Not a Standalone Skill?

`SmartGridBench` (`arXiv:2612.00963`) extends `AssetOpsBench` (`arXiv:2506.03828`) to power-transformer diagnostics and maintenance (`36` validated scenarios + `5` negative schema fixtures reconciled across `4` domains and `19` registered tools) in order to isolate three evaluation variables that industrial-agent benchmarks routinely confound: **protocol transport** (`direct Python` vs. `MCP baseline` vs. `optimized MCP`), **orchestration topology** (`Agent-as-Tool` vs. `Plan-Execute` vs. `Verified Plan-Execute` vs. `+Self-Ask`), and **trajectory failure accounting** (`baseline` vs. `evidence guard` vs. `repair` vs. `adjudication`). Rather than proposing a new portable runtime skill beyond existing Praxis evaluation and MCP design procedures (such as [`paired-serving-substrate-mas-benchmarking`](../skills/paired-serving-substrate-mas-benchmarking/SKILL.md), [`serving-stack-eval-checklist`](../skills/serving-stack-eval-checklist/SKILL.md), and [`mcp-hallucination-boundary-guards`](../skills/mcp-hallucination-boundary-guards/SKILL.md)), its contribution is a **two-axis benchmark design and negative/trade-off systems study** showing where `MCP` standardization, `Self-Ask`, and deterministic evidence/adjudication guards hurt latency or rubric pass rates—making it a **Research Brief** paired with quantitative benchmark-design rules in [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md).

---

## 1. Architecture / Setup & Manuscript Verification Notes

### Benchmark Corpus, Tool Surface & Evaluation Stack
- **Synthetic Fleet & Scenario Curation**: Public transformer datasets (FDD/RUL, DGA, health index, monitoring, fault records) are reconciled onto a shared `transformer_id` key checked against `IEC 60599:2022` and `IEEE C57.104-2019` operational bounds (`§2`; `§7` notes that while individual values are range-plausible, a statistical realism validator finds the small synthetic DGA distribution does not yet match real labeled DGA fleet distributions). Of **`36` canonical scenarios**, **`31` are hand-authored** and **`5` LLM-generated candidates** were promoted after manual disposition, bounded edits, and structural validation—rejecting **`10` of `15` (`66.7%`) generated candidates as near-duplicates**—paired with **`5` negative schema fixtures** (e.g., `SG-NEG-002` testing rejection of non-canonical `wo.generate_work_order`).
- **Four Tool Domains (`19` Registered Public Tools, `Table 1` & `Appendix D`)**:
  - `IoT` (`4` tools): `list_assets`, `get_asset_metadata`, `list_sensors`, `get_sensor_readings`.
  - `FMSR` (`5` tools, Failure Mode Sensor Relation): `list_failure_modes`, `search_failure_modes`, `get_sensor_correlation`, `get_dga_record`, `analyze_dga`.
  - `TSFM` (`4` tools, Time-Series Foundation Model / linear baseline): `get_rul`, `forecast_rul`, `detect_anomalies`, `trend_analysis`.
  - `WO` (`6` tools, Work Order): `list_fault_records`, `get_fault_record`, `create_work_order`, `list_work_orders`, `update_work_order`, `estimate_downtime`.
- **Actors, Judge & Evidence Registry (`§4–§5`, `Appendices C & F`)**:
  - **Primary 8B actor**: `openai/Llama-3.1-8B-Instruct` (`vLLM 0.19.0` on `NVIDIA A100-SXM4-40GB`, `TEMPERATURE=0.0`, wrapper default `MAX_TOKENS=0`), plus quantized `Llama-3.1-8B-Instruct-int8` (`compressed-tensors` on `A100`, `MAX_TOKENS=1024` in checked-in `ZSD`) for serving follow-ons (`Cells D, ZSD`).
  - **Hosted 70B top-up actor**: `watsonx/meta-llama/llama-3-3-70b-instruct` (`45` trials/cell for `A70B, B70B, C70B`; `75` trials/cell for `Y70B, YS70B, Z70B, ZS70B`).
  - **Outcome judge**: `watsonx/meta-llama/llama-4-maverick-17B-128E-Instruct-FP8` (`temperature=0.0`, `max_tokens=512`), grading `6` boolean dimensions (`task_completion`, `data_retrieval_accuracy`, `generalized_result_verification`, `agent_sequence_correct`, `clarity_and_justification`, and inverted `hallucinations`), averaging `score_6d` over `6`, and passing trajectories at **`score_6d >= 0.6`** (`>= 4/6` satisfied dimensions).
  - **Evidence gating**: `results/metrics/evidence_registry.csv` selects **`2,420` paper-grade judged trajectories (`include_in_paper=true`) across `37` row groups** out of a **`3,716`-row total evaluation pool**, retaining superseded/diagnostic/invalid-tooling runs for audit.

### Verified Manuscript & HTML-vs-PDF Cross-Check Notes
1. **PDF-only `score_6d` scalars, raw tool `ERROR` strings, and control JSON payloads (`Appendix A1–A6`)**: All summary numbers in `Tables 1–5` match identically between `_html.txt` and `_pdf.txt`. However, the LaTeXML HTML extraction strips numerical per-example judge scores (`score_6d = 0.0` in `A1`/`A3 guard`, `1.0` in `A2`, `0.6667` in `A3 repair`, `0.3333` in `A4`/`A6`, `0.5` in `A5`), raw tool error messages (e.g., `A1` Call 2 `No readings found for transformer='T-015' sensor='winding_temp_c'` and `A3`/`A4` Call 3 Pydantic `validation error for list_sensorsArguments: transformer_id Field required [type=missing]`), full `Guard BLOCKED` / `Repair REPAIRED` / `Verification RETRY` JSON records, and `A1`'s manual `MAST` audit note (`task_verification` / `final_answer`), all of which are preserved in `_pdf.txt` (`pp. 10–19`).
2. **Cohort trial-sum (`2,750`) vs. unique registry floor (`2,420`) across `37` row groups (`Abstract`, `§4`, `Appendix F`)**: Summing the six cohort rows in `Appendix F` yields `7 + 11 + 4 + 8 + 3 + 4 = 37` cell/rung groups (matching the abstract's `"37 row groups"`), whose nominal per-group trial counts sum to `1,085 (Core 31) + 330 (Matched A100 timing) + 300 (Serving/transport follow-ons) + 600 (Mitigation ladder) + 135 (Hosted 70B AaT) + 300 (Hosted 70B PE) = 2,750`—exceeding the `2,420` unique `include_in_paper=true` trajectories by exactly **`330`** (`11 × 30`, the size of the `Matched A100 timing` cohort, indicating slice reuse across summary views).
3. **`Table 4` omission of `3` matched timing cells & cell-code drift (`Table 2`, `Table 4`, `Figure 4`, `Appendix F`)**: `Table 2` names Self-Ask follow-ons `PE-S-M` (`YS`) and `V-S-M` (`ZS`), while `Table 4` / `Figure 4` introduce `PE-S-TP`, `V-S-TP`, and `V-S-TPQ` (`YS_TP`, `ZS_TP`, `ZSD` in `Appendix F`). Although `Figure 4` and `Appendix F` state that all `11` timing cells (`N = 30` each) were measured in the matched final-six A100 cohort, **`Table 4` prints only `8` rows—omitting `PE-S-M` (`YS`), `V-S-M` (`ZS`), and `V-S-TPQ` (`ZSD`)**, so tabular comparisons between `PE-M` (`29.62s` p50) and `PE-S-TP` (`20.26s` p50) or `V-M` (`37.92s` p50) and `V-S-TP` (`27.30s` p50) vary *both* `Self-Ask` and `optimized MCP` simultaneously.
4. **Incomplete Hosted-70B tabular disclosure (`§5.3` & `Appendix F`)**: Despite `435` paper-included `Llama-3.3-70B-Instruct` trajectories across `7` cells (`A70B–ZS70B`), the manuscript prints no 70B table and quotes numbers in prose for only `ZS70B` (`0.644` mean, `39/75` [`52.0%`] pass).
5. **Post-mutation guard ordering, `\bmissing\b` regex coupling & synthetic DGA tool contradictions (`Appendices A2–A6`)**:
   - In `Appendix A3` (`SGT-007`, `PDF pp. 12–14`), `missing_evidence_final_answer_guard` fires **after** `Call 5` (`wo.create_work_order`) already created open backend record `WO-4E9F4554`, blocking only the final prose summary (`score_6d = 0.0`). Moreover, its detector triggers on regex `\bmissing\b`, matching Pydantic's schema-validation error `[type=missing]` when the executor nested `{"tool": "list_sensors", "params": {"transformer_id": "T-013"}}`; on the paired `repair` retry (`Call 4`), `iot.list_sensors` succeeded only because the LLM emitted `create_work_order` arguments that happened to include a top-level `"transformer_id": "T-013"`.
   - Across `Appendices A2, A3, A4, A6`, `fmsr.get_dga_record` returns synthetic ground-truth fault labels (`"Arc discharge"` on `T-016`; `"Low-temperature overheating"` on `T-012`/`T-013`) whose gas ratios cause `fmsr.analyze_dga` (`IEC 60599`) to return `{"iec_code": "N", "diagnosis": "Normal / Inconclusive"}`—explaining why explicit `adjudication` (`Table 5`) surfaces unresolved inter-tool conflicts that depress rubric pass rates.

---

## 2. Core Empirical Findings

### Finding 1: Core 31-Scenario Quality Matrix — `MCP` Adds Zero Quality Lift, `PE` Family Wins Quality, and `Self-Ask` Splits Mean vs. Pass Rate
Across `31 scenarios × 5 trials = 155` judged trajectories per cell with `Llama-3.1-8B-Instruct` (`Table 3`):

| Cell | Display | Axis / Configuration | Judged Trials | Judge Mean (`score_6d`) | Judge Pass (`>= 0.6`) |
|:-----|:--------|:---------------------|--------------:|------------------------:|----------------------:|
| `A` | `AT-I` | `Agent-as-Tool` direct in-process Python tools | `155` | `0.474` | `67/155` (`43.2%`) |
| `B` | `AT-M` | `Agent-as-Tool` `MCP` baseline servers (shared anchor) | `155` | `0.442` | `57/155` (`36.8%`) |
| `C` | `AT-TP` | `Agent-as-Tool` optimized `MCP` transport | `155` | `0.473` | `61/155` (`39.4%`) |
| `Y` | `PE-M` | `Plan-Execute` `MCP` baseline (`Self-Ask` disabled) | `155` | `0.582` | `76/155` (`49.0%`) |
| `YS` | `PE-S-M` | `Plan-Execute` + `Self-Ask` (`MCP` baseline) | `155` | `0.606` | `78/155` (`50.3%`) |
| `Z` | `V-M` | `Verified Plan-Execute` (`MCP` baseline) | `155` | `0.599` | **`86/155` (`55.5%`)** |
| `ZS` | `V-S-M` | `Verified Plan-Execute` + `Self-Ask` (`MCP` baseline) | `155` | **`0.620`** | `80/155` (`51.6%`) |

- **Transport standardization vs. answer quality**: Moving `Agent-as-Tool` from direct Python calls (`Cell A`) to baseline `MCP` (`Cell B`) drops pass rate by **`-6.4` pp (`43.2% -> 36.8%`)** and mean score by `-0.032` (`0.474 -> 0.442`); optimized `MCP` (`Cell C`) recovers mean score (`0.473`) but still trails direct Python on pass rate (`39.4%`, `-3.8` pp).
- **Orchestration dominates model/protocol swaps**: Holding `MCP` fixed, switching from `Agent-as-Tool` (`Cell B`, `36.8%`) to `Plan-Execute` (`Cell Y`, `49.0%`) and `Verified Plan-Execute` (`Cell Z`, **`55.5%`**) lifts pass rate by **`+12.2` pp and `+18.7` pp**. Even scaling the actor `8.8x` to hosted `Llama-3.3-70B-Instruct` (`ZS70B`: `0.644` mean, `39/75` [`52.0%`] pass, `§5.3`) yields only modest gains over `8B` `PE`-family orchestration (`0.599–0.620` mean, `51.6%–55.5%` Core-31 pass).
- **Non-uniform `Self-Ask` effect**: Enabling `Self-Ask` nudges plain `Plan-Execute` up (`49.0% -> 50.3%`, `0.582 -> 0.606`) and produces the highest `8B` mean score on `Verified PE` (`0.620`), **but lowers `Verified PE` pass rate by `-3.9` pp (`86/155 [55.5%] -> 80/155 [51.6%]`)**.

### Finding 2: Matched Final-Six A100 Latency Cohort — `MCP` Adds `+3.71s` p50 Overhead While `Verified PE` Trades `3.1x–6.8x` Latency for Accuracy
On the matched `6 scenarios × 5 trials = 30` A100 latency cohort (`Table 4`):

| Cell | Meaning | `N` | `p50` Latency | `p95` Latency | Judge Pass |
|:-----|:--------|----:|--------------:|--------------:|-----------:|
| `AT-I` (`A`) | Direct Python tools | `30` | **`8.51s`** | `20.73s` | `6/30` (`20.0%`) |
| `AT-M` (`B`) | `MCP` baseline | `30` | `12.22s` | `13.99s` | `3/30` (`10.0%`) |
| `AT-TP` (`C`) | Optimized `MCP` | `30` | `12.01s` | `14.58s` | `6/30` (`20.0%`) |
| `AT-TPQ` (`D`) | Optimized `MCP` + `int8` serving | `30` | `11.38s` | **`12.87s`** | `3/30` (`10.0%`) |
| `PE-M` (`Y`) | `Plan-Execute` `MCP` | `30` | `29.62s` | `60.74s` | `17/30` (`56.7%`) |
| `V-M` (`Z`) | `Verified Plan-Execute` `MCP` | `30` | `37.92s` | `94.93s` | **`22/30` (`73.3%`)** |
| `PE-S-TP` (`YS_TP`) | `PE` + `Self-Ask` + opt. `MCP` | `30` | `20.26s` | `41.70s` | `17/30` (`56.7%`) |
| `V-S-TP` (`ZS_TP`) | `Verified PE` + `Self-Ask` + opt. `MCP` | `30` | `27.30s` | `75.22s` | `16/30` (`53.3%`) |

- **`MCP` & quantized-serving trade-offs**: In `Agent-as-Tool`, baseline `MCP` adds **`+3.71s` (`+43.6%`) `p50` latency** over in-process Python (`8.51s -> 12.22s`), and optimized `MCP` (`AT-TP`) trims only `0.21s` off `p50` (`12.01s`). Adding `int8` quantized serving (`AT-TPQ`) lowers `p95` (`12.87s`) but halves pass rate (`6/30 -> 3/30`), with `§6` noting that quantized runs hallucinate nonexistent failure-mode IDs.
- **Orchestration latency multiplier**: `Plan-Execute` (`29.62s` p50 / `60.74s` p95) and `Verified PE` (`37.92s` p50 / `94.93s` p95—**`3.10x` p50 and `6.79x` p95** vs. `AT-M`) lift cohort pass rate from `3/30` (`10.0%`) to `17/30` (`56.7%`) and **`22/30` (`73.3%`)**, whereas `V-S-TP` cuts latency (`27.30s` / `75.22s`) at a **`-20.0` pp (`22/30 -> 16/30`)** pass-rate drop relative to `V-M`.

### Finding 3: Failure Taxonomy (`1,276` Failed Rows) & `4`-Tier Mitigation Ladder (`N = 75` per Rung)
- **`MAST` audit of failed trajectories (`§6`)**: Across `1,276` paper-eligible failed trajectories, a `46`-row `(experiment_cell, auto_taxonomy_label)` manual audit confirmed **`42/46` (`91.3%`)** auto-labels (`1` relabel, `3` evidence-thin). Among the `43` rows with concrete `MAST` labels, **`34/43` (`79.1%`) are `task verification` failures** and **`9/43` (`20.9%`) are `inter-agent orchestration` failures** (`0` specification failures)—dominated by unverified sensor names (`winding_temp_c` instead of `winding_temp_top_c`), physically incompatible DGA diagnoses, ungrounded `create_work_order` calls after tool errors, and meta-narrative final answers (`Appendix A1`).
- **Detection and adjudication lower rubric pass rates when unrecovered (`Table 5`, `15 scenarios × 5 trials = 75`/rung)**:
  - **`YS` (`PE + Self-Ask`)**: `baseline` `0.611` mean, `40/75` (`53.3%`) pass $\to$ `evidence guard` `0.476` mean, `36/75` (`-4` pass) $\to$ `repair` `0.580` mean, `36/75` (`-4` pass) $\to$ `adjudication` `0.524` mean, `31/75` (`-9` pass, `-12.0` pp).
  - **`ZS` (`Verified PE + Self-Ask`)**: `baseline` `0.569` mean, `36/75` (`48.0%`) pass $\to$ `evidence guard` `0.509` mean, `35/75` (`-1` pass) $\to$ `repair` **`0.578` mean, `37/75` (`+1` pass)** $\to$ `adjudication` `0.524` mean, `31/75` (`-5` pass, `-6.7` pp).
  - Blocking answers on missing evidence (`evidence guard`) or forcing explicit conflict resolution (`adjudication`) improves auditability and suppresses overconfident guesses, **but penalizes task-completion rubrics unless paired with targeted step-level `repair`**.

---

## 3. Practical Implications for Agent Engineering

1. **Factor protocol transport and orchestration into orthogonal benchmark axes**: Always anchor `direct-tool` vs. `MCP` transport comparisons and `ReAct`/`AaT` vs. `Plan-Execute`/`Verifier` comparisons on a shared baseline cell (`Cell B`) with a single trace/judge schema, rather than comparing direct `ReAct` against `MCP Plan-Execute` or silently bundling `Self-Ask` into baseline planners (`Self-Ask` reduced `Verified PE` pass rate `-3.9` pp on Core-31 and `-20.0` pp in `V-S-TP` vs. `V-M`).
2. **Gate side-effecting write tools *before* dispatch using typed error schemas, never post-trajectory prose regexes**: Do not follow `SmartGridBench`'s post-hoc `missing_evidence_final_answer_guard` pattern (`Appendix A3`), which allowed `wo.create_work_order` to commit open database records before blocking the final answer and relied on `\bmissing\b` regex matching that confused Pydantic nested-argument validation errors (`params.transformer_id`) with missing sensor telemetry. Enforce pre-dispatch prerequisite gates and flatten/validate MCP tool arguments deterministically at the client wrapper.
3. **Score error detection, step repair, and operational completion separately**: When evaluating safety or evidence-grounding guardrails under `LLM-as-a-Judge` rubrics, report **safe-abstention / blocked-ungrounded-write precision** separately from **task-completion pass rate**—otherwise conservative `evidence guard` (`-1` to `-4` pass) and conflict `adjudication` (`-5` to `-9` pass) interventions look strictly worse than unguarded baselines that hallucinate past failed reads.
4. **Filter LLM-expanded benchmark scenarios manually (`66.7%` near-duplicate rejection)**: Schema validity alone does not prevent synthetic benchmark circularity; require manual deduplication and cross-tool consistency checks (such as reconciling `get_dga_record` fault labels against `analyze_dga` `IEC 60599` ratio outputs) before promoting generated scenarios.

---

## Cross-References

- **Rules**:
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Replay frozen plan-task-arrival schedules across serving substrates and report submitted-job Effective Quality alongside survivor-matched intersection P95"`, `"DO: Run model-by-harness grids across multi-service delegation suites and separate infra retries, steering compliance, and reticent-user elicitation"`, and `"DO: Grade tool-agent faithfulness across all turn outputs with negation handling, and verify lifecycle completion by tool execution rather than keyword substrings"`
  - [`skill-system-design.md`](../rules/skill-system-design.md) — `"DO: Enforce fast-fail circuit breakers, output schema validation, and grounded-fulfillment gates for MCP tool faults"` and `"DO: Pre-inject deterministic analyzer outputs for open-weight models and resolve domain aliases server-side rather than exposing raw ISO-code MCP arguments"`
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Override MCP identity and backend-routing parameters from authoritative session state rather than relying on model inputs, hardcoded defaults, or chat history"`
  - [`multi-agent-coordination.md`](../rules/multi-agent-coordination.md) — `"DO: Size protocol overhead against per-hop work before choosing an agent protocol or client"`
- **Spec Templates**:
  - [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Orthogonal `transport × orchestration` cells, tiered sample-size registries, and separate detection vs. repair vs. completion scoring
  - [`adk-agentic-workflow.spec.md`](../specs/adk-agentic-workflow.spec.md) — Latency budgeting (`8.51s` `AaT` direct vs. `12.22s` `MCP` vs. `29.62s–37.92s` `PE`/`Verified PE`) and pre-dispatch write-tool gating
- **Related Skills**:
  - [`paired-serving-substrate-mas-benchmarking`](../skills/paired-serving-substrate-mas-benchmarking/SKILL.md) — Controlling substrate and completion-rate confounds in workflow latency/quality comparisons (`MASSys`)
  - [`serving-stack-eval-checklist`](../skills/serving-stack-eval-checklist/SKILL.md) — Auditing `int8`/quantized serving stack degradations (`AT-TPQ` `6/30 -> 3/30` pass drop and invented enum IDs)
  - [`mcp-hallucination-boundary-guards`](../skills/mcp-hallucination-boundary-guards/SKILL.md) — Preventing post-error parametric fabrication and ungrounded write commitments in MCP workflows (`MCPHallu`)
  - [`skeptical-mcp-state-parameter-override`](../skills/skeptical-mcp-state-parameter-override/SKILL.md) — Deterministic server-side argument validation and state binding for multi-tool MCP workflows
  - [`mcp-server-design`](../skills/mcp-server-design/SKILL.md) — Designing flat, unambiguous MCP tool schemas that avoid nested `params` wrapper errors on `8B` executors
- **Research Briefs**:
  - [`mcp-vs-cli-tool-integration-analysis.md`](mcp-vs-cli-tool-integration-analysis.md) — Architectural and latency trade-offs between direct local invocation and typed MCP servers (`arXiv:2610.30157`)
  - [`agent-protocol-handshake-overhead-benchmark.md`](agent-protocol-handshake-overhead-benchmark.md) — Cold/warm MCP discovery and round-trip latency breakdown (`arXiv:2610.30151`)
  - [`mcp-fault-injection-resilience.md`](mcp-fault-injection-resilience.md) — Why scaling model size alone (`8B -> 70B` / `20B -> 120B`) fails to eliminate tool-fault fabrication without grounded-fulfillment gates (`arXiv:2610.32555`)
  - [`mcp-code-mode-return-shape-stubs-vs-routers.md`](mcp-code-mode-return-shape-stubs-vs-routers.md) — Controlled MCP gateway evaluation with pre-registered baseline cells (`arXiv:2611.19123`)
  - [`prompt-preanalysis-vs-mcp-uralic-translation.md`](prompt-preanalysis-vs-mcp-uralic-translation.md) — Argument-schema errors and MCP vs. direct-injection trade-offs on small/mid-size open-weight models (`arXiv:2611.19439`)

## Sources

- Xin, W. A., Bhandari, A., Fan, A., & Rathod, T. (2026). *SmartGridBench: MCP-Based Industrial Agent Benchmarking for Smart Grid Transformer Operations*. `arXiv:2612.00963` (`src:2612-00963v1`). Code: `https://github.com/HPML6998-S26-Team13/hpml-assetopsbench-smart-grid-mcp`.
