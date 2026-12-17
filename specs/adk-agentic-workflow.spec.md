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
- [ ] **Institutional `{cooperate, refuse, escalate}` Triage Check (`DiscernBench`, `arXiv:2611.28787`)**: Avoid splitting 3-way institutional decisions across separate `Policy`, `Hidden-Harm`, and `Oversight` specialist personas feeding a prose LLM `Final Responder` (`B3`), which inflates Over-Escalation Rate `7.5x` (`3.79% -> 28.27%`), induces up to `350x` lone-escalation Minority-Signal Override (`69.8%` vs. `0.2%`), and lowers social-pressure consistency on `8/8` models; prefer single-specialist joint rubric scoring (`B2`) or equal-weight `2-of-3` majority voting with deterministic tie-breakers ([`discernbench-institutional-cooperative-discernment`](../research-briefs/discernbench-institutional-cooperative-discernment.md)).
- [ ] **Divide-and-Conquer Graph Boundary-Interface Check (`RSIGraph`, `arXiv:2612.25152`)**: When fanning out a large relational or dependency graph across parallel local `Agent` nodes and a `JoinNode`/synthesizer, verify in a deterministic `Function Node` that vertex partitions preserve `100%` of nodes and cross-cut edges $E_{\mathrm{inter}}$, include an `identity` single-node bypass for small (`<= 20`-node) inputs, expose query-augmented boundary interfaces $I_i = B_i \cup (V_i \cap V_{\mathcal{Q}})$ with compact $|I_i|$ ($O(|I_i|^2)$ pairwise distance synthesis), and execute pure in-memory graph algorithms (`BFS`/`Dijkstra`) directly in Python rather than LLM nodes ([`rsigraph-recursive-graph-partition-planning`](../research-briefs/rsigraph-recursive-graph-partition-planning.md)).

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
- [ ] **Compaction Timing, Epistemic Tagging & Authorization Separation (`arXiv:2611.25673`, `arXiv:2611.32194`)**: Delay working-context compaction in repository-editing workflows until edits materialize on disk (`86.9%` vs. `53.0%` accuracy), externalize negative search exclusions before compacting read-only research workflows (`52.9% -> 34.6%` late decay), structure summaries into explicit `verified` / `ruled-out (settled)` / `open hypothesis` buckets, key shared sub-agent caches by `(entity, period, source_id, route)` (`arXiv:2611.25071`), and deliver summaries in a `tool` role while gating authorization on `Witnessed-Request Gate` user turns ([`witnessed-request-compaction-gate`](../skills/witnessed-request-compaction-gate/SKILL.md)).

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
> nodes for shared RAG corpus queries. For multi-session personal Memory Banks (`~40` sessions / `~115K` tokens) or multi-hop RAG fan-out readers where relevant evidence lacks direct lexical overlap, replace iterative LLM query-expansion loops (`ThinkQE`, `ComoRAG`) with zero-reflection bidirectional sparse topic-basin attractor + dense chunk fusion (`Nomi-Mem`, `arXiv:2612.06375`: `90.58%` `LongMemEval` `R@5`, `+11.7%` relative mean QA `F1`, `-54.7%` `MuSiQue` inference tokens at `1,818.4` vs. `4,010.4`; see [`sparse-dense-attractor-memory-retrieval`](../skills/sparse-dense-attractor-memory-retrieval/SKILL.md)), segregating topic merging by provenance trust tier (`arXiv:2611.36401`).

---

## 5. Deterministic Guardrails & Routing

### How are safety, compliance, and formatting policies evaluated?

