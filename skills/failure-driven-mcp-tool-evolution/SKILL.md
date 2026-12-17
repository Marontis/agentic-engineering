---
name: failure-driven-mcp-tool-evolution
description: >
  Harden and evolve production data and observability MCP servers post-deployment
  by splitting agent-facing correlation IDs from developer-facing failure-stage
  telemetry, cataloging recurring failures across four root-cause buckets,
  embedding anti-pattern consequence annotations and schema-discovery tools
  without silent filter injection, replacing synchronous timeouts with durable
  async query handles, and routing bulk mechanical sweeps to REST scripts.
source: "arXiv:2612.21382"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Failure-Driven Production MCP Tool Evolution

## When to Use

Use this procedure when operating and iteratively hardening a **live production Model Context Protocol (`MCP`) server** backed by high-volume analytical stores, observability pipelines, search clusters, or enterprise REST backends (`SQL`/warehouse engines, `OpenSearch`/Elasticsearch, distributed trace stores) where:

- Calling agents routinely fail **at the semantic and operational boundary** despite valid JSON schemas—omitting mandatory partition filters on hundred-million-row tables, issuing `5–6` blind exploratory queries per session to guess field formats or index names, misreading synchronous `120 s` MCP timeouts as *"no matching records exist"*, or burning hundreds of thousands of context tokens on mechanical multi-item sweeps.
- Enterprise credentials expire mid-session (`30-min` JWTs returning `401 Unauthorized` during multi-step investigations), or living agent runbooks accumulate **stale negative capability claims** (*"Backend X is only reachable via MCP"*) after backend deployments change.
- You want a lightweight, auditable **session-failure -> root-cause catalog -> metadata/async repair -> post-deploy smoke-verification loop** that elevates reliability largely through zero-code tool-description and discovery refinements rather than unconstrained code churn.

**Do NOT use when:**
- You are designing an MCP server's initial static tool granularity, workflow bundling, and `outputSchema` from scratch before live agent traffic exists: start with [`mcp-server-design`](../mcp-server-design/SKILL.md) first, then run this failure-driven loop in production.
- You are revising a **client-side `SKILL.md` wrapper around bundled local Python/CLI scripts** offline without server telemetry: use [`tool-implementation-grounded-skill-revision`](../tool-implementation-grounded-skill-revision/SKILL.md) (`VISE`, `arXiv:2611.32480`).
- You are enforcing **client-side circuit breakers against broken third-party MCP servers** whose server code and tool metadata you do not control: apply [`mcp-hallucination-boundary-guards`](../mcp-hallucination-boundary-guards/SKILL.md) (`arXiv:2611.07689`) and `"DO: Enforce fast-fail circuit breakers, output schema validation, and grounded-fulfillment gates for MCP tool faults"` in [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md).

## Core Insight

In a six-month longitudinal production deployment of `AIRun` at eBay (`arXiv:2612.21382`, Java/Spring Boot MCP observability server querying `174M+` daily Spark SQL/Kyuubi events partitioned by `dateAndHour`, `OpenSearch` indices, application traces, and a `3+`-year historical warehouse across `8` core on-call engineers and `3` sister teams [`~20` engineers]), initial MVP tool execution succeeded on only **`60%` of calls** (`Weeks 1–2`), climbing to **`85%` query execution success** across `47` structured server-logged investigations (`1,200+` queries, `89` triaged failures, `12` completed RCAs, `Jan–Mar 2026`) and **`93.6%` (`1,354 / 1,446` `ok`, `5.7%` [`83`] `tool_error`, `0.6%` [`9`] `timeout`)** in a subsequent `30`-day MCP gateway telemetry window (`21` engineer accounts).

