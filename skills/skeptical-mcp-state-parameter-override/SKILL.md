---
name: skeptical-mcp-state-parameter-override
description: >
  Harden Model Context Protocol (MCP) tool boundaries against LLM parameter
  omission, placeholder fabrication, silent wrong-backend default routing, and
  history-induced zero-tool outcome fabrication by stripping and injecting
  session identity server-side, overriding routing parameters from authoritative
  session state after lookup-key ownership checks, withholding multi-turn chat
  history on tool-grounded turns, scrubbing sensitive metadata before LLM
  ingestion, and stamping outcome-tiered trust labels with deterministic templates.
source: "arXiv:2611.36609"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Skeptical MCP Tool-Boundary State Completion and Parameter Override

## When to Use

Use this procedure when exposing multi-step, stateful, cryptographic, or multi-backend workflows through Model Context Protocol (`MCP`) tools—such as zero-knowledge proof pipelines (`submit -> status -> download -> verify`), asynchronous cloud/CI job runners, clinical/financial analytics engines, or tenant-bound enterprise services—where:
- The LLM serves strictly as a **natural-language intent interpreter**, while precise backend selectors (circuit/service/port types), principal identifiers (`user_id`), commitment hashes, nonces, and job lineage (`job_id`) must maintain exact semantic and cryptographic fidelity across turns.
- Casual follow-up requests (`"Check my status"`, `"Download my proof"`, `"Verify my proof"`) routinely omit lookup keys or backend-routing parameters, causing naive hardcoded defaults to silently query the wrong backend port or generate valid artifacts for the wrong computation.
- Sensitive execution metadata (dataset commitment hashes, internal account UUIDs, job identifiers) or prior-turn success transcripts risk either **leaking to external LLM providers** or **inducing zero-tool outcome fabrications** on subsequent turns.

**Do NOT use when:**
- Callers or external documents are **actively adversarial** (direct/indirect prompt injection or rogue-principal escalation): this pattern assumes a fallible, non-adversarial LLM and must be paired with [`mcp-zero-trust-tool-authorization`](../mcp-zero-trust-tool-authorization/SKILL.md), [`principal-context-permission-intersection`](../principal-context-permission-intersection/SKILL.md), or [`schema-derived-write-integrity-gate`](../schema-derived-write-integrity-gate/SKILL.md) under untrusted inputs.
- Target open-weight checkpoints (`<= 27B`) cannot reliably invoke tools over `MCP` (`45.2%` silent rate in `arXiv:2611.19439`, `"DO: Pre-inject deterministic analyzer outputs for open-weight models and resolve domain aliases server-side rather than exposing raw ISO-code MCP arguments"` in [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md)): server-side fallbacks never fire if the model asks the user in prose without calling the tool (`Mistral 24B` `10/10` download turns).
- You need post-turn verification of **free-form assistant prose** across arbitrary local `stdio` file/git/shell tools where deterministic response templates are too rigid: use `receipt-bound-mcp-prose-supervision` (`Epistemic Guard`, `arXiv:2611.27095`).

## Core Insight

