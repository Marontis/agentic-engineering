---
name: task-bound-claim-rich-a2a-authentication
description: >
  Authenticate autonomous Agent2Agent (A2A) callers across long-running,
  asynchronous tasks and mid-task step-up boundaries without runtime
  Authorization Server round-trips by carrying server-issued OID4VP challenges
  and holder-bound SD-JWT Verifiable Presentations in A2A message metadata,
  isolating holder keys in a deterministic non-LLM signer, buffering task
  execution in AUTH_REQUIRED until verification succeeds, and binding KB-JWTs
  to the TLS channel. Derived from cratb-auth (arXiv:2612.48473).
source: https://arxiv.org/abs/2612.48473
---

# Task-Bound, Claim-Rich Agent-to-Agent (A2A) Authentication

Authenticate an autonomous **Agent Client** (`Holder`) to an **Agent Server** (`Verifier`) inside the `Agent2Agent` (`A2A`) message protocol when counterparties are selected dynamically at runtime, tasks span asynchronous disconnects, and required caller attributes escalate mid-task (`cratb-auth` / `agentic-identity-credentials/v1`, `arXiv:2612.48473`).

## When to Use

- Dynamic `A2A` multi-agent deployments where an `Agent Client` discovers an `Agent Server` at runtime (via an `Agent Registry` or `/.well-known/agent-card.json`) with no prior per-agent registration or shared Authorization Server.
- Long-running, streaming, or pause-and-resume `A2A` tasks where the `Agent Server` encounters higher-risk operations mid-task—potentially while the `Agent Client` is offline—and must demand stronger assurance or additional identity attributes before continuing (**step-up authentication**).
- Zero-trust inter-agent boundaries that require selective disclosure of verifiable runtime identity and execution-context attributes—accountable `Subject` (legal or natural person, distinct from the delegating `Principal`), active `model`, `TEE` (`Trusted Execution Environment`), `SBOM` / `AIBOM`, `key_protection_level`, or accreditations—while treating the caller's LLM reasoning loop as fully untrusted under prompt injection.

## Core Insight: Why Transport-Only Schemes Fail the A2A Triad

Autonomous agent-to-agent authentication must simultaneously satisfy three requirements (`arXiv:2612.48473`, `§4`):
- **`R1` (Mid-Task Step-Up Authentication)**: The `Agent Server` must be able to raise caller identity or claim assurance requirements midway through a task, because non-deterministic planning prevents knowing every required attribute at the opening request.
- **`R2` (Task-Persisted Asynchronous State & Task-Bound Proof)**: Identity challenges must persist inside `A2A` `task_id` state across streaming or offline pauses and be satisfied by a single-use proof consumed by that specific task—not bound merely to one HTTP invocation or reusable across tasks.
- **`R3` (Claim-Rich Selective Disclosure for Zero-Trust Policy)**: The handshake must convey dynamic runtime attributes (`R3a`: `Subject`, `model`, `TEE`, `SBOM`/`AIBOM`, accreditations) as structured verifiable inputs to per-task authorization policy (`R3b`).

Existing transport-layer authentication schemes (`OpenAPI` HTTP header schemes and HTTP proof drafts) fail to meet `R1–R3` simultaneously (`Table 2` of `arXiv:2612.48473`):

| Mechanism | `R1` Step-Up | `R2` Task-Bound Async | `R3a` Dynamic Claims | `R3b` Policy Claims | Structural Bottleneck |
|:---|:---:|:---:|:---:|:---:|:---|
| `OAuth 2.0 Client Credentials` (`Pre-reg`, `SPIFFE`) | No | No | No | No | Off-protocol HTTP `Bearer` token fixed at token issuance; no mid-task caller identity challenge or dynamic runtime claims |
| `OAuth 2.0 Client Credentials` (`DCR`, `CIMD`) | No | No | No | Partial | `private_key_jwt` is the sole auth method across all `4` registration flows (`Table 1`), but `DCR` (`software_statement`) and `CIMD` (self-asserted metadata URL) only pass static registration-time metadata to the AS |
| `HTTP Message Signatures` (`RFC 9421`) | No | No | No | No | Signs single HTTP requests (`Signature-Input`/`Signature`) with no `task_id` lifecycle, no server challenge upgrade, and no agent identity model |
| `AAuth` (`draft-hardt-oauth-aauth-protocol-10`) | Partial | No | No | Partial | `AAuth-Requirement: auth-token` escalates *authorization scope*, not caller *identity* claims; HTTP `202` polling binds to one short-lived (minutes) HTTP call and yields tokens reusable across tasks (`T123 -> T456`); fixed provider claims lack selective disclosure |
| `x401` (`v0.2.0`) | Yes | No | Yes | Yes | `PROOF-REQUEST` (`OID4VP`/`DCQL`) headers support dynamic claims and re-challenging, but bind to single HTTP requests (optional one-time nonces, reusable `request_id`/`Verification Tokens`, optional agent binding) rather than `A2A` `task_id` state |
| **In-Protocol `A2A` `OID4VP` (`cratb-auth`)** | **Yes** | **Yes** | **Yes** | **Yes** | Carries `OID4VP` challenges and holder-bound `dc+sd-jwt` + `KB-JWT` proofs inside `A2A` `message.metadata`, persisted in `AUTH_REQUIRED` task state with zero runtime Authorization Server calls |