- [ ] **Deterministic Regex / Word List (Recommended)**: Policy terms stored in external data files (`policy_words.txt`); evaluated in sub-milliseconds at 0 LLM cost.
- [ ] **Model Self-Evaluation (Discouraged)**: LLM evaluates its own safety; vulnerable to jailbreaks and prompt overrides.
- [ ] **Hybrid**: Fast deterministic filter first; ambiguous matches routed to an LLM evaluator.
- [ ] **Typed Non-Generative Routers, Python Math & Post-Turn Receipt Supervision (`arXiv:2611.25071`, `arXiv:2611.27095`)**: Route fixed-taxonomy intents with a compact encoder classifier (`~400M` `ModernBERT`, `0.85` intent in `~315 ms` vs. `0.52` `7B` / `0.67` `R1-8B` at `2,588 ms`), run ratio/margin arithmetic in deterministic `Python` (`100%` vs. `29%–72%` in `7B–8B` LLMs), and verify post-turn side-effect prose claims against signed `executed=true && ok=true` `MCP` wire receipts ([`receipt-bound-mcp-prose-supervision`](../skills/receipt-bound-mcp-prose-supervision/SKILL.md)).
- [ ] **Downstream Revision-Stage Lineage Screening (`JailFlowEval`, `arXiv:2611.41281`)**: Run policy/intent guardrails not only at Turn-1 planner ingress, but also on inter-stage `exec`, `review`, and `improve` handoffs over cumulative workflow history `(H_t, T_t)` (`review`/`improve` amplified unsafe continuation up to `90%–100%` across `10` models), binding upstream stage-completion status to runtime-verified session state rather than caller-supplied `WORK HISTORY` prose ([`jailfloweval-workflow-stage-safety-defensive-lessons`](../research-briefs/jailfloweval-workflow-stage-safety-defensive-lessons.md)).
- [ ] **Stage-1 Non-Answering Closure, Pre-Dispatch Evidence Gates & Final-Reply Review (`arXiv:2612.01915`, `arXiv:2612.00963`, `arXiv:2612.00870`)**: Explicitly close Stage-1 operational non-answering instructions (`S`) before re-presenting verbatim user queries (`S+CT+R`, cutting paired over-refusal `3.60–37.83` pp vs. `+71` net regressions under `CT+R`; [`inter-stage-handoff-repair-intention-analysis-over-refusal`](../research-briefs/inter-stage-handoff-repair-intention-analysis-over-refusal.md)), block mutative work-order/write tools pre-dispatch via typed prerequisite statuses rather than post-trajectory `\bmissing\b` regexes ([`smartgridbench-mcp-transport-orchestration-benchmark`](../research-briefs/smartgridbench-mcp-transport-orchestration-benchmark.md)), and review toolless weak-drafter final replies (`0.56` checks/task lifting `OSWorld 2.0` `SR` `14.89% -> 23.40%` vs. `AgentCollab*` `13.83%`; [`irreversibility-gated-speculative-execution`](../skills/irreversibility-gated-speculative-execution/SKILL.md)).
- [ ] **Post-Denial Incident Replanning & Verifier-Input Anomaly Escalation (`SAFE-IR` `arXiv:2612.05996`; `arXiv:2612.05155`)**: Pair telemetry-corroborated incident gates (`ECRA`) with `1` bounded safe-action replanning edge and live `RequestInput` on-call approval routing so blocked proposals do not strand active outages (`5/6 -> 2/6` without recovery paths; [`safe-ir-evidence-constrained-incident-recovery-authorization`](../research-briefs/safe-ir-evidence-constrained-incident-recovery-authorization.md)), and expose a non-destructive `VERIFIER_INPUT_ANOMALY` quarantine edge in `LLM-Modulo` remediation loops rather than mandatory `"fix every alert"` prompts (`0/10,090` refusals and `38/38` value-doubting encounters mutating records; [`phantom-verifier-constraints-data-repair-case-study`](../research-briefs/phantom-verifier-constraints-data-repair-case-study.md)).
- [ ] **Sliding-Window Stagnation Exits & Terminal Permission-Denial Halts (`arXiv:2612.09306`, `arXiv:2612.08340`)**: Gate iterative external tool/RAG verification loops (`c_k >= tau`) with sliding-window progress/stagnation exits + convergence-screened channel rotation rather than stateless threshold rejection alone (`+65–67` pp livelock `AILD` jump under stateless controller enforcement, where tighter call budgets fail; [`delegation-induced-harness-livelock-defensive-lessons`](../research-briefs/delegation-induced-harness-livelock-defensive-lessons.md)), and route upstream application `HTTP 401/403` / RBAC denials to terminal `BlockedByPermission` edges rather than re-prompting `mode="task"` workers to `"continue"` (`+44%` autonomous vulnerability-exploitation surge in [`verticalexploit-benign-task-exploitation-defensive-lessons`](../research-briefs/verticalexploit-benign-task-exploitation-defensive-lessons.md)).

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
- [ ] Parallel gated tool calls bind confirmations to individual `call_id` + target arguments (never collapsing `approve-both` into a single untyped boolean, which dropped `1` approved branch in `3/3` `ADK 2.14.0` tasks; [`dual-obligation-approval-auditing`](../skills/dual-obligation-approval-auditing/SKILL.md), arXiv:2611.19237), commerce/transaction workflows enforce revocable `L0–L4` value-and-safety step-up mandates (`p_unauth * L > f`, `-70%` human approvals across `180/180` reconciled `Stripe` charges) with execution-time `Idempotency-Key` + `consent_receipt` revocation checks ([`gcp-safety-aware-automotive-agent-commerce-protocol`](../research-briefs/gcp-safety-aware-automotive-agent-commerce-protocol.md), arXiv:2612.01127), and pre-dispatch approval gates atomically consume operation-digest approvals while persisting counterparty-discharged obligations with idempotent retry caching ([`deontic-receipt-discharged-tool-authorization`](../skills/deontic-receipt-discharged-tool-authorization/SKILL.md), arXiv:2612.04095)
- [ ] **Explicit `FNR` Budgets & Static Read-Only Tags Over Generic Zero-Shot Approval Screeners (`arXiv:2612.21585` — [`production-approval-logs-llm-guardrail-savings-limits`](../research-briefs/production-approval-logs-llm-guardrail-savings-limits.md))**: Retain static developer `read-only` metadata (zero-FNR LLM thresholds inflate read-only FPR to `56.3%–100%` on `5/9` models while saving `<= 1.2%` of side-effect approvals), never use `AlignmentCheck` to filter operational quality/timing approvals (`100%` FNR), and replace generic risk prompts (`84.2%` false holds on routine client reports) with explicit domain scope rules or formally verified `TAP` (`arXiv:2612.19882`) SOP guards (`4,080/4,080` `100%` CSR).