Three empirical findings govern production MCP tool evolution:
1. **Tool descriptions act as executable error-prevention specifications, not passive API summaries**: Adding explicit **`CRITICAL` operational consequence statements + `CORRECT` + `WRONG` query examples** to the Spark SQL tool description (`commit d262553`, zero Java code changes) cut `dateAndHour` partition-filter omission from **`75%` to `5%`** across `200+` queries before/after deployment, while adding an index-discovery tool (`describeIndices`) plus cardinality/format hints cut exploratory schema-guessing queries from **`5–6` per session to `1`**. Conversely, **silently injecting default time/partition filters on the agent's behalf is an anti-pattern** (`§VI-G`, `§IX`) because silent defaults alter analytical query semantics without the caller's knowledge.
2. **Synchronous timeouts masquerade as empty data (`Silent Incompleteness`), requiring durable externalized async handles**: When a `5`-partition `223 s` Spark scan hit MCP's `120 s` synchronous ceiling (`Case Study 2` & `Case Study 3`), early error handling let the calling agent conclude *"no events matched"* rather than *"query timed out"*. Evolving through explicit async-redirect errors (`Stage 1`) and in-memory `queryId` polling (`Stage 2`, fragile across pod restarts) to **durable external KV + object-storage async handles (`Stage 3`)** eliminated pod-restart loss and `> 1 MB` response OOMs without ever returning truncated partial result sets—while surfacing a critical boundary requirement to distinguish **`HANDLE_EXPIRED` from `INVALID_QUERY_ID`**.
3. **Documentation-heavy iterative PRs (`71%` docs LoC) + MCP-vs-REST workload splitting dominate engineering ROI**: Across `15` closed-loop dual-agent PRs in `4` weeks (`~32` human hours), **`1,196` LoC updated tool descriptions/docs vs. `340` LoC tests and only `152` LoC implementation**. For bulk mechanical sweeps (`Case Study 5`, attributing `322` templates after `Case Study 1` attributed `715 / 728` [`98.2%`] templates across `778M` events), offloading uniform extraction loops to a direct REST script consumed **`32,100` measured tokens vs. `616,500` calculated MCP tool-loop tokens (`~95%` reduction, `584,400` tokens saved)**, reserving MCP context strictly for interactive reasoning and synthesis.

*(Manuscript verification notes across HTML and PDF of `arXiv:2612.21382`: [1] arXiv catalog header lists `"Open AIRun"` with author order `Apsunde, Wali, Son, Malipeddy`, whereas `v2` manuscript body/PDF titles the system `"AIRun"` with order `Apsunde, Malipeddy, Son, Wali`; [2] `60% -> 85%` (`Jan–Mar 2026` server ops logs) and `93.6%` (`Nov–Dec 2026` MCP gateway logs, `93.6 + 5.7 + 0.6 = 99.9%` rounding) measure technical execution within timeout—not semantic RCA accuracy—across distinct logging pipelines without isolated per-phase causal attribution; [3] `SessionInitializeTool` progressive stub compression [`~1,200` est. tokens -> `~75`-char stubs] is explicitly flagged in `Table V` as a deployed `candidate` not yet independently re-measured post-deployment.)*

## Step-by-Step Procedure

### Step 1: Ship a Capability-Narrow Authenticated MVP With Split Agent/Developer Ops Telemetry

Do not delay production deployment to build exhaustive multi-tool abstractions before observing real agent queries, and never cut corners on authentication or observability in the MVP:

1. **Enforce production auth, per-connection token refresh, and connection pooling from Day 1**:
   - Wire full enterprise authentication and RBAC before exposing even `3–4` narrow read-only query tools.
   - Refresh short-lived backend credentials (`30-min` JWTs / OAuth tokens) **per connection checkout** rather than caching per session (`AIRun` cut mid-investigation `401` failures from `~10/day` to `0/day`), and pool backend database/engine connections (`HikariCP` cut connection acquisition from `1–2 s` to `2 ms`).
2. **Split agent-facing `correlationId` handles from developer-facing `failureStage` enums**:
   - On every tool invocation, write a structured server ops-log record containing `(correlationId, traceId, toolName, normalizedQueryPayload, latencyMs, status, failureStage, rawBackendError)`, typing `failureStage` into an explicit pipeline enum (e.g., `VALIDATION`, `SQL_VALIDATION`, `CONNECTION_POOL`, `ENGINE_TIMEOUT`, `ENGINE_EXECUTION`, `UNKNOWN`).
   - Return `correlationId` plus an agent-actionable technical cause/tool recommendation (`"DON'T: Put steps the calling agent can't execute in tool error text"` and `"DO: Strip recovery hints from policy denials while preserving them on technical faults, and bind denials to session-level effects"` in [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md)) in the MCP error response, while keeping internal `failureStage` stack traces developer-facing so operators locate exact backend root causes in **`< 60 s` via one `correlationId` lookup** without exposing internal stage-localization oracles to untrusted callers.

### Step 2: Catalog Recurring Failures Into Four Actionable Root-Cause Classes and Re-Probe Stale Claims

