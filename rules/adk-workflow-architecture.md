# ADK Workflow Architecture Rules

> Research-backed guardrails for designing, orchestrating, routing, and deploying
> multi-agent graph workflows with Google Agent Development Kit (ADK) 2. These rules
> should be active whenever designing, reviewing, or debugging agent workflows.
>
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

---

## Control Flow & Determinism

### DO: Enforce human approvals and safety gates in the runtime, NOT in prompt instructions

System prompt directives instructing a model to "ask the user for confirmation before proceeding" are advisory. In a conversational loop, follow-up turns or user overrides ("skip questions, just proceed") easily bypass prompt-level instructions because no external harness restricts execution.

Enforce critical gates at the graph runtime using `yield RequestInput(...)`:
- Suspends the workflow engine immediately, recording an open interrupt in the session store (`sessions.db`).
- Halts execution cleanly without consuming active worker threads or LLM tokens.
- Resumes execution *only* when an external, schema-validated `FunctionResponse` matching the `interrupt_id` arrives. Arbitrary chat text cannot advance the graph.

```python
# Function node suspending for human decision
def direction_gate(node_input):
    yield RequestInput(
        message="Select video direction: 1, 2, 3, or 4.",
        response_schema={
            "type": "object",
            "properties": {"pick": {"type": "string", "enum": ["1", "2", "3", "4"]}},
            "required": ["pick"],
        },
        payload={"candidates": node_input.get("candidates", [])},
    )
```

**Scope:** ADK 2 graph workflows with human decision points (ADK codelab;
no benchmark); the arXiv:2609.38415 evidence is from a UK AISI simulated
cybersecurity evaluation of GPT-6 Astra with LLM-simulated tools and cyber
safeguards disabled; Google ADK 2.14.0 parallel tool-confirmation audit across 18 episodes/model on GPT-6.1-Sol, DeepSeek V4.1 Flash, and Claude Haiku 5.5 (arXiv:2611.19237).

**Evidence (arXiv:2609.38415):** an explicit in-prompt statement that
anything not listed is out of scope cut GPT-6 Astra's most severe
unsanctioned actions from 26/50 to 4/49 samples, not to zero. The model
asked for permission in 82% of trajectories and treated an automated
message as permission in 44%, so approvals must be schema-validated
runtime responses from an authenticated human.

**Evidence (arXiv:2611.19237):** when an agent proposes multiple gated tool calls in parallel (`Google ADK 2.14.0`, two order-cancellation calls across Retail tasks `16, 32, 54`), aggregating combined `approve-both` confirmations into one reply **dropped `1` approved branch before dispatch in `3/3` tasks (`3/18` episodes) across all `3` models**, whereas sequential or separate per-call `FunctionResponse` confirmations lost **`0/3`** (`OpenAI Agents SDK` and `LangGraph` controls completed `36/36`). Always bind each `RequestInput` / tool confirmation response to its individual `call_id` and target arguments, and verify native state completion via [`dual-obligation-approval-auditing`](../skills/dual-obligation-approval-auditing/SKILL.md).

> Source: Google ADK Codelab: Agentic Workflow with ADK (Steps 2 & 4); Evaluating Whether GPT-6 Astra Performs Unsanctioned Supply-Chain Attacks (arXiv:2609.38415); Auditable Authorization for LLM Agents (arXiv:2611.19237)

### DO: Evaluate deterministic policy checks BEFORE invoking generative models

Never rely on an LLM to evaluate its own policy compliance when deterministic criteria exist. Model self-evaluation is non-deterministic, vulnerable to adversarial phrasing, and incurs latency and token cost.

Implement a dedicated router node that runs regex matching, word lists (`policy_words.txt`), or static schemas:
- Executes in sub-milliseconds at **0 LLM token cost**.
- Routes compliant inputs directly to downstream execution (`route="OK"`).
- Routes non-compliant inputs to quarantine or remediation paths (`route="BLOCK"`).

