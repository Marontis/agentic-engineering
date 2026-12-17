<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Reliability Must Be A Protocol-Level Requirement of the Agentic Web: False-Commitment Audit of Stateless MCP vs. Session-Stateful Execution-Oracle Contracts

**Paper**: [arXiv:2612.16953](https://arxiv.org/abs/2612.16953) (Submitted 2026-12-10 / 2026-12-11)  
**Authors**: Vishesh Narayan, Faizan Wajid, Ashok Agrawala (`Ashok Agarwala` in manuscript title block) (University of Maryland, College Park)  
**Category**: Multi-Agent & Tool Protocol Reliability / Execution-Gated Commit Governance  
**Triage**: Research Brief + Rule Contribution (`output/rules/skill-system-design.md`, cross-referenced to `output/rules/multi-agent-coordination.md`)  
**Code / Benchmark**: Anonymous artifacts at `https://anonymous.4open.science/r/ACP-EB2F/`

---

## Why Not a Standalone Skill?

The authors explicitly characterize the **Agent Contract Protocol (`ACP`)** (`§1`, `Appendix C`) as a concrete illustrative vehicle demonstrating three protocol-level properties—session continuity (`HELLO` $\to$ `SessionID`), typed semantic error signaling (`ERROR_OBJECT`), and independent pre-commit execution verification (`BEGIN_TASK` / `END_TASK` gated by a deterministic execution oracle writing `COMMITTED` or `ABORTED` to a Central Contract Store `CCS`)—rather than a novel standalone algorithm. The Praxis skill library already covers subtask-level obligation and receipt gating at handoff and MCP boundaries via [`obligation-tiered-handoff-verification`](../skills/obligation-tiered-handoff-verification/SKILL.md), [`deontic-receipt-discharged-tool-authorization`](../skills/deontic-receipt-discharged-tool-authorization/SKILL.md), and [`receipt-bound-mcp-prose-supervision`](../skills/receipt-bound-mcp-prose-supervision/SKILL.md).

This paper's distinct engineering value lies in its **controlled false-commitment audit (`FCR = FP / (FP + TP)`)** comparing stateless request–response `MCP` against session-stateful oracle-gated commits across `4` benchmarks (`APPS`, `InterCode-Spider`, preliminary `SWE-bench Verified`, `TravelPlanner`) and an `11`-scenario noise sweep ($\varepsilon \in [0.0, 1.0]$), its **multi-step $(1 - \varepsilon)^k$ compounding analysis and compute break-even threshold ($K \ge 5$ at $\varepsilon = 0.4$, $K \ge 2$ at $\varepsilon = 0.8$)**, and its **negative formalizability boundary**: replacing a deterministic execution oracle with an LLM-as-judge commit gate degrades `ACP` to `FCR = 0.333` (worse than `MCP`'s `0.000` on that slice) at `23–32x` token overhead.

---

## 1. Protocol Comparison, Experimental Setup & Manuscript Verification Notes

### Stateless `MCP` vs. Session-Stateful `ACP`

In stateless request–response tool invocation (`MCP`), any syntactically valid HTTP `200 OK` JSON response is indistinguishable at the wire level from a semantically sound task result (`status-code conflation`), retries lack a protocol-native `SessionID` linking corrective rounds to failed preconditions, and no protocol-level commit boundary separates candidate output emission from downstream state commitment. `ACP` enforces three primitives inside a `5`-phase session lifecycle (`HELLO` $\to$ `CAPABILITY_ADS` / `CONTRACT_ACCEPT` $\to$ `BEGIN_TASK` / `ERROR_OBJECT` / `END_TASK` $\to$ `CLOSE_SESSION`, `Table 1`):