Moving authentication into `A2A` `message.metadata` requires enforcing two separation invariants by architecture rather than transport (`§9`): **`C1`** (proofs are produced exclusively by a deterministic signing component whose private key the LLM never holds) and **`C2`** (the `Agent Server` retains and withholds task business execution until authentication verification completes, keeping identity payloads strictly separate from task content). Formal verification in `ProVerif 2.05` across an unbounded number of honest/malicious agents and sessions proves `6` security properties (`P1–P6`) under full LLM compromise (`A0`), exposes a **pre-use presentation-leakage session-takeover vulnerability (`F2`)** under metadata/log leakage (`A1`), and proves that **TLS channel binding (`RFC 9266`) inside the `KB-JWT`** restores all `6` properties (`Table 5`), backed by `425/425` passing SDK unit, conformance, and multi-agent ADK tests (`§8.4`).

---

## Procedure

### Step 1: Provision Holder-Bound `dc+sd-jwt` Credentials Off-Protocol and Anchor Trust per Issuer

Eliminate runtime `Authorization Server` round-trips and per-agent pre-registration by separating off-protocol issuance from runtime presentation (`§8.1–8.2`):
1. **Credential Issuance & Durable Key Custody**: At provisioning time (e.g., via `OID4VCI` Pre-Authorized Code Flow), have a trusted `Issuer` attest the agent's accountable `Subject` and context attributes (`model`, `TEE`, `SBOM`/`AIBOM`, `key_protection_level`, converging on `ITU-T X.aiidm`) in an `AIAgentIdentityCredential` (`dc+sd-jwt`, `RFC 9901`) cryptographically bound to the agent's public key (`cnf.jwk`). Store the credential and holder private key in isolated durable/hardware storage inaccessible to the LLM reasoning runtime.
2. **Issuer & Status-List Trust Configuration**: Configure `Agent Servers` to trust accredited `Issuers` (via `JWKS` discovery or root-authority chains of trust, configured once per Issuer/root rather than per caller) and require a reachable revocation status endpoint (e.g., `Token Status List`).
3. **Mandatory Extension Advertisement**: Publish `extensions["agentic-identity-credentials/v1"]` with `required: true` (blocking extension-stripping downgrades, `T9`), `vp_formats_supported: {"dc+sd-jwt": {...}}`, and TLS channel-binding requirements in the server's `/.well-known/agent-card.json`.

### Step 2: Retain Initial Requests Fail-Closed in `AUTH_REQUIRED` and Issue Per-Task Nonce Challenges (`C2`)

Never allow task payloads or unsolicited metadata to execute business logic prior to completed verification (`P3`, `T7`, `T8`, `T13`):
1. **Server-Side Snapshot Retention**: When an `Agent Client` sends `POST /a2a message/send` declaring `A2A-Extensions: agentic-identity-credentials/v1`, allocate a cryptographically random `128-bit` `task_id` (`T10`) and store an **immutable snapshot** of the Initial Request server-side under strict buffer size, pending-request count, and TTL caps (`T13` resource-exhaustion defense). Do not dispatch any part of the request to business handlers.
2. **Task-Persisted `IdentityChallenge`**: Transition the task to `AUTH_REQUIRED`, generate a fresh single-use cryptographic `nonce`, record `(nonce -> task_id, challenge_purpose)` in server task state, and return an `OID4VP` `IdentityChallenge` (`{nonce, dcql_query, client_id, response_uri, response_mode}`) inside `message.metadata[ext_uri]`.
   - *Design caveat (`F3`)*: The signed proof does **not** need `task_id` inside the `KB-JWT` payload to achieve injective task agreement (`P1`, `P6`); binding a fresh single-use `nonce` to `(task_id, challenge_purpose)` in server task state uniquely binds the proof to the task and distinguishes initial challenges from step-up challenges (`F4`).

