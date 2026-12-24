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
- Resumes execution *only* when an external, schema-validated `FunctionResponse` matching the `interrupt_id` arrives.

**Scope:** ADK 2 graph workflows with human decision points (ADK codelab; no benchmark); the arXiv:2609.38415 evidence is from a UK AISI simulated cybersecurity evaluation of GPT-6 Astra with LLM-simulated tools and cyber safeguards disabled; Google ADK 2.14.0 parallel tool-confirmation audit across 18 episodes/model on GPT-6.1-Sol, DeepSeek V4.1 Flash, and Claude Haiku 5.5 (arXiv:2611.19237).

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

- The agent iterates over provided tools autonomously.
- ADK automatically synthesizes a `finish_task` tool derived from `output_schema`.
- Execution halts only when the agent satisfies the schema and invokes `finish_task`, emitting a guaranteed typed payload to downstream graph nodes.

The graph author wiring the node (its tools, its schema, its place behind the policy router) is the pre-granted, bounded authorization.

**Scope:** ADK 2 graph workflows, single-agent remediation nodes whose tools and output schema are fixed at graph-build time (ADK codelab; no benchmark).

> Source: Google ADK Codelab: Agentic Workflow with ADK (Step 5)

---

### DO: Ground ADK Prover-Verifier diagnostic loops in sandboxed hypothesis scripts and FDR-thresholded statistical tools with conservative manual-review defaults

When orchestrating iterative diagnostic or root-cause analysis (`RCA`) workflows in Google ADK (`LoopAgent` / `SequentialAgent`), separate open-ended hypothesis exploration from deterministic statistical adjudication and fail conservatively toward human review rather than unverified fault attribution:.

1. **Enforce `Prover` hypothesis-to-code self-consistency and restrict the `Verifier` to pre-audited statistical tools (`N_max = 3`)**: Require the `Prover` to state an explicit initial hypothesis $O_{\mathrm{init}}$, execute read-only sandboxed analysis code $K_{\mathrm{gen}}$ over raw telemetry, and emit `None` whenever executed numbers contradict $O_{\mathrm{init}}$.
2. **Hard-code multiple-hypothesis corrections (`Bonferroni` / `Benjamini-Hochberg` FDR) inside verifier tools and benchmark against tool-matched single-agent baselines**: Never let an LLM `Verifier` judge raw $p$-values across `50+` sensors without fixed family-wise/FDR thresholds, report minority anomalous-cohort localization recall separately from majority nominal specificity, and compare two-agent loops against a single-agent baseline granted the same sandbox, statistical tools, and `3`-turn budget.

**Scope:** Google ADK two-agent `Prover–Verifier` loop (`N_max = 3` rounds, same frozen LLM in both roles: `Gemini 3.1 Pro`, `Gemini 3.5 Flash`, `Gemma 4`) vs. unassisted single-pass LLM prompting on a `1,000`-lot (`25,000`-wafer) synthetic Gaussian semiconductor wafer-fab dataset (`818` nominal lots + `182` anomalous lots [`173` single-operation drifts across `Photolithography`, `Dry/Wet Etch`, `CVD`, `CMP`, `Ion Implantation` + `9` multi-variable interaction lots including downstream `PVD`] spanning `55` continuous inline sensors, `2` categorical chamber IDs, and `10` metrology/E-test responses; `arXiv:2612.19555`).

> Source: A Multi-Agent Prover-Verifier Framework for Root Cause Analysis in Semiconductor Manufacturing (arXiv:2612.19555)

---

## Related Skills

