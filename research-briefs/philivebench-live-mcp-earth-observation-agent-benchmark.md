<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# PhiLiveBench: Benchmarking Single- and Multi-Agent MCP Workflows Across Live Earth Observation Services

**Paper**: *PhiLiveBench: Benchmarking LLMs in Agentic Frameworks for Earth Observation* (`arXiv:2612.03735`)  
**Authors**: Riccardo D'Ercole\*, Kaushik Pillalamarri\*, Eva Gmelich Meijling\*, Chiara Maria Cocchiara, Ranga Raju Vatsavai, & Nicolas Longépé (European Space Agency $\Phi$-lab, ESRIN; North Carolina State University; \*equal contribution)  
**Category**: `cs.AI` (2026-12-02)  
**Triage**: **Research Brief** (`261`-task live/hybrid multi-agent `Google ADK` + `10`-server `MCP` benchmark separating diagnostic trajectory matching from answer-type-routed scientific outcome verification across `12` general-purpose and domain-specialized `4B–675B` LLM configurations)  
**Code / Benchmark**: `https://github.com/Riccardo7-DS/agenticeoecosystem`

---

## Why Not a Standalone Skill?

`PhiLiveBench` (`arXiv:2612.03735`) contributes an operational Earth Observation (`EO`) evaluation suite (`261` human-validated tasks spanning `71` distinct tools across `10` `MCP` servers, with `85%` querying live evolving archives) and a `12`-candidate empirical comparison of single-agent vs. hierarchical `Google ADK` multi-agent delegation, domain-specialized vs. general-purpose checkpoints, and trajectory-level vs. outcome-level grading. Because the paper introduces a **domain-grounded live benchmark and empirical evaluation findings** rather than a new portable runtime algorithm beyond existing Praxis orchestration and evaluation skills (such as [`google-adk`](../skills/google-adk/SKILL.md), [`mcp-hallucination-boundary-guards`](../skills/mcp-hallucination-boundary-guards/SKILL.md), [`necessary-tool-evidence-path`](../skills/necessary-tool-evidence-path/SKILL.md), and [`paired-serving-substrate-mas-benchmarking`](../skills/paired-serving-substrate-mas-benchmarking/SKILL.md)), it belongs as a **Research Brief** paired with benchmark-design and multi-agent scaffolding evidence in [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) and [`recursive-improvement.md`](../rules/recursive-improvement.md).

---

## 1. Architecture / Setup & Manuscript Verification Notes

### Ecosystem, Task Composition & Decoupled Two-Level Grading
- **Hierarchical `Google ADK` + `10` `MCP` Sub-Agents (`§3.5`, `Appendix A` `Table 7`)**: A supervisor $S$ coordinates `10` specialized `MCP`-backed sub-agents (`eo_stac_agent` on live ESA/NASA/JAXA EO Dashboard + trilateral STAC; `cdse_agent` on Copernicus Data Space + geocoding; `eumetsat_agent` on MTG/MSG; `climate_agent` on ERA5/ERA5-Land/CMIP6 + NetCDF inspection; `gee_agent` on Google Earth Engine; `gis_agent` on raster/vector analysis; `vlm_agent` using a separate VLM; `arxiv_rag_agent` on live arXiv; `mooc_rag_agent` on `343` local Qdrant MOOC transcripts [`73%` English across `10` languages, `nasa-smd-ibm-st-v2` `768`-d embeddings + top-`20` `ms-marco-MiniLM-L-6-v2` cross-encoder reranking to top-`5`]; and `graph_rag_agent` on Memgraph `EO Science Strategy 2040` [`3` docs, `129` chunks, `398` nodes across `10` types, `398` typed edges]). All runs start isolated ($H_0 = \emptyset$).
- **Dataset (`261` Tasks, `1–13` Reference Calls, Median `3`, `§3.1–§3.2`, `Tables 1–2`)**:
  - **Workflow complexity tiers**: `69` `Tool Grounding` (`TG`, $\le 1$ source), `109` `Sequential Reasoning` (`SR`, `91/109` using `1` source), and `83` `Cross-agent Synthesis` (`CS`, `70/83` multi-source, including `58` combining observational and textual knowledge sources). Overall, `114` tasks (`44%`) require textual domain knowledge, `81` (`31%`) span multiple modalities, and `17` (`7%`) use geospatial operations only.
  - **Live vs. static volatility**: `223` tasks (`85%`) query $\ge 1$ live data/knowledge source (`34` mixing live + static), `10` rely solely on live geocoding, `21` (`8%`) use exclusively static local indexes (`EOSS GraphRAG`, `EO MOOCs`), and the remaining `7` (`261 - 254`) are pure local geospatial-operation tasks.