1. **Session Continuity**: A handshake-minted `SessionID` binds capabilities, structured fault history, and retry budgets (capped at `3` execution retries and `3` negotiation rounds) across turns.
2. **Typed Error Signaling (`ERROR_OBJECT`)**: Semantic faults return structured fields (`error_code`, `failed_constraint`, `severity`, `recoverable`, `context`) rather than unstructured string payloads inside a `200 OK` envelope.
3. **Independent Deterministic Execution-Oracle Pre-Commit Gate**: An external deterministic oracle (sandboxed `subprocess` test suite on `APPS`/`SWE-bench`, SQLite query result-set equivalence on `InterCode-Spider`, deterministic `8`-rule hard-constraint checker on `TravelPlanner`, and field-level semantic assertions on the `11`-scenario synthetic sweep) evaluates candidate outputs *before* the Central Contract Store (`CCS`) transitions the contract to `COMMITTED`; exhausted retries transition terminally to `ABORTED`.

All controlled experiments use matched model decoding (`temperature = 0.3`, `max_tokens = 2,048`, deterministic trial seeds `42 + trial + hash(scenario)`), with controlled semantic corruption rate $\varepsilon$ capped at **at most `1` semantic fault event per session** (`§3.1`) so retries test recovery rather than unbounded noise resampling.

### Manuscript Verification & Internal Discrepancy Notes

Cross-checking the full LaTeXML HTML against the `21`-page PDF surfaced six internal accounting and formatting discrepancies that downstream citations must keep explicit:

1. **Author surname spelling**: arXiv metadata records the third author as `Ashok Agrawala`, whereas the HTML and PDF title blocks typeset `Ashok Agarwala`.
2. **`PDF Fig. 1` vs. `Table 2` model count on `InterCode-Spider` ($\varepsilon = 0.4$)**: `Table 2` and the `Fig. 1` caption state `"three model families (1,440 total trials)"` (`gpt-4o-mini`, `claude-haiku-4-5`, `gemini-2.5-flash` at `480` trials each across $\varepsilon \in \{0.0, 0.2, 0.4, 0.6\}$), but the rendered `PDF Fig. 1` bar chart plots a **fourth model, `GPT-4o`** (`ACP FCR = 0.000, TCR = 0.683`; `MCP FCR = 0.417, TCR = 0.583`).
3. **`§3.1` prose FCR range conflation**: `§3.1` states `"MCP's FCR is 0.27–0.47 across the three model families at \varepsilon = 0.4"`, conflating `Table 2`'s $\varepsilon = 0.4$ range (`0.267–0.400`) with `Table 7`'s `Claude Haiku 4.5` $\varepsilon = 0.6$ cell (`0.467`).
4. **`Table 3` mixed-model/mixed-noise baseline & ablation layout**: `Table 3` combines framework baselines (`MCP`, `Self-Refine`, `LLM-as-Judge + Retry`) and `ACP (full)` run on `Claude Haiku` at $\varepsilon = 0.4$ (`30` trials) with protocol ablations (`ACP - oracle`, `ACP - typed errors`, `MCP + oracle + retry`) run on `gpt-4o-mini` at $\varepsilon = 0.2$. Furthermore, `Appendix B` (`p. 19`) attributes `TCR = 0.855` at $\varepsilon = 0.2$ to `"full ACP"` when quoting a `20`-point typed-error recovery gap over `0.655` (`ACP - typed errors`), whereas `Table 3` prints `0.855` on the `MCP + oracle + retry` row (`426` tokens).
5. **`PDF Fig. 7` embedded plot title mismatch**: `PDF Fig. 7` is captioned as `InterCode-Spider` (`480` trials, `gpt-4o-mini`), matching `Table 6` on `FCR`/`TCR`, but its embedded figure header reads `"Controlled Noise Sweep 880 Trials, 11 Scenarios"` and plots `Commit Rate = 0.992–1.000`.
6. **Residual draft notes in `References`**: Several bibliography items retain author draft annotations (e.g., `"The baseline for your Section 4.2 evaluation"`).

---

## 2. Core Empirical Findings

### Summary Table: Single-Step & Ablation Results (`Tables 2–3, 5–8`, `Fig. 10`)

