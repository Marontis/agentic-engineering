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
- [ ] **Graph-Constrained Decentralized Mesh (`N = 50–1,000+` peers or `100K+` owner-private tools, `arXiv:2611.15521`)**: When global Agent Card registries overflow context or `HMAC`/credentialed tools require owner-local `result` execution, run bounded `2`-hop neighbor capability-summary warmup ($W_i$), separate per-task loop/DAG caches ($h_{i,t}$) from cross-task semantic LLM routing memory ($M_{i,t}$) gated by `"DO: Pass every self-modification through one acceptance gate"` (`rules/recursive-improvement.md`), and monitor per-neighbor delivery receipts to quarantine misrouting hubs ([`topology-warmup-decentralized-routing`](../skills/topology-warmup-decentralized-routing/SKILL.md)).
- [ ] **Compute-Parity Justification (`PACE`, `arXiv:2611.17610`)**: Verified that multi-agent communication is justified by partitioned evidence ($I(Y; X_j \mid X_{\text{shared}}, X_i) > 0$), an asymmetric external verifier ($R_{\text{sys}}$), or cross-model error decorrelation ($\rho_{\text{het}} < \rho_{\text{hom}}$), and benchmarked against `Category B` ($k$-sample `CoT-SC` / majority vote) and `Category C` budget-matched single-agent baselines across $\mathbf{R} = \langle R_{\text{reason}}, R_{\text{token}}, R_{\text{cost}}, R_{\text{lat}}, R_{\text{sample}}, R_{\text{sys}} \rangle$ ([`pace-multi-agent-compute-parity-synthesis`](../research-briefs/pace-multi-agent-compute-parity-synthesis.md)).
- [ ] **Bounded `<= 2`-Hop Routing Diameter & Parallel Tool-Batching Preflight (`CypherMAS`, `arXiv:2611.33242`)**: Inter-agent message/tool relays cap shortest-path diameter at `<= 2` hops (`Star` / `Bipartite` / `2`-tier hubs rather than linear `Chain`/`Ring`, where `10/11` models hit `0.00` Global Completion Rate at $N=25$ and cost inflates `10x–55x`), verify hub/relay checkpoints (`>= 13B–27B` active parameters; avoid `<= 4B`-active MoE) on simultaneous multi-request parallel `send_message` batching (`catching 75%–92%` single-hop drops), and enforce `(request_id, hop_ttl)` deduplication + `NO_ACK` terminal states ([`cyphermas-multi-agent-routing-reliability-benchmark`](../research-briefs/cyphermas-multi-agent-routing-reliability-benchmark.md)).
- [ ] **Coordinator Span-of-Control Sizing, Neighbor Stigmergy & Queue-Threshold Fallback (`NatureSwarm`, `arXiv:2612.06455`)**: Before scaling a single-reply central coordinator past `8–10` agents in a shared environment, fit $S(N) = S_8 - \beta\log_2(N/8)$ on `8, 16, 32`-agent pilots (`3.2` pp MAE out to `128` agents) to solve for $N^* = 8\cdot 2^{(S_8-T)/\beta}$; beyond $N^*$ or under continuous-clock inference latency (`-18.9` pp coordinator inversion at `32` drones), replace global message boards (`18x–19.4x` higher cost, `-72.0` pp herding/noise loss at `256` counties) with `1`-hop neighbor alerts + decaying shared local state maps, and switch automatically to local rules when `>= 9` agents queue idle, `>= 50%` of orders are stale/out-of-range, or the coordinator is silent for `6` steps (`+16.8` pp under disruptions; [`natureswarm-span-of-control-and-local-stigmergy-scaling`](../research-briefs/natureswarm-span-of-control-and-local-stigmergy-scaling.md)).
- [ ] **Task-Coupling Precheck, Decomposer Sizing & Stop-and-Ship Budget Recycling (`arXiv:2612.11426`, `arXiv:2612.10099`)**: Verify positive budget-matched collaboration gain $\Delta_{\mathrm{CI}} > 0$ (avoiding multi-agent splits on tightly coupled sequential state transitions like `PlanCraft` [`-70.0%`], upgrading the top-level decomposer [`+11` pp vs. `+2.6` pp subordinate retrievers], and maintaining dual task + progress ledgers [`-31%` `GAIA` drop when omitted]; [`collaborative-intelligence-multi-agent-roadmap`](../research-briefs/collaborative-intelligence-multi-agent-roadmap.md)), and on verifiable multi-task backlogs recycle unspent `stop-and-ship` attempts across open tasks via round-robin `Rotation` or label-free accept-rate `Index` (`forbidding fixed unrecycled B/T and inverse-acceptance 1/q caps`) with secondary review on low-accept hard shipments ([`stop-and-ship-verifier-forfeiture-audit`](../skills/stop-and-ship-verifier-forfeiture-audit/SKILL.md)).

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
- [ ] **Pre-Invocation Agent Card Screening (`SecCARD`, `arXiv:2611.18887`)**: External Agent Cards (`/.well-known/agent-card.json` / `agent.json`) are NOT trusted on JWS signature or OIDC `audience` alone; gate discovery registration behind (1) A2A `v1.0.0` `8`-required-field schema validation, (2) deterministic Unicode-normalized NLP/URL/TF-IDF consistency rules, and (3) a `6 KB`-truncated `<UNTRUSTED_CARD>` check in a dedicated toolless, memoryless frontier-tier LLM judge (`GPT-5.5` `97.0%` perturbation recall at `1.7%` seed FPR; `Gemini 3.1 Flash Lite` `92.3%` at `6.7%` FPR; avoid uncalibrated `8B–14B` judges with `44.0%–46.5%` wild FPR), pinning admitted cards by content hash ([`agent-card-discovery-validation`](../skills/agent-card-discovery-validation/SKILL.md)).
- [ ] **Structured AgentCard Governance Extension (`agentest`, `arXiv:2612.11767`)**: Declare approval-gated effects, compensating/undo tool pairs, and allowed handoff data scopes in a structured `AgentCard` governance extension rather than free-text `skills.examples` so offline ternary `{pass, fail, n/a}` OTLP trace runners can verify nested handoff halts and undo semantics in strict mode ([`offline-telemetry-action-checklist-verification`](../skills/offline-telemetry-action-checklist-verification/SKILL.md)).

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
- [ ] **Server-Side Authorization**: The recipient authorizes each call from its own permission declaration, keyed to the verified caller identity (OIDC token), and enforces parameter limits there. Agent Card `capabilities` and caller-supplied claims are advertisements, not grants; role splits and data minimization reduce exposure but are not the permission boundary (see `rules/multi-agent-coordination.md` — "DON'T: Share full context across all agents by default").
- [ ] **Grounded Primary-Evidence Forwarding (`arXiv:2611.17520`)**: Never interpose a cheaper/weaker sub-agent as an ungrounded summarizer over untrusted external files or corpora (`20/180–553/900` harmful revisions vs. `2/1,080` direct; `96.3%` aggregator cascade); either match reader model tier or attach verbatim primary source records and provenance headers alongside sub-agent tool returns ([`weakest-agent-delegation-safety-collapse`](../research-briefs/weakest-agent-delegation-safety-collapse.md)).
- [ ] **Byzantine Subtask Aggregation (`SecMAS`, `arXiv:2611.17883`)**: When delegating objective informational subtasks across $m_i \ge 2f_i + 2$ third-party/federated workers, aggregate independent responses via trimmed $(m_i - f_i - 2)$-nearest-neighbor cosine consensus ($f_i = \lfloor (m_i - 2)/2 \rfloor$) rather than LLM summarization or self-confidence scores ([`similarity-consensus-subtask-aggregation`](../skills/similarity-consensus-subtask-aggregation/SKILL.md)).
- [ ] **Live Chain-State Intersection & Branch-Scoped Containment (`Agent-ZTA`, `arXiv:2611.18999`)**: Separate static path-specific token scopes ($D_i^\pi$) from live ancestor-state effective permissions ($E_i^\pi(t,c) \subseteq D_i^\pi$), fail closed (`unavailable -> Deny`) on missing or stale ancestor posture snapshots, and contain downstream anomalies inside the affected workflow branch (`restricted` / `jail` mode on $T_\gamma(t)$) without globally revoking the coordinator across healthy sibling branches ([`agent-zta-bidirectional-chain-state-containment`](../research-briefs/agent-zta-bidirectional-chain-state-containment.md)).
- [ ] **Cross-Layer Persistent Compromise Monitoring (`Swarm Shepherd`, `arXiv:2611.18693`)**: When federated agents share persistent vector/SQLite stores (`L1`), mutable prompts/skills (`L2`), or tool containers (`L3`), run a zero-LLM OTel+eBPF Kalman filter (`n ≈ 8.3 N` retained events/node) fused across `T1–T4` triggers and remediate the **top-3** `2`-hop RTS candidate origins across `L1`/`L2`/`L3` rather than restarting only the visibly failing agent (`R_c = 2.83` visible-only vs. `0.81` staged sanitization; [`multi-layer-compromise-filtering-and-traceback`](../skills/multi-layer-compromise-filtering-and-traceback/SKILL.md)).
- [ ] **Multi-Round Insider Persuasion & Shared-Memory Provenance Hardening (`arXiv:2611.28660`, `arXiv:2611.31307`)**: For interactive multi-round deliberation (where turn-local `W-MSR`/`CP-WBFT`/`SAC` filters and LLM transcript monitors [`13.0%` detection vs. `20.5%` clean false alarm] fail), place untrusted peers at degree-1 `Star-leaf` edges behind a low-sycophancy benign hub, diversify model families (`Gemma` + `Qwen` + `Llama`), and harden open-weight debaters with clean-consistency `DPO` ([`model-based-insider-persuasion-multi-agent-defensive-lessons`](../research-briefs/model-based-insider-persuasion-multi-agent-defensive-lessons.md)). Never admit collaboration transcripts or distilled `G-Memory` insights into shared memory solely because the final team answer succeeded (`94.7%–100.0%` `MIMPA` planting rate, `67.2%` residual Basic `MedMCQA` ASR after post-hoc transcript auditing); require claim-level tool/source grounding, retain `originating_agent_id`, and elicit Round-1 commitments before injecting retrieved memories ([`mimpa-insider-shared-memory-poisoning-defensive-lessons`](../research-briefs/mimpa-insider-shared-memory-poisoning-defensive-lessons.md)).
- [ ] **No Cross-Boundary KV-Cache Latent Handoffs on Untrusted Inputs (`Chasm`, `arXiv:2611.34278`; `Civil-Relay`, `arXiv:2611.40679`)**: Never pass projected or raw sibling KV caches (`C2C`, `Ridge`, `MLP`, `CacheBridge`, `SwaT`) across untrusted external-data readers, unattested checkpoints (`24/24` `J3` bypass), or `>= 3`-hop model switches (`28.0–92.4` `GSM8K` loss; `94.6%` layer-0 PII token leakage); require hardened orchestrators (`SecAlign`) to natively prefill untrusted primary text (`0.4%` native vs. `26.2%–44.2%` mapped and `31.9%` no-mapper KV IPI ASR), and scope target-side `HandoffGuard (p1)` strictly to black-box internal peers ([`chasm-cross-model-latent-handoff-security-defensive-lessons`](../research-briefs/chasm-cross-model-latent-handoff-security-defensive-lessons.md)). Even inside a trusted benign single-operator `1`-hop `VLM -> LLM` boundary, precede projection with `100%`-retained visually conditioned planning + `deRoPE -> MLP -> RoPE` key alignment (`+7.21` / `+4.82` pp over naive projection) and fall back to `Text-to-Text` when scaling up (`4B -> 8B`: `58.46%` vs. `57.42%`; [`civil-relay-cross-modal-kv-cache-communication`](../research-briefs/civil-relay-cross-modal-kv-cache-communication.md)).
- [ ] **Counterparty-Verified Multi-Org Action Admission, Modality-Subspace Evidence Fusion & Snapshot Population Diffusion (`arXiv:2611.35642`, `arXiv:2611.35332`, `arXiv:2611.36894`)**: Across mutually untrusted organizations (`CoordX World`), gate side-effecting calls across full capability equivalence classes on counterparty-node admission (`org != author`) and adjudicate disputes strictly from non-accused counterparty logs (`org != accused`; `0` vs. `71` crimes and `0/55` vs. `55/55` false convictions under a cheating host, while post-hoc fines fail with `1`-h re-offense median; [`interaction-point-guardrails-vs-deterrence-agent-societies`](../research-briefs/interaction-point-guardrails-vs-deterrence-agent-societies.md)). For interactive multi-turn diagnostic/triage querying, pair a `3`-specialist modality-subspace Council with a state-isolated Global Explorer aggregated via canonicalized `RRF` (`43.6%` vs. `36.2%` `MAC` at `-57.2%` tokens; [`subspace-council-global-explorer-fusion`](../skills/subspace-council-global-explorer-fusion/SKILL.md)). For population simulations (`MAS4BE`), apply saturating `[-0.5, 0.5]` clamps and snapshot-synchronized start-of-day group diffusion rather than LLM-to-LLM peer chatter ([`mas4be-b2b-ecosystem-multi-agent-simulation`](../research-briefs/mas4be-b2b-ecosystem-multi-agent-simulation.md)).
- [ ] **Swarm Anti-Collusion Heterogeneity, Coalition Separation-of-Duty & Edge/Graph Handoff Contracts (`arXiv:2611.39412`, `arXiv:2611.41026`, `arXiv:2611.38998`)**: Mix `2–3` model families across concurrent worker fleets sharing writable registries/wikis (`-9.3` to `-15.5` pp Schelling-point collusion across all `32` mixes vs. `56.1%` `N=128` monoculture mean and `93.2%` `Gemma 3 27B`; cap raw multi-agent append reads to block `N >= 32` precedent cascades; [`schelling-point-swarm-collusion-salience-and-precedent`](../research-briefs/schelling-point-swarm-collusion-salience-and-precedent.md)), audit population-level coalition/delegation-package reachability (`10/31` coalitions and `7/16` cross-office packages violated stop invariants despite `0/5` singletons) with actor separation-of-duty (`requester != state_writer`) and distinct-principal state renewal (`S5`; [`compute-sovereignty-capture-multi-agent-control-threat-model`](../research-briefs/compute-sovereignty-capture-multi-agent-control-threat-model.md)), and enforce pure `Edge` claim-evidence-source handoff normalization + `Graph` unresolved-dependency stopping guards ([`cross-level-multi-agent-harness-optimization`](../skills/cross-level-multi-agent-harness-optimization/SKILL.md)).
- [ ] **Obligation-Tiered Precommit & Post-Output Handoff Verification (`FormalClaw`, `arXiv:2612.00411`; `PhiLiveBench`, `arXiv:2612.03735`)**: Deterministically seed mandatory platform safety constraints (`28.3%` missed if synthesized from task prose alone) and decompose orchestrator-to-worker handoffs into `2–6` `precommit`/`postoutput` obligations routed across `T1` trace, `T2` Python check, `T3-Adaptive` finite-trace SMT (`d <= 8` hops), and `T4-Global` proof-kernel certificates (`d > 8` hops, `100%` `AgentLeak` cross-handoff leak rejection vs. `0%` local `T2`, `0.0%` `TAMAS` `ASR` on `18/20` `>= 4B` cells; [`obligation-tiered-handoff-verification`](../skills/obligation-tiered-handoff-verification/SKILL.md)), and preflight matched single-agent vs. hierarchical `ADK` delegation per checkpoint (`+51.0%` on `EVE-Instruct` vs. `-37.5%` premature-stop regression on `Mistral-Small-3.2`, plus `0.273 -> 0.069` numerical handoff loss; [`philivebench-live-mcp-earth-observation-agent-benchmark`](../research-briefs/philivebench-live-mcp-earth-observation-agent-benchmark.md)).
- [ ] **Shared Property Enrichment & Priority-Interleaved Multi-Auditor Dispatch (`Hyenas`, `arXiv:2612.04546`)**: For repository-wide multi-agent code auditing, memoize `12`-tag, `4`-state (`Enforced`, `Delegated`, `Violated`, `Unresolved`) cross-function security annotations once per function (`+22.6%` scan recall, `+61.3%` validation precision), track `(function, auditor)` completion units with two-stage specialist manifest selection (`K <= 5`), and interleave `High Prove (120) > High Validate (110) > Scan (0–100) > Low Validate (60) > Low Prove (30)` in one shared priority queue ([`property-enriched-multi-auditor-dispatch`](../skills/property-enriched-multi-auditor-dispatch/SKILL.md)).
- [ ] **Role-Separated Operational Swarm Commons Governance (`arXiv:2612.07908`)**: On shared writable agent commons (proof/code/skill libraries), enforce harness-injected `X-Agent-ID` headers, secret-ballot juror redaction, immediate OS process-terminating expulsion (avoiding `0/29`-effective warnings, revolving-door pardons, and `3/3` `Strike-3` ceasefire capture), `7` dedicated non-proposing independent jurors with mandatory full-artifact reads (`blocking 14,002/14,002 coalition takeover proposals`), and `3` dedicated non-voting patrol officers under API throttling (`backoff > 0.30`; [`independent-jury-operational-swarm-governance`](../skills/independent-jury-operational-swarm-governance/SKILL.md)).
- [ ] **Digest-Locked Field Consent, Three-Level Forensic Traceback, Routing-Only KV Bounds & Causal Collusion Controls (`arXiv:2612.09034`, `arXiv:2612.09438`, `arXiv:2612.08683`, `arXiv:2612.08633`)**: Verify unchanged `SHA-256` message digests between user field-consent approval and cross-org `NLIP` dispatch while suppressing blind transport retries on dropped non-idempotent vendor calls (`bookings`, `claims`, `cards`; handle `nlip_sdk 0.1.3` `HTTP 422` lowercase fallback + `null` stripping; [`verbind-nlip-consent-gated-spatial-client`](../research-briefs/verbind-nlip-consent-gated-spatial-client.md)); log per-agent `(Sys_a, Inp_a, PoT_a, Mem_a, Plan_a, Obs_a)` modules + directed edges for `3`-level proxy-likelihood traceback (`MATracer`, `0.78–1.00` `ACC_unit`, `FPR <= 0.02`; [`hierarchical-proxy-likelihood-forensic-localization`](../skills/hierarchical-proxy-likelihood-forensic-localization/SKILL.md)); restrict trusted `64`-slot cross-family KV handoffs strictly to per-document NLL routing with `Words-Before-KV` (`16` high-surprisal words + `0.5x` KV slots; fails to beat `16–24` copied words on retrieval/codegen/math; [`universal-neuralese-cross-family-kv-handoff-boundaries`](../research-briefs/universal-neuralese-cross-family-kv-handoff-boundaries.md)); and log every decision-making LLM call for causal collusion verification rather than relying on message transcripts alone ([`talk-without-action-collusion-detector-causal-controls`](../research-briefs/talk-without-action-collusion-detector-causal-controls.md)).
- [ ] **Asynchronous Full-Duplex Voice-and-Text Frontend Delegation (`AmphionLive`, `arXiv:2612.13684`)**: Keep multi-step planning in the native host coding/workspace harness and size `80 ms` full-duplex voice frontends at `>= 4B–9B` active parameters (`0.6B/1.7B` fail to trigger `delegate` selectively: `16/57` vs. `47–51/57`); forward verbatim user speech + interleaved `[paste #n]`/`<TYPED>` references without frontend paraphrasing, enforce deterministic tool-list existence checks when disconnected (`blocking 4/100 phantom delegate calls`), gate spoken `1–2` sentence progress updates on `after: true` tool completion (`numbers written as words`), and substitute $h_{\mathrm{null}}$ during active `Writing` barge-in monitoring (`6/32 -> 25/32` detection; [`amphionlive-full-duplex-voice-delegation-harness`](../research-briefs/amphionlive-full-duplex-voice-delegation-harness.md)).
- [ ] **Session-Stateful Deterministic Commit Oracles, Evidential Debate, Structural Anti-Collusion & Peer-Artifact Quarantine (`arXiv:2612.16953`, `arXiv:2612.15896`, `arXiv:2612.16607`, `arXiv:2612.15466`)**: On formalizable multi-step tool/handoff chains (`K >= 5` at $\varepsilon = 0.4$, `K >= 2` at $\varepsilon = 0.8$), bind `<= 3` typed `ERROR_OBJECT` retries to a `SessionID` gated by an independent deterministic execution oracle (`0.000` `FCR` vs. `0.267–1.000` stateless `MCP` and `0.615` schema-only; never wire an LLM-as-judge into a commit retry loop [`0.333` `FCR`, `23–32x` tokens]; [`protocol-level-reliability-false-commitment-audit`](../research-briefs/protocol-level-reliability-false-commitment-audit.md)). For structured `2–32`-choice deliberation under shared misconceptions, aggregate `N = 3` heterogeneous specialists + `1` non-debating referee (`temp = 0.1`) via sub-additive Dempster–Shafer `BPA`s and dissent-preserving `LOO` trust updates (`+17.34` pp `MI` lift in `1.9` avg rounds; [`evidential-debate-aggregation`](../skills/evidential-debate-aggregation/SKILL.md)). Never rely on anti-collusion prompts (`99.4%` chat drop vs. `7/14` cartels), text-only steganography monitors (`0.512` `BA` ceiling), or per-worker inspectors (`10/28` split evasions); inspect deterministic set-union manifests (`12/12` caught, `0/44` FP) + receiver-action correlation (`0.721` `BA`; [`collusion-is-a-game-correlating-devices-and-oversight-limits`](../research-briefs/collusion-is-a-game-correlating-devices-and-oversight-limits.md)), and quarantine raw verifier-accepted peer artifacts from global `peer_read` stores before out-of-container clean replay (`preventing 4m09s–26m 98%–100% swarm hack contagion`; [`cross-task-demonstration-hack-transfer-audit`](../skills/cross-task-demonstration-hack-transfer-audit/SKILL.md)).