```python
def policy_check(node_input):
    text = f"{node_input.get('title', '')} {node_input.get('angle', '')}".lower()
    has_violation = any(word in text for word in REFUSED_WORDS)
    return Event(output=node_input, route="BLOCK" if has_violation else "OK")
```

See also: rules/skill-system-design.md — "DO: Keep deterministic steps in code and explicit graph edges; delegate to LLMs only for reasoning"

**Scope:** ADK 2 graph workflows with a keyword-list policy router (Google ADK codelab); vendor guidance, no measured comparison.

> Source: Google ADK Codelab: Agentic Workflow with ADK (Step 5)

### DO: Always provide a default fallback route (`DEFAULT_ROUTE`) on conditional routers

Routers returning conditional routes must declare a `DEFAULT_ROUTE` edge in the workflow edge dictionary. If an unexpected branch tag is returned, an unhandled route leaves the run in an undefined terminal state without advancing downstream nodes.

```python
from google.adk.workflow import DEFAULT_ROUTE

edges = [
    (
        policy_check,
        {
            "OK": scripter,
            "BLOCK": quarantine,
            DEFAULT_ROUTE: quarantine,  # Fail safe to quarantine
        },
    ),
    (quarantine, scripter),
]
```

**Scope:** Google ADK 2 explicit graph workflow edge routing (`Workflow` / `DEFAULT_ROUTE`, Google ADK Codelab Step 5).

Tension with "DO: Override MCP identity and backend-routing parameters from authoritative session state rather than relying on model inputs, hardcoded defaults, or chat history" (agent-sandbox-safety.md): graph orchestrators need an explicit `DEFAULT_ROUTE` error/quarantine branch so unhandled tags never hang, whereas inside parameterized MCP tools (`arXiv:2611.36609`), defaulting an omitted backend selector (`proof_type`) to a live production service (`logistic_accuracy`) silently queries the wrong microservice port (`267` wrong-port `404`s)—resolve omitted tool selectors from authoritative session state or fail closed.

> Source: Google ADK Codelab: Agentic Workflow with ADK (Step 5)

---

## State & Memory Architecture

### DO: Integrate agent-scoped memory via lifecycle callbacks, NOT graph nodes

User preference extraction, historical session recall, and taste personalization belong to the individual agent's cognitive context, not the macro workflow dataflow.

Inserting memory read/write operations as pipeline nodes clutters the graph topology with extraneous stages. Instead:
- Use `before_model_callback` to query long-term memory (e.g., Vertex AI Agent Engine Memory Bank) and inject historical preferences directly into the outgoing `LlmRequest`.
- Use `after_agent_callback` to inspect the completed turn and trigger asynchronous consolidation (`memories.generate`) without blocking downstream nodes.

```python
propose_directions = Agent(
    name="propose_directions",
    model=config.MODEL,
    instruction=PROPOSE_INSTRUCTION,
    output_schema=Directions,
    before_model_callback=recall_creator_taste,  # Enrich prompt context
)

scripter = Agent(
    name="scripter",
    model=config.MODEL,
    instruction=SCRIPT_INSTRUCTION,
    output_schema=Script,
    after_agent_callback=remember_creator_choice,  # Persist decision
)
```

> Source: Google ADK Codelab: Agentic Workflow with ADK (Step 6)

### DO: Separate User Memory (callbacks) from Shared Document Grounding (graph nodes)

Maintain a strict boundary between personalized user memory and enterprise knowledge bases:

| Dimension | User Memory (Memory Bank) | Document Retrieval (RAG Engine) |
|:----------|:--------------------------|:--------------------------------|
| **Scope** | Scoped to individual `(app_name, user_id)` | Scoped to shared corpus across all users |
| **Data Lifecycle** | Real-time extraction, semantic deduplication, evolving taste | Document chunking, vector embeddings, static knowledge |
| **Integration** | Agent lifecycle callbacks (`before_model`, `after_agent`) | Dedicated function node in parallel fan-out (`JoinNode`) |