Standard `MCP` schemas delegate parameter supply to the LLM and either reject missing fields or fall back to plausible defaults. Across **more than `6,000` query executions** (`82`-query benchmark: `75`-query primary ablation $\times$ `5` runs = `375` records per model-configuration across `Configs A, B, C, D, A*` on `Qwen 3 32B`, `Mistral Small 3.2 24B`, and `Llama 3 8B`, plus `Config B` error-recovery sweeps on `Qwen 2.5 72B` and `Qwen 3 235B-A22B` and `210` `7`-query verification records) over the `CoSMeTIC` multi-circuit `zkSNARK` framework (`KS`, `LRT`, `logistic_accuracy` provers on separate ports; `arXiv:2611.36609`), Shanto and Ramanan demonstrate that **correctness lives at the tool boundary, not in model size or honesty**:
1. **Plausible hardcoded defaults are worse than no default (`Completion` vs. `Override` vs. `No-Default`)**: When `check_status` defaulted omitted `proof_type` parameters to `logistic_accuracy` (`Config B`), **`267` status turns** (`68` `Qwen 3 32B`, `70` `Llama 3 8B`, `60` `Mistral 24B`, `69` `Qwen 2.5 72B`) routed existing jobs to the wrong prover port and received `HTTP 404`. Models stopped after **`1` call in `252 / 267` (`94.4%`)** cases (`0 / 199` retries on `Llama`, `Mistral`, and `Qwen 2.5 72B`) and **falsely denied the job existed in `102 / 252` (`40.5%`)** replies (`48` `Qwen 3 32B`, `54` `Mistral`). By contrast, `verify_proof`—which defined **no default**—produced **`0 / 24` wrong-port `404`s and `0` false `PASSED` verdicts** in `Config B`, and resolving stored `proof_type` from Redis (`B5`, `Config C`) eliminated **`198 -> 0` (`100%`)** missing-type wrong-port errors across all `3` primary models (`78/88 -> 10/86` expected control `404`s on `Qwen 3 32B`), cutting status tool calls from **`1.44` to `1.00`/turn** and mean latency from **`16.6 s` to `12.4 s` (`-25.3%`)**.
2. **Server-side state + deterministic templates lift task completion by `+22.8` to `+23.3` pp across all three model families (`Table VII`)**: End-to-end task completion rose from **`70.2%` (`Config A`) $\to$ `84.5%` (`B`) $\to$ `90.3%` (`C`) $\to$ `93.0%` (`Config D`, `+22.8` pp; `65.2% -> 88.3%` [`+23.1` pp] excluding the `21` reference-job queries)** on `Qwen 3 32B` (`47.5% -> 93.0%` on the `43` login-required queries; `20.0% -> 93.8%` on `Source 6` multi-step workflows; **`5 / 5` (`100%`)** full `prove -> status -> download -> verify` lifecycles in `Configs C–D` vs. `0 / 5` in `A–B`), from **`65.1%` $\to$ `88.4%` (`+23.3` pp)** on `Mistral 24B`, and from **`54.9%` $\to$ `78.1%` (`+23.2` pp)** on `Llama 3 8B`, while tool selection (`86.3%–89.0%` `Qwen`, `79.4%–82.0%` `Mistral`, `74.1%–77.8%` `Llama`) remained model-bound.
3. **Prior success in chat history triggers zero-tool fabrications (`B1`), and flawed graders invert model rankings (`§V-D, §V-F`)**: All **`7` fabricated outcomes** across all `24` result files (`5 / 10` `Llama` downloads and `2 / 5` `Mistral` repeats, `0` on `Qwen 3`) occurred in **`Config A*`**—the sole configuration combining retained chat history with prior successful turns to imitate—and **`5 / 7`** passed keyword-substring task completion! Meanwhile, a naive single-call faithfulness grader misranked `Qwen 3 32B` (`83.8%` in `Config B` vs. **`100.0%`** under the multi-call negation-aware grader, `150 / 151` hand-label agreement).

