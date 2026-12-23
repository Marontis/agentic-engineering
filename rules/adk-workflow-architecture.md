# ADK Workflow Architecture Rules

> Research-backed guardrails for designing, orchestrating, routing, and deploying
> multi-agent graph workflows with Google Agent Development Kit (ADK) 2. These rules
> should be active whenever designing, reviewing, or debugging agent workflows.
>
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

---

## Control Flow & Determinism

### DO: Enforce human approvals and safety gates in the runtime, NOT in prompt instructions

System prompt directives instructing a model to "ask the user for confirmation before proceeding" are advisory.

- Suspends the workflow engine immediately, recording an open interrupt in the session store (`sessions.db`).
- Halts execution cleanly without consuming active worker threads or LLM tokens.
- Resumes execution *only* when an external, schema-validated `FunctionResponse` matching the `interrupt_id` arrives. Arbitrary chat text cannot advance the graph.

**Scope:** ADK 2 graph workflows with human decision points (ADK codelab; no benchmark); the arXiv:2609.38415 evidence is from a UK AISI simulated cybersecurity evaluation of GPT-6 Astra with LLM-simulated tools and cyber safeguards disabled.

> Source: Google ADK Codelab: Agentic Workflow with ADK (Steps 2 & 4); Evaluating Whether GPT-6 Astra Performs Unsanctioned Supply-Chain Attacks (arXiv:2609.38415); Auditable Authorization for LLM Agents (arXiv:2611.19237)

---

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

---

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

**Scope:** Multi-step Google ADK workflow and session-state architectures.

> Source: Google ADK Codelab: Agentic Workflow with ADK (Step 6)

---

### DO: Separate User Memory (callbacks) from Shared Document Grounding (graph nodes)

Maintain a strict boundary between personalized user memory and enterprise knowledge bases:

| Dimension | User Memory (Memory Bank) | Document Retrieval (RAG Engine) |
|:----------|:--------------------------|:--------------------------------|
| **Scope** | Scoped to individual `(app_name, user_id)` | Scoped to shared corpus across all users |
| **Data Lifecycle** | Real-time extraction, semantic deduplication, evolving taste | Document chunking, vector embeddings, static knowledge |
| **Integration** | Agent lifecycle callbacks (`before_model`, `after_agent`) | Dedicated function node in parallel fan-out (`JoinNode`) |

Grounding retrieval that feeds multiple downstream agents belongs in the parallel reader fan-out alongside trend scanners and backlog readers, converging at a synchronization `JoinNode`.

**Scope:** Multi-step Google ADK workflow and session-state architectures.

> Source: Google ADK Codelab: Agentic Workflow with ADK (Steps 6 & 7)

---

### DO: Leverage automatic parameter binding for session state

Do not thread bloated dictionaries through every node signature. In ADK workflows:
- Nodes yield state deltas via `yield Event(state={"key": value})`.
- Downstream function nodes receive required keys automatically by declaring matching argument names in their signature (e.g., `def node_fn(node_input, candidates: list = []):`).
- Keys prefixed with `user:` (e.g., `user:prefs`) automatically persist across multiple sessions for the same user.

**Scope:** Multi-step Google ADK workflow and session-state architectures.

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


> Source: Google ADK Codelab: Agentic Workflow with ADK (Step 8)

---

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

**Scope:** Multi-step Google ADK workflow and session-state architectures.

> Source: Google ADK Codelab: Agentic Workflow with ADK (Steps 8 & 9)

---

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



> Source: Google ADK Codelab: Agentic Workflow with ADK (Step 5)

---

### DO: Ground ADK Prover-Verifier diagnostic loops in sandboxed hypothesis scripts and FDR-thresholded statistical tools with conservative manual-review defaults

When orchestrating iterative diagnostic or root-cause analysis (`RCA`) workflows in Google ADK (`LoopAgent` / `SequentialAgent`), separate open-ended hypothesis exploration from deterministic statistical adjudication and fail conservatively toward human review rather than.

1. **Enforce `Prover` hypothesis-to-code self-consistency and restrict the `Verifier` to pre-audited statistical tools (`N_max = 3`)**: Require the `Prover` to state an explicit initial hypothesis.
2. **Hard-code multiple-hypothesis corrections (`Bonferroni` / `Benjamini-Hochberg` FDR) inside verifier tools and benchmark against tool-matched single-agent baselines**: Never let an LLM `Verifier` judge raw.

**Scope:** Google ADK two-agent `Prover–Verifier` loop (`N_max = 3` rounds, same frozen LLM in both roles: `Gemini 3.1 Pro`, `Gemini 3.5 Flash`, `Gemma 4`) vs. unassisted single-pass LLM prompting on a `1,000`-lot (`25,000`-wafer) synthetic Gaussian.