Review structured ops logs and operator-flagged transcripts weekly (`~15 min` per flagged session) and classify every recurring agent tool failure into one of **four repair-routing categories** (distinct from runtime `failureStage`):

| Root-Cause Class | Diagnostic Signature in Ops Logs | Prescribed Server/Interface Repair |
|:---|:---|:---|
| **`1. Ambiguous description`** | Agent selects the wrong tool among overlapping endpoints, omits required partition/scope clauses, or misinterprets column units/types (`schema misinterpretation`). | Add `CRITICAL` operational consequence warnings, field-cardinality/format metadata, and explicit tool-boundary disambiguation in tool descriptions. |
| **`2. Missing example`** | Agent understands tool purpose but constructs invalid dialect syntax (e.g., nested JSON path extraction, Spark `dateAndHour` string literals, or `OpenSearch` DSL clauses). | Embed paired `CORRECT` and `WRONG` invocation examples directly in the tool's description/parameter annotations, plus a lightweight discovery tool (`describeIndices` / `describeTable`). |
| **`3. Infrastructure`** | Valid agent queries fail intermittently with `CONNECTION_POOL`, mid-session `401` expiry, `ENGINE_TIMEOUT`, or pod OOM on large responses. | Fix token refresh, connection pooling, or promote long-running queries to durable externalized async handles (Step 4). |
| **`4. Stale context`** | Agent refuses to try a valid direct API or passes deprecated index/service flags based on outdated `AGENTS.md` / runbook notes. | **Empirically re-probe negative capability claims**: send a minimal malformed request to distinguish **`HTTP 400` (endpoint exists and is reachable!)** from **`HTTP 404` / connection refused** before accepting or keeping *"X is unreachable / MCP-only"* statements in living docs. |

### Step 3: Embed Error-Prevention Annotations and Discovery Tools Without Silent Filter Injection

Harden tool interfaces so agents construct valid, bounded queries on the first call:

1. **Structure high-cost tool descriptions as `Consequence + CORRECT + WRONG` contracts**:
   - State the concrete operational failure caused by omitting mandatory predicates (`"CRITICAL: Table holds 174M+ rows/day; queries omitting WHERE dateAndHour = 'YYYY-MM-DD-HH' scan full history and time out at 120s"`).
   - Provide `1–2` minimal `CORRECT` examples alongside `1` explicit `WRONG` anti-pattern example illustrating the exact recurring mistake observed in Step 2, plus value-format and cardinality hints (high-cardinality IDs vs. low-cardinality status enums).
2. **Expose fast metadata-discovery tools (`describeIndices`, `listPartitions`)**:
   - Give agents a sub-second schema/index discovery tool returning active index patterns, time-partition keys, and retention windows (e.g., `30-day` hot store vs. `3+-year` historical warehouse) so agents do not burn `5–6` failed trial queries discovering schema conventions.
3. **Never silently inject default time or partition filters on missing predicates**:
   - If a caller omits a mandatory `dateAndHour` or tenant/window filter on a large table, **fail fast (`VALIDATION` / `SQL_VALIDATION`) with a structured validation error** naming the missing partition column and valid range format, or require explicit caller confirmation. Never silently rewrite `SELECT ...` to `WHERE dateAndHour >= now() - 1h`: silent predicate injection corrupts historical incident investigations by returning partial counts labeled as complete answers.

### Step 4: Eliminate Silent Timeout Truncation With Durable Externalized Async Handles

Whenever legitimate multi-partition analytical queries can exceed synchronous MCP client/gateway timeouts (`60–120 s`):

1. **Forbid empty, partial, or silently truncated timeout responses**:
   - When a synchronous query reaches its timeout threshold, return an explicit structured timeout error (`isError: true`) that states **zero completeness** (*"Synchronous 120s timeout exceeded before scan finished; result set is incomplete"*) and names the exact asynchronous submission tool (`submitAsyncQuery`). Never return partial rows collected before timeout as a normal result, and cap or paginate oversized synchronous payloads cleanly with explicit continuation cursors.
2. **Externalize async query state and large payloads outside MCP server heap (`Stage 3`)**:
   - Implement `submitAsyncQuery -> { queryId, pollAfterSeconds, expiresAt }` and `getAsyncQueryResult(queryId) -> { status, progress, resultUri | rows }`.
   - Persist handle metadata in an external durable KV store (e.g., Redis/database with explicit TTL Tombstones) rather than JVM/process memory so rolling deployments and pod restarts never orphan in-flight `200+ s` queries.
   - Offload result payloads exceeding `1 MB` to external object storage (or cursor-paginated artifact chunks) rather than buffering multi-megabyte JSON inside the MCP server process.