### Step 3: Construct Selective-Disclosure Presentations in a Deterministic Non-LLM Signer with TLS Channel Binding (`C1`)

Treat the `Agent Client`'s LLM reasoning component as fully attacker-controlled (`A0`)—trusted only to decide *whether* to trigger a response, never *what* is signed or *where* keys reside (`Table 3`):
1. **Canonical TLS Origin & Relay Verification (`T5`)**: Before using the holder private key, the deterministic signing component (middleware/callback/daemon) must verify that the challenge's `client_id` equals the canonical `Agent Card` or interface URL fixed prior to the exchange and authenticated over Web PKI TLS. Reject mismatches to block relay/mix-up attacks where a prompt-injected LLM contacts a malicious `Agent Server` forwarding a genuine server's challenge (`F4`).
2. **LLM-Independent Disclosure Policy Gate**: Evaluate `(client_id, dcql_query)` against an operator-configured allowlist of permitted `Agent Servers` and disclosable claims outside the LLM, preventing a prompt-injected reasoning loop from using the signer as an unrestricted identity/disclosure oracle (`§9.7`).
3. **Minimal `SD-JWT` Assembly & Channel-Bound `KB-JWT` Signing**: Select only the `DCQL`-requested disclosures from the `SD-JWT` (`T14`) and append a **Key Binding JWT (`KB-JWT`)** signed by the holder private key over:
   - `nonce` (the exact server challenge nonce) and `aud` (the complete `client_id`, blocking cross-server reuse `T3`),
   - `sd_hash` (digest over the presented `SD-JWT` + selected disclosures) and `iat`,
   - **TLS channel-binding value (`RFC 9266`)** derived from the active TLS connection carrying the `IdentityResponse` (closing the `A1` pre-use presentation-leakage session-takeover flaw `F2` / `T11`),
   - Optional scoping claims: `conversation_id` (bound to `A2A` `context_id`, `T4`) and `domains`.
   If TLS channel binding cannot be used in a legacy deployment, ensure `vp_token` metadata never enters LLM context, middleware traces, or logs (`§9.5`, `§9.7`).

### Step 4: Verify Deterministically, Bind the Task Session to TLS, and Release Buffered Work Once

When `POST /a2a message/send` arrives on the same `task_id` and `context_id` carrying `IdentityResponse {vp_token}` in `message.metadata[ext_uri]`:
1. **Strict Non-Dispatch of Identity Metadata (`T8`)**: Never forward `IdentityResponse` parts or unsolicited `vp_token` payloads to the agent's business logic or LLM planner, and never mutate the retained Initial Request snapshot.
2. **Complete Mandatory Verification Order (`F4`, `F5`)**: Validate in order—failing closed on any error:
   - `Issuer` signature against trusted `Issuer` `JWKS` + disclosure digests against `sd_hash` (`T1`),
   - Credential `exp`, `KB-JWT` `iat` freshness window, and `Token Status List` revocation check fail-closed (`T12`),
   - `KB-JWT` signature against `cnf.jwk` in the `SD-JWT`,
   - `aud == client_id` (`T3`), optional `conversation_id == context_id` (`T4`) / `domains`, and `DCQL` claim satisfaction,
   - Single-use `nonce` match against the pending `(task_id, challenge_purpose)` record, atomically consuming `nonce` (`T2`, `F5`),
   - TLS channel-binding claim match against the receiving TLS connection (`T11`, `F2`).
3. **Connection-Bound Session & Once-Only Release (`T7`, `T10`)**: Bind the `Authenticated Task Session` to the verified TLS connection so knowledge of the public `task_id` cannot inject subsequent task messages from another connection (`P4`). Transition task state to `WORKING` and release the retained Initial Request snapshot **exactly once** (enforcing atomic single-release under concurrent responses and failing closed if the retention buffer expired or is missing).

### Step 5: Persist Mid-Task Step-Up Challenges in `AUTH_REQUIRED` Across Offline Gaps (`R1`, `R2`)

