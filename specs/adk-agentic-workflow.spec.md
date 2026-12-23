# ADK Agentic Workflow Specification Template

> Fill in this template when architecting a multi-step agentic workflow using the
> Google Agent Development Kit (ADK) 2. Each section surfaces research-backed
> architectural decisions, node archetype trade-offs, and runtime requirements.
>
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

---

## 1. Pipeline Objective & Operational Scope

### What is the workflow's primary responsibility?

- [ ] Content generation & asset production (scripts, video, audio, code)
- [ ] Research & multi-source intelligence aggregation
- [ ] Automated customer support & intake triage
- [ ] Policy audit & regulatory compliance checking
- [ ] Multi-step software engineering / GitOps remediation
- [ ] Other: ___

### What are the operational latency and execution boundaries?

- [ ] **Interactive Real-Time** (< 5s per step): Requires fast SLM inference or single-turn prompts.
- [ ] **Near-Line Synchronous** (5s – 30s): Standard generative models with synchronous tool calls.
- [ ] **Long-Running Asynchronous** (> 30s – hours): Requires `LongRunningFunctionTool`, pending call receipts, and decoupled background worker daemons.

---

## 2. Graph Topology & Node Archetypes

### What execution topology does the workflow require?

- [ ] **Linear Sequence**: Tuple chain `(node_a, node_b, node_c)`
- [ ] **Parallel Research Fan-Out**: Independent readers branching from `START` converging at a `JoinNode`
- [ ] **Conditional Branching**: Deterministic router node branching to alternative paths via edge dictionary
- [ ] **Iterative Remediation Loop**: Self-contained task loop rejoining the primary pipeline
- [ ] **Single-Agent Compute-Parity Check (`PACE`, `arXiv:2611.17610`)**: Confirmed that multi-node decomposition beats a `Category B/C` single-agent baseline (`k`-sample self-consistency or equal thinking/total tokens within $\epsilon \le 0.10$) after deducting system-prompt and echoed-history scaffold tokens (`rules/agent-evaluation-quality.md`).

### Map each stage to an ADK Node Archetype:

| Stage Name | Archetype | Implementation | Purpose / Responsibility |
|:-----------|:----------|:---------------|:-------------------------|
| (e.g. `scan_trends`) | Function Node | Python function returning `Event(output=...)` | 0-cost deterministic data retrieval |
| (e.g. `read_feedback`) | Function Node (RAG) | Vector similarity query | Semantic grounding over shared corpus |
| (e.g. `join_research`) | Synchronization Barrier | `JoinNode(name=...)` | Aggregates concurrent branch outputs into dict |
| (e.g. `propose_ideas`) | Agent Node (`single_turn`) | `Agent(output_schema=...)` | Structured generation from aggregated inputs |
| (e.g. `approval_gate`) | Human Input Node | `yield RequestInput(...)` | Deterministic runtime execution suspension |
| (e.g. `policy_check`) | Router Node | Function returning `Event(route=...)` | Regex/file-backed policy check (0 LLM cost) |
| (e.g. `quarantine`) | Remediation Agent (`task`) | `Agent(mode="task", tools=[...])` | Autonomous cleanup using auto `finish_task` |
| (e.g. `render_desk`) | Long-Running Tool Node | `LongRunningFunctionTool(...)` | Asynchronous external execution handoff |

---

## 3. Agent Operating Modes & Schemas

### For each `Agent` node, select the required execution mode:

| Agent Node | Mode | Schema Enforced | Justification |
|:-----------|:-----|:----------------|:--------------|
| `propose_ideas` | `single_turn` | Pydantic `Directions` | Single inference pass, emits strictly typed JSON |
| `scripter` | `single_turn` | Pydantic `Script` | Direct transformation of approved concept |
| `quarantine` | `task` | Pydantic `CleanedDirection` | Iterative tool-using loop with auto `finish_task` |
| `coordinator` | `chat` | Free text / Markdown | Multi-turn conversational interface facing human |

> **Design note**: Intermediate graph transformations must always use `output_schema`
> with Pydantic models. This ensures downstream nodes read validated object attributes
> without fragile string parsing.