### Long-Running External Tools (`LongRunningFunctionTool`)

- [ ] Tool function returns immediately with `{ "status": "pending", "call_id": ..., "operation_id": ... }`
- [ ] Suspension call metadata journaled in persistent database session
- [ ] External background worker / webhook listener configured
- [ ] Delivery daemon dispatches `Part(function_response=FunctionResponse(id=call_id, response={...}))`
- [ ] Verified that completed upstream nodes do not re-execute upon resumption
- [ ] For **stateful, interactive scientific/CAD/CAE simulation engines** (`minutes–hours` per run coexisting with a live human console, `arXiv:2611.33926`) where full workflow suspension would blind mid-solve diagnostics, pair `2` zero-embedding `BM25`/`browse` manual tools (`< 3%` manual token read) with `5` orthogonal sync/async primitives (`execute_code` parked at a single-timestep `cycle hold`, `execute_task`, lock-free `check_task_status`, post-loop-deferred `interrupt_task`, `list_tasks`) and bidirectional human `console_history` injection ([`shared-console-async-simulation-mcp`](../skills/shared-console-async-simulation-mcp/SKILL.md)).
- [ ] For **interactive human-steered multi-stage asset/document pipelines** requiring surgical post-hoc edits without downstream graph replay (`WeaveMX`, `arXiv:2611.35783`), bind flat local-alias worker specs via two-tier symbolic-wave + zero-LLM MCP port verification (`weave_verify`/`weave_update` over 7-key `weave.md` manifests), isolate intra-stage waves inside ephemeral per-stage sub-orchestrators (`21.1%` coordination share across `51` workers), and propagate surgical edits via recorded `conversation_id` `send_message` wakeups (`11.3%` uncached cost, `0` new spawns across `6` stages; [`port-contract-manifest-orchestration`](../skills/port-contract-manifest-orchestration/SKILL.md)).
- [ ] For **multi-partition analytical or observability MCP queries** exceeding `60–120 s` synchronous gateway timeouts (`AIRun`, `arXiv:2612.21382`), never return empty or partial timeout payloads (which agents misreport as *"zero events matched"*); persist `submitAsyncQuery` (`queryId`) state in an external durable KV store + object storage (`> 1 MB` payloads) with TTL tombstones that return distinct **`HANDLE_EXPIRED` vs. `INVALID_QUERY_ID`** status codes ([`failure-driven-mcp-tool-evolution`](../skills/failure-driven-mcp-tool-evolution/SKILL.md)).
- [ ] For **multi-server engineering/CAD/CAE MCP toolchains** (`KiCad -> ngspice -> FreeCAD -> openEMS -> Elmer`, `Pallas14`, `arXiv:2612.23474`), exchange native geometry/netlist/solver files directly on disk (`2–6` calls/handoff vs. `55–77` layout calls) rather than re-serializing artifacts through LLM tokens, check upstream structural preconditions before probing downstream servers, and enforce deterministic closed-form or conservation-balance gates (`energy balance`, `field settling`, `pad-level netlist connectivity`) at **every intermediate stage** so upstream numerical errors (`B9` `+53.9%` FDTD overestimate $\to$ `10.4%` FEM thermal energy loss) cannot propagate silently ([`pallas14-mcp-tool-experience-engineering-handoffs`](../research-briefs/pallas14-mcp-tool-experience-engineering-handoffs.md)).
- [ ] For **repeated multi-regime quantitative or risk-bounded specialist orchestration** (`TradingTeam`, `arXiv:2612.23566`), factor each decision into two separate stages—`Meta Agent` state-conditioned DAG instantiation ($G_t = f_{\mathrm{inst}}(s_t, \mathcal{A})$, selecting $k = 3\text{--}4$ weakly correlated specialists $|r| < 0.5$) followed by `Orchestration Agent` synthesis ($\mathrm{Program}_t = f_{\mathrm{synth}}(G_t, s_t, \mathcal{I})$) composing typed `(magnitude, confidence, regime_tag)` triples through deterministic role-ordered domain-operator IR primitives (`sign_agree` [`-13.3` LOO] $\to$ `regime_gate` $\to$ `exhaustion` $\to$ `clamp`)—avoiding both single-call joint generation (`-separation`, `-8.8` to `-26.8` pp drop across `5/5` suites) and free-form LLM fusion (`-programmatic`, `-11.9` to `-33.6` pp drop; [`typed-operator-ir-multi-agent-orchestration`](../skills/typed-operator-ir-multi-agent-orchestration/SKILL.md)).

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
- [ ] **Prover–Verifier Diagnostic Loops (`arXiv:2612.19555`)**: Iterative ADK root-cause/diagnostic loops (`N_max = 3`) require the `Prover` to check executed sandboxed-script numbers against its initial hypothesis $O_{\mathrm{init}}$ (returning `None` on mismatch), restrict the `Verifier` to vetted read-only statistical tools (`ANOVA`, control charts, $\chi^2$) with hard-coded `Bonferroni`/`Benjamini–Hochberg` FDR cutoffs across multi-sensor panels, and route `Reject` or round-cap terminations to `None + manual_review_flag` ([`adk-prover-verifier-semiconductor-rca`](../research-briefs/adk-prover-verifier-semiconductor-rca.md)).
