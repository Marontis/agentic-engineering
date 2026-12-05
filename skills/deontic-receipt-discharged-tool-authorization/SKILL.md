---
name: deontic-receipt-discharged-tool-authorization
description: >
  Mediate every proposed agent tool call outside the LLM through a load-time-compiled
  deontic policy engine (`Permissions`, `Prohibitions`, `Obligations`, `Dispensations`)
  that separates cryptographic credential verification from policy-named issuer
  authority, consumes operation-digest approvals atomically before dispatch, and
  discharges follow-on obligations strictly via third-party signed receipts.
source: "arXiv:2612.04095"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Out-of-LLM Deontic Tool Authorization with Receipt-Discharged Obligations

## When to Use

Use this procedure when governing tool-calling agents in enterprise, infrastructure, clinical, or regulated operational environments (`AgenticRei`) where:
- Whether an agent may execute a specific tool call depends jointly on **four attribute dimensions**—verified **agent** authority/service scope, **tool** technical capabilities (such as rollback support or audit logging), live **operational context** (approved maintenance windows, alert levels, active major incidents), and **request/target** parameters (exact release digest, target environment).
- Granting permission for a privileged action creates **mandatory follow-on duties (`deontic:Obligation`)**—such as filing a change-management record within `30` minutes (`"PT30M"^^xsd:duration`) or reporting a host software installation to the security office within `1` day—that **must not** rely on the agent's context window to remember or the agent's own self-report to mark complete.
- Organizational rules span hierarchical domain classes and action subclasses (`DeployAction -> StagedDeployment`) where **prohibitions must override approvals** unless explicitly outranked by meta-policy priority, and **missing context telemetry must fail closed (`incomplete evidence`)**.

**Do NOT use when:**
- Every authorization check reduces to **relational row/object ownership (`BOLA`/`IDOR`) and role tiers** over an existing SQL replica without deontic post-grant obligations or ontology class closures: use [`fact-grounded-access-control-proxy`](../fact-grounded-access-control-proxy/SKILL.md) (`BACGuard`, `arXiv:2611.10157`), which resolves `88%–90%` of requests in `0.7–1.0 ms` via read-only foreign-key joins.
- You need an LLM to **classify unstructured text provenance (`L2` bounded records)** on dynamically discovered targets where human-written ontologies do not exist: use [`verified-policy-action-governance`](../verified-policy-action-governance/SKILL.md) (`ActGov`, `arXiv:2609.24446`), which checks policy bundles offline in `Z3`.
- Your primary concern is **auditing human-in-the-loop (`HITL`) harness scheduling and workflow branches** so multi-item batch approvals are not silently dropped after checkpoint resume: use [`dual-obligation-approval-auditing`](../dual-obligation-approval-auditing/SKILL.md) (`arXiv:2611.19237`), or pair this PDP with [`cross-interception-governance-differential-testing`](../cross-interception-governance-differential-testing/SKILL.md) (`Oathpost`, `arXiv:2611.40820`) when exposing the same policy across `SDK`, `MCP`, `egress`, and `hook` front ends.

## Core Insight

Prompt-level security instructions suffer from context summarization loss and *security reasoning drift*, while flat tool allowlists cannot distinguish an authorized production release during an open maintenance window with a rollback-capable tool from an unauthorized release or one attempted during an active major incident—nor can permit/deny engines track post-grant duties once a tool call is allowed.