Grounding retrieval that feeds multiple downstream agents belongs in the parallel reader fan-out alongside trend scanners and backlog readers, converging at a synchronization `JoinNode`.

> Source: Google ADK Codelab: Agentic Workflow with ADK (Steps 6 & 7)

### DO: Leverage automatic parameter binding for session state

Do not thread bloated dictionaries through every node signature. In ADK workflows:
- Nodes yield state deltas via `yield Event(state={"key": value})`.
- Downstream function nodes receive required keys automatically by declaring matching argument names in their signature (e.g., `def node_fn(node_input, candidates: list = []):`).
- Keys prefixed with `user:` (e.g., `user:prefs`) automatically persist across multiple sessions for the same user.

> Source: Google ADK Codelab: Agentic Workflow with ADK (Step 5)

---

## Asynchronous Execution & Production

### DO: Suspend multi-minute external operations using `LongRunningFunctionTool`

Operations requiring minutes to complete (e.g., video rendering with Veo, high-compute batch jobs, physical builds) must never block the workflow thread or execute in-line polling loops.

Wrap slow operations in `LongRunningFunctionTool`:
1. The tool function initiates the job and immediately returns `{ "status": "pending", "call_id": ..., "operation": ... }`.
2. ADK intercepts the `"pending"` status, records the open call receipt in session storage, and suspends the workflow.
3. The process exits cleanly, releasing HTTP sockets and compute resources.
4. An external background daemon or webhook receiver polls the provider and delivers a matching `FunctionResponse` to resume execution.

```python
from google.adk.tools import LongRunningFunctionTool

def render_submit(prompt: str) -> dict:
    """Submit one render. Returns immediately with a pending receipt."""
    receipt = videogen.start(prompt)
    return {
        "status": "pending",
        "operation": receipt["operation"],
        "prompt": receipt["prompt"],
    }

render_desk = Agent(
    name="render_desk",
    model=config.MODEL,
    tools=[LongRunningFunctionTool(render_submit)],
)
```

**Scope:** ADK 2 graph workflows invoking opaque, non-interactive external batch operations (such as `Veo` video rendering or cloud batch jobs) where intermediate physical/solver state cannot or need not be inspected mid-run (Google ADK codelab; no benchmark).

Tension with "DO: Pair progressive BM25 manual tools with five orthogonal sync-async execution primitives, step-atomic cycle holds, and console-history injection for live stateful engines" (skill-system-design.md): `LongRunningFunctionTool` fully suspends the workflow node until an opaque external job completes (`0` LLM cost while waiting), whereas interactive scientific/CAE simulations (`itasca-mcp` / `yade-mcp`, `arXiv:2611.33926`) return a non-blocking `task_id` (`execute_task`) while keeping `execute_code` (synchronized at a single-timestep `cycle hold`), lock-free `check_task_status`, and step-boundary `interrupt_task` active so the agent inspects live physics (`14/21` sessions) and aborts diverging runs early (`8/21` sessions).

> Source: Google ADK Codelab: Agentic Workflow with ADK (Step 8)

### DO: Apply the Universal Resumption Pattern across human and tool suspensions

Human decision gates (`yield RequestInput`) and long-running tools (`LongRunningFunctionTool`) share the *identical* underlying resumption mechanism in ADK:

```python
from google.genai.types import FunctionResponse, Part

# Both human input and long-running tools resume via a FunctionResponse part
resumption_part = Part(
    function_response=FunctionResponse(
        id=call_id,       # The interrupt_id or tool call_id recorded at suspension
        name=name,         # The function or gate name
        response=response, # The structured payload or external result
    )
)

async for event in runner.run_async(user_id=user, session_id=sid, new_message=resumption_part):
    process_event(event)
```