| Benchmark / Condition | Model & Noise ($\varepsilon$) | `MCP` `FCR` | `ACP` `FCR` | `MCP` `TCR` | `ACP` `TCR` | Mean Tokens (`MCP` / `ACP`) |
|:----------------------|:------------------------------|:------------|:------------|:------------|:------------|:----------------------------|
| `InterCode-Spider` (`480` trials/model) | `gpt-4o-mini`, $\varepsilon = 0.4$ (`0.0..0.6` sweep) | `0.392` (`0.158–0.433`) | **`0.000`** | `0.608` (`0.842–0.567`) | `0.083` (`0.100–0.083`) | `462` / `3,572` (`Table 6`) |
| `InterCode-Spider` (`480` trials/model) | `claude-haiku-4-5`, $\varepsilon = 0.4$ (`0.0..0.6` sweep) | `0.400` (`0.050–0.467`) | **`0.000`** | `0.600` (`0.950–0.533`) | **`0.900`** (`0.633–0.917`) | `838` / `4,832` (`Table 3`) |
| `InterCode-Spider` (`480` trials/model) | `gemini-2.5-flash`, $\varepsilon = 0.4$ | `0.267` | **`0.000`** | `0.733` | `0.700` | — (`Table 2`) |
| `InterCode` Baselines (`30` trials) | `claude-haiku-4-5`, $\varepsilon = 0.4$: `Self-Refine` / `LLM-Judge+Retry` | `0.100` / `0.167` | **`0.000`** (`ACP`) | `0.900` / `0.833` | **`0.900`** (`ACP`) | `2,450` / `3,172` vs. `4,832` |
| `InterCode` Ablations | `gpt-4o-mini`, $\varepsilon = 0.2$: `ACP - oracle (schema-only)` | `0.615` (ablated `ACP`) | **`0.000`** (`- typed err` / `MCP+oracle`) | — | `0.527` vs. `0.655` / `0.855` | `2,489` / `3,168` / `426` |
| `APPS` (`40` probs: `20` intro, `8` med, `12` comp) | `gpt-4o-mini`, $\varepsilon = 0.0..0.6$ | `0.667–0.750` (`1.000` commit) | **`0.000`** | `0.250–0.333` | `0.250` / `0.375` / `0.167` | — (`Table 5`) |
| `SWE-bench Verified` ($n = 3$, preliminary) | `gpt-4o-mini`, $\varepsilon = 0.0$ (`0` injected faults) | **`1.000`** (`100%` wrong commit) | **`0.000`** (`100%` `ABORTED`) | `0.000` | `0.000` (`4.0` retries) | `786` / `9,449` (`Table 8`) |
| `TravelPlanner` (`180` trials, `8` hard rules) | `gpt-4o-mini`, $\varepsilon = 0.0..0.6$ | **`0.800–1.000`** (`15–35` violations/plan) | **`0.000`** (`100%` `ABORTED`) | `0.000` | `0.000` | — (`§3.2`, `Fig. 10`) |

### Summary Table: Multi-Step Cascading & Cost Scaling (`Tables 4, 9–11`)

