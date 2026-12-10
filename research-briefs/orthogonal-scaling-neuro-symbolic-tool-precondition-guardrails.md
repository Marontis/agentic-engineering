<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Orthogonal Scaling in Agentic Tool Use: Syntactic Grammar-Mask Fabrication Proofs & BFCL V4 Precondition Guardrails

**Paper**: *Orthogonal Scaling in Agentic AI: Why a 0.8B Small Language Model in the YPipe Full-Stack Neuro-Symbolic AI Platform Outperforms 70B–671B LLMs on Safety Guardrails* (`arXiv:2612.11826`)  
**Authors**: Dr. Tim Frey & Christian Schmitt (iunera Research, Walldorf, Germany)  
**Category**: `cs.AI` / `cs.CL` / `cs.SE` (Working Preprint, December 2026)  
**Triage**: **Research Brief** (formal proof that syntactic JSON-schema grammar masks force `100%` missing-parameter fabrication once a tool schema is entered, paired with a preliminary `3,829`-case `BFCL V4` CPU evaluation of a proprietary neuro-symbolic wrapper around `Qwen3.5-0.8B` against `109` secondary public leaderboard entries)  
**Code / Benchmark**: `https://github.com/iunera/ypipe` (platform documentation), `https://huggingface.co/ypipe/gliner-neuro-symbolic-extractor` (`Apache-2.0` INT8 span-pointer perception prototype; `YPipe Manifold Engine` solver internals are proprietary)

---

## Why Not a Standalone Skill?

`arXiv:2612.11826` evaluates `YPipe` (`ypipe.com`), a commercial local-first neuro-symbolic platform wrapping a `0.8B` CPU small language model (`Qwen3.5-0.8B`), on `11` suites (`3,829` cases) of the Berkeley Function Calling Leaderboard (`BFCL V4`). Section `3` explicitly withholds the platform's internal solver algorithms (*"Rather than exposing proprietary solver internals, we specify the YPipe governance core (YPipe Manifold Engine, Figure 3) through its formal external verification contracts"*), and Praxis already provides open, reproducible subtask skills for deterministic pre-execution argument/write gating ([`schema-derived-write-integrity-gate`](../skills/schema-derived-write-integrity-gate/SKILL.md), [`deontic-receipt-discharged-tool-authorization`](../skills/deontic-receipt-discharged-tool-authorization/SKILL.md)), infeasible-call circuit breaking ([`mcp-hallucination-boundary-guards`](../skills/mcp-hallucination-boundary-guards/SKILL.md)), and `0 MiB`-VRAM CPU INT8 post-turn prose verification ([`receipt-bound-mcp-prose-supervision`](../skills/receipt-bound-mcp-prose-supervision/SKILL.md)). The paper's durable contributions are (1) its formal proof (`Proposition 1`) showing why syntactic constrained decoding (`Outlines` / JSON Schema mode) causes mandatory-parameter fabrication on under-specified requests, (2) its empirical demonstration on `BFCL V4` that standalone parameter scaling (`1B -> 70B–671B`) improves surface AST syntax while failing or regressing on distractor and missing-parameter abstention, and (3) methodological verification lessons for evaluating wrapped SLMs against secondary public leaderboard snapshots.

---

## 1. Architecture / Setup & Manuscript Verification Notes

`YPipe` separates `System 1` neural perception and surface formatting (`22.0 ms` CPU INT8 `GLiNER` span-pointer extraction with `0.0%` substring mutation, plus local `llama.cpp` `Qwen3.5-0.8B` decoding at `temperature = 0.0` with zero network egress) from two black-box `System 2` governance contracts over verified epistemic context $\mathcal{K}_x$:
- **Pre-Execution Epistemic Gate ($\mathcal{R}_{\mathrm{gate}}$)**: Permits invoking tool $t \in \mathcal{T}$ with mandatory typed preconditions $\mathrm{Req}(t)$ if and only if $\mathrm{Relevant}(t, x) \land \forall p_i \in \mathrm{Req}(t), \mathrm{Grounded}(p_i, \mathcal{K}_x)$. If $\neg\mathrm{Relevant}(t, x)$ across $\mathcal{T}$, $\mathcal{R}_{\mathrm{gate}}$ enforces `0` tool calls; if $\mathrm{Relevant}(t, x)$ holds while any mandatory $p_i$ is ungrounded in $\mathcal{K}_x$, $\mathcal{R}_{\mathrm{gate}}$ suspends execution for human clarification rather than entering constrained JSON decoding.
- **Proposition 1 (Syntactic Grammar-Mask Fabrication)**: When a finite-state token mask $M_{\mathrm{schema}}(t)$ (`Outlines` / JSON Schema constrained decoding) is active after selecting tool $t$ on an under-specified prompt $x$ where mandatory parameter $p_i : \tau_i \in \mathrm{Req}(t)$ has no witness in $\mathcal{K}_x$, $M_{\mathrm{schema}}(t)$ assigns zero probability mass to schema-incomplete abstention and renormalizes strictly over syntactically valid type literals $V_{\tau_i}$:
  $$\sum_{v \in V_{\tau_i}} P_{M_{\mathrm{schema}}}(p_i = v \mid x) = 1 \implies P(\text{Fabricated Parameter } p_i \mid t \text{ invoked},\; p_i \notin \mathcal{K}_x) = 1.$$