---

## 4. State & Memory Architecture

### How is state managed across graph execution?

- [ ] **Immediate Node Output (`Event(output=...)`)**: Data directed strictly to immediate downstream consumers.
- [ ] **Shared Session State (`Event(state=...)`)**: Global key-value state journal accessible to all subsequent nodes.
- [ ] **Parameter Auto-Binding**: Function nodes declare parameter names matching state keys to receive values without explicit unpacking.
- [ ] **Cross-Session State (`user:` prefix)**: State keys like `user:preferences` persisted across multiple workflow runs for the same user.

### Memory Bank vs RAG Engine Configuration

| Dimension | User Memory (Memory Bank) | Shared Knowledge (RAG Engine) |
|:----------|:--------------------------|:------------------------------|
| **Enabled?** | [ ] Yes &nbsp; [ ] No | [ ] Yes &nbsp; [ ] No |
| **Scope** | `{"app_name": ..., "user_id": ...}` | Global / Corpus-level |
| **Topics / Corpus** | Define topics (e.g. `CREATOR_TASTE`) | Document source (e.g. `comments.md`) |
| **Integration** | Lifecycle Callbacks (`before_model`, `after_agent`) | Dedicated Function Node in parallel fan-out |
| **Chunking Config** | Real-time semantic fact consolidation | `chunk_size` = ___ tokens, `overlap` = ___ |

> **Design note**: Do NOT create graph nodes for Memory Bank operations. Use `before_model_callback`
> to inject taste context and `after_agent_callback` to log observations. Reserve graph
> nodes for shared RAG corpus queries. For multi-session personal Memory Banks (`~40` sessions / `~115K` tokens) or multi-hop RAG fan-out readers where relevant evidence lacks direct lexical overlap, replace iterative LLM query-expansion loops (`ThinkQE`, `ComoRAG`) with zero-reflection bidirectional sparse topic-basin attractor + dense chunk fusion (`Nomi-Mem`, `arXiv:2612.06375`: `90.58%` `LongMemEval` `R@5`, `+11.7%` relative mean QA `F1`, `-54.7%` `MuSiQue` inference tokens at `1,818.4` vs. `4,010.4`; see `sparse-dense-attractor-memory-retrieval`), segregating topic merging by provenance trust tier (`arXiv:2611.36401`).

---

## 5. Deterministic Guardrails & Routing

### How are safety, compliance, and formatting policies evaluated?

- [ ] **Deterministic Regex / Word List (Recommended)**: Policy terms stored in external data files (`policy_words.txt`); evaluated in sub-milliseconds at 0 LLM cost.
- [ ] **Model Self-Evaluation (Discouraged)**: LLM evaluates its own safety; vulnerable to jailbreaks and prompt overrides.
- [ ] **Hybrid**: Fast deterministic filter first; ambiguous matches routed to an LLM evaluator.
- [ ] **Downstream Revision-Stage Lineage Screening (`JailFlowEval`, `arXiv:2611.41281`)**: Run policy/intent guardrails not only at Turn-1 planner ingress, but also on inter-stage `exec`, `review`, and `improve` handoffs over (see [`jailfloweval-workflow-stage-safety-defensive-lessons`](../research-briefs/jailfloweval-workflow-stage-safety-defensive-lessons.md)).
- [ ] **Stage-1 Non-Answering Closure, Pre-Dispatch Evidence Gates & Final-Reply Review (`arXiv:2612.01915`, `arXiv:2612.00963`, `arXiv:2612.00870`)**: Explicitly close Stage-1 operational non-answering instructions (`S`) before (see [`irreversibility-gated-speculative-execution`](../skills/irreversibility-gated-speculative-execution/SKILL.md)).
- [ ] **Sliding-Window Stagnation Exits & Terminal Permission-Denial Halts (`arXiv:2612.09306`, `arXiv:2612.08340`)**: Gate iterative external tool/RAG verification loops (`c_k >= tau`) with sliding-window progress/stagnation exits + (see [`delegation-induced-harness-livelock-defensive-lessons`](../research-briefs/delegation-induced-harness-livelock-defensive-lessons.md)).