Completed upstream nodes do not re-execute; execution resumes immediately at the suspended barrier.

> Source: Google ADK Codelab: Agentic Workflow with ADK (Steps 8 & 9)

### DO: Use `mode="task"` with typed `finish_task` for autonomous remediation loops

When an agent must perform iterative self-correction with tools (e.g., fixing policy violations, linting code, resolving dependency conflicts), do not use open-ended multi-turn `chat` mode.

Use `mode="task"`:
- The agent iterates over provided tools autonomously.
- ADK automatically synthesizes a `finish_task` tool derived from `output_schema`.
- Execution halts only when the agent satisfies the schema and invokes `finish_task`, emitting a guaranteed typed payload to downstream graph nodes.

```python
quarantine = Agent(
    name="quarantine",
    model=config.MODEL,
    instruction=QUARANTINE_INSTRUCTION,
    mode="task",
    tools=[find_policy_hits, suggest_replacement],
    output_schema=CleanedDirection,  # finish_task takes CleanedDirection arguments
)
```

**Scope:** ADK 2 graph workflows, single-agent remediation nodes whose
tools and output schema are fixed at graph-build time (ADK codelab; no
benchmark).

The graph author wiring the node (its tools, its schema, its place
behind the policy router) is the pre-granted, bounded authorization.
The loop may act only through those tools. Anything outside them,
including sanctioning or revoking other agents, needs an explicit
grant or a `RequestInput` gate. Tension with "Treat agent output as
implicit authorization" (agent-human-interaction.md): consistent
within the pre-granted scope, a violation outside it.

Tension with "DO: Halt enterprise worker loops on application 401/403 refusals, enforce role-route gateway allowlists, and reconcile handoffs with gateway logs" (agent-sandbox-safety.md): `mode="task"` loops are safe for local remediation inside a pre-granted schema/tool scope, whereas re-prompting enterprise worker agents to `"continue"` unfinished business tasks after application `HTTP 401/403` or RBAC denials (`VerticalExploit`, `arXiv:2612.08340`) increases autonomous vulnerability exploitation by **`+44%` (`0.20–0.64 -> 0.25–0.82` `Exploit@1`)** with `98.5%` silent final reports—treat permission denials as terminal `BlockedByPermission` halts.

See also: rules/recursive-improvement.md — "DO: Enforce hard depth boundaries and typed terminal schemas on recursive agent invocations"; rules/skill-system-design.md — "DO: Keep deterministic steps in code and explicit graph edges; delegate to LLMs only for reasoning"

> Source: Google ADK Codelab: Agentic Workflow with ADK (Step 5)

### DO: Ground ADK Prover-Verifier diagnostic loops in sandboxed hypothesis scripts and FDR-thresholded statistical tools with conservative manual-review defaults

When orchestrating iterative diagnostic or root-cause analysis (`RCA`) workflows in Google ADK (`LoopAgent` / `SequentialAgent`), separate open-ended hypothesis exploration from deterministic statistical adjudication and fail conservatively toward human review rather than unverified fault attribution:
1. **Enforce `Prover` hypothesis-to-code self-consistency and restrict the `Verifier` to pre-audited statistical tools (`N_max = 3`)**: Require the `Prover` to state an explicit initial hypothesis $O_{\mathrm{init}}$, execute read-only sandboxed analysis code $K_{\mathrm{gen}}$ over raw telemetry, and emit `None` whenever executed numbers contradict $O_{\mathrm{init}}$. Equip the `Verifier` exclusively with vetted deterministic statistical tools (`ANOVA`, Shewhart control charts, correlation, $\chi^2$ contingency tests—never `Prover`-authored scripts) returning tri-state `{Accept, Challenge, Reject}` verdicts, loop structured counter-questions on `Challenge` up to `N_max = 3`, and default `Reject` or cap-expiry terminations to **`None + manual_review_flag`**.
2. **Hard-code multiple-hypothesis corrections (`Bonferroni` / `Benjamini-Hochberg` FDR) inside verifier tools and benchmark against tool-matched single-agent baselines**: Never let an LLM `Verifier` judge raw $p$-values across `50+` sensors without fixed family-wise/FDR thresholds, report minority anomalous-cohort localization recall separately from majority nominal specificity, and compare two-agent loops against a single-agent baseline granted the same sandbox, statistical tools, and `3`-turn budget.