When task execution dynamically reaches an action requiring stronger assurance (e.g., `key_protection_level` hardware backing) or extra claims (`Subject`, `TEE`, `SBOM`/`AIBOM`) not requested in Step 2:
1. Pause task execution before the sensitive step, transition `task_id` back to `AUTH_REQUIRED`, and persist a new `IdentityChallenge` with a fresh single-use `nonce'` (tagged as a step-up purpose in task state so step-up and initial proofs cannot be swapped, `F4`) and updated `dcql_query'`.
2. Deliver the persisted challenge immediately on the bound connection—or when an offline `Agent Client` reconnects/polls the asynchronous `task_id`—and resume `WORKING` only after the step-up `IdentityResponse` passes full Step 4 verification (`P5`).

---

## Failure Modes & Mitigations

| Failure Mode | Symptom / ProVerif Trace | Mitigation |
|:---|:---|:---|
| Pre-use presentation leakage (`A1`) without TLS channel binding (`F2`, `T11`) | Leaked `vp_token` raced over an attacker's TLS connection before the honest copy arrives binds the `Authenticated Task Session` to the attacker (`P4` fails; attacker injects later messages on `task_id`) | Include an `RFC 9266` TLS channel-binding claim in the `KB-JWT` and verify it against the receiving TLS connection (`P4` restored); keep `vp_token` out of LLM context and logs |
| Skipping client-side `client_id` TLS origin check (`F4`, `T5`) | `P1, P2, P4, P5, P6` fail: prompt-injected LLM contacts a malicious `Agent Server` that relays an honest server's initial challenge as a step-up challenge and replays the signed proof | Signing component verifies `client_id` matches the canonical `Agent Card` / interface URL authenticated over TLS before signing, and server tags `(nonce -> task_id, purpose)` |
| Skipping server `aud` check (`T3`) or reusing/skipping `nonce` (`T2`, `F5`) | Cross-server presentation replay (`P1, P2, P4, P5` fail under `A0`) or cross-task replay when presentations leak (`P1, P2, P4` fail under `A1`) | Require `aud == client_id` and consume a fresh single-use server `nonce` bound to `task_id` on every initial and step-up challenge |
| Dispatching task content before auth or accepting unbound session messages (`T7`, `T10`) | Business side effects run before verification (`P3` fails) or an attacker knowing public `task_id` injects follow-up messages (`P4` fails) | Buffer an immutable Initial Request snapshot in `AUTH_REQUIRED` with atomic once-only post-verification release, and bind the `Authenticated Task Session` to the verified TLS connection |
| Prompt-injected LLM abusing the local signer as an identity/claim oracle (`§9.7`) | Compromised LLM authenticates the agent to unintended servers or over-discloses sensitive `SD-JWT` attributes | Enforce an LLM-independent per-server and per-claim allowlist inside the deterministic signing component plus `DCQL` minimization |
| Stale `Token Status List` cache or unbounded pending buffers (`T12`, `T13`) | Revoked credential remains accepted during cache TTL, or unauthenticated pending tasks exhaust server memory | Bound status-list cache TTL with fail-closed validation on stale/unreachable lists, and enforce strict size, count, and TTL quotas on retained `AUTH_REQUIRED` snapshots |

## Cross-References

- [`multi-hop-delegation-auth-propagation`](../multi-hop-delegation-auth-propagation/SKILL.md) — Composes single-hop caller authentication with origin-private asymmetric delegation commitments, per-hop Ed25519 envelopes, separated replay caches, and monotonic scope attenuation across multi-hop `A2A` chains (`arXiv:2611.07050`).
- [`vault-mediated-credential-injection`](../vault-mediated-credential-injection/SKILL.md) — Zero-context secret isolation keeping credentials and signing material outside LLM token context and environment variables (`arXiv:2609.33371`).
- [`policy-scoped-authorization-history-enforcement`](../policy-scoped-authorization-history-enforcement/SKILL.md) — Per-policy logical owner binding and continuity contracts once caller identity is established across persistent sessions (`HistBound`, `arXiv:2612.45906`).
- [`memory-receipt-authorization-attenuation`](../memory-receipt-authorization-attenuation/SKILL.md) — Model-immutable control-plane receipts separating stored agent memory from executable tool-argument authority (`ATLAS-Scope`, `arXiv:2612.40629`).
- [`residual-auth-state-preservation`](../residual-auth-state-preservation/SKILL.md) — Session-level revocation, expiry, and context-bound approval state tracking (`ResidualAuth`).
- Rules: [`identity-and-protocol-governance.md`](../../rules/identity-and-protocol-governance.md), [`agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md)