| Pipeline / Sweep | Step Depth & Noise | `MCP` Yield / `FCR` | `ACP` Yield / `FCR` | Relative Advantage / Cost Scaling |
|:-----------------|:-------------------|:--------------------|:--------------------|:----------------------------------|
| `4`-Step Codegen (`10` trials/cell, `Table 4`) | $k = 4$, $\varepsilon = 0.2 / 0.4 / 0.6$ | `0.300 / 0.200 / 0.100` yield | **`1.000 / 0.900 / 1.000`** yield | Tracks $(1-\varepsilon)^k$ on `MCP`; **`+90` pp (`10x`)** at $k=4, \varepsilon=0.6$ |
| `InterCode` Chained SQL (`960` trials, `Table 11`) | $k = 2$, $\varepsilon = 0.4 / 0.6$ | `0.300 / 0.233` yield | **`0.600 / 0.700`** yield | **`2.0x / 3.0x`** end-to-end yield (`ACP` `FCR = 0.000` at every step) |
| `InterCode` Chained SQL (`960` trials, `Table 11`) | $k = 3$, $\varepsilon = 0.4 / 0.6$ | `0.167 / 0.100` yield | **`0.367 / 0.533`** yield | **`2.2x / 5.3x`** end-to-end yield |
| `11`-Scenario Synthetic Sweep (`585` trials/proto, `Tables 9–10`) | $\varepsilon = 0.0 \to 0.4 \to 0.8 \to 1.0$ | `FCR`: `0.000 -> 0.445 -> 0.836 -> 1.000` | `FCR`: **`0.000`** across all $\varepsilon$ | Raw tokens `13.6x–16.5x`, but **effective tokens/correct commit shrinks to `2.7x` (`8,231` vs. `3,072`) at $\varepsilon = 0.8$** ($\infty$ for `MCP` at $\varepsilon = 1.0$) |
| Pipeline Total Compute Break-Even (`§3.5`, `Fig. 6`) | Chain length $K$ at $\varepsilon = 0.4$ / $\varepsilon = 0.8$ | Exponential wasted downstream work | Bounded step-local retry | **`ACP` consumes less total pipeline compute at $K \ge 5$ ($\varepsilon = 0.4$) and $K \ge 2$ ($\varepsilon = 0.8$)** |

### Key Findings

1. **Structural elimination of false commitments (`0.000` FCR) and capability-conditioned recovery**: Across every evaluated benchmark, model family, and noise level $\varepsilon \in [0.0, 1.0]$, deterministic pre-commit execution gating held `ACP` `FCR` at **`0.000`**, whereas stateless `MCP` exhibited `FCR` scaling linearly at `0.95–1.11x` $\varepsilon$ on the synthetic sweep (`0.191` at $\varepsilon=0.2$ to `1.000` at $\varepsilon=1.0$) and **`0.667–1.000` even at $\varepsilon = 0.0$** whenever intrinsic task difficulty exceeded model capability (`APPS`, `SWE-bench`, `TravelPlanner`). When the model could interpret structured `ERROR_OBJECT` diagnostics (`claude-haiku-4-5`), `ACP` simultaneously raised `InterCode-Spider` `TCR` from `0.600` to **`0.900`** at $\varepsilon = 0.4$ (`0.917` at $\varepsilon = 0.6$, `Table 7`); when SQL generation capacity was weak (`gpt-4o-mini`, `0.083–0.100` `ACP` `TCR` in `Table 6`), `ACP` converted silent data-corrupting commits into explicit `ABORTED` states rather than fabricating capabilities.
2. **Schema validation alone and LLM self-evaluation cannot substitute for an independent deterministic oracle**: Removing the execution oracle while retaining `ACP`'s JSON schema checks and session negotiation (`ACP - oracle`, `Table 3`) caused `FCR` to jump to **`0.615`** at $\varepsilon = 0.2$—confirming that semantically corrupted tool responses routinely satisfy output schemas. Agent-side `Self-Refine` (`FCR = 0.100`) and `LLM-as-Judge + Retry` (`FCR = 0.167`) at $\varepsilon = 0.4$ reduced but could not eliminate false commitments because the generator and LLM judge share blind spots on plausible-looking wrong query results.
3. **Step-local recovery breaks exponential multi-step $(1 - \varepsilon)^k$ failure compounding and amortizes token overhead**: Because `MCP` commits corrupted intermediate outputs silently, $k$-step pipeline yield decays approximately as $(1 - \varepsilon)^k$ (`0.100` at $k = 4, \varepsilon = 0.6$ on `4`-step codegen and $k = 3, \varepsilon = 0.6$ on chained SQL), whereas step-local `ACP` verification + retry preserved **`1.000`** (`4`-step codegen) and **`0.533` (`5.3x`)** (`3`-step SQL) yield. While single-call raw token usage is `13.6x–16.5x` higher on the synthetic sweep (`6,783` vs. `500` tokens at $\varepsilon = 0.0$, `Table 10`)—and `MCP` spends virtually identical tokens (`~477–515`) on right and wrong commits—effective cost per *correct* commitment narrows to **`2.7x`** at $\varepsilon = 0.8$ (`8,231` vs. `3,072` tokens) and total end-to-end pipeline compute turns net-favorable for `ACP` at **`K >= 5` ($\varepsilon = 0.4$) and `K >= 2` ($\varepsilon = 0.8$)**.
4. **Hard formalizability boundary against LLM-as-judge commit gates (`Limitations`, `p. 11`)**: On tasks lacking deterministic machine-checkable postconditions, substituting an LLM-as-judge inside `ACP`'s commit gate degraded `FCR` to **`0.333`** (worse than `MCP`'s `0.000` on the same slice) while inflating token consumption **`23–32x`**, establishing that pre-commit protocol gates must only be wired to deterministic oracles.

