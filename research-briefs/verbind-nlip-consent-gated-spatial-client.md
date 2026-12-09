<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Verbind: Universal Spatial Client, Digest-Locked Field Consent & Reference-Server Interoperability for ECMA-430 NLIP Agents

**Paper**: *Verbind: A Universal Spatial Client and Consent-Gated Runtime for ECMA-430 NLIP Agents* (`arXiv:2612.09034`)  
**Authors**: Aadvait Hirde & Sagar Samtani (Indiana University, Bloomington)  
**Category**: `cs.AI` (2026-12-05)  
**Triage**: **Research Brief** (5-page system artifact, interoperability shim report against unmodified `nlip_server 0.1.3`, 9-agent cross-organizational flight-disruption case study, and single-host queue-to-dispatch / 100-node canvas microbenchmarks)  
**Code / Benchmark**: `https://github.com/Aadvait-Hirde/verbind` (`v1.0.0`, `MIT` License; hosted demo at `https://verbnd.com` and reference `nlip_server` concierge at `https://runtime.verbnd.com/concierge/nlip/`)

---

## Why Not a Standalone Skill?

`Verbind` (`arXiv:2612.09034`) presents an open-source full-stack workbench (`Next.js` control plane + `verbind-runtime` / `pg-boss` execution plane + `React Flow` spatial canvas + `JSONPath` REST `Endpoint Studio`) for connecting heterogeneous `ECMA-430`–`433` Natural Language Interaction Protocol (`NLIP`) agents across organizational boundaries without manual user copy-paste. Canonical `NLIP` envelope construction, multi-transport binding (`HTTP`, `WebSocket`, `AMQP`), gateway bridging, and transport-bound signature authorization are already covered as an actionable procedure in [`nlip-agent-message-envelope`](../skills/nlip-agent-message-envelope/SKILL.md) (`arXiv:2609.04135`), while declarative port-typed multi-agent workspace wiring is covered in [`port-contract-manifest-orchestration`](../skills/port-contract-manifest-orchestration/SKILL.md). Because `arXiv:2612.09034` is a compact `5`-page system-demonstration paper whose planned `6–8` participant usability evaluation is incomplete and whose novel contributions are **(1) empirical control-to-execution queue-dispatch and spatial-canvas benchmarks**, **(2) concrete wire-compatibility divergences between the `ECMA-430` specification and official `nlip_sdk` / `nlip_server 0.1.3` packages**, and **(3) field-scoped, `SHA-256`-digest-locked cross-vendor consent with non-idempotent drop suppression**, it belongs as a **Research Brief** extending our human-interaction and coordination rules.

---

## 1. Architecture / Setup & Manuscript Verification Notes

### Split Control / Execution Plane & Three-Transport `NLIP` Matrix (`Table 1`)
- **Control plane (`Next.js App Router`, `Drizzle`, `Better Auth`, `Stalwart SMTP` magic links, `OAuth` via Google/GitHub/Microsoft/Apple)**: Manages multi-tenant workspace isolation, per-category transfer consent rules (`ask`, `allow`, `deny` over user identity, GPS location, and file attachments), workspace snapshots, and `Wire Inspector` packet traces (`/api/v1/workspace`).
- **Execution plane (`verbind-runtime`, `pg-boss`, `PostgreSQL`, `S3` or local blob storage, `nlip-sdk==0.1.3` in a Python subprocess)**: Dispatches outbound `NLIP` jobs across three `Ecma TC56` bindings and two gateway adapters:
  - **`ECMA-431` HTTPS**: `JSON POST` with an `8 MiB` wire limit (`United Airlines`, `FAA Airspace`, `Hilton Hotels`, `Uber Business`, `Stripe Treasury`, `SAP Concur` Python HTTP peers in `fixtures/travel.py`).
  - **`ECMA-432` WebSocket**: Pooled persistent connections supporting both `CBOR` and `JSON` frames (`BART Transit` streaming rail routes and GPS pins).
  - **`ECMA-433` AMQP 1.0**: Brokered queue binding via `rhea` and `RabbitMQ 4.1` (`--profile amqp`), supporting `message/x-amqp-list` or `JSON` payloads with correlation IDs and reply queues.
  - **Official `nlip_server 0.1.3` & `Endpoint Studio` REST/LLM Gateway**: Connects unmodified FastAPI `nlip-server 0.1.3` (`OpenAI Concierge` at `runtime.verbnd.com/concierge/nlip/`), maps legacy non-`NLIP` REST webhooks via a `JSONPath` adapter (`runtime/server.ts`, publishing `Allianz Travel` `/claims` with PDF attachment support), and hosts local `llama.cpp` (`SmolLM2`, `Qwen2.5`) or cloud models behind revocable bearer-token endpoints (`/e/<slug>/nlip`, published only after passing a live pre-publish test).