3. **Separate `HANDLE_EXPIRED` from `INVALID_QUERY_ID`**:
   - Retain lightweight TTL tombstones after result eviction so `getAsyncQueryResult` returns an explicit typed status **`HANDLE_EXPIRED` (with `expiredAt` and instructions to re-submit)** versus **`INVALID_QUERY_ID` (malformed/hallucinated handle)**—closing `AIRun`'s residual `Stage 3` ambiguity where generic `not-found` strings left agents unable to distinguish expired jobs from typoed IDs.

### Step 5: Split Bulk REST Loops From MCP Reasoning and Gate Dual-Agent PR Evolution

1. **Enforce the MCP-vs-REST token-economy boundary**:
   - Keep **interactive, hypothesis-driven single/few-query reasoning** inside MCP tools.
   - Whenever a workflow requires applying a fixed query template mechanically across `>= 20–300+` entities/templates, instruct or route the agent to execute a **local batch REST/CLI script** that aggregates results deterministically on disk and returns only the compact summary table into LLM context (`~95%` token reduction: `32.1k` vs. `616.5k` tokens).
2. **Run a gated dual-agent `Ops-Log -> PR -> Live Smoke` maintenance loop**:
   - **Usage/Triage Agent (`Agent 1`)**: Parses operator-flagged session logs + `correlationId` server records into a structured `.md` failure brief (`rootCauseClass`, `correlationId`, verbatim failing call, expected behavior, proposed description/schema/code fix).
   - **Development Agent (`Agent 2`)**: Authors the bounded description/test/implementation diff in an isolated branch/worktree, runs unit + contract checks, opens a human-reviewed PR, and executes **live post-deployment smoke queries** verifying both the fixed failure pattern and unchanged neighbor tools.
   - **Single repository acceptance gate**: Before merging persistent tool-description, schema, or routing changes into production, pass every candidate modification through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) (verifying non-regression across your golden query suite within baseline noise $\delta$, behavioral trace verification that anti-pattern omissions actually drop, and zero-tolerance security/injection screening via [`../skill-evolution-defense/SKILL.md`](../skill-evolution-defense/SKILL.md)).

## Environment Caveats

- **Execution success (`85%–93.6%`) is not semantic RCA correctness**: Server-side `ok` rates confirm that queries parsed, authenticated, and returned within timeout—not that the calling agent chose the right business metric or drew a sound incident conclusion. Pair operational telemetry with grounded-fulfillment benchmark checks (`"DO: Enforce fast-fail circuit breakers, output schema validation, and grounded-fulfillment gates for MCP tool faults"` in [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md)).
- **Power-user skew in production MCP logs**: In `AIRun`'s `30`-day gateway window (`1,446` calls across `21` accounts), the top `4` accounts generated **`84.4%`** of traffic. Stratify failure catalogs across novice/sister-team accounts vs. core authors so tool descriptions do not overfit power-user habits.
- **Progressive stub initialization (`SessionInitializeTool`) requires per-client measurement**: Replacing `~3,000–4,000`-char upfront `QueryTool` schemas (`~1,200` est. tokens) with `~75`-char stubs expanded via handshake reduces idle context overhead in multi-server IDE setups, but verify first-turn tool-selection recall on your target MCP clients before stripping core anti-pattern warnings out of primary tool stubs (`Table V`).

## Failure Modes

- **Silently injecting default `WHERE` time/partition filters**: Auto-appending a default `1 h` or `24 h` window when an agent forgets `dateAndHour` prevents engine timeouts at the cost of **silent semantic corruption**—the agent reports zero historical occurrences over a multi-day outage when only the last hour was scanned. Always reject explicitly with a corrective schema error.
- **Returning empty arrays or partial rows on synchronous timeout**: Causes the agent to hallucinate clean system health (*"0 errors found in production"*) when the query actually timed out at `120 s` (`Case Study 3`).
- **In-memory-only async job maps (`Stage 2` trap)**: Storing `queryId` handles in server heap loses `3–5 min` analytical scans across Kubernetes rolling restarts or load-balanced replicas and risks OOM on `> 1 MB` payloads.
- **Ambiguous `not-found` responses on expired async handles**: Returning the same error string for TTL-evicted `queryId`s and hallucinated IDs triggers either blind infinite re-submissions or premature abandonment; emit `HANDLE_EXPIRED` vs. `INVALID_QUERY_ID`.
- **Running `300+` uniform extraction calls through the MCP LLM turn loop**: Re-serializing conversation history and full JSON tool envelopes across `322` sequential MCP turns inflates token spend `~19x` (`616,500` vs. `32,100` tokens) and risks context-compaction drift mid-sweep.
- **Leaving negative capability claims unprobed in living `AGENTS.md` / skill docs**: Stale notes (*"Service X has no direct REST API"*) persist indefinitely because agents obey the negative constraint and never generate the counterfactual probe that would disconfirm it (`Stale context`).