- [`deontic-receipt-discharged-tool-authorization`](../skills/deontic-receipt-discharged-tool-authorization/SKILL.md) — Mediate every proposed agent tool call outside the LLM through a load-time-compiled deontic policy engine (`Permissions`, `Prohibitions`, `Obligations`, `Dispensations`) that separates cryptographic credential verification from policy-named issuer authority, consumes operation-digest approvals atomically before dispatch, and discharges follow-on obligations strictly via third-party signed receipts.
- [`cross-interception-governance-differential-testing`](../skills/cross-interception-governance-differential-testing/SKILL.md) — Differentially test multi-point AI agent governance layers (SDK wrappers, MCP gateways, HTTP egress proxies, and coding-agent pre-tool hooks) against a single Policy Decision Point using wire-tapped request witnesses, reason-coded expressibility auditing, boundary value grids, and dual-engine + shared-helper mutation testing.
- [`google-adk`](../skills/google-adk/SKILL.md) — Design, orchestrate, secure, federate, and evaluate production multi-agent systems with Google Agent Development Kit (ADK 2).
- [`verified-policy-action-governance`](../skills/verified-policy-action-governance/SKILL.md) — Authorize every LLM-proposed tool call deterministically against a policy bundle that was generated offline and checked with an SMT solver.
- [`mcp-server-design`](../skills/mcp-server-design/SKILL.md) — Best practices for designing MCP servers in the era of progressive tool discovery and programmatic tool calling (code mode).
- [`state-anchored-trajectory-auditing`](../skills/state-anchored-trajectory-auditing/SKILL.md) — Audit multi-session, shared-ledger multi-agent workflows against gradual alignment decay without perimeter over-refusal by combining deterministic state-divergence, provenance, and debate-capitulation anchors with a conformal-calibrated intent-divergence scorer and a grey-zone disagreement arbiter.
- [`observation-dependency-step-fusion`](../skills/observation-dependency-step-fusion/SKILL.md) — Reduce multi-step tool-use reasoning rounds and inference cost in `CodeAct` and programmatic tool agents by fusing all observation-resolved operations plus prerequisite lookups for deferred observation-dependent operations into each execution block, while selectively printing only values the next reasoning turn must inspect (`ODFuse`).
- [`dependency-scoped-plan-validation`](../skills/dependency-scoped-plan-validation/SKILL.md) — Validate that pending tool actions derive from current, un-superseded memory dependencies before execution in multi-agent and distributed systems.
- [`port-contract-manifest-orchestration`](../skills/port-contract-manifest-orchestration/SKILL.md) — Orchestrate multi-stage, multi-agent asset and document pipelines in plain Markdown without imperative glue code by pairing topology-decoupled file/parameter port signatures with symbolic wave data-flow auditing, per-worker CWD sandboxing, zero-LLM MCP lifecycle manifests, and session-resumed surgical edits.
- [`covert-tool-injection-defense`](../skills/covert-tool-injection-defense/SKILL.md) — How to defend against covert indirect prompt injection through tool outputs.
- [`scoped-multi-agent-harness-composition`](../skills/scoped-multi-agent-harness-composition/SKILL.md) — Adapt multi-agent harnesses across closed-loop campaigns, coding, and interactive API workflows by decoupling a provenance-typed shared evidence graph from three isolated editors (role procedures, handoff coordination, and memory policy) followed by isolated public probing and tested-component composition.
- [`schema-derived-write-integrity-gate`](../skills/schema-derived-write-integrity-gate/SKILL.md) — Enforce prompt-injection write integrity for small language model (SLM) and local tool-using agents without model-written security artifacts.
- [`counterfactual-tool-dependency-induction`](../skills/counterfactual-tool-dependency-induction/SKILL.md) — - Induce runtime-verified tool dependency graphs ahead of time without task trajectories by synthesizing per-tool executable contracts, testing input-provenance and state-precondition edges via counterfactual sandbox execution, and applying bounded one-hop retrieval propagation.
- [`universal-tool-defense`](../skills/universal-tool-defense/SKILL.md) — Multi-layered defense framework protecting tool-integrated LLM agents against direct prompt injection, indirect prompt injection, memory poisoning, and backdoor tools.
- [`poisoned-skill-tool-call-authorization`](../skills/poisoned-skill-tool-call-authorization/SKILL.md) — Authorize each tool call at the before-tool-call boundary when the agent follows third-party skills that may be poisoned.
- [`prefix-preserving-context-assembly`](../skills/prefix-preserving-context-assembly/SKILL.md) — Database-inspired prompt context assembly and compaction for long-horizon agents.

## Sources

- [arXiv:2609.38415 (arXiv:2609.38415)](https://arxiv.org/abs/2609.38415)
- [Auditable Authorization for LLM Agents: Empirical Evidence Across Model, Harness, and Workflow Layers (arXiv:2611.19237)](https://arxiv.org/abs/2611.19237)
- [A Multi-Agent Prover-Verifier Framework for Root Cause Analysis in Semiconductor Manufacturing (arXiv:2612.19555)](https://arxiv.org/abs/2612.19555)