- **Spatial Canvas & Consent-Gated Wires (`§3`, `Figures 1–2`)**: Built on `React Flow` and `Dagre` left-to-right layout, each agent card exposes typed format ports; wires are accepted **only between ports of matching format**. Before forwarding structured vendor receipts across organizations (e.g., `United Airlines` delay receipt -> `Allianz Travel`), a transfer preview dialog surfaces the exact outbound fields (`Allow Once And Send` vs. `Deny`), verifies an unchanged **`SHA-256` message digest** between approval and transmission, and **suppresses automatic retries when a vendor connection drops** so non-idempotent external side effects (bookings, virtual-card issuance, claims) are never duplicated.

### Verified Manuscript Notes (`_html.txt` vs. `_pdf.txt`)
1. **Exact HTML-vs-PDF parity**: All numerical values, component versions (`nlip-sdk==0.1.3`, `nlip-server 0.1.3`, `RabbitMQ 4.1`, `667` `CycloneDX 1.5` SBOM components in `sbom.cdx.json`), and `Tables 1–3` match identically between `_html.txt` and `_pdf.txt`.
2. **Unenumerated "five security invariants" (`§2` vs. `§5`)**: `§2` states that `Verbind` enforces *"five security invariants that involve checking addresses, encrypting stored tokens, and removing secrets from traces"*, and `§5` tests format validity, private-address (`SSRF`) blocking, and trace secret redaction across `11` unit tests (alongside `§2`'s no-retry rule and `§3`'s `SHA-256` approval-digest check and revocable endpoint bearer tokens), but the `5`-page paper never prints a formal numbered list of the five invariants.
3. **Transport coverage in the `9`-agent demo & live `Wire Inspector` capture (`Tables 1–3`)**: Although `Table 1` and `pnpm smoke` implement `ECMA-433 AMQP 1.0`, none of the `9` flight-disruption agents (`Table 2`) binds to `AMQP 1.0` (`6` use `ECMA-431 HTTPS`, `1` uses `ECMA-432 WebSocket`, `1` uses the `Endpoint Studio` REST `JSONPath` gateway, and `1` uses `nlip_server 0.1.3`), and the `14`-packet live `verbnd.com` `Wire Inspector` capture (`Figure 3`, `Table 3`) exercises `HTTPS` and `WebSocket` only.
4. **Incomplete user study & transport-only encryption (`§5`)**: The planned `6–8` participant usability study comparing the spatial consent canvas against manual multi-portal copy-paste was explicitly not completed at submission, and `Verbind` relies on transport `TLS` rather than `ECMA-434` end-to-end message encryption across untrusted proxies.

---

## 2. Core Empirical Findings