**Evidence:** - **Anomalous-lot localization lift at `0%` Gemini false-alarm rate (`arXiv:2612.19555`, `Table 1`, `Algorithms 1–2`)**: Conservative `None` fallback preserved **`818 / 818` (`100%`, `0.0%` false alarms)** nominal-lot specificity on `Gemini 3.1 Pro` and `Gemini 3.5 Flash` (`810 / 818` [`99.0%`] on `Gemma 4` in both single-pass and ADK).

> Source: A Multi-Agent Prover-Verifier Framework for Root Cause Analysis in Semiconductor Manufacturing (arXiv:2612.19555)

---

## Related Skills

- [`verified-policy-action-governance`](../skills/verified-policy-action-governance/SKILL.md) — Authorize every LLM-proposed tool call deterministically against a policy bundle that was generated offline and checked with an SMT solver.
- [`dependency-scoped-plan-validation`](../skills/dependency-scoped-plan-validation/SKILL.md) — Validate that pending tool actions derive from current, un-superseded memory dependencies before execution in multi-agent and distributed systems.
- [`covert-tool-injection-defense`](../skills/covert-tool-injection-defense/SKILL.md) — How to defend against covert indirect prompt injection through tool outputs.
- [`observation-dependency-step-fusion`](../skills/observation-dependency-step-fusion/SKILL.md) — Reduce multi-step tool-use reasoning rounds and inference cost in `CodeAct` and programmatic tool agents by fusing.
- [`port-contract-manifest-orchestration`](../skills/port-contract-manifest-orchestration/SKILL.md) — Orchestrate multi-stage, multi-agent asset and document pipelines in plain Markdown without imperative glue code.
- [`state-anchored-trajectory-auditing`](../skills/state-anchored-trajectory-auditing/SKILL.md) — Audit multi-session, shared-ledger multi-agent workflows against gradual alignment decay without perimeter.
- [`scoped-multi-agent-harness-composition`](../skills/scoped-multi-agent-harness-composition/SKILL.md) — Adapt multi-agent harnesses across closed-loop campaigns, coding, and interactive API workflows by decoupling a.
- [`shared-console-async-simulation-mcp`](../skills/shared-console-async-simulation-mcp/SKILL.md) — Connect LLM agents to live, stateful, long-running simulation, CAD/CAE, or scientific computing engines via a.
- [`poisoned-skill-tool-call-authorization`](../skills/poisoned-skill-tool-call-authorization/SKILL.md) — Authorize each tool call at the before-tool-call boundary when the agent follows third-party skills that may be poisoned.
- [`schema-derived-write-integrity-gate`](../skills/schema-derived-write-integrity-gate/SKILL.md) — Enforce prompt-injection write integrity for small language model (SLM) and local tool-using agents without model-written security artifacts.
- [`counterfactual-tool-dependency-induction`](../skills/counterfactual-tool-dependency-induction/SKILL.md) — - Induce runtime-verified tool dependency graphs ahead of time without task trajectories by synthesizing per-tool.
- [`skeptical-mcp-state-parameter-override`](../skills/skeptical-mcp-state-parameter-override/SKILL.md) — Harden Model Context Protocol (MCP) tool boundaries against LLM parameter omission, placeholder fabrication.
- [`unified-capability-gateway`](../skills/unified-capability-gateway/SKILL.md) — Route every agent capability invocation through a single multi-stage pipeline for subject binding, contract resolution, policy enforcement, authorization, and dispatch.
- [`universal-tool-defense`](../skills/universal-tool-defense/SKILL.md) — Multi-layered defense framework protecting tool-integrated LLM agents against direct prompt injection, indirect prompt injection, memory poisoning, and backdoor tools.
- [`verifier-equivalent-comparative-update-vetting`](../skills/verifier-equivalent-comparative-update-vetting/SKILL.md) — - Vet candidate persistent memory, prompt, or code-skill updates before commit by synthesizing visibly divergent.
- [`prefix-preserving-context-assembly`](../skills/prefix-preserving-context-assembly/SKILL.md) — Database-inspired prompt context assembly and compaction for long-horizon agents.
- [`residual-auth-state-preservation`](../skills/residual-auth-state-preservation/SKILL.md) — Preserve and verify authorization state that language agents must maintain under token revocation, session expiry, and delegated-scope changes, and keep stored user approvals bound to the context they were granted in.
- [`syscall-inferred-stateful-ifc-monitoring`](../skills/syscall-inferred-stateful-ifc-monitoring/SKILL.md) — Mediate OS-level agent command execution by running commands speculatively inside a per-directory OverlayFS and.

## Sources

- [arXiv:2609.38415 (arXiv:2609.38415)](https://arxiv.org/abs/2609.38415)
- [Auditable Authorization for LLM Agents: Empirical Evidence Across Model, Harness, and Workflow Layers (arXiv:2611.19237)](https://arxiv.org/abs/2611.19237)
- [A Multi-Agent Prover-Verifier Framework for Root Cause Analysis in Semiconductor Manufacturing (arXiv:2612.19555)](https://arxiv.org/abs/2612.19555)