- **Process Diagnostics vs. `[0, 2]` Outcome Meta Score (`§3.3`, `Eqs. 1–3`, `Table 2`)**:
  - **Process level (diagnostic only, excluded from Meta Score $M$)**: Compares traces on answered questions against reference workflows via `Tools-in-order`, `Tools-Exact-Match`, `Parameter Accuracy`, `Agent-In-Order`, `Agent-Exact-Match` ($\in [0,1]$), and unbounded call-count `Efficiency` (candidate/reference tool calls).
  - **Outcome level (`297` total checks across `261` questions, averaged over `3` judges / runs onto `[0, 2]`)**: Routes each question by its `8` answer types (`Open-ended text` [`88`], `Numerical value` [`39`], `Artifact` [`37`], `Mixed` [`33`], `Downloaded files` [`32`], `Set` [`15`], `Retrieved records` [`14`], `Identifier` [`3`]) into `126` **Agent-as-a-Judge (`AAJ`)** checks (with read-only GIS raster/NetCDF specialist inspection and trace-recorded response verification separating valid empty results from service errors), `108` **Rubric** checks (scientific correctness, grounding/completeness, internal consistency), `44` **Numerical** checks (`NumScore`, `Hit@tol`, `WGS84` geodesic error, $\times 2$), and `19` **Deterministic** checks (normalized set precision/recall/$F_1$/EM against **candidate-trace-recorded time-varying inventories**, CRS equivalence, joint UTM zone+hemisphere, exact API IDs, $\times 2$). Missing, errored, or unverifiable checks score `0` (`M = \frac{1}{261}\sum_{q} s_q$).

### Verified Manuscript & HTML-vs-PDF Cross-Check Notes
1. **Model naming & configuration-label inconsistencies across `Tables 3–6` and `Figure 3`**: `Table 3` and `Table 6` label the `675B / 41B` candidate `Mistral-Large`, whereas `Table 4` and `Table 5` label the identical row `Mistral-Large-3`. Moreover, only `6` of `12` rows carry explicit `-single` or `-multi` suffixes in `Tables 3–6`, whereas `Figure 3`'s legend (`_pdf.txt` p. 11, stripped from `_html.txt`) distinguishes `Single-agent configuration` points graphically. Exact `(69·TG + 109·SR + 83·CS)/261` weighted sums from `Table 6` match `Table 3` `Meta Score` within `±0.0007` across all `12` rows, and recomputing Spearman correlations directly from `Table 3` reproduces `ρ = 0.7439` (total) and `ρ = 0.1388` (active), matching reported `0.74` and `0.14`.
2. **Prose `"tool exact-prefix agreement"` vs. tabular `"Exact match"` (`Tools-Exact-Match`)**: `§3.3.1` and `Table 5` define and tabulate `Tools-Exact-Match` (`Qwen3.6-27B` `0.416`, `EVE-Instruct-single` `0.404`, `EVE-Instruct-multi` `0.364`), whereas `§4` (`Tool and agent workflow metrics`) calls those exact rounded values (`0.42`, `0.40 vs. 0.36`) `"tool exact-prefix agreement"`.
3. **Broken `"Appendix 3"` reference, LaTeXML author-footnote misbinding & unstated judge/VLM checkpoints**: `§4` (`Performance by model size`) cites `"Appendix 3"` for **`Figure 3` in `Appendix B`** (`p = 0.006` in prose vs. `p < 0.01` on `Fig. 3a`'s PDF axis label). In `_html.txt` (`lines 49–61`), LaTeXML misbinds `* Equal contribution` to `Pillalamarri` and `Vatsavai` and drops `Cocchiara`'s ESA $\Phi$-lab affiliation, whereas `_pdf.txt` (`lines 4–8`) correctly marks `D'Ercole*`, `Pillalamarri*`, and `Gmelich Meijling*`. Finally, `Figure 1` names the `3`-judge pool `Mistral, Luna, and DeepSeek` and `§3.5` notes a separate VLM inside `vlm_agent`, without disclosing exact checkpoint versions for either.

---

## 2. Core Empirical Findings (`12` Configurations Across `261` Tasks)

### Finding 1: Severe Gap Between Plausible/Artifact Scores (`AAJ`) and Verifiable Quantitative Accuracy (`Numerical` / `Deterministic`)
All scores are on `[0, 2]` (`Tables 3, 5, 6`):

| Candidate | Params (Tot / Act) | Meta `M` | `AAJ` (`126`) | `Rubric` (`108`) | `Num.` (`44`) | `Det.` (`19`) | `TG` (`69`) | `SR` (`109`) | `CS` (`83`) | Tool `IO` / `EM` / `Param` | `Eff.` |
|:----------|:-------------------|---------:|--------------:|-----------------:|--------------:|--------------:|------------:|------------:|------------:|:--------------------------:|-------:|
| `DeepSeek-V4-Flash-Vision-Exp-multi` | `284B / 13B` | **`0.856`** | **`1.196`** | `0.740` | **`0.424`** | `0.404` | **`0.818`** | **`0.935`** | **`0.784`** | **`0.652`** / `0.363` / `0.158` | `4.58` |
| `Qwen3.6-27B` | `27B` | `0.790` | `1.021` | **`0.823`** | `0.138` | `0.386` | `0.700` | `0.861` | `0.773` | `0.612` / **`0.416`** / `0.165` | `2.56` |
| `Mistral-Small-4` | `119B / 6.5B` | `0.717` | `1.056` | `0.581` | `0.235` | `0.281` | `0.656` | `0.829` | `0.620` | `0.548` / `0.374` / `0.117` | `2.57` |
| `MiMo-V2.6-Flash-multi` | `309B / 15B` | `0.699` | `1.042` | `0.536` | `0.212` | **`0.456`** | `0.681` | `0.808` | `0.572` | `0.627` / `0.365` / `0.172` | `9.83` |
| `Mistral-Large[-3]` | `675B / 41B` | `0.650` | `0.963` | `0.540` | `0.091` | `0.263` | `0.583` | `0.709` | `0.627` | `0.572` / `0.346` / `0.127` | `2.75` |
| `GLM-5.3-Flash-OR` | `320B / 18B` | `0.618` | `1.119` | `0.283` | `0.183` | `0.316` | `0.499` | `0.771` | `0.516` | `0.619` / `0.374` / **`0.173`** | `3.71` |
| `EVE-Instruct-multi` *(EO-spec.)* | `24B` | `0.545` | `0.762` | `0.499` | `0.069` | `0.333` | `0.483` | `0.694` | `0.401` | `0.507` / `0.364` / `0.119` | `1.38` |
| `Mistral-Small-3.2-single` | `24B` | `0.464` | `0.619` | `0.419` | `0.295` | `0.193` | `0.598` | `0.579` | `0.203` | `0.408` / `0.302` / `0.112` | `0.90` |
| `EVE-Instruct-single` *(EO-spec.)* | `24B` | `0.361` | `0.672` | `0.075` | `0.273` | `0.105` | `0.490` | `0.443` | `0.146` | `0.523` / `0.404` / `0.123` | `1.24` |
| `Qwen3-8B` | `8B` | `0.342` | `0.540` | `0.259` | `0.091` | `0.175` | `0.406` | `0.395` | `0.217` | `0.510` / `0.393` / `0.147` | `1.52` |
| `Mistral-Small-3.2-multi` | `24B` | `0.290` | `0.394` | `0.275` | `0.036` | `0.105` | `0.320` | `0.340` | `0.200` | `0.328` / `0.266` / `0.069` | `0.59` |
| `OpenEarthAgent` *(EO-spec., 0-shot)* | `4B` | `0.187` | `0.405` | `0.006` | `0.000` | `0.105` | `0.167` | `0.280` | `0.082` | `0.408` / `0.297` / `0.101` | `1.54` |

- **Low ceiling & cross-metric divergence**: Even the top candidate (`DeepSeek-V4-Flash-Vision-Exp-multi`) reaches only **`0.856 / 2.0` (`42.8%`)** overall, **`0.424 / 2.0`** on `Numerical` checks (`Qwen3.6-27B` drops to **`0.138`** despite leading `Rubric` at **`0.823`**), and **`0.456 / 2.0`** max on `Deterministic` checks (`MiMo-V2.6-Flash-multi`). `GLM-5.3-Flash-OR` scores **`1.119` (`2nd` overall) on `AAJ` yet collapses to `0.283` on `Rubric`**, proving that artifact/retrieval generation (`AAJ`) does not imply scientifically grounded synthesis.
- **Cross-agent synthesis bottleneck (`Table 6`)**: `9` of `12` configurations score **higher on multi-step `Sequential Reasoning` (`SR`) than single-retrieval `Tool Grounding` (`TG`)**, because `TG` penalizes exact single-call parameter misses (`Param. acc.` **`0.069–0.173`** across all models on dates, bounding boxes, and STAC collection IDs) without multi-step recovery, whereas **`Cross-agent Synthesis` (`CS`) drops below `0.65 / 2.0` on `10 of 12` candidates**.

### Finding 2: Reference-Trajectory Agreement Fails to Predict Scientific Outcome Quality
- Every model matched expected service/agent order (`Agent-In-Order` **`0.408–0.739`**) far better than individual tool order (`Tools-in-order` **`0.328–0.652`**) or exact arguments (`0.069–0.173`, `Table 5`).
- **Trajectory-vs-outcome inversion**: `EVE-Instruct-single` beat `EVE-Instruct-multi` across **all four sequence-matching metrics** (`Tools-Exact-Match` **`0.404` vs. `0.364`**, `Tools-in-order` **`0.523` vs. `0.507`**, `Agent-In-Order` **`0.667` vs. `0.649`**, `Agent-Exact-Match` **`0.625` vs. `0.583`**) while scoring **`33.8%` lower on verified outcome `Meta Score` (`0.361` vs. `0.545`)** and **`6.7x` lower on `Rubric` (`0.075` vs. `0.499`)**. Conversely, top outcome models (`DeepSeek` `4.58x`, `GLM-5.3-Flash` `3.71x`, `MiMo-V2.6-Flash` `9.83x`) executed `2.6x–9.8x` as many tool calls as minimal reference traces to explore catalogs, inspect metadata, and recover from parameter errors.

### Finding 3: Hierarchical `ADK` Delegation Flips Sign Across `24B` Models, Domain Fine-Tunes Trail General Models, and Total (Not Active) Parameters Drive `EO` Score
- **Opposite `24B` multi-agent delegation effects**: Moving from single-agent to the `10`-sub-agent `Google ADK` hierarchy lifted `EVE-Instruct` (`24B`) by **`+51.0%` (`0.361 -> 0.545`, `SR` `0.443 -> 0.694`, `CS` `0.146 -> 0.401`, `Rubric` `0.075 -> 0.499`)**, yet **degraded `Mistral-Small-3.2` (`24B`) by `-37.5%` (`0.464 -> 0.290`, `Numerical` `0.295 -> 0.036`)** via premature supervisor termination (`0.59x` call ratio vs. `0.90x` single-agent; `Agent-In-Order` `0.607 -> 0.408`). Note also that `EVE-Instruct`'s `Numerical` score *fell* under delegation (`0.273 -> 0.069`) even as its overall Meta Score rose, indicating numeric loss across supervisor–sub-agent handoffs.
- **Domain specialization vs. general scale (`§3.4, §4`)**: Despite `5.3B` Earth Science pretraining tokens + `10.7B` synthetic instruction tokens + `DPO`, `EVE-Instruct-multi` (`24B`, `0.545`) trailed all `6` `27B–675B` general-purpose models (`0.618–0.856`), while trace-fine-tuned `OpenEarthAgent` (`4B`, zero-shot) ranked last (`0.187`, `0.000` `Numerical`). Across all `12` candidates, **total parameter count** correlated strongly with `Meta Score` (**Spearman $\rho = 0.74, p = 0.006$**), whereas **active parameters per token** did not (**$\rho = 0.14, p = 0.67$**), as `6.5B–18B`-active MoEs (`Mistral-Small-4` `119B/6.5B` at `0.717`, `DeepSeek-V4-Flash` `284B/13B` at `0.856`) outperformed `24B` dense models on `2`-hop `ADK` knowledge/tool synthesis.

---

## 3. Practical Implications for Agent Engineering

1. **Keep reference-trajectory matching diagnostic-only and route outcome verifiers by answer type**: Never blend `Tools-Exact-Match` or `Efficiency` into headline pass gates on exploratory `MCP` workflows (`3.7x–9.8x` valid exploration calls; `0.404` vs. `0.364` EM inversion on `EVE-Instruct`), and always pair `Rubric`/`AAJ` judges with strict `Numerical` and **trace-snapshot-anchored `Deterministic`** validators (`0.091–0.424` `Numerical` vs. `0.963–1.196` `AAJ`) plus read-only artifact inspection tools.
2. **Resolve live-archive drift by grading deterministic sets against candidate-recorded source responses and distinguishing `unverifiable` from `fabricated`**: On live `MCP` benchmarks (`85%` evolving sources), bind expected inventory sets to the raw API responses captured in the candidate's own execution trace, distinguish valid empty query results from HTTP/service faults, and report `insufficient/unverifiable evidence` separately from `factual fabrication` (`§5 Limitations`).
3. **Harden `MCP` parameter schemas (`0.069–0.173` accuracy) and verify supervisor–sub-agent numeric handoffs per model**: Expose server-side collection/CRS alias resolvers and bounding-box/date validators to address the universal `< 0.18` parameter-accuracy bottleneck, benchmark `ADK` hierarchical delegation against a matched single-agent baseline for every candidate model (`+51.0%` on `EVE-Instruct` vs. `-37.5%` early-stopping collapse on `Mistral-Small-3.2`), and forward exact numeric records across sub-agent boundaries (`EVE-Instruct` `Numerical` `0.273 -> 0.069`).

---

## Cross-References

- **Rules**:
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Expose OpenTelemetry trajectory spans to analytics-agent graders and combine functional boundary synthesis with security probing"`, `"DO: Audit trajectory verifiers for Verification Transport across abstraction boundaries and attach lossless boundary provenance"`, `"DO: Run model-by-harness grids across multi-service delegation suites and separate infra retries, steering compliance, and reticent-user elicitation"`, and `"DO: Audit domain fine-tuned models against their matched base checkpoints across capability, knowledge-centric abstention, newly-answered accuracy, and shared-error commitment"`
  - [`adk-security-and-evaluation.md`](../rules/adk-security-and-evaluation.md) — `"DO: Gate production deployment on golden dataset trajectory validation in CI/CD"` and `"DO: Use multi-criteria rubrics for LLM-as-a-Judge rather than single scalar scores"`
  - [`recursive-improvement.md`](../rules/recursive-improvement.md) — `"DON'T: Assume multi-agent scaffolding is universally monotonic across model architectures"`
  - [`multi-agent-coordination.md`](../rules/multi-agent-coordination.md) — `"DON'T: Default to a fixed multi-agent topology"` and `"DO: Bound multi-agent routing diameter to two hops and preflight parallel tool-call batching and active-parameter floors before deploying peer relays"`
  - [`skill-system-design.md`](../rules/skill-system-design.md) — `"DO: Pre-inject deterministic analyzer outputs for open-weight models and resolve domain aliases server-side rather than exposing raw ISO-code MCP arguments"` and `"DO: Enforce fast-fail circuit breakers, output schema validation, and grounded-fulfillment gates for MCP tool faults"`
- **Spec Templates**:
  - [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Answer-type-routed outcome verifiers, diagnostic-only trajectory sequence metrics, and live-trace inventory grounding
  - [`adk-multi-agent-a2a.spec.md`](../specs/adk-multi-agent-a2a.spec.md) — Per-model `Google ADK` supervisor–sub-agent benchmarking and lossless numeric preservation across `Cross-agent Synthesis`
- **Related Skills**:
  - [`google-adk`](../skills/google-adk/SKILL.md) — Hierarchical `Google ADK` supervisor and `MCP` tool-agent patterns
  - [`mcp-hallucination-boundary-guards`](../skills/mcp-hallucination-boundary-guards/SKILL.md) — Grounding final answers in recorded `MCP` tool responses and distinguishing empty results from tool errors
  - [`necessary-tool-evidence-path`](../skills/necessary-tool-evidence-path/SKILL.md) — Evaluating whether multi-step tool calls extract required intermediate evidence rather than matching rigid call prefixes
  - [`paired-serving-substrate-mas-benchmarking`](../skills/paired-serving-substrate-mas-benchmarking/SKILL.md) — Controlling early-termination and serving confounds in multi-agent comparisons
- **Research Briefs**:
  - [`smartgridbench-mcp-transport-orchestration-benchmark.md`](smartgridbench-mcp-transport-orchestration-benchmark.md) — Orthogonal `MCP` transport vs. orchestration vs. evidence-guard trade-offs (`arXiv:2612.00963`)
  - [`multiverse-cross-harness-delegation-benchmark.md`](multiverse-cross-harness-delegation-benchmark.md) — `12` models $\times$ `5` harnesses cross-service `MCP` delegation variance (`arXiv:2611.31259`)
  - [`cyphermas-multi-agent-routing-reliability-benchmark.md`](cyphermas-multi-agent-routing-reliability-benchmark.md) — Contrasting `3B–5.1B`-active MoE multi-hop routing collapse against `>= 6.5B–13B`-active MoE `2`-hop hub performance (`arXiv:2611.33242`)
  - [`guardrail-erosion-domain-finetuned-abstention.md`](guardrail-erosion-domain-finetuned-abstention.md) — Why domain fine-tuned `4B–70B` checkpoints require matched capability and abstention audits (`arXiv:2611.08780`)
  - [`enterprise-analytics-agent-eval-framework-comparison.md`](enterprise-analytics-agent-eval-framework-comparison.md) — Full-trace vs. text-only vs. deterministic grading trade-offs (`arXiv:2611.14493`)

## Sources

- D'Ercole, R., Pillalamarri, K., Gmelich Meijling, E., Cocchiara, C. M., Vatsavai, R. R., & Longépé, N. (2026). *PhiLiveBench: Benchmarking LLMs in Agentic Frameworks for Earth Observation*. `arXiv:2612.03735` (`src:2612-03735v1`). Code: `https://github.com/Riccardo7-DS/agenticeoecosystem`.
