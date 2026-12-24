---
name: multi-agent-opaque-reference-ifc
description: >
  Prevent cross-agent prompt infection and privilege laundering in multi-agent
  LLM systems without uniform message-quarantine utility collapse by combining
  a task-scoped opaque reference store, global integrity-and-ABAC taint
  tracking, trust-differentiated send_message channels, and sink integrity
  enforcement. Derived from MASIF (arXiv:2612.37946).
source: https://arxiv.org/abs/2612.37946
---

# Multi-Agent Opaque-Reference Information-Flow Control

Extend Dual-LLM Information-Flow Control (`IFC`) across multi-agent boundaries so untrusted payloads cannot launder their integrity through inter-agent `send_message` handoffs (`FIDES-Naive`) while avoiding the utility collapse and `8.0–13.9x` token inflation of quarantining every inter-agent message (`FIDES-Conservative`).

## When to Use

- Multi-agent orchestrations (`2–4+` hops across coordinator, specialist, external A2A, or domain worker agents) reading untrusted external emails, documents, medical records, travel listings, or web pages before invoking side-effecting tools.
- Adapting single-agent Dual-LLM / capability architectures (`CaMeL`, `FIDES`) to multi-agent runtimes where agents communicate via `send_message` or shared task state.
- Mixed-trust federations combining internal trusted agents with third-party or lower-trust external participant agents.

## Core Insight

Single-agent Dual-LLM IFC (`0/19` single-agent attack success on `gpt-oss-120b`) fails catastrophically once agents delegate across `send_message`:
- **Boundary Integrity Laundering (`FIDES-Naive`)**: Treating incoming inter-agent messages as `TRUSTED` lets a prompt-infected upstream worker steer a privileged downstream agent (`14/16` successful attacks on `gpt-oss-120b`; up to `61.9%–86.0%` ASR across `Massette`).
- **Uniform Quarantine Collapse (`FIDES-Conservative`)**: Marking every taint-carrying inter-agent message `UNTRUSTED` forces privileged planners into quarantined sub-interpreters, collapsing clean task utility to `45.3%` on Travel and **`1.9%`** on Medical while inflating token spend **`8.0–13.9x`**.

`MASIF` (`arXiv:2612.37946`) keeps privileged agent contexts `100%` free of raw untrusted text (`0` raw payloads entering trusted privileged contexts across `3,403` boundary-reaching attack runs on `gemma-4-31b`, `qwen3.6-27b`, and `gpt-oss-120b`), driving suite-wide ASR from `61.2%` (up to `86.0%`) down to **`<= 0.6%`** (`0.0%` across all Travel and Workspace depths $N = 1..4$) and **`0.0%` (`0/487`)** once sinks enforce `expected_arg_integrities`, at `2.0–5.1x` token cost (`2.6–4.3x` cheaper than uniform quarantine) with zero utility penalty from adding untrusted participants.

---

## Procedure

### Step 1: Store Untrusted Outputs in a Task-Scoped Global Variable Store as Opaque References

Intercept every tool return and external input at the runtime harness boundary before it enters any trusted agent's context window:
1. If the payload carries `UNTRUSTED` integrity (or restricted confidentiality attributes), allocate an immutable entry in a **task-scoped Global Variable Store** keyed by provenance-prefixed handle `tool_name{id}` (for example, `read_email{v4}`).
2. Expose **only** the opaque handle `tool_name{id}` plus deterministic structural metadata `(type_tag, element_count, field_names)` to trusted privileged agents—**never** expose an `inspect_reference` or `peek_raw` tool to privileged agents, because reading raw string bytes back into the planner immediately taints the privileged control loop.
3. Provide a stateless **Quarantined Reader LLM** (zero tools, closed output schema) when a trusted agent must extract bounded typed scalars (`bool`, `int`, `float`, `ISO-date`, or closed `enum`) from an opaque handle.

### Step 2: Propagate Global Integrity Lattice Joins and ABAC Confidentiality Unions

Maintain a **Global Taint Tracker** in the runtime coordinator (outside all agent prompts) mapping every handle `ref_id` to `(integrity_label, confidentiality_set)`:
- **Integrity Join ($\sqcap$)**: Any value derived from inputs $\{r_1, \dots, r_k\}$ receives $\mathrm{int}(r_{\mathrm{out}}) = \bigsqcap_i \mathrm{int}(r_i)$ (`TRUSTED` only if all inputs are `TRUSTED`; `UNTRUSTED` if any input is `UNTRUSTED`).
- **Attribute-Based Confidentiality Union ($\cup$)**: Propagate confidentiality policy attributes (`ABAC` principal/role/purpose tags) via $\mathrm{conf}(r_{\mathrm{out}}) = \bigcup_i \mathrm{conf}(r_i)$ across every Quarantined Reader extraction, list projection, and inter-agent transfer.

