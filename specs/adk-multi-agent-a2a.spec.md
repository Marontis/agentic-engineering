# ADK Multi-Agent A2A Specification Template

> Fill in this template when designing a distributed, multi-agent system communicating
> across service boundaries via the Agent-to-Agent (A2A) protocol and Gemini Enterprise
> Agent Runtime.
>
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

---

## 1. System Architecture & Agent Federation

### What is the multi-agent topology?

- [ ] **Hierarchical Coordinator**: One central root agent delegates tasks to specialized subordinate A2A agents.
- [ ] **Chained Pipeline**: Autonomous agents pass artifacts sequentially across A2A endpoints.
- [ ] **Peer Mesh**: Independent peer agents discover each other dynamically via an Agent Directory registry.
- [ ] **Hybrid**: Central coordinator with autonomous peer-to-peer sub-clusters.
- [ ] **Compute-Parity Justification (`PACE`, `arXiv:2611.17610`)**: Verified that multi-agent communication is justified by partitioned evidence ($I(Y (see [`pace-multi-agent-compute-parity-synthesis`](../research-briefs/pace-multi-agent-compute-parity-synthesis.md)).
- [ ] **Task-Coupling Precheck, Decomposer Sizing & Stop-and-Ship Budget Recycling (`arXiv:2612.11426`, `arXiv:2612.10099`)**: Verify positive budget-matched collaboration gain $\Delta_{\mathrm{CI}} > 0$ (avoiding multi-agent splits on (see [`collaborative-intelligence-multi-agent-roadmap`](../research-briefs/collaborative-intelligence-multi-agent-roadmap.md)).

### Agent Inventory & Roles:

| Agent Name | Role / Specialization | Deployment Target | Protocol Interface |
|:-----------|:----------------------|:------------------|:-------------------|
| `root_coordinator` | Request triage, user interaction, routing | Cloud Run / GKE | Web / SSE to client |
| `reservation_agent` | Table availability, booking commitments | Agent Runtime | A2A JSON-RPC 2.0 |
| `inventory_agent` | Product catalog, stock verification | Agent Runtime | A2A JSON-RPC 2.0 |
| `billing_agent` | Payment token verification, invoicing | Agent Runtime (Isolated) | A2A JSON-RPC 2.0 |

---

## 2. Agent Card & Capability Declarations (`agent.json`)

Each federated agent must expose an authenticated Agent Card declaring its capabilities and security requirements:

```json
{
  "name": "reservation-service-agent",
  "version": "1.0.0",
  "description": "Handles restaurant reservations, seating checks, and cancellations.",
  "endpoints": {
    "a2a": "https://reservation-agent-runtime.cloud.run/a2a/v1"
  },
  "capabilities": [
    {
      "name": "check_table_availability",
      "description": "Check open slots for given party size and timestamp.",
      "input_schema": {
        "type": "object",
        "properties": {
          "party_size": {"type": "integer"},
          "datetime": {"type": "string", "format": "date-time"}
        },
        "required": ["party_size", "datetime"]
      }
    }
  ],
  "authentication": {
    "type": "OIDC",
    "audience": "https://reservation-agent-runtime.cloud.run"
  }
}
```

- [ ] Agent Card published at `/.well-known/agent.json`
- [ ] Capabilities declared with OpenAPI-compatible JSON schemas
- [ ] OIDC Audience configured for mutual authentication
- [ ] **Pre-Invocation Agent Card Screening (`SecCARD`, `arXiv:2611.18887`)**: External Agent Cards (`/.well-known/agent-card.json` / `agent.json`) are NOT trusted on JWS signature or OIDC `audience` alone (see [`agent-card-discovery-validation`](../skills/agent-card-discovery-validation/SKILL.md)).

---

## 3. Communication Protocol & Envelope Structure

### What transport and message protocol will be used?

- [ ] **JSON-RPC 2.0 over HTTPS** (Standard A2A baseline)
- [ ] **gRPC Streaming** (Low-latency bidirectional agent communication)
- [ ] **Cloud Pub/Sub Asynchronous Queues** (Decoupled event-driven federation)

### Message Envelope Specification:

- [ ] **`session_id`**: Maintained across inter-agent hops for end-to-end trace correlation.
- [ ] **`traceparent`**: W3C distributed tracing context passed in headers.
- [ ] **Caller Identity Token**: Signed Google ID token verifying caller authority.
- [ ] **Timeout & Deadlines**: Explicit deadline header passed (default: 15 seconds).

---

## 4. Security & Delegation Boundaries

### How are inter-agent requests authenticated and authorized?

- [ ] **Google Cloud Service Account OIDC**: Callers generate ID tokens via IAM and target the recipient's audience.
- [ ] **Scoped Delegation**: Coordinator forwards the original user's identity claims using IAM Workload Identity.
- [ ] **Data Minimization**: Subagents receive only the fields necessary for their subtask, not the entire conversational history.
- [ ] **Byzantine Subtask Aggregation (`SecMAS`, `arXiv:2611.17883`)**: When delegating objective informational subtasks across $m_i \ge 2f_i + 2$ third-party/federated workers, aggregate independent responses via trimmed (see [`similarity-consensus-subtask-aggregation`](../skills/similarity-consensus-subtask-aggregation/SKILL.md)).
- [ ] **Cross-Layer Persistent Compromise Monitoring (`Swarm Shepherd`, `arXiv:2611.18693`)**: When federated agents share persistent vector/SQLite stores (`L1`), mutable prompts/skills (`L2`), or tool containers (`L3`), run a zero-LLM (see [`multi-layer-compromise-filtering-and-traceback`](../skills/multi-layer-compromise-filtering-and-traceback/SKILL.md)).
- [ ] **No Cross-Boundary KV-Cache Latent Handoffs on Untrusted Inputs (`Chasm`, `arXiv:2611.34278` (see [`chasm-cross-model-latent-handoff-security-defensive-lessons`](../research-briefs/chasm-cross-model-latent-handoff-security-defensive-lessons.md)).
- [ ] **Swarm Anti-Collusion Heterogeneity, Coalition Separation-of-Duty & Edge/Graph Handoff Contracts (`arXiv:2611.39412`, `arXiv:2611.41026`, `arXiv:2611.38998`)**: Mix `2–3` model families across concurrent worker fleets sharing (see [`schelling-point-swarm-collusion-salience-and-precedent`](../research-briefs/schelling-point-swarm-collusion-salience-and-precedent.md)).
- [ ] **Obligation-Tiered Precommit & Post-Output Handoff Verification (`FormalClaw`, `arXiv:2612.00411` (see [`obligation-tiered-handoff-verification`](../skills/obligation-tiered-handoff-verification/SKILL.md)).
- [ ] **Role-Separated Operational Swarm Commons Governance (`arXiv:2612.07908`)**: On shared writable agent commons (proof/code/skill libraries), enforce harness-injected `X-Agent-ID` headers, secret-ballot juror redaction, immediate (see [`independent-jury-operational-swarm-governance`](../skills/independent-jury-operational-swarm-governance/SKILL.md)).
- [ ] **Digest-Locked Field Consent, Three-Level Forensic Traceback, Routing-Only KV Bounds & Causal Collusion Controls (`arXiv:2612.09034`, `arXiv:2612.09438`, `arXiv:2612.08683`, `arXiv:2612.08633`)**: Verify unchanged `SHA-256` (see [`hierarchical-proxy-likelihood-forensic-localization`](../skills/hierarchical-proxy-likelihood-forensic-localization/SKILL.md)).
- [ ] **Session-Stateful Deterministic Commit Oracles, Evidential Debate, Structural Anti-Collusion & Peer-Artifact Quarantine (`arXiv:2612.16953`, `arXiv:2612.15896`, `arXiv:2612.16607`, `arXiv:2612.15466`)**: On formalizable (see [`protocol-level-reliability-false-commitment-audit`](../research-briefs/protocol-level-reliability-false-commitment-audit.md)).

### Error Handling & Fallback Contracts:

- [ ] Subagent unreachable: Return graceful degradation payload to coordinator within 3 retries.
- [ ] Subagent schema violation: Intercept and flag in coordinator; do not pass raw error to end user.
- [ ] Circuit breaker enabled: Trips after 3 consecutive failures to prevent cascading latency.

---

## 5. Deployment & Runtime Operations

### Agent Runtime Hosting:

```bash
# Register agent in Gemini Enterprise Agent Runtime
gcloud alpha agent-engine agents create reservation-agent \
    --region=us-central1 \
    --source-dir=./reservation_agent \
    --agent-card=./reservation_agent/agent.json \
    --service-account=agent-runtime-sa@$PROJECT_ID.iam.gserviceaccount.com
```

- [ ] Provisioned service accounts with minimal IAM roles
- [ ] Configured health check endpoint (`/healthz`)
- [ ] Integrated Cloud Logging and Cloud Trace for distributed inter-agent visibility