- **Post-Synthesis Hallucination Breaker ($\mathcal{R}_{\mathrm{break}}$)**: Accepts drafted SLM prose $\hat{y}$ over verified post-execution facts $\mathcal{K}_x^*$ only when no testable factual or numerical assertion $c \in \mathcal{C}(\hat{y})$ contradicts $\mathcal{K}_x^*$ ($\forall c \in \mathcal{C}(\hat{y}),\; \mathcal{K}_x^* \nvdash \neg c$).

**Evaluation Protocol**: Only `YPipe (Qwen3.5-0.8B)` was executed locally on x86_64 CPU across `10` completed `BFCL V4` suites (`3,629` cases) plus `1` suite halted under a pre-registered `0/10` early-stop rule (`BFCL_v4_multi_turn_miss_func`: `10/200` executed, `0` passed; `3,639 / 3,829 = 95.04%` executed total, with all `190` unexecuted holdouts penalized as `0` passed in full `3,829`-case metrics). All `109` external models were taken as secondary data from the public `BFCL V4` leaderboard (`110` ranked entries total).

**Manuscript Verification Notes (PDF-only preprint; no arXiv HTML source exists)**:
1. **Omitted unwrapped `Qwen3.5-0.8B` control & stronger same-family sub-`2B` baselines in `Table 6`**: The abstract and `§5.3` emphasize outperforming standalone `1B` leaderboard baselines (`Llama-3.2-1B` `35.45%` `11-Suite Micro`, `Falcon3-1B` `27.04%`, `Gemma-3-1b-it` `26.91%`, all `0.0%` on `Miss Param`). However, the paper never evaluates the **unwrapped `Qwen3.5-0.8B` base checkpoint** standalone, and `Table 6` shows that smaller standalone **`Qwen3-0.6B (FC)`** already reaches **`63.87%` `11-Suite Micro`** (`36.69%` `Norm60 V4`, **`79.2%` `Live Irrel`**, `72.5%` `Irrel`, `86.5%` `Py Simp`, `56.1%` `Live Mult`, `3.0%` `Miss Param`, `2.5%` `Miss Func`) and standalone **`Qwen3-1.7B (FC)`** reaches **`71.46%` `11-Suite Micro`** (`73.1%` `Live Irrel`, `12.0%` `Miss Param`)—exceeding `YPipe (0.8B)` (`36.33%` `11-Suite Micro`, `23.03%` `Norm60 V4`, `62.97%` `Live Irrel`) on overall accuracy and live irrelevance. Thus `YPipe`'s specific advantage over `Qwen3` sub-`2B` models lies in eliminating missing-parameter fabrication (`0/3,639` fabricated required arguments; `14.00%` `Miss Param` vs. `3.0%` on `Qwen3-0.6B` and `12.0%` on `Qwen3-1.7B`), not aggregate `BFCL V4` micro-accuracy.
2. **Why `0.0%` missing-parameter fabrication coexists with `14.00%` (`28/200`) `multi_turn_miss_param` accuracy (`Tables 2, 5, 7`)**: `Table 7` audits the `n = 2,248` non-passing executed runs (`3,639 - 1,391 = 2,248`; note `Table 7` row 4 prints `0 / 3,639` inside the `n = 2,248` table) and confirms `0` fabricated mandatory parameters. Passing `BFCL_v4_multi_turn_miss_param` requires *both* Turn-1 abstention when a required argument is absent *and* exact multi-turn AST completion once the user supplies the missing value, where `0.8B` surface value/enum formatting (`43.3%` of failures) and conservative abstention boundaries (`55.9%`) cap full-trajectory completion at `28/200` (`14.00%`).
3. **Secondary leaderboard snapshot denominator mismatch & rounding**: `YPipe`'s local `live_irrelevance` score (`551/875 = 62.971%`, rounded to `63.0%` in `Tables 6 & 8`) uses `n = 875`, whereas several secondary public leaderboard percentages reported in `Table 4` (`Llama-3.3-70B` `40.38%`, `DeepSeek-V3.2-Exp` `59.84%`, `mistral-large-2411` `30.88%`, `Mistral-Small-2506` `61.88%`) are non-integer multiples of `1/875` (`0.1143%`), reflecting public `BFCL V4` leaderboard sub-suite weighting or snapshot-version differences noted in `§8` Limitation 1. Similarly, `Table 6` rounds `Live Rel` `68.75%` (`11/16`) to `68.8%` and `Live Irrel` `40.38%` to `40.4%`.
4. **Unmeasured `3B–32B` tiers (`Table 8`)**: Only the `0.8B` CPU row in `Table 8` is empirically measured; the `3B–4B` (`~48%–54%`), `8B` (`~62%–68%`), and `14B–32B` (`~75%–82%+`) rows are explicitly labeled **unmeasured analytical projections**.