---

## 3. Practical Implications for Agent Engineering

- **Separate transport/schema health from semantic commit readiness**: Pair fast-fail transport circuit breakers and Pydantic/JSON output-schema checks with an explicit `BEGIN_TASK` / `END_TASK` deterministic oracle gate before committing irreversible state transitions or forwarding artifacts down a $K$-step chain; schema-only checks leave `0.615` `FCR` under `20%` semantic corruption.
- **Return typed `ERROR_OBJECT` diagnostics inside `SessionID`-bound retry loops (`<= 3` retries)**: Expose `failed_constraint` and `recoverable` fields on semantic oracle rejections so capable models (`Claude Haiku 4.5`) can repair faults in-session (`+20` pp `TCR` over untyped error strings in `Table 3` / `Appendix B`), and transition exhausted retries cleanly to `ABORTED` so orchestrators trigger fallback routing rather than downstream corruption.
- **Never wire an LLM-as-judge into a hard pre-commit retry loop**: Restrict `ACP`-style retry-until-commit gates strictly to domains with deterministic execution oracles (test suites, SQL/invariant assertions, SMT/constraint checkers); on open-ended tasks without deterministic postconditions, prefer human step-up confirmation or single-pass abstaining provenance checks rather than burning `23–32x` tokens on a `0.333`-`FCR` LLM commit judge.

---

## Cross-References

- **Rules**: [`skill-system-design.md`](../rules/skill-system-design.md) (`"DO: Enforce fast-fail circuit breakers, output schema validation, and grounded-fulfillment gates for MCP tool faults"` and proposed session-stateful deterministic execution-oracle commit rule); [`multi-agent-coordination.md`](../rules/multi-agent-coordination.md) (`"DO: Decompose agent handoffs into tiered precommit and post-output verification obligations while seeding mandatory platform safety constraints"`).
- **Skills**: [`obligation-tiered-handoff-verification`](../skills/obligation-tiered-handoff-verification/SKILL.md), [`deontic-receipt-discharged-tool-authorization`](../skills/deontic-receipt-discharged-tool-authorization/SKILL.md), [`receipt-bound-mcp-prose-supervision`](../skills/receipt-bound-mcp-prose-supervision/SKILL.md), [`stop-and-ship-verifier-forfeiture-audit`](../skills/stop-and-ship-verifier-forfeiture-audit/SKILL.md).
- **Research Briefs**: [`orthogonal-scaling-neuro-symbolic-tool-precondition-guardrails.md`](orthogonal-scaling-neuro-symbolic-tool-precondition-guardrails.md).

---

## Sources

- Narayan, V., Wajid, F., & Agrawala, A. (`Agarwala, A.` in manuscript) (2026). *Reliability Must Be A Protocol-Level Requirement of the Agentic Web*. arXiv:2612.16953 (`src:2612-16953v1`).