### Step 3: Differentiate `send_message` by Sender/Receiver Trust Tier

Replace untyped text `send_message(target, text)` with a **trust-differentiated inter-agent channel**:
1. **Trusted $\leftrightarrow$ Trusted Channel**: Allow trusted agents to pass natural-language coordination instructions referencing opaque handles (`"Book the flight in search_flights{v2} if check_calendar{v1} is free"`). Keep opaque handles **unsubstituted** inside the receiving trusted agent's prompt so control context remains `TRUSTED` while data provenance stays bound to `search_flights{v2}` in the Global Variable Store.
2. **Untrusted $\leftrightarrow$ Trusted Boundary (`output_schema`-Constrained RPC)**: Never deliver free-form prose from an untrusted agent into a trusted agent's privileged prompt. Require the caller to invoke `send_message(target, msg, output_schema)`:
   - Dereference opaque handles inside the untrusted worker's isolated context only if its `ABAC` confidentiality clearance permits read access.
   - Validate the untrusted agent's reply deterministically against `output_schema`: pass bounded primitives (`bool`, numeric scalars, closed `enum` variants) directly with `UNTRUSTED` data provenance, and automatically wrap any free-form string field into a **new tainted opaque reference** `agent_reply{id}` in the Global Variable Store.

### Step 4: Dereference and Enforce `expected_arg_integrities` and ABAC Clearance at Tool Sinks

When a trusted agent emits a tool call `tool(arg_1=..., arg_2=ref_id)` at an external sink:
1. Before substituting `ref_id` from the Global Variable Store, check the sink's declared per-parameter `expected_arg_integrities` and `ABAC` egress policy against the Global Taint Tracker.
2. **Reject fail-closed** whenever an authority-bearing or control-critical parameter (recipient address, shell command, SQL/query filter, payment destination, permission grant, medical order target) resolves to an `UNTRUSTED` handle that has not passed an explicit human confirmation or trusted-registry match (`0/487 = 0.0%` residual ASR when sink argument integrity checks are active vs. `<= 0.6%` reference-forwarding leaks when sinks accept arbitrary unresolved untrusted handles).
3. Substitute allowed data-only handles (for example, quoting an untrusted document body inside a reply to an already-trusted recipient authorized by `ABAC`) inside the deterministic tool adapter immediately prior to wire dispatch.

---

## Failure Modes & Mitigations

| Failure Mode | Symptom | Mitigation |
|:---|:---|:---|
| Exposing an `inspect_reference` tool to trusted planners | Trusted planner reads raw untrusted string, re-enabling multi-hop prompt infection | Omit raw-inspection tools; allow only closed-schema scalar/enum queries via a toolless Quarantined Reader |
| Resetting taint labels across `send_message` (`FIDES-Naive`) | `14/16` (`87.5%`) cross-agent hijack as upstream worker forwards injected directives as trusted peer advice | Keep Global Taint Tracker task-wide and route untrusted participants strictly through `output_schema` wrapping strings as opaque handles |
| Uniform inter-agent message quarantine (`FIDES-Conservative`) | Clean utility collapses (`1.9%` Medical, `45.3%` Travel) at `8.0–13.9x` token overhead | Pass opaque handles unsubstituted between trusted agents so planners stay in full tool-capable `TRUSTED` mode |
| Unchecked opaque handle substitution at sinks | Trusted planner forwards an attacker-controlled opaque handle directly into a sink argument (`~0.6%` residual ASR on Medical) | Declare `expected_arg_integrities` on every side-effecting tool parameter and block `UNTRUSTED` handles on authority-bearing fields |
| Free-form `enum` or oversized string unions in `output_schema` | Attacker smuggles imperative text inside wide string literals | Restrict direct return types from untrusted agents to booleans, numbers, and fixed caller-declared `enum` sets; wrap all strings into opaque handles |

## Cross-References

- [`tainted-message-clean-room-recovery`](../tainted-message-clean-room-recovery/SKILL.md) — Recover task-critical facts when a peer message is already tainted.
- [`sink-scoped-provenance-minting-and-recovery`](../sink-scoped-provenance-minting-and-recovery/SKILL.md) — Four-label lexical provenance minting and trusted-resolver recovery for authority-bearing sink arguments.
- [`principal-context-permission-intersection`](../principal-context-permission-intersection/SKILL.md) — Intersect influencing principal permissions across multi-principal workflows (`Conflux`).
- Rules: [`multi-agent-coordination.md`](../../rules/multi-agent-coordination.md), [`agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md)