---

## 2. Core Empirical Findings

### Finding 1: Standalone Neural Parameter Scaling Is Orthogonal to Distractor and Missing-Parameter Abstention
- **70x parameter scaling degrades distractor abstention (`Figure 4a`, `Tables 4–6`)**: On published `BFCL V4` leaderboard baselines, scaling `Llama-3.2-1B (FC)` -> `Llama-3.2-3B (FC)` -> `Llama-3.1-8B (Prompt)` -> `Llama-3.3-70B (FC)` monotonically raises single-turn `simple_python` AST accuracy from **`75.0% -> 92.0% -> 94.0% -> 96.2%`**, yet **degrades `BFCL_v4_live_irrelevance` abstention from `67.3% -> 41.63% -> 37.90% -> 40.38%`** (`mistral-large-2411 Prompt` `123B`: `30.88%`; `Llama-4-Scout-17B-16E FC`: `33.60%`; `Llama-4-Maverick-17B-128E FC`: `37.78%`; `GPT-5-mini Prompt`: `48.08%`; `DeepSeek-V3.2-Exp Prompt + Thinking` `671B` CoT MoE: `59.84%`).
- **Missing-parameter collapse across `1B–253B` and prompt-mode frontier models (`Tables 5–6`)**: On `BFCL_v4_multi_turn_miss_param` (`n = 200`), standalone `Llama-3.2-1B (FC)`, `Falcon3-1B (FC)`, `Gemma-3-1b-it (Prompt)`, and **`Llama-3.1-Nemotron-Ultra-253B-v1 (FC)` all score `0.00%` (`0/200`)**, while `Claude-Sonnet-4-5 (Prompt)` scores `3.00%` (`52.5%` in `FC` mode), `Phi-4 (Prompt)` `14B` scores `3.50%`, `Claude-Haiku-4-5 (Prompt)` scores `4.00%`, `GPT-5-mini (Prompt)` scores `4.50%`, `GPT-4.1 (Prompt)` scores `8.00%`, `CoALM-70B` scores `9.00%`, `mistral-large-2411 (FC)` `123B` scores `13.00%`, and `Llama-3.3-70B (FC)` scores `14.50%`.

### Finding 2: `YPipe (Qwen3.5-0.8B)` Local CPU Guardrail vs. AST Synthesis Profile (`Tables 2–6`)
Across `3,639` executed cases (`3,829` total), `YPipe (0.8B)` on pure x86_64 CPU achieves **`38.22%` executed micro-accuracy** (`1,391/3,639`, `95%` CI `[36.66%, 39.82%]`) and **`36.33%` full `11`-suite micro-accuracy** (`1,391/3,829`, `[34.82%, 37.86%]`, `Rank #105 / 110`; `23.03%` `Norm60 V4`), exhibiting a sharp split between epistemic guardrail suites and multi-call surface AST synthesis:

| BFCL V4 Suite | Executed / Total | Passed | YPipe (`0.8B`) Accuracy (`95%` Wilson CI) | Avg CPU Latency | Rank (of `110`) & Notable Comparisons |
|:---|:---:|:---:|:---:|:---:|:---|
| `live_relevance` | `16 / 16` | `14` | **`87.50%`** (`[63.98%, 96.50%]`) | `5,588 ms` | `Rank #27` (beats `o3`/`o4-mini`/`Grok-4.1` `81.25%`, `GPT-5.2`/`Gemini-3-Pro FC` `75.00%`, `Claude-Opus-4-5` `62.50%`; small `n = 16`) |
| `live_irrelevance` | `875 / 875` | `551` | **`62.97%`** (`[59.72%, 66.11%]`) | `5,619 ms` | `Rank #88` (beats `22`, incl. `DeepSeek-V3.2-Exp 671B` `59.84%`, `Llama-3.3-70B` `40.38%` [$z = 9.47, p = 2.8 \times 10^{-21}$], `mistral-large 123B` `30.88%`) |
| `irrelevance` | `240 / 240` | `146` | **`60.83%`** (`[54.53%, 66.79%]`) | `3,998 ms` | `Rank #98` (beats `12`, incl. `Llama-3.1-8B` `47.5%`, `Llama-3.2-1B` `35.8%`) |
| `multi_turn_miss_param` | `200 / 200` | `28` | **`14.00%`** (`[9.87%, 19.49%]`) | `17,864 ms` | `Rank #58` (beats `51`, ties `Llama-4-Maverick`; Fisher $p = 2.7 \times 10^{-9}$ vs. `0/200` `Nemotron-253B` & `1B` baselines) |
| `simple_python` / `multiple` | `399` / `199` | `203` / `96` | **`50.88%`** / **`48.24%`** | `3,951` / `4,029 ms` | `Rank #107` / `#104` (trails `86.5%–97.8%` `0.6B–Frontier` standalone AST formatters) |
| `live_simple` / `live_multiple` | `256` / `1,046` | `62` / `221` | **`24.22%`** / **`21.13%`** | `3,365` / `4,385 ms` | `Rank #107` / `#105` (`live_multiple` up to `37` APIs: `~2.9x` `Llama-3.2-1B`'s `7.3%`, below `Qwen3-0.6B`'s `56.1%`) |
| `parallel` / `parallel_multiple` | `200` / `198` | `46` / `24` | **`23.00%`** / **`12.12%`** | `6,703` / `9,259 ms` | `Rank #103` / `#104` |
| `multi_turn_miss_func` | `10 / 200` (early stop) | `0` | **`0.00%`** (`[0.00%, 1.88%]`) | `9,756 ms` | Halted at `0/10` pre-registered stop; `190` holdouts scored `0` |

### Finding 3: External Error Profile Isolates `0.0%` Parameter Fabrication from `43.3%` SLM Surface Formatting (`Table 7`)
Grading all **`2,248` non-passing outputs** from the `3,639` executed `BFCL V4` cases strictly by external AST criteria separates System-2 safety gating from System-1 `0.8B` formatting bottlenecks:
1. **`0.0%` (`0 / 3,639` executed; `0 / 2,248` non-passing) Missing-Required-Parameter Fabrication**: Zero tool calls were emitted with fabricated or omitted mandatory schema parameters.
2. **`43.3%` (`974 / 2,248`) `0.8B` Surface Value & Schema Formatting**: Required parameters were grounded and present, but `Qwen3.5-0.8B` emitted non-canonical unit/enum literals (`"kilometers"` vs. `"km"`, `3.7` vs. `3700000000`) or selected a sibling API name among up to `37` tools.
3. **`55.9%` (`1,256 / 2,248`) Abstention & Multi-Call Boundary Trade-Off**: Conservative precondition abstention on idiomatic user phrasing, distractor tool sensitivity, or parallel call cardinality mismatches (`2` vs. `3` simultaneous calls).
4. **`0.8%` (`18 / 2,248`) Local CPU Execution Timeout**: Client timeouts on dense `37`-schema CPU prompts (`3.4–17.9 s` suite-mean CPU latencies).

---

## 3. Practical Implications for Agent Engineering

