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