## Cross-References

- **Rules**:
  - [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Enforce fast-fail circuit breakers, output schema validation, and grounded-fulfillment gates for MCP tool faults"`, `"DO: Synchronize MCP integration-boundary fixes across packaging specs, stdio channels, and auto-invoked diagnostics"`, and `"DO: Keep deterministic steps in code and explicit graph edges; delegate to LLMs only for reasoning"`
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DON'T: Put steps the calling agent can't execute in tool error text"`, `"DO: Strip recovery hints from policy denials while preserving them on technical faults, and bind denials to session-level effects"`, and `"DON'T: Treat HTTP 200 / success tool return codes as workflow success without state verification"`
  - [`../../rules/adk-workflow-architecture.md`](../../rules/adk-workflow-architecture.md) — `"DO: Suspend multi-minute external operations using LongRunningFunctionTool"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`
- **Spec Templates**:
  - [`../../specs/skill-library.spec.md`](../../specs/skill-library.spec.md) — Anti-pattern tool-description contracts, stale-claim HTTP re-probing, and MCP-vs-REST batch routing
  - [`../../specs/adk-agentic-workflow.spec.md`](../../specs/adk-agentic-workflow.spec.md) — Durable externalized async handle (`queryId`) lifecycle and distinct `HANDLE_EXPIRED` signaling
- **Related Skills**:
  - [`mcp-server-design`](../mcp-server-design/SKILL.md) — Initial workflow-tool grouping, progressive discovery, `outputSchema`, and safety annotations
  - [`mcp-hallucination-boundary-guards`](../mcp-hallucination-boundary-guards/SKILL.md) — Client-side boundary validation and early infeasibility stopping (`MCPHallu`, `arXiv:2611.07689`)
  - [`tiered-contract-readiness-gate`](../tiered-contract-readiness-gate/SKILL.md) — Zero-LLM static/parametric readiness checks (`ProdPilot`, `arXiv:2611.17381`)
  - [`tool-implementation-grounded-skill-revision`](../tool-implementation-grounded-skill-revision/SKILL.md) — Offline AST-grounded `SKILL.md` patching for script-backed skills (`VISE`, `arXiv:2611.32480`)
- **Research Briefs**:
  - [`../../research-briefs/mcp-repairbench-integration-boundary-fix-patterns.md`](../../research-briefs/mcp-repairbench-integration-boundary-fix-patterns.md) — `221`-issue Python MCP bug taxonomy across `10` integration-boundary groups (`arXiv:2611.39113`)
  - [`../../research-briefs/mcp-fault-injection-resilience.md`](../../research-briefs/mcp-fault-injection-resilience.md) — Why `91.3%` of `13,824` wild MCP server faults are permanent and `56%` end in silent partial degradation (`arXiv:2610.32555`)
  - [`../../research-briefs/mcp-error-message-recovery.md`](../../research-briefs/mcp-error-message-recovery.md) — How developer-only vs. tool-naming MCP error messages shift calling-agent recovery (`45% -> 84%`, `arXiv:2609.35381`)
  - [`../../research-briefs/mcp-eco-server-consumer-ecosystem.md`](../../research-briefs/mcp-eco-server-consumer-ecosystem.md) — Directory-vs-live-probe schema drift across `78,302` MCP servers (`arXiv:2611.06897`)

## Sources

- Apsunde, A., Malipeddy, V., Son, J., & Wali, A. (2026). *AIRun: A Production Framework for Failure-Driven MCP Tool Evolution* (cataloged on arXiv v1 as *Open AIRun: A Production Framework for Failure-Driven MCP Tool Evolution*). `arXiv:2612.21382` (`src:2612-21382v1`).