**`AgenticRei`** (`arXiv:2612.04095`) places an independent, deterministic `Extract -> Evaluate -> Apply` Policy Decision Point (`PDP`) at pre-tool-call hooks outside the LLM, encoding **permissions, prohibitions, obligations, dispensations, and rule priorities** over `OWL/RDF` ontologies (`Rei` in Turtle) compiled at load time into **one read-only `SPARQL 1.1` query per action class**. Across **`>2,400` automated tests** passing identically on **`3` `SPARQL 1.1` engines** (`RDFox`, `Oxigraph` `v0.5.13`, and `Apache Jena Fuseki` `v6.2.0`)—including **`175` construct-level specification tests** and **`34` differential policy-evaluation scenarios** verified against an independent direct-Python reference evaluator—compiled evaluation runs in **a few milliseconds** on policy sets with tens of rules while writing nothing to the RDF store per request. Crucially, `AgenticRei` enforces three structural separations that prevent authority laundering and silent compliance gaps:
1. **Signature validity $\neq$ policy authority**: Cryptographic verification of signed `W3C Verifiable Credentials v2.0` (`JWT`) tokens proves only *who* made an assertion; a validly signed credential from a registry-trusted issuer contributes **nothing** unless the active policy rule explicitly names that issuer as an accepted authority (`arei:issuingAuthority`).
2. **Priority-governed prohibitions & closed-world evidence completeness**: Human or third-party approvals satisfy a condition on a `Permission` and nothing more—an unranked or higher-priority `Prohibition` (such as `dep:Proh_DeployDuringIncident`) still blocks execution, and any rule whose required fact kinds cannot be declared complete (such as an unobtainable incident status) fails closed with **`incomplete evidence`**.
3. **Pre-dispatch atomic obligation recording & third-party receipt discharge**: Single-use operation-digest approvals are marked spent and attached `Obligation` instances (`dischargeWithin`, `dischargeableBy`) are persisted in **one atomic transaction before tool dispatch**, so retried requests return the cached tool outcome idempotently, interrupted dispatches still carry their audit obligations, and discharge requires a **signed receipt from the policy-named counterparty** rather than the agent's own completion claim.

*(Manuscript verification note: `_html.txt` and `_pdf.txt` match across all code listings, `Table 1`, and test counts; arXiv submission metadata omits the space after the colon in `AgenticRei:A Holistic Security...` whereas both manuscript files print `AgenticRei: A Holistic Security...` and `_pdf.txt` carries an AAAI 2027 copyright header. Notably, while the Abstract mentions controlled delegation and `OpenClaw` integration broadly, `Implementation -> Scope` clarifies that speech-act delegation/revocation, post-issuance obligation waivers, policy-triggered sanctions on violated obligations, proof-of-possession, and credential/obligation plumbing through the `OpenClaw` TypeScript hook are ongoing work beyond the current prototype.)*

## Step-by-Step Procedure

### Step 1: Compile Deontic Policies and Class/Action Closures at Load Time

Do not rely on runtime OWL reasoner entailment or allow unsupported policy clauses to degrade silently:
1. **Author policies in deontic RDF/Turtle with explicit obligation metadata**: Express `Permission`, `Prohibition`, `Obligation`, `Dispensation`, and priority rules over shared `Agent`, `Tool`, `Context`, and `Action/Target` vocabularies, annotating every `Obligation` with its responsible actor, obliged recipient (`deontic:obligedTo`), deadline duration (`arei:dischargeWithin`, e.g., `"PT30M"^^xsd:duration` or `1` day), and discharging authority (`arei:dischargeableBy`).
2. **Reject unsupported constructs at compile time**: Validate every loaded rule against an explicit table of supported policy constructs and **refuse the entire policy set** if any unsupported construct appears, guaranteeing zero silent rule approximation.
3. **Precompute closures and pin policy/query hashes**: Compute transitive closures of the entity class hierarchy, action hierarchy (so rules on `DeployAction` automatically govern subclasses such as `StagedDeployment`), and meta-policy rule priorities at load time; emit **one standard `SPARQL 1.1` query per action class**; and compute an immutable cryptographic hash over the policy sources and generated queries to record alongside every runtime decision. If policies or ontologies are modified automatically, gate promotion through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).

### Step 2: Intercept Proposed Tool Calls and Verify Issuer-Scoped Credentials