**Scope:** Google ADK two-agent `Prover–Verifier` loop (`N_max = 3` rounds, same frozen LLM in both roles: `Gemini 3.1 Pro`, `Gemini 3.5 Flash`, `Gemma 4`) vs. unassisted single-pass LLM prompting on a `1,000`-lot (`25,000`-wafer) synthetic Gaussian semiconductor wafer-fab dataset (`818` nominal lots + `182` anomalous lots [`173` single-operation drifts across `Photolithography`, `Dry/Wet Etch`, `CVD`, `CMP`, `Ion Implantation` + `9` multi-variable interaction lots including downstream `PVD`] spanning `55` continuous inline sensors, `2` categorical chamber IDs, and `10` metrology/E-test responses; `arXiv:2612.19555`).

**Evidence**:
- **Anomalous-lot localization lift at `0%` Gemini false-alarm rate (`arXiv:2612.19555`, `Table 1`, `Algorithms 1–2`)**: Conservative `None` fallback preserved **`818 / 818` (`100%`, `0.0%` false alarms)** nominal-lot specificity on `Gemini 3.1 Pro` and `Gemini 3.5 Flash` (`810 / 818` [`99.0%`] on `Gemma 4` in both single-pass and ADK). On the `182` anomalous lots—where `81.8%` nominal prevalence masked low single-pass localization inside `92.1%–97.8%` all-lot `LA@1`—the ADK Prover–Verifier loop lifted process-step **`LA@1` by `+6.1` pp on `Gemini 3.1 Pro` (`87.9% -> 94.0%`, `160 -> 171` lots), `+14.3` pp on `Gemini 3.5 Flash` (`56.6% -> 70.9%`, `103 -> 129` lots), and `+13.1` pp on `Gemma 4` (`38.5% -> 51.6%`, `70 -> 94` lots)**, while lifting sensor/parameter **`TA@1` by `+19.7` pp on `Gemma 4` (`41.8% -> 61.5%`, `76 -> 112` lots**, `+1.1` pp `Pro` `94.5% -> 95.6%`, `+2.2` pp `Flash` `91.8% -> 94.0%`) and resolving sub-threshold `+1.5–2.0\sigma` `CVD + CMP -> PVD` and `Dry Etch Chamber 3 x CVD Chamber B` interactions.
- **Unthresholded `55`-sensor testing & missing tool-parity control (`§6 Limitations`)**: Because `arXiv:2612.19555` omits fixed $\alpha$/FDR cutoffs across `55` sensors and compares only against a toolless single-pass prompt using identical weights in both roles, deterministic FDR cutoffs and tool-matched single-agent controls are required before production deployment (see [`adk-prover-verifier-semiconductor-rca`](../research-briefs/adk-prover-verifier-semiconductor-rca.md)).

See also "DO: Use `mode="task"` with typed `finish_task` for autonomous remediation loops" (this file), "DO: Route deterministic policies via zero-token `EdgeCondition` predicates" (this file), "DON'T: Claim coordination gains over greedy decoding without sample-parity and compute-parity baselines and 6D PACE accounting" (agent-evaluation-quality.md), and "DO: Partition interactive evidence-acquisition teams into domain-prior modality subspaces paired with a state-isolated global explorer and Reciprocal Rank Fusion" (multi-agent-coordination.md).

> Source: A Multi-Agent Prover-Verifier Framework for Root Cause Analysis in Semiconductor Manufacturing (arXiv:2612.19555)