### Finding 1: Unmodified Reference `nlip_sdk` / `nlip_server 0.1.3` Diverges from `ECMA-430` Key Casing and Null-Field Semantics
Integrating the official reference server (`nlip-server 0.1.3` + `nlip-sdk 0.1.3`) without patching its source code exposed **two wire-level incompatibilities against the written `ECMA-430` specification (`§4`)**:
- **Key-casing rejection (`HTTP 422`)**: While `ECMA-430` specifies capitalized envelope keys, `nlip_sdk 0.1.3` strictly expects lowercase keys (e.g., `format`, `content`) and rejects spec-capitalized payloads with **`HTTP 422`**.
- **Explicit `null` serialization on optional fields**: `nlip_server 0.1.3` serializes omitted optional fields as explicit `null` values rather than omitting them.
- **Zero-patch client compatibility shim**: Sending `ECMA-430` capitalized keys first, falling back **once** to lowercase keys upon `HTTP 422`, and stripping `null` optional fields on ingress achieved **`100%` valid packet interoperability (`14/14` captured live `HTTPS` + `WebSocket` packets)** across a `3`-stage, `9`-agent `UA 837` flight-disruption workflow (`165`-minute mechanical delay at `SFO Gate G9` -> `$450` `Allianz` claim PDF, `$289/night` `Hilton` voucher PDF, `Uber` Black Car to `FAA` `GDP-28R` GPS pins, `Stripe Treasury` virtual card, `$0` net `SAP Concur` reconciliation, and `OpenAI Concierge` executive summary).

### Finding 2: Persistent Queue-Backed Consent & Subprocess Bridging Add `~686 ms` Local `p95` Overhead (`1–3 s` Cross-Region), While `100`-Node Spatial Routing Stays Sub-`17 ms`
On a single `Apple M5 Pro` host (`48 GB` RAM, `18`-core CPU, `Table 3`):
- **Protocol & security test suites (`Experiments 1–2`)**: Passed **`11/11` protocol/security unit tests** (`pnpm test`: `NLIP` schema validation, private-IP blocking, trace secret scrubbing, `HTTP 422` casing fallback) and all **`4` end-to-end interoperability suites** (`pnpm smoke`: workspace isolation, field consent, bearer-token revocation, and multi-transport routing).
- **Queue-to-dispatch vs. direct `NLIP` latency (`Experiment 3`, `20` concurrent sessions)**: Direct `HTTP` to a Python `NLIP` peer measured **`12.0 ms`** baseline latency, whereas routing through `Verbind`'s `pg-boss` PostgreSQL job queue, consent-rule/digest gate, and Python `nlip-sdk` subprocess achieved **`698.0 ms` `p95` queue-to-dispatch latency** (within the `< 1,000 ms` interactive target, a `58.2x` local durability/isolation premium over raw loopback `HTTP`) and **`948.0 ms` `p95` from workspace provisioning to first agent result**. When control and execution components were deployed across separate cloud regions, network round-trips added **`1 to 3 s`** of latency (`§5`).
- **Spatial canvas scalability (`100` agent nodes, `240` frames at `1440 x 960`)**: Dragging across a `100`-node `React Flow` + `Dagre` canvas achieved a **`16.8 ms` `p95` frame time** (`~59.5 FPS`, well below the `< 32.0 ms` target).

---

## 3. Practical Implications for Agent Engineering

1. **Pair cross-organization agent wiring with field-level transfer previews and `SHA-256` approval-to-dispatch digest locks**: Eliminating the *"human as copy-paste transport layer"* anti-pattern across external vendor agents must not silently forward full structured receipts containing surplus PII/payment fields. Enforce format-matched ports, project only user-approved fields (`ask`/`allow`/`deny` over identity, location, and files), and re-verify the approved payload's `SHA-256` digest immediately before network dispatch to prevent TOCTOU payload mutation.
2. **Never auto-retry dropped connections on non-idempotent external vendor agents**: Assign a unique job identifier at dispatch and treat connection drops after request transmission as indeterminate state requiring reconciliation or user confirmation rather than blind transport retries that can duplicate bookings, claims, or card charges.
3. **Test against reference SDKs (`nlip_sdk 0.1.3`) rather than written protocol standards alone, and co-locate queue/execution planes**: Include dialect-conformance tests for key casing (`HTTP 422`) and `null` optional fields when implementing `ECMA-430` clients, co-locate control, `PostgreSQL` queue, and execution workers in one region to avoid the `1–3 s` cross-region penalty on top of the `698.0 ms` queue-dispatch path, and layer `ECMA-434` end-to-end payload encryption whenever messages traverse untrusted gateways.