*Manuscript verification notes (`_html.txt` and `_pdf.txt` match on all `10` tables)*: (a) The Abstract writes `"settling at 93% across for Qwen family of models"`, whereas `93.0%` is specifically `Qwen 3 32B` in `Config D` (`Qwen 2.5 72B` and `Qwen 3 235B-A22B` ran only in `Config B`); (b) `§I` bullet `2` says `"20 labeled decisions and two toggled behaviors"`, whereas `Table I` and `§IV-B` toggle **`5` labeled decisions (`A3, B1, B4, B5, B6`)** plus `2` non-decision experiment flags (`Identity in prompt` in `A*` and `Deterministic templates` in `D`); (c) `§IV-C`/`§VI-E` note reference jobs stayed queued for `Mistral 24B`, `Qwen 2.5 72B`, and `Qwen 3 235B`, while `§V-D` cites `Qwen 3 235B` retrying `6/19` `404`s during its `"single complete run"` (`1` completed `75`-query sweep, omitted from `Table VI`'s `4`-model sum `68+70+60+69=267`); and (d) `§III-C` defines `4` `C1` trust labels (`[Backed by CoSMeTIC prover]`), while `§V-C` and `Table VIII` confirm the evaluated logs emitted only two labels and printed capital-`O` `[Backed by COSMeTIC prover]` even on `252` `HTTP 404` failures.

## Step-by-Step Procedure

### Step 1: Strip Model-Supplied Principal Claims and Cryptographic Commitments at the MCP Interceptor (`A1–A4`, `B7`, `D1–D2`)

Treat the LLM as untrusted for identity, cryptographic randomness, and commitment hashes:
1. **Lock sessions and overwrite `user_id` at a pre-tool interceptor (`A3`, `D1`)**: Bind each session ID to its first authenticated principal in server-side storage (`D1`). On every `MCP` tool call, strip any `user_id` or account argument emitted by the model and inject the authenticated session identity before dispatch. Never rely on model-supplied identity (`300` omitted + `20` fabricated placeholder calls in `Config A`) or system-prompt identity injection (`Config A*`, which leaks user IDs to external LLM providers on every turn without server validation).
2. **Remove nonces, hashes, and per-backend payload assembly from the model's parameter space (`A1`, `A2`, `A4`, `B7`, `D2`)**:
   - Normalize natural-language circuit/service aliases (`"ks"`, `"kolmogorov"` $\to$ canonical enum `KS`) deterministically (`A1`) and assemble backend-specific auxiliary structures (e.g., `LRT`'s `smt_list`) in server code (`A4`).
   - Generate a **fresh cryptographic nonce per submission request** on the server (`A2`; avoid static default nonces in production so repeated submissions maintain unique commitments).
   - Resolve participant/dataset commitment hashes directly from an admin-synced backend store (`PostgreSQL`, `B7`, disabling public hash-write endpoints `D2`) rather than passing raw hashes through chat turns.

### Step 2: Pair Stateless Per-Turn LLM Context With Authoritative Session-State `Override` and `No-Default` Validation (`B1–B6`)

Eliminate multi-turn imitation hallucinations while preserving seamless multi-step continuity (`submit -> status -> download -> verify`):
1. **Withhold prior multi-turn chat history on tool-grounded requests (`B1`) and persist workflow state server-side (`B2`)**: Send only the current user message to the tool-calling agent while storing `(job_id, proof_type / backend_route, status, timestamps)` in a TTL-bounded server store (`Redis`, e.g., `7`-day TTL). Preventing the model from seeing prior successful download/submit transcripts eliminates history-imitation zero-tool fabrications (`7 -> 0`).
2. **Validate lookup-key ownership before applying `Completion` (`B4`) or `Override` (`B5`, `B6`)**:
   - **Session-membership check on `job_id` first**: Before looking up or overriding metadata, check whether any model-supplied `job_id` exists in the authenticated user's active session store. If the model invents a placeholder key (such as `job_id = "12345"`, which defeated both `B4` fallback and `B5` lookup across `75` `Llama 3 8B` download calls), reject or fall back explicitly rather than querying backends with an unowned key.
   - **`Completion` for omitted lookup keys (`B4`)**: When `job_id` is omitted (`76/86` `Qwen 3 32B`, `84/108` `Llama 3 8B`, and `70/83` `Mistral 24B` `check_status` calls), resolve the user's latest session `job_id` server-side.
   - **`Override` over `Completion` for backend routing (`B5`, `B6`)**: Wherever an authoritative `job_id` record already stores the target `proof_type` / backend route, **discard the model's supplied routing parameter and override it from stored session state** (and probe candidate backends `B6` if state is absent). Reserve pass-through `Completion` only when users intentionally test cross-type mismatches, and **never** configure a plausible hardcoded backend default (like `logistic_accuracy`) when a routing parameter is missing—fail closed with an explicit `"proof_type is required"` error (`0` wrong-port `404`s on `verify_proof`).
3. **Separate live backend state from cached session state (`B3`)**: Never silently serve stale Redis status when a live backend check fails; return a structured error state rather than a cached `"queued"`/`"done"` payload without an error flag, since even reasoning models ignore prose staleness warnings (`4` `Qwen 3 32B` turns).

### Step 3: Scrub Tool Outputs Pre-LLM, Render Tool Turns via Deterministic Templates, and Stamp Outcome-Tiered Trust Labels (`C1–C5`, `D3–D4`, `Config D`)

Close the return-path privacy, summarization, and provenance gaps:
1. **Scrub sensitive metadata *before* tool outputs re-enter the LLM loop (`§III-B`, `§VI-D`)**: Masking hashes only at the UI display layer (`D3`) still exposes dataset commitments, `job_id`s, and account UUIDs (`get_session_context`) to the LLM provider on every tool return. Redact or opaque-alias hashes and account UUIDs in the `MCP` interceptor *before* returning tool observations to the model, validate artifact paths against directory traversal (`D4`), and inspect downloaded artifacts so plaintext backend error payloads are never served as valid `.zip`/proof files (`C5`).
2. **Substitute deterministic reply templates on successful tool-backed turns (`Config D`) and constrain error/follow-up text (`C2–C4`)**: Format verified tool outputs directly via deterministic server templates while reserving free-form LLM generation for non-tool clarifications and out-of-scope redirects (`+2.7` pp on `Qwen 3 32B`, `+7.9` pp on `Mistral 24B`, `+10.0` pp on `Llama 3 8B` over `Config C`; `-44%` response length; `0` false promises of unimplemented push/email capabilities on `Mistral`). In tool descriptions and error payloads, forbid promising unimplemented capabilities (`C3`) and return structured, cause-specific error descriptions rather than raw `stderr` (`C4`).
3. **Append code-enforced, *outcome-tiered* trust badges (`C1`)**: Outside model control, strip raw `<think>` blocks and append an immutable verification badge tiered strictly by **execution and verification outcome**—e.g., `[Cryptographically verified]` (`verify_proof == PASSED`), `[Cryptographically provable]` (confirmed commitment inclusion), `[Tool-executed: success]`, `[Tool-executed: error]` (for `404`/failed calls—never stamping `[Backed by ... prover]` on errored calls!), and `[Not backed by tool]` (`0` tool calls).
4. **Gate boundary/template updates on multi-call and invocation-grounded evaluation (`§V-F`)**: Score faithfulness across **all** tool outputs in the turn with negation handling plus zero-tool action-claim detection, and define workflow/lifecycle completion by **verified tool-call execution outcomes** rather than keyword substrings. If evolving tool descriptions, alias tables (`A1`), or response templates automatically across releases, pass every candidate change through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).

## Environment Caveats

- **Tool-invocation willingness across model families (`§V-D`, `Table IX`)**: Server-side completion (`B4`) and override (`B5`) only execute *after* the model emits a tool call. On multi-step download/verify turns where `job_id` was absent from the stateless user message, `Qwen 3 32B` called the tool in `10/10` download steps (`5/5` full lifecycles), whereas `Mistral 24B` (`0/5` lifecycles; `verify_proof` selected in only `7/20` `Config C` and `9/20` `Config D` turns) and `Qwen 2.5 72B` stopped to ask the user for a `job_id` in prose (`10/10` `Mistral` cases). Document in each tool's `MCP` schema description that `job_id` and `proof_type` are **optional and auto-resolved from the active session**, and benchmark every candidate model before deployment.
- **Nearest-tool substitution on infeasible requests (`Source 4`)**: When users ask for unsupported actions (`"Email me the results"`, `"Export to PDF"`), `Qwen 3 32B` and `Llama 3 8B` substituted the nearest available tool (`download_proof`) in **`9–11 / 25` (`36%–44%`)** requests per configuration, whereas `Mistral 24B` called no tool and hallucinated future capability promises (`4, 6, 8` times in `B, C, A*`, eliminated to `0` in `Config D`). Pair `C3` schema negative constraints with [`mcp-hallucination-boundary-guards`](../mcp-hallucination-boundary-guards/SKILL.md).
- **Upstream submission circuit binding (`Table X`)**: While `B5` overrides `download_proof` and `verify_proof` using the stored job's `proof_type`, an initial `prove_my_data` submission still relies on the model mapping user prose (`"Kolmogorov-Smirnov"`) to `KS`. A misrouted initial submission produces a **cryptographically valid proof of the wrong statistical test** that passes `verify_proof` silently—so on irreversible or high-stakes submissions, echo the canonical circuit/test name in the deterministic template or require user confirmation when query-to-circuit lexical mapping (`A1`) is ambiguous.

## Failure Modes

- **Silent wrong-port default (`Config B` `check_status` trap)**: Assigning a valid enum default (`logistic_accuracy`) to a routing parameter turns parameter omissions into authoritative `HTTP 404` responses from the wrong microservice, causing models to halt (`252/267`) and tell users their job does not exist (`102/252`).
- **Unvalidated lookup-key pass-through (`job_id = 12345` bypass)**: Checking `if job_id is None:` for fallback (`B4`) allows model-hallucinated placeholder keys (`12345` in `75` `Llama 3 8B` download calls) to bypass session fallback and fail `B5` Redis lookup. Always validate `job_id in session_jobs`.
- **Invocation-only provenance labels (`[Backed by COSMeTIC prover]` on `404`s)**: Attaching a trust badge whenever *any* tool was called legitimizes `252` wrong-port `404` denials to non-expert users; bind badges to `ok == true` / cryptographic verification state.
- **Display-only PII/hash masking (`D3` without pre-LLM scrubbing)**: Redacting hashes only in the frontend leaves commitments, `job_id`s, and account UUIDs in raw `MCP` tool returns sent to third-party LLM APIs.
- **Substring task-completion and first-call-only faithfulness graders**: Substring checks pass `5/7` zero-tool fabricated downloads and credit `Mistral` with `5/5` lifecycles when it explicitly states it lacks verification tools, while first-call-only graders penalize `32` honest error reports containing `"submitted"` and `8` valid post-`404` retries.

## Cross-References

- **Rules**:
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DON'T: Treat HTTP 200 / success tool return codes as workflow success without state verification"`, `"DON'T: Put steps the calling agent can't execute in tool error text"`, and `"DO: Supervise post-turn prose claims against Ed25519 MCP wire receipts and restrict durable SQLite writes by provenance domain"`
  - [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Pre-inject deterministic analyzer outputs for open-weight models and resolve domain aliases server-side rather than exposing raw ISO-code MCP arguments"` and `"DO: Enforce fast-fail circuit breakers, output schema validation, and grounded-fulfillment gates for MCP tool faults"`
  - [`../../rules/adk-workflow-architecture.md`](../../rules/adk-workflow-architecture.md) — `"DO: Leverage automatic parameter binding for session state"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DO: Expose OpenTelemetry trajectory spans to analytics-agent graders and combine functional boundary synthesis with security probing"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`
- **Spec Templates**:
  - [`../../specs/agent-sandbox.spec.md`](../../specs/agent-sandbox.spec.md) — Pre-execution interceptor identity/parameter overrides and pre-LLM output redaction
  - [`../../specs/adk-eval-quality-gate.spec.md`](../../specs/adk-eval-quality-gate.spec.md) — Multi-call negation-aware faithfulness and invocation-verified lifecycle grading
  - [`../../specs/nextjs-public-agent-app.spec.md`](../../specs/nextjs-public-agent-app.spec.md) — BFF/MCP session-identity injection and zero-trust backend state binding
- **Related Skills**:
  - `receipt-bound-mcp-prose-supervision` — Out-of-process Ed25519 `MCP` wire receipts and post-turn prose action-claim verification (`Epistemic Guard`, `arXiv:2611.27095`)
  - [`mcp-zero-trust-tool-authorization`](../mcp-zero-trust-tool-authorization/SKILL.md) — Enterprise zero-trust principal and scope enforcement on `MCP` calls (`arXiv:2609.22573`)
  - [`mcp-hallucination-boundary-guards`](../mcp-hallucination-boundary-guards/SKILL.md) — Guarding against `Unreachable Goal` (`Source 4` nearest-tool substitution) and `Tool Misuse` (`MCPHallu`, `arXiv:2611.07689`)
  - `mcp-server-design` — `MCP` schema and actionable error-payload design
  - `tiered-contract-readiness-gate` — Zero-LLM static and ambiguity-refusing parametric `MCP` gates (`ProdPilot`, `arXiv:2611.17381`)
- **Research Briefs**:
  - [`../../research-briefs/mcp-error-message-recovery.md`](../../research-briefs/mcp-error-message-recovery.md) — Why unactionable or caller-mismatched `MCP` errors stall recovery (`arXiv:2609.35381`)
  - [`../../research-briefs/mcp-fault-injection-resilience.md`](../../research-briefs/mcp-fault-injection-resilience.md) — Permanent vs. transient `MCP` faults and grounded-fulfillment scoring (`arXiv:2610.32555`)
  - [`../../research-briefs/prompt-preanalysis-vs-mcp-uralic-translation.md`](../../research-briefs/prompt-preanalysis-vs-mcp-uralic-translation.md) — Open-weight `MCP` call silence and server-side alias resolution (`arXiv:2611.19439`)

## Sources

- Shanto, M. N. H., & Ramanan, P. (2026). *Natural-Language Zero-Knowledge Verification via Skeptical MCP Tools*. Accepted at *2026 IEEE International Conference on Big Data (IEEE BigData 2026)*; `arXiv:2611.36609` (`src:2611-36609v1`).