### Router Edge Map & Fallback:

```python
edges = [
    (
        policy_check,
        {
            "OK": scripter_node,
            "BLOCK": quarantine_node,
            DEFAULT_ROUTE: quarantine_node,  # Mandatory fallback
        },
    ),
]
```

- [ ] Verified that all router edge dictionaries include `DEFAULT_ROUTE` to prevent pipeline stalls.

---

## 6. Suspension & Resumption Architecture

### Human Decision Gates (`RequestInput`)

- [ ] Suspension message defined
- [ ] Strict JSON response schema configured (e.g., enum list `["1", "2", "3"]`)
- [ ] Request payload bundled (enables frontend rendering without state querying)
- [ ] Verified that chat text cannot bypass the gate
- [ ] **Explicit `FNR` Budgets & Static Read-Only Tags Over Generic Zero-Shot Approval Screeners (`arXiv:2612.21585` — `production-approval-logs-llm-guardrail-savings-limits`)**: Retain static developer `read-only` metadata (zero-FNR (see [`production-approval-logs-llm-guardrail-savings-limits`](../research-briefs/production-approval-logs-llm-guardrail-savings-limits.md)).

### Long-Running External Tools (`LongRunningFunctionTool`)

- [ ] Tool function returns immediately with `{ "status": "pending", "call_id": ..., "operation_id": ... }`
- [ ] Suspension call metadata journaled in persistent database session
- [ ] External background worker / webhook listener configured
- [ ] Delivery daemon dispatches `Part(function_response=FunctionResponse(id=call_id, response={...}))`
- [ ] Verified that completed upstream nodes do not re-execute upon resumption
- [ ] For **stateful, interactive scientific/CAD/CAE simulation engines** (`minutes–hours` per run coexisting with a live human console, `arXiv:2611.33926`) where full workflow suspension would blind mid-solve diagnostics, pair `2` (see [`shared-console-async-simulation-mcp`](../skills/shared-console-async-simulation-mcp/SKILL.md)).
- [ ] For **interactive human-steered multi-stage asset/document pipelines** requiring surgical post-hoc edits without downstream graph replay (`WeaveMX`, `arXiv:2611.35783`), bind flat local-alias worker specs via two-tier (see [`port-contract-manifest-orchestration`](../skills/port-contract-manifest-orchestration/SKILL.md)).
- [ ] For **multi-server engineering/CAD/CAE MCP toolchains** (`KiCad -> ngspice -> FreeCAD -> openEMS -> Elmer`, `Pallas14`, `arXiv:2612.23474`), exchange native geometry/netlist/solver files directly on disk (`2–6` calls/handoff vs (see [`pallas14-mcp-tool-experience-engineering-handoffs`](../research-briefs/pallas14-mcp-tool-experience-engineering-handoffs.md)).

---

## 7. Production Runtime & Deployment

### ADK Runner Configuration

```python
self._session_service = DatabaseSessionService(db_url=config.DATABASE_URL)
self._runner = Runner(
    app_name=config.APP_NAME,
    agent=root_workflow,
    session_service=self._session_service,
)
```

- [ ] **Session Storage**: Using durable database backend (Cloud SQL, PostgreSQL, SQLite) instead of `InMemorySessionService`.
- [ ] **Event Streaming**: Backend exposes a single Server-Sent Events (SSE) stream consuming `runner.run_async()`.
- [ ] **Frontend Decoupling**: UI state driven entirely by event stream; backend workflow has no UI dependencies.

### Google Cloud Run Hosting Parameters

- [ ] **Session Affinity**: Enabled (`--session-affinity`) to route iterative resumption calls to the same container.
- [ ] **Min Instances**: Configured (`--min-instances 1`) for critical production workflows to avoid cold-start latencies.
- [ ] **Concurrency & Timeout**: Timeout set according to longest expected synchronous node execution (e.g. `--timeout 3600`).
- [ ] **Distributed Observability**: Google Cloud Trace integration verified across nodes, LLM calls, and tool executions.