---

## Cross-References

- **Rules**:
  - [`agent-human-interaction.md`](../rules/agent-human-interaction.md) — `"DON'T: Let the human become the transport layer between agents"`, `"DO: Present structured, inspectable choices at approval gates"`, and `"DON'T: Let a stored user approval outlive the context it was granted in"`
  - [`multi-agent-coordination.md`](../rules/multi-agent-coordination.md) — `"DO: Use standardized message envelopes for cross-agent communication"`, `"DO: Size protocol overhead against per-hop work before choosing an agent protocol or client"`, and `"DON'T: Share full context across all agents by default"`
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DON'T: Assume external API calls can be rolled back"` and `"DO: Enforce out-of-LLM deontic tool authorization with policy-named credential issuers, digest-bound single-use approvals, and receipt-discharged obligations"`
- **Spec Templates**:
  - [`adk-multi-agent-a2a.spec.md`](../specs/adk-multi-agent-a2a.spec.md) — Cross-organization data minimization, non-idempotent drop handling vs. read-only retry budgets, and `NLIP`/`A2A` gateway shims
  - [`nextjs-public-agent-app.spec.md`](../specs/nextjs-public-agent-app.spec.md) — Split `Next.js` control-plane vs. worker execution-plane SSRF/private-address blocking and trace secret scrubbing
- **Related Skills**:
  - [`nlip-agent-message-envelope`](../skills/nlip-agent-message-envelope/SKILL.md) — Canonical `ECMA-430` semantic message envelopes, `HTTP`/`WebSocket`/`AMQP` bindings, and transport-bound signature verification (`arXiv:2609.04135`)
  - [`deontic-receipt-discharged-tool-authorization`](../skills/deontic-receipt-discharged-tool-authorization/SKILL.md) — Digest-bound single-use approvals and counterparty-signed receipt obligations (`AgenticRei`, `arXiv:2612.04095`)
  - [`port-contract-manifest-orchestration`](../skills/port-contract-manifest-orchestration/SKILL.md) — Typed port-contract isomorphism for multi-stage agent workspaces (`WeaveMX`, `arXiv:2611.35783`)
  - [`parent-gated-hierarchical-authorization-prediction`](../skills/parent-gated-hierarchical-authorization-prediction/SKILL.md) — Structured human-inspectable permission proposals over multi-domain personal-agent catalogs (`PATH`, `arXiv:2611.32018`)
- **Research Briefs**:
  - [`nlip-a2a-hop-latency-benchmark.md`](nlip-a2a-hop-latency-benchmark.md) — Sequential per-hop `NLIP 0.1.2` (`2.56–2.64 ms` connection) vs. `A2A-SDK` latency decomposition (`arXiv:2610.04053`)
  - [`agent-protocol-handshake-overhead-benchmark.md`](agent-protocol-handshake-overhead-benchmark.md) — Cold/warm handshake RTT and capability-token slopes across `MCP`, `A2A`, and `ACP` (`arXiv:2610.30151`)
  - [`civilization-framework-sovereign-agent-communication.md`](civilization-framework-sovereign-agent-communication.md) — Eliminating human copy-paste intermediation via asynchronous cross-domain messaging (`arXiv:2609.03425`)
  - [`residual-auth-revocable-delegation.md`](residual-auth-revocable-delegation.md) — Why standing `allow` rules must stay scoped to task and resource context (`arXiv:2609.33910`)
  - [`interaction-point-guardrails-vs-deterrence-agent-societies.md`](interaction-point-guardrails-vs-deterrence-agent-societies.md) — Why cross-organization handoffs require interaction-point enforcement (`CoordX World`, `arXiv:2611.35642`)

## Sources

- Hirde, A., & Samtani, S. (2026). *Verbind: A Universal Spatial Client and Consent-Gated Runtime for ECMA-430 NLIP Agents*. `arXiv:2612.09034` (`src:2612-09034v1`). Code: `https://github.com/Aadvait-Hirde/verbind` (`v1.0.0`, `MIT`).