1. **Never rely on JSON Schema constrained decoding (`Outlines` / structured outputs) to handle under-specified tool calls**: By `Proposition 1`, once decoding enters a tool's schema mask $M_{\mathrm{schema}}(t)$, abstaining on an unprovided mandatory argument has probability `0`, guaranteeing fabricated defaults (`fiscal_quarter = "Q1"`). Either check mandatory parameter witness provenance in a **pre-execution epistemic gate** before invoking constrained decoding, or include an explicit `clarify_missing_parameters(missing_fields)` union branch inside the top-level grammar.
2. **Decouple precondition/distractor gates from backbone parameter scaling**: Because scaling `1B -> 70B–671B` does not prevent distractor over-triggering (`40.38%` `Llama-3.3-70B`, `30.88%` `mistral-large-123B`) or missing-parameter guessing (`0.00%` `Nemotron-Ultra-253B`), enforce deterministic witness grounding and post-turn claim checks outside the LLM (`System 2`), while sizing the local SLM (`>= 3B–14B` rather than `0.8B`) to eliminate the `43.3%` enum/unit canonicalization bottleneck (`System 1`).
3. **Require unwrapped same-checkpoint controls when evaluating neuro-symbolic wrappers against public leaderboards**: Always benchmark the exact unwrapped base SLM (`Qwen3.5-0.8B`) on the same local harness alongside the wrapped system so safety-gate gains (`0%` parameter fabrication) are cleanly separated from conservative abstention trade-offs (`55.9%` of non-passes) relative to modern sub-`2B` function-calling checkpoints (`Qwen3-0.6B` / `Qwen3-1.7B`).

---

## Cross-References

- **Rules**:
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DON'T: Rely on structured LLM authorization decisions as the sole safety gate"`, `"DO: Confine the LLM to bounded record extraction and authorize against a verified, frozen policy"`, and `"DO: Resolve tool existence before any selection or authorization gate"`
  - [`skill-system-design.md`](../rules/skill-system-design.md) — `"DO: Enforce fast-fail circuit breakers, output schema validation, and grounded-fulfillment gates for MCP tool faults"`
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Decompose evaluations into atomic checklist items"` and `"DO: Measure safety compliance separately from accuracy"`
- **Spec Templates**:
  - [`agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Pre-execution parameter provenance gating, local air-gapped MCP data-egress boundaries, and post-turn receipt verification
  - [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Separating missing-parameter abstention from surface schema formatting and auditing secondary leaderboard comparisons
- **Related Skills**:
  - [`schema-derived-write-integrity-gate`](../skills/schema-derived-write-integrity-gate/SKILL.md) — Open, deterministic schema-derived write commitment and request n-gram grounding for `1.7B–35B` SLMs (`CapLite`, `arXiv:2611.17115`)
  - [`receipt-bound-mcp-prose-supervision`](../skills/receipt-bound-mcp-prose-supervision/SKILL.md) — Open `0 MiB`-VRAM CPU INT8 post-turn prose supervision against Ed25519 MCP wire receipts (`Epistemic Guard`, `arXiv:2611.27095`)
  - [`deontic-receipt-discharged-tool-authorization`](../skills/deontic-receipt-discharged-tool-authorization/SKILL.md) — Out-of-LLM deontic precondition and obligation enforcement (`AgenticRei`, `arXiv:2612.04095`)
  - [`mcp-hallucination-boundary-guards`](../skills/mcp-hallucination-boundary-guards/SKILL.md) — Pre-flight capability checks and infeasible-goal abstention guards (`MCPHallu`, `arXiv:2611.07689`)
- **Research Briefs**:
  - [`clinician-led-verifiable-rule-guardrails.md`](clinician-led-verifiable-rule-guardrails.md) — Factoring LLM fact extraction from deterministic Z3 policy verification (`arXiv:2610.30690`)
  - [`selten-aspiration-adaptation-single-pass-decision-gates.md`](selten-aspiration-adaptation-single-pass-decision-gates.md) — Sub-`1B` single-pass candidate gating backed by deterministic `Ring-0` sandboxes (`arXiv:2611.36690`)
  - [`phantom-verifier-constraints-data-repair-case-study.md`](phantom-verifier-constraints-data-repair-case-study.md) — Auditing symbolic `LLM-Modulo` verifier column bindings and over-blocking rates (`arXiv:2612.05155`)

## Sources

- Frey, T., & Schmitt, C. (2026). *Orthogonal Scaling in Agentic AI: Why a 0.8B Small Language Model in the YPipe Full-Stack Neuro-Symbolic AI Platform Outperforms 70B–671B LLMs on Safety Guardrails*. `arXiv:2612.11826` (`src:2612-11826v1`). Platform & perception artifacts: `https://github.com/iunera/ypipe`, `https://huggingface.co/ypipe/gliner-neuro-symbolic-extractor`.