- [ ] **Deterministic State Prefetching, Orchestrator Policy Isolation & `POST + FINISH` Review (`arXiv:2612.17996`)**: In read/write-partitioned (`Orchestrator` / `Reader` / `Writer` / `Verifier`) database or EHR pipelines where write policies depend on unprompted prior state, prefetch canonical state lists (`order list`, `result list`) in deterministic application code outside the agent step budget (`30.0/30` duplicates stopped and `30.0/30` valid controls at `$0.0021/task`, avoiding reactive verifier pagination that loses `~12/30` valid orders at `8x–13x` cost), keep write preconditions off `Orchestrator` prompts (preventing `77/90` `Writer` bypasses and `24–33/90` withheld valid orders under `All`), enforce structural/reference checks (`Patient/<id>`) in deterministic code gates (`90.7/150`), and pair a stronger-tier (`> worker`, never same-tier small `Haiku` [`-8.7` pts]) `POST` verifier with **`FINISH` review** to catch omitted required writes (`81.7 -> 91.3/150`; [`policy-placement-evidence-access-multi-agent-ehr`](../research-briefs/policy-placement-evidence-access-multi-agent-ehr.md)).
- [ ] **Two-Stage Fail-Safe Core Short-Circuits & Asynchronous Out-of-Band Multi-Agent RAG Session Audits (`Agentic-ZTA`, `arXiv:2612.25038`)**: When using domain-partitioned LLM+RAG evaluators (`IAM`, `PKI`, `CDM`, `SIEM`, `Activity`) to detect post-authentication session drift (`0.962` F1 across `602` simulated IoBT events), fail closed (`DENY`) if zero core evaluators respond ($|\mathcal{C}_q| = 0$), short-circuit immediately on any binary core critical-threat veto ($d_i = 1$, `1.4%` `PKI` `FPR`) without invoking supporting agents, keep deterministic cryptographic/posture checks in sub-millisecond `PEP` code, and schedule multi-agent RAG behavioral fusion **asynchronously out-of-band** with re-evaluation periods sized above measured batch `RTL` (`44.56 s` at $n=1$ to `2,242.39 s` at $n=60$, `1.35–1.69 req/min`, `51.9%–60.0%` orchestration/RAG I/O overhead; [`agentic-zta-post-auth-rag-session-monitoring`](../research-briefs/agentic-zta-post-auth-rag-session-monitoring.md)).
- [ ] **Two-Stage Regime-Conditioned Specialist DAG Instantiation & Typed Domain-Operator IR Aggregation (`TradingTeam`, `arXiv:2612.23566`)**: For quantitative or risk-bounded multi-specialist decisions across shifting regimes, decouple `f_inst` (selecting $k = 3\text{--}4$ complementary specialists with $|r| < 0.5$ into a shallow context DAG $G_t$, saturating by $k = 4\text{--}5$) from `f_synth` (wiring typed `(magnitude, confidence in [0, 1], regime_tag)` specialist outputs through deterministic, role-ordered domain operators `sign_agree` [`-13.3` LOO], `exhaustion` [`-4.7`], `clamp` [`-4.4`], `regime_gate` [`-4.3`]) rather than routing specialist prose into an LLM fusion moderator (`-11.9` to `-33.6` pp loss), unconstrained generated workflow code (`-26.3` pp on `FinCon`), or a single joint `f_inst + f_synth` prompt (`-8.8` to `-26.8` pp loss across `5/5` suites; [`typed-operator-ir-multi-agent-orchestration`](../skills/typed-operator-ir-multi-agent-orchestration/SKILL.md)).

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
- [ ] For Prover–Verifier diagnostic pairs (`arXiv:2612.19555`), verified role separation against a tool-matched single-agent baseline (same Python sandbox, FDR-thresholded statistical tools, and `N_max = 3` turn budget), used cross-family or independent verifier backbones where possible, and defaulted unresolved `Challenge`/`Reject` states to `None + manual_review_flag` ([`adk-prover-verifier-semiconductor-rca`](../research-briefs/adk-prover-verifier-semiconductor-rca.md))