At every pre-tool-call hook (outside the LLM's editable workspace and process memory):
1. **Extract canonical `<subject, action, resource>` + structured arguments**: Bind `subject` from the trusted host/platform integration (never from unverified model parameters or prompt claims) and extract policy-relevant call arguments (e.g., release identifier, deployment tool, target service/environment, rollout percentage).
2. **Fail-closed cryptographic verification of `W3C VC` JWTs**: Verify presented identity, role, and approval JWTs against an operator-maintained registry mapping issuer `HTTPS` URLs or `DID`s to public keys or `X.509` trust anchors:
   - Enforce an explicit allowlist of asymmetric signature algorithms and **never** use key material embedded inside the token header/payload.
   - Discard any token whose signature fails or whose credential `subject` matches neither the request's `actor` nor its `target`, logging the rejection reason before evaluation.
3. **Require explicit policy-level issuer naming (`chain of assertions`)**: Treat signature verification solely as proof of issuer authorship. Require each policy rule to explicitly name which authority's credential it accepts—and for third-party approvals, require the full assertion chain (`identity authority -> key binding`, `organizational authority -> approver role`, and `approver key -> operation-specific approval`)—so valid tokens signed by un-named trusted issuers confer zero permission.

### Step 3: Execute Stateless Closed-World `SPARQL` Evaluation With Incomplete-Evidence Denial

1. **Issue one read-only `SPARQL 1.1` query per intercepted call**: Bind the extracted request facts and verified credential assertions into the precompiled query for the target `action` class and query the trusted contextual RDF store **without writing transient request state into the policy store**.
2. **Enforce closed-world completeness checks**: Track the exact fact predicates each candidate rule reads from the request and operational context store (such as active-incident status or maintenance-window state). If the integration cannot declare a required fact kind complete, **deny immediately for `incomplete evidence`**; likewise deny on any evaluator error.
3. **Resolve deontic priorities deterministically (default-deny)**:
   - Apply any matching `Prohibition` unless a matching `Permission` is explicitly ranked **above** that prohibition in the meta-policy (preventing valid human approvals from overriding unranked incident freezes).
   - Otherwise permit iff at least one `Permission` matches, and return all `Obligation` provisions attached to matching permissions unless waived by an applicable `Dispensation`.

### Step 4: Atomically Consume Digest-Bound Approvals and Persist Pre-Dispatch Obligations

Before allowing the host hook to invoke the external tool:
1. **Bind single-use approvals to exact operation digests**: Require every human or supervisor approval token to carry a cryptographic digest of the exact operation and parameters being authorized so an approval for one release or host cannot be replayed against another.
2. **Execute a single pre-dispatch transaction in the durable obligation gate**:
   - Atomically mark the operation-digest approval as **used** and instantiate durable records for every attached `Obligation` (`responsible_party`, `recipient`, `deciding_rule`, `policy_version_hash`, `deadline`, `dischargeableBy`) in a persistent store separate from both the RDF policy store and the append-only audit log.
   - **Idempotent retry protection**: If the agent or transport retries the exact same `(operation, approval)`, return the recorded tool outcome directly **without re-dispatching the tool or creating duplicate obligation instances**.
   - **Crash-safe duty retention**: Because obligation instances commit *before* dispatch, an interrupted or failing tool invocation (`unknown` or `failed` tool outcome, logged separately from the authorization decision) still retains its audit/reporting obligation.

### Step 5: Discharge Obligations Strictly via Counterparty Receipts and Audit Deadline Violations

1. **Reject agent self-reports of obligation completion**: Never close an open obligation because the agent calls a status tool or claims in prose/logs that it filed the change ticket or notified the owner. Require a **cryptographically signed receipt from the exact party named in `arei:dischargeableBy`** (e.g., the change-management service or security office).
2. **Monitor deadlines continuously and preserve violation history**: Run an out-of-band deadline sweep over open obligations. When `now > deadline` with no valid receipt, record the violation **once** in the append-only audit trail and trigger policy-defined escalation; if a valid signed receipt arrives *after* the deadline, mark the obligation **fulfilled late without erasing the recorded deadline violation**.

## Environment Caveats

- **Prototype vs. full deontic language surface (`Implementation -> Scope`)**: While the `Rei` ontology models speech-act delegation/revocation, post-issuance obligation waivers, and policy rules conditioned on prior obligation violations, `AgenticRei`'s current prototype confers authority via credentials/approvals only and monitors/audits obligations without yet feeding obligation-violation state back into subsequent `SPARQL` denials; similarly, the `OpenClaw` TypeScript hook currently exercises permissions and prohibitions while credential/obligation forwarding over that bridge is still in design.
- **Bearer-token replay & DID resolution limits**: Without proof-of-possession (`PoP` / `DPoP` / `mTLS`), a stolen valid bearer JWT could be presented by another caller matching the subject binding; pair with transport-bound workload identities (`"DO: Enforce Workload Identity Federation for tool database and API access"` in [`../../rules/adk-security-and-evaluation.md`](../../rules/adk-security-and-evaluation.md)) when cross-process token theft is in scope, and note that revocation currently relies on operator registry updates rather than live `DID` resolution.
- **Audit-log replayability & bypass paths**: Logging only the **names** of attributes consulted (for privacy/compactness) in an append-only log prevents standalone decision replay and lacks cryptographic tamper-evidence; when regulatory replayability is required, pair with hash-chained sealed attribute/state recording via [`sealed-replayable-agent-audit-log`](../sealed-replayable-agent-audit-log/SKILL.md) (`NovaFabric`, `arXiv:2610.34594`), and enforce network/syscall containment so agents cannot reach target resources outside the mediated hook path.
- **Large rule-set query scaling**: Generating one `SPARQL 1.1` query per action class yields few-millisecond latency for tens of rules across `RDFox`, `Oxigraph`, and `Fuseki`, but query size grows linearly with rules per action class; benchmark incremental Datalog materialization if a single action class accumulates hundreds of rules.

## Failure Modes

- **Treating registry-valid signatures as implicit rule authority**: Accepting any JWT signed by a key in the global trust store allows an HR or staging issuer to satisfy a production release rule; every rule must pin its own accepted `arei:issuingAuthority`.
- **Letting human approvals bypass unranked prohibitions**: Treating an emergency/CISO approval as a blanket `ALLOW` rather than one predicate inside a `Permission` lets approved routine releases execute during an active `MajorIncident` when the prohibition was meant to take precedence.
- **Failing open on missing context telemetry**: Approving a deployment when the incident-management feed times out violates closed-world completeness; missing required fact kinds must return `incomplete evidence` (`DENY`).
- **Instantiating obligations *after* tool dispatch or accepting agent self-discharge**: Recording obligations post-call loses duties on mid-flight network timeouts and creates duplicate duties on retries, while accepting the agent's own `"change record filed"` message allows a prompt-injected or hallucinating agent to spoof compliance.

## Cross-References

- **Rules**:
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DO: Route all agent invocations through a single auditable pipeline"`, `"DON'T: Let agents self-declare their identity"`, `"DON'T: Permit dialogue-driven identity authentication or self-issued credentials"`, `"DO: Separate assurance evidence validity from contextual applicability, gate actions by authority epoch, and enforce hard step-wise safety projections"`, `"DO: Verify both denied-effect suppression and bounded approval completion across decision, call, dispatch, and native-state witnesses"`, and `"DO: Configure governed enforce roles as fail-closed, align front-end serializer guards with the PDP, and audit mode-specific policy reachability and argument-rewrite parity"`
  - [`../../rules/agent-human-interaction.md`](../../rules/agent-human-interaction.md) — `"DON'T: Treat agent output as implicit authorization"` and `"DON'T: Let a stored user approval outlive the context it was granted in"`
  - [`../../rules/adk-workflow-architecture.md`](../../rules/adk-workflow-architecture.md) — `"DO: Enforce human approvals and safety gates in the runtime, NOT in prompt instructions"` and `"DO: Evaluate deterministic policy checks BEFORE invoking generative models"`
  - [`../../rules/adk-security-and-evaluation.md`](../../rules/adk-security-and-evaluation.md) — `"DO: Enforce Workload Identity Federation for tool database and API access"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`
- **Spec Templates**:
  - [`../../specs/agent-sandbox.spec.md`](../../specs/agent-sandbox.spec.md) — Pre-execution PDP hooks, digest-bound single-use approvals, and receipt-discharged obligations
  - [`../../specs/adk-agentic-workflow.spec.md`](../../specs/adk-agentic-workflow.spec.md) — Deterministic pre-tool-call gating and idempotent retry caching
  - [`../../specs/adk-multi-agent-a2a.spec.md`](../../specs/adk-multi-agent-a2a.spec.md) — Issuer-scoped credential chains and cross-party obligation receipts
- **Related Skills**:
  - [`verified-policy-action-governance`](../verified-policy-action-governance/SKILL.md) — Offline Z3-checked policy bundles with bounded `L2` LLM provenance extraction (`ActGov`, `arXiv:2609.24446`)
  - [`dual-obligation-approval-auditing`](../dual-obligation-approval-auditing/SKILL.md) — Four-witness auditing of `Refusal Safety` and `Bounded Authorization Completeness` across HITL harnesses (`arXiv:2611.19237`)
  - [`obligation-tiered-handoff-verification`](../obligation-tiered-handoff-verification/SKILL.md) — `T1–T4` precommit/postoutput contract verification across multi-agent handoffs (`FormalClaw`, `arXiv:2612.00411`)
  - [`cross-interception-governance-differential-testing`](../cross-interception-governance-differential-testing/SKILL.md) — Differential and mutation testing when wiring one PDP across `SDK`, `MCP`, `Egress`, and `Hook` bridges (`Oathpost`, `arXiv:2611.40820`)
  - [`proof-carrying-agent-messages`](../proof-carrying-agent-messages/SKILL.md) — Cryptographic Merkle-proven `T2` execution receipts for inter-agent claims (`PCM`, `arXiv:2610.39109`)
  - [`sealed-replayable-agent-audit-log`](../sealed-replayable-agent-audit-log/SKILL.md) — Tamper-evident hash-chained decision and attribute logging for deterministic replay (`NovaFabric`, `arXiv:2610.34594`)
  - [`mcp-zero-trust-tool-authorization`](../mcp-zero-trust-tool-authorization/SKILL.md) — Single-declaration MCP `list_tools` + `call_tool` authorization (`arXiv:2609.22573`)
  - [`unified-capability-gateway`](../unified-capability-gateway/SKILL.md) — Five-stage subject-bound capability invocation pipeline (`CrabOS`, `arXiv:2608.28165`)
- **Research Briefs**:
  - [`../../research-briefs/acca-assurance-conditioned-continuous-authorization.md`](../../research-briefs/acca-assurance-conditioned-continuous-authorization.md) — Separating intrinsic evidence validity from live contextual applicability (`ACCA`, `arXiv:2611.05632`)
  - [`../../research-briefs/trap-trust-responsive-runtime-authorization.md`](../../research-briefs/trap-trust-responsive-runtime-authorization.md) — Hysteresis and gradual-drift pitfalls in dynamic runtime authority controllers (`TRAP`, `arXiv:2611.06996`)
  - [`../../research-briefs/arcbench-rule-compliance-context-compaction.md`](../../research-briefs/arcbench-rule-compliance-context-compaction.md) — Why prompt-level safety constraints drop during context compaction (`arXiv:2610.29980`)

## Sources

- Bhuiyan, S., Kumar, D. P., Kagal, L., Joshi, K. P., Finin, T., & Joshi, A. (2026). *AgenticRei: A Holistic Security Framework for Agentic AI Systems*. `arXiv:2612.04095` (`src:2612-04095v1`).
