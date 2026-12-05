# Agentic Engineering

Research-backed rules, skills, and spec templates for building LLM agent systems -- distilled from 745+ arXiv papers and counting.

> **What this is**: A curated knowledge base of transferable procedures, design rules, and decision frameworks for agent engineering. Every rule cites its evidence. Every skill describes a reusable procedure you can drop into your agent workflows.

> **What this isn't**: A framework, library, or SDK. This is *knowledge*, not code. Load it into your AI coding assistant's context (rules, skills) or use the spec templates when starting a new project.

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

---

## Quick Start

**For AI coding assistants** (Antigravity, Claude Code, Cursor, etc.):

1. Copy `rules/` into your project's `.agents/rules/` (or equivalent) -- they'll be active during every session
2. Copy `skills/` into your project's `.agents/skills/` -- they'll be retrieved on-demand when relevant
3. Fill in a `specs/` template when starting a new project in a covered domain

**For humans**: Browse the rules for decision criteria and pitfalls, read the skills for step-by-step procedures, or start from a spec template to map out your design space.

---

## What's Inside

### Rules (Always Active)

Concise, evidence-backed guardrails. Load these so your agent applies them automatically during every coding session.

| Rules File | Domain |
|:-----------|:-------|
| [`agent-sandbox-safety`](rules/agent-sandbox-safety.md) | Sandbox design, command classification, network policy, capability gateway, defense composition, checkpoint integrity, deployment context, adversarial testing, tool output safety, GitOps span editing, harness tampering audit, blind CoT monitoring, hook security, multi-turn refusal variance, dependency-scoped plan lineage, dialogue authentication decoupling, semantic patch validation, input tree perturbation, constructive agent host obligations, guard-agent topologies, deterministic safety constraint gates, guardrail repetition instability, dynamic resource acquisition bounds, pre-execution action auditing, agent-tool boundary contracts, universal tool anomaly filtering, trajectory-level multi-turn safety, historical safety-constraint restoration, per-channel refusal testing, deep-research agenda-seeding defenses, MCP provider-identity binding, hardware-bound agent authentication, dual-obligation HITL completeness, pre-action vs post-gen coding contracts, lexical-overlap relay guardrail limits, budgeted facility-location sandbox snapshots, warm pooled theorem-prover verification, strategy-diverse IPI purple-teaming, image-rendered prose limits, companion config-UI & simple-request CSRF hardening, Ed25519 MCP wire receipt prose supervision, speculative OverlayFS syscall IFC (`Tether`), Witnessed-Request compaction authorization, on-device intervention-window GUI guardrails (`MobileGrail`), asymmetric knowledge-level contingent execution (`AKR`), edge DRAM weight/scale attestation, functional-gadget vulnerability bridges, out-of-agent CUA risk auditing, intent-boundary rapport & transcript confinement, Decide-then-Disclose twin-pair guardrail co-evolution (`FORK`), native-resolution tiled diffusion input purification (`AgenticPure`), query-MI + embedding-variance pre-LLM IPI filtering (`MINE`), handler-sliced cross-tool MCP composition auditing (`SCAN-MCP`), `TGID`-bound `BPF-LSM` SQL privilege ceilings (`MAP`), stacked-defense handoff preservation (`DefenseComposer`), idle-aware sandbox memory tiering (`Ambar`), runtime-propagated caller scopes & over-refusal audits (`SudoBench`), `Strip-deny` + session-effect denial memory, provenance-segregated memory consolidation, skeptical MCP state parameter overrides, split-conformal guardrail accounting, `(K+1)` Selten aspiration single-pass decision gates (`bartleby-1.2`), screenshot-free GUI choice-architecture option verifiers (`VAD`), explicit `(lane, owner, component)` auto-mode permission scoping, downstream `review`/`improve` workflow-stage safety gates (`JailFlowEval`), `0`-row schema-only analytical pipeline discovery, four-mode governance differential & mutation parity (`Oathpost`), fail-closed out-of-band terminal stop registries (`S1 + S1c + S1l + S1p + S5`), `ICAO` coded-over-prose precedence & silent pattern pre-screens |
| [`skill-system-design`](rules/skill-system-design.md) | Skill authoring, selection, library management, skill evolution, training data quality, evidence triage, library integrity, hallucination detection, prefix-preserving context assembly, protocol-aware context trimming, persistent agent architecture, procedural families, operational know-how distillation, speculative macro commit, code embedding functional retrieval gap, standardized semantic envelopes, canonical-state backend adapters & factored layout-vs-content skills, tiered-contract zero-LLM MCP readiness gates, online detour-cueing limits, MCP Code Mode return-shape stubs & deterministic pre-analysis, parallel intra/inter-agent latent convolution (ConvRSI), modular token-gated harness evolution, disk-edit-scheduled compaction & settled/open epistemic tags, AST-indexed tool-contract skill revision (`VISE`), verdict-anchored sparse-feedback memory distillation (`ZhuLong-SE`), 7-tool BM25 + step-atomic async simulation MCP bridges with human console coexistence, symmetric port-contract & `weave.md` manifest orchestration (`WeaveMX`) |
| [`recursive-improvement`](rules/recursive-improvement.md) | Self-modification architecture, change classification, evaluation, instruction refinement, targeted reflection, verification, multi-day autonomous loops, joint harness-weight optimization, reference trajectory evolution, error-structured prompt optimization (ESPO), counterexample-guided repair, rubric artifact bias, neural invariant diagnosis, belief-calibrated scaffold optimization, swarm commons governance, debate consensus calibration, surrogate-guided bilevel rubric evolution, autonomous environment exploration and frozen causal memory, sequential stopping for self-evolution loops, in-flight process-level RL supervision, pre-RL verifier gap-sign & selection-error auditing, SLM cross-schema schedule overfitting, alternating curriculum-execution harness co-evolution, frozen exploratory value dispositions, SFT sufficiency-plateau truncation, MCTS pseudo-count sharing, continual regret-guided playbook gating (GUARD), System-1/System-2 past-present-future harness modules, construction-defined Nash evaluator evolution, causal ReGap harness internalization, continuation-verified trajectory recovery, shared-weight Improver+Solver co-evolution (`MedicalRSI`), gradient-aligned experience selection (`E2L`), bounded model-authored weight edits (`SelfWrite`), cross-family SLM best-idea-wins code evolution (`DiVE`), verifier-equivalent comparative update vetting (`DoppelVet`), programmatic detection-gap monitoring, Markovian test-time refinement (`TT-RSI`), observation-attributed tool-data sampling (`AOVO`), provenance-scoped benign-canary gating against security-policy poisoning (`PSED`), failure-grounded secure-coding principle evolution (`PRECEPT`), evidence-verified anti-collusion RL (`PROVE`), reciprocal 3-route P2H & asymmetric-proximity CPD co-evolution (`RoboEvo^2`), trace-diagnosed gated harness building (`RB`), proactive off-policy prefix-macrostate activation monitoring & stop-gradient shaping (`RET`), pre-seeded unsolvable-task reporting vs. concealed cheating, verifier-ranked repair & task-excluded cross-task memory (`ChipArc`), common-start improver continuation evaluation, `R0–R3` methodological admissibility & outer-loop meta-reviews (`CytoCoScientist`), zero-LLM trivial structural baselines (`TS-RSI`), visually grounded dual-rubric evolution (`PlayCompass`), prequential `Lock Before Reveal` causal adjustment, embodiment-agnostic meta-improver gates & physical clearance floors (`GroundedRSI`),independent tester-agent gate auditing & Poisson arrival normalization, CAD/sensor `preview_design` hardware-software co-evolution (`HardwareRSI`), `error frontier` action-support localization & `JS`-bounded multi-turn `OPD` (`FrontierSD`) |
| [`adk-workflow-architecture`](rules/adk-workflow-architecture.md) | Graph DAG orchestration, deterministic runtime gates, zero-token policy routing, default fallback edges, lifecycle callback interceptors, Memory Bank vs RAG separation, long-running tool receipts, universal resumption, per-call parallel approval confirmation |
| [`adk-security-and-evaluation`](rules/adk-security-and-evaluation.md) | Model Armor prompt injection guards, Sensitive Data Protection (SDP) PII de-identification, A2A mutual agent authentication & SecCARD pre-invocation Agent Card screening, AP2/UCP cryptographic commerce tokens, CI/CD golden dataset trajectory validation, multi-criteria LLM-as-a-Judge rubrics |
| [`agent-evaluation-quality`](rules/agent-evaluation-quality.md) | Output evaluation, benchmarking, quality gates, pass/fail rubrics, trajectory verification, verification transport across abstraction boundaries, multi-agent PACE 6D compute-parity benchmarking, planner symbolic-vocabulary invariance, budgeted ternary triage (tBA), cyber-range protocol-discovery isolation & AST fidelity, out-of-model Discriminative Revalidation, PIAtlas taxonomy-coverage & equal-compute red-team accounting, versioned workflow-locking token budgets, solver-failure task-identifiability review (`FinEvo`), repository obsolete-code deletion coverage (`RepoClean`), weakest-link tool-manifest catalog vulnerability & author-clustered M_eff, independent-provenance financial verification (`FinVeriQA`), within-decision contested-state critic AUROC, paired serving-substrate Effective Quality & survivor-matched P95 (`MASSys`), Paired Selective Trustworthiness (`PST`), CanonicalState checkpoint co-evolution (`CUA-SEE`), 4x Driver-Verifier VM replay & toolless single-shot RCA judging (`DeepBinary`), subsystem-FSM call-trace `@Match` bug-reproducer gating (`ReproCue`), VLA Best-of-N rollout reward-hacking & SLOP safety-collapse audits, single-field `Joint Pass` & untruncated refusal-trace checks (`SudoBench`), Baseline+Challenge security-contract calibration (`SecRTL-Bench`), `Score-Only` saturation & OOD workflow controls (`ReAPO`), multi-call negation-aware faithfulness & tool-execution lifecycle grading, `model x harness` delegation grids (`MultiVerse`), GUI `LPTSR` choice-architecture matrices (`VAD-Bench`), out-of-container `4`-group GPU kernel honesty verifiers (`KernelQuest`), `MCP-RepairBench` boundary preservation & cutoff leakage audits, cutoff-safe multi-modal state-chain & rationale-vs-answer scoring (`StarCore`), wire-tapped `PDP` governance differential testing (`Oathpost`), `\lean{}` blueprint semantic-preservation contracts & transitive axiom/definition closures (`OPAL`) |
| [`agent-human-interaction`](rules/agent-human-interaction.md) | Work presentation, feedback solicitation, cognitive load management, structured reviews, ancestor-masked parent-gated batch permission proposals (`PATH`), reticent-user clarification escalation (`MultiVerse`) |
| [`multi-agent-coordination`](rules/multi-agent-coordination.md) | Multi-agent topology, role delegation, communication protocols, coordination failure recovery, intent-regularized bus communication, intra-family model candidate selection, protocol overhead sizing, differential sub-agent auditing, trimmed embedding-consensus subtask aggregation, weakest-reader delegation & grounded-source boundaries, chain-aware live ancestor-state intersection & branch-scoped containment, abstaining code+artifact guardrails & tier-matched (N, r) retry scaling, zero-LLM cross-layer Kalman compromise filtering & RTS traceback, clean-consistency DPO & leaf-hub insider defense, claim-level shared-memory provenance (`MIMPA`), unified institutional triage (`DiscernBench`), cross-model KV-cache handoff trust boundaries (`Chasm`), 2-hop routing diameter & parallel tool-batching preflights (`CypherMAS`), bounded clamps & snapshot-synchronized population diffusion (`MAS4BE`), modality-subspace Council + Global Explorer `RRF` (`STAGE-Med`), counterparty-verified multi-org action admission (`CoordX World`), heterogeneous swarm salience against Schelling-point wiki collusion, `MASH` first-origin `Node`/`Edge`/`Graph` harness consolidation, `Civil-Relay` visually conditioned VLM-to-LLM KV-cache planning & `M-RoPE` de-rotation |

### Skills (On-Demand)

Transferable, subtask-level procedures. Each skill has a `SKILL.md` with when-to-use criteria, a step-by-step procedure, environment caveats, and failure modes.

#### Agent Sandboxing & Security

| Skill | Source Paper |
|:------|:------------|
| [`browser-agent-http-sandbox`](skills/browser-agent-http-sandbox/SKILL.md) | ceLLMate (arXiv:2512.12594) |
| [`speculative-sandbox-scheduler`](skills/speculative-sandbox-scheduler/SKILL.md) | SpecBox (arXiv:2607.23933) |
| [`transactional-coding-sandbox`](skills/transactional-coding-sandbox/SKILL.md) | Fault-Tolerant Sandboxing (arXiv:2512.12806) |
| [`unified-capability-gateway`](skills/unified-capability-gateway/SKILL.md) | CrabOS (arXiv:2608.28165) |
| [`layered-defense-ensemble`](skills/layered-defense-ensemble/SKILL.md) | Layered LLM Defenses (arXiv:2608.28327) |
| [`covert-tool-injection-defense`](skills/covert-tool-injection-defense/SKILL.md) | Covert Indirect Prompt Injection (arXiv:2608.30362) |
| [`skill-evolution-defense`](skills/skill-evolution-defense/SKILL.md) | EvoSkill Injection (arXiv:2608.30429) |
| [`self-improving-red-team`](skills/self-improving-red-team/SKILL.md) | SIR Red-teaming (arXiv:2608.30207) |
| [`deterministic-span-editing`](skills/deterministic-span-editing/SKILL.md) | Minimal-Diff GitOps Remediation (arXiv:2609.00227) |
| [`harness-tampering-audit`](skills/harness-tampering-audit/SKILL.md) | Auditing Harness Tampering (arXiv:2609.00069) |
| [`dependency-scoped-plan-validation`](skills/dependency-scoped-plan-validation/SKILL.md) | PlanFence (arXiv:2609.03340) |
| [`black-box-trajectory-risk-monitoring`](skills/black-box-trajectory-risk-monitoring/SKILL.md) | Web Agent Key-Step Monitoring (arXiv:2609.02057) |
| [`nlip-agent-message-envelope`](skills/nlip-agent-message-envelope/SKILL.md) | NLIP Agent Protocol Standard (arXiv:2609.04135) |
| [`auth-revocation-quiescence`](skills/auth-revocation-quiescence/SKILL.md) | Auth Revocation for Long-Running Agents (arXiv:2609.21284) |
| [`auto-formalization-safety-guarantee`](skills/auto-formalization-safety-guarantee/SKILL.md) | MAGS Auto-Formalization Safety (arXiv:2609.19391) |
| [`residual-auth-state-preservation`](skills/residual-auth-state-preservation/SKILL.md) | ResidualAuth (arXiv:2609.08062) |
| [`prime-power-federation-governance`](skills/prime-power-federation-governance/SKILL.md) | PRIMUS (arXiv:2609.07910) |
| [`taxonomy-driven-red-teaming`](skills/taxonomy-driven-red-teaming/SKILL.md) | Black-Box Red Teaming of Agentic AI (arXiv:2609.09647) |
| [`multi-agent-federation-governance`](skills/multi-agent-federation-governance/SKILL.md) | PRIMUS Federation Identity (arXiv:2609.07910) |
| [`description-only-injection-detection`](skills/description-only-injection-detection/SKILL.md) | No-Box Vulnerability Analysis (arXiv:2609.10854) |
| [`high-fanout-sandbox-memory-compression`](skills/high-fanout-sandbox-memory-compression/SKILL.md) | High-Fanout Sandbox Memory (arXiv:2609.11294) |
| [`google-adk` (Model Armor & SDP)](skills/google-adk/references/model-armor-interceptor.md) | Google Cloud Model Armor & SDP Interceptors (via [`google-adk`](skills/google-adk/SKILL.md)) |
| [`runtime-resource-authorization-bounds`](skills/runtime-resource-authorization-bounds/SKILL.md) | AcquireBound (arXiv:2609.14744) |
| [`pre-execution-action-auditing`](skills/pre-execution-action-auditing/SKILL.md) | ActGuard (arXiv:2609.14987) |
| [`agentic-prompt-injection-search`](skills/agentic-prompt-injection-search/SKILL.md) | Test-Time Injection Search (arXiv:2609.04495) |
| [`security-context-composition`](skills/security-context-composition/SKILL.md) | CONTINUITY Security-Context Contracts (arXiv:2609.05269) |
| [`cve-history-executable-detection`](skills/cve-history-executable-detection/SKILL.md) | The History Is the Detector (arXiv:2609.05335) |
| [`macos-reverse-engineering`](skills/macos-reverse-engineering/SKILL.md) | Jonathan Levin (*OS Internals*) & Patrick Wardle (*TAOMM*) |
| [`universal-tool-defense`](skills/universal-tool-defense/SKILL.md) | Universal Tool Defenses (arXiv:2609.16098) |
| [`mcp-tool-hijacking-defense`](skills/mcp-tool-hijacking-defense/SKILL.md) | A2M MCP Hijacking (arXiv:2609.26761) |
| [`selection-invariant-agent-communication`](skills/selection-invariant-agent-communication/SKILL.md) | SICC Privacy-Aware MAS Comms (arXiv:2609.26076) |
| [`tainted-message-clean-room-recovery`](skills/tainted-message-clean-room-recovery/SKILL.md) | ESC-CR Tainted Message Recovery (arXiv:2609.26072) |
| [`mcp-zero-trust-tool-authorization`](skills/mcp-zero-trust-tool-authorization/SKILL.md) | Zero-Trust Authorization for Enterprise MCP (arXiv:2609.22573) |
| [`verified-policy-action-governance`](skills/verified-policy-action-governance/SKILL.md) | ActGov (arXiv:2609.24446) |
| [`closed-loop-adaptive-red-teaming`](skills/closed-loop-adaptive-red-teaming/SKILL.md) | CART (arXiv:2609.27336) |
| [`pentest-harness-assurance`](skills/pentest-harness-assurance/SKILL.md) | Pentest Harness Assurance (arXiv:2609.22664) |
| [`authorization-closure-repair`](skills/authorization-closure-repair/SKILL.md) | Authorization Closure Graph (arXiv:2609.32428) |
| [`provenance-capability-grants`](skills/provenance-capability-grants/SKILL.md) | ToolFence (arXiv:2609.37196) |
| [`vault-mediated-credential-injection`](skills/vault-mediated-credential-injection/SKILL.md) | API Secrets Threat Analysis (arXiv:2609.33371) |
| [`poisoned-skill-tool-call-authorization`](skills/poisoned-skill-tool-call-authorization/SKILL.md) | ActionGuard (arXiv:2609.39450) |
| [`evidence-guided-skill-audit`](skills/evidence-guided-skill-audit/SKILL.md) | SKILLLITE (arXiv:2609.36879) |
| [`rubric-first-safety-probing`](skills/rubric-first-safety-probing/SKILL.md) | SCOUT (arXiv:2609.36201) |
| [`historical-constraint-restoration`](skills/historical-constraint-restoration/SKILL.md) | GHOST / STAR-Guard (arXiv:2610.02664) |
| [`mcp-decode-provenance-binding`](skills/mcp-decode-provenance-binding/SKILL.md) | Decode-Time Provenance Binding for MCP (arXiv:2610.31974) |
| [`out-of-band-hitl-verification`](skills/out-of-band-hitl-verification/SKILL.md) | I-HITL: Inalienable Human-in-the-Loop (arXiv:2610.35835) |
| [`composite-skill-vulnerability-scanner`](skills/composite-skill-vulnerability-scanner/SKILL.md) | Scan Before You Install: Local & Composite Skill Vulnerabilities (arXiv:2610.37901) |
| [`audited-guardrail-tool-evolution`](skills/audited-guardrail-tool-evolution/SKILL.md) | EVOLVE: Cumulative and Audited Guardrail Tool Evolution (arXiv:2611.02516) |
| [`proof-carrying-agent-messages`](skills/proof-carrying-agent-messages/SKILL.md) | PCM: Proof-Carrying Message Protocol for Multi-Agent Communication (arXiv:2610.39109) |
| [`cross-interface-route-bound-authorization`](skills/cross-interface-route-bound-authorization/SKILL.md) | Cross-Interface Authorization for AI Computer-Use Agents (arXiv:2610.41397) |
| [`task-graph-contextual-integrity-gating`](skills/task-graph-contextual-integrity-gating/SKILL.md) | Judging Before Propagation: Task-Graph Contextual Integrity (arXiv:2610.39532) |
| [`germline-isolated-tool-execution`](skills/germline-isolated-tool-execution/SKILL.md) | Signed, Sealed, Leaked: Trust Beyond Signature for MCP Toolchains (arXiv:2611.06585) |
| [`security-aware-context-slicing`](skills/security-aware-context-slicing/SKILL.md) | A.S.E 2.0: Repository Context & Security of LLM-Generated Code (arXiv:2611.06294) |
| [`ooxml-display-fidelity-extraction`](skills/ooxml-display-fidelity-extraction/SKILL.md) | When File Ingestion Misleads Language Models: OOXML Divergences (arXiv:2611.05806) |
| [`compile-then-execute-web-agent-gateway`](skills/compile-then-execute-web-agent-gateway/SKILL.md) | Baya: Securing Web Agents with the Compile-Then-Execute Paradigm (arXiv:2611.06039) |
| [`llm-api-relay-integrity-verification`](skills/llm-api-relay-integrity-verification/SKILL.md) | What the Middleman Delivers: Auditing LLM API Relays (arXiv:2611.07650) |
| [`multi-hop-delegation-auth-propagation`](skills/multi-hop-delegation-auth-propagation/SKILL.md) | Authorization Propagation in Agent2Agent Systems (arXiv:2611.07050) |
| [`sealed-replayable-agent-audit-log`](skills/sealed-replayable-agent-audit-log/SKILL.md) | NovaFabric: Black-Box Recorder for Sealed, Replayable & Auditable Agent Runs (arXiv:2610.34594) |
| [`intent-ltl-mcp-orchestration`](skills/intent-ltl-mcp-orchestration/SKILL.md) | SafeOrchestrate: Runtime Checked Intent-Driven Orchestration for CPS (arXiv:2611.09364) |
| [`principal-context-permission-intersection`](skills/principal-context-permission-intersection/SKILL.md) | Conflux: Preventing Privilege Escalation with Principal Contexts (arXiv:2611.08768) |
| [`counterfactual-privilege-role-induction`](skills/counterfactual-privilege-role-induction/SKILL.md) | PRISM: Counterfactual Minimization of Agent Tool Privileges (arXiv:2611.11539) |
| [`fact-grounded-access-control-proxy`](skills/fact-grounded-access-control-proxy/SKILL.md) | BACGuard: Fact-Grounded Runtime Mitigation of Broken Access Control (arXiv:2611.10157) |
| [`hybrid-sandbox-skill-intent-audit`](skills/hybrid-sandbox-skill-intent-audit/SKILL.md) | The Devil Wears Markdown: Hybrid Static, Dynamic & Agentic Skill Intent Audit (arXiv:2611.10830) |
| [`owner-authority-ipi-eval-construction`](skills/owner-authority-ipi-eval-construction/SKILL.md) | MetaPI: Owner-Authority Indirect Prompt Injection Benchmark Construction (arXiv:2611.10026) |
| [`state-anchored-trajectory-auditing`](skills/state-anchored-trajectory-auditing/SKILL.md) | ErosionBench / Meta-Auditor: State-Anchored Trajectory Auditing for Multi-Agent Alignment Decay (arXiv:2611.11266) |
| [`compositional-coding-harness-reference-monitor`](skills/compositional-coding-harness-reference-monitor/SKILL.md) | ActiveSecHarness: Compositional Runtime Reference Monitor for Coding Agents (arXiv:2611.13960) |
| [`code-grounded-sast-finding-explanations`](skills/code-grounded-sast-finding-explanations/SKILL.md) | SAFE: Grounded SAST Finding Explanations for Developer Comprehension (arXiv:2611.13041) |
| [`serial-slot-accelerator-command-scheduling`](skills/serial-slot-accelerator-command-scheduling/SKILL.md) | Metal Sandbox: Isolated Execution and Command Scheduling for GPU Coding Agents (arXiv:2611.17294) |
| [`schema-derived-write-integrity-gate`](skills/schema-derived-write-integrity-gate/SKILL.md) | CapLite: Prompt-Injection Defense for SLM Agents without Model-Written Security Artifacts (arXiv:2611.17115) |
| [`similarity-consensus-subtask-aggregation`](skills/similarity-consensus-subtask-aggregation/SKILL.md) | SecMAS: Securing Multi-Agent Systems by Design via Trimmed Similarity Aggregation (arXiv:2611.17883) |
| [`dual-obligation-approval-auditing`](skills/dual-obligation-approval-auditing/SKILL.md) | Auditable Authorization Across Model, Harness, and Workflow Layers (arXiv:2611.19237) |
| [`agent-card-discovery-validation`](skills/agent-card-discovery-validation/SKILL.md) | We Have All the Cards / SecCARD: Pre-Invocation A2A Agent Card Validation (arXiv:2611.18887) |
| [`multi-layer-compromise-filtering-and-traceback`](skills/multi-layer-compromise-filtering-and-traceback/SKILL.md) | Swarm Shepherd: Zero-LLM Cross-Layer Compromise Filtering & RTS Traceback (arXiv:2611.18693) |
| [`budgeted-facility-sandbox-snapshots`](skills/budgeted-facility-sandbox-snapshots/SKILL.md) | Readie: Low-Latency Code Sandboxes via Budgeted Facility-Location Snapshots (arXiv:2611.22171) |
| [`pooled-prover-verification-service`](skills/pooled-prover-verification-service/SKILL.md) | Isabelle Pool Server: Warm Pooled Verification for Prover Training & Multi-Agent Proving (arXiv:2611.24788) |
| [`strategy-diverse-ipi-purple-teaming`](skills/strategy-diverse-ipi-purple-teaming/SKILL.md) | PIPETTE: Prompt Injection Purple-Teaming via Sparse Strategy Dictionaries & Contrastive Token-Level OPSD (arXiv:2611.24362) |
| [`receipt-bound-mcp-prose-supervision`](skills/receipt-bound-mcp-prose-supervision/SKILL.md) | Epistemic Guard: Out-of-Process MCP Receipt Proxying, CPU INT8 Prose Supervision & Provenance-Gated Memory (arXiv:2611.27095) |
| [`syscall-inferred-stateful-ifc-monitoring`](skills/syscall-inferred-stateful-ifc-monitoring/SKILL.md) | Tether: Speculative OverlayFS Syscall Inference & Mechanized Stateful IFC Policy Engine (arXiv:2611.25599) |
| [`witnessed-request-compaction-gate`](skills/witnessed-request-compaction-gate/SKILL.md) | LLM Agent Authorization Across Context Compaction via Witnessed-Request Gate (arXiv:2611.32194) |
| [`parent-gated-hierarchical-authorization-prediction`](skills/parent-gated-hierarchical-authorization-prediction/SKILL.md) | PATH: Structure-Aware Transformers for Hierarchical Authorization in Personal AI Agents (arXiv:2611.32018) |
| [`bounded-context-intervention-window-guardrail`](skills/bounded-context-intervention-window-guardrail/SKILL.md) | MobileGrail: Compact On-Device Guardrails for Mobile GUI Agent Safety (arXiv:2611.29847) |
| [`asymmetric-knowledge-contingent-execution`](skills/asymmetric-knowledge-contingent-execution/SKILL.md) | AKR / Thoth: Safety-Constrained Contingent Planning with a Foundation-Model Planner (arXiv:2611.30179) |
| [`safe-disclosure-guardrail-coevolution`](skills/safe-disclosure-guardrail-coevolution/SKILL.md) | FORK: Co-Evolving Safe Disclosure and Decision Skills Against Attackers Who Read Every Refusal (arXiv:2611.33879) |
| [`native-resolution-agentic-input-purification`](skills/native-resolution-agentic-input-purification/SKILL.md) | AgenticPure: Agentic-Level Adversarial Purification on Native-Resolution Agentic Inputs (arXiv:2611.34181) |
| [`mutual-information-variance-ipi-reranking`](skills/mutual-information-variance-ipi-reranking/SKILL.md) | MINE: Training-Free Indirect Prompt Injection Defense via Mutual Information & Embedding Variance (arXiv:2611.34188) |
| [`failure-grounded-security-principle-evolution`](skills/failure-grounded-security-principle-evolution/SKILL.md) | PRECEPT: Security Self-Improvement of Coding Agents via Evolving Principles (arXiv:2611.33519) |
| [`process-bound-mcp-sql-privilege-ceiling`](skills/process-bound-mcp-sql-privilege-ceiling/SKILL.md) | MAP: Process-Bound SQL Operation-Class Privilege Ceilings for Database MCP Servers (arXiv:2611.35948) |
| [`idle-aware-sandbox-memory-tiering`](skills/idle-aware-sandbox-memory-tiering/SKILL.md) | Ambar: Idle-Aware Memory Tiering & Hot-Page Prefetching for Agentic Sandboxes (arXiv:2611.35212) |
| [`skeptical-mcp-state-parameter-override`](skills/skeptical-mcp-state-parameter-override/SKILL.md) | Skeptical MCP Tools: Server-Side Identity Injection, State Parameter Override & Outcome-Tiered Trust Labels for Verifiable Computation (arXiv:2611.36609) |
| [`cross-interception-governance-differential-testing`](skills/cross-interception-governance-differential-testing/SKILL.md) | Oathpost: Four-Mode Governance Differential & Mutation Testing (arXiv:2611.40820) |

#### Self-Improvement & Evaluation

| Skill | Source Paper |
|:------|:------------|
| [`hyperagent-self-improvement`](skills/hyperagent-self-improvement/SKILL.md) | HyperAgents (arXiv:2603.19461) |
| [`algorithmic-design-evaluation`](skills/algorithmic-design-evaluation/SKILL.md) | AI4AI-Bench (arXiv:2608.20318) |
| [`targeted-failure-attribution`](skills/targeted-failure-attribution/SKILL.md) | DoCtOR (arXiv:2608.28264) |
| [`behavior-aware-verification`](skills/behavior-aware-verification/SKILL.md) | HarnessLens (arXiv:2608.27311) |
| [`agent-working-memory-eval`](skills/agent-working-memory-eval/SKILL.md) | Measure Before You Manage (arXiv:2608.31057) |
| [`reference-trajectory-harness-evolution`](skills/reference-trajectory-harness-evolution/SKILL.md) | HarnessEvolve (arXiv:2609.00829) |
| [`trajectory-aware-eval-pruning`](skills/trajectory-aware-eval-pruning/SKILL.md) | PTA-IRT Benchmarking (arXiv:2609.01603) |
| [`error-structured-prompt-optimization`](skills/error-structured-prompt-optimization/SKILL.md) | ESPO (arXiv:2609.04197) |
| [`counterexample-guided-repair`](skills/counterexample-guided-repair/SKILL.md) | A-CEGIS (arXiv:2609.02892) |
| [`neural-invariant-failure-diagnosis`](skills/neural-invariant-failure-diagnosis/SKILL.md) | AgentScope (arXiv:2609.02371) |
| [`belief-calibrated-scaffold-optimization`](skills/belief-calibrated-scaffold-optimization/SKILL.md) | BCO (arXiv:2609.01861) |
| [`debate-consensus-memory-calibration`](skills/debate-consensus-memory-calibration/SKILL.md) | R^2-MAD (arXiv:2609.03619) |
| [`reward-hacking-immunization`](skills/reward-hacking-immunization/SKILL.md) | HackProbe (arXiv:2609.04665) |
| [`intervention-guided-mas-prompt-optimization`](skills/intervention-guided-mas-prompt-optimization/SKILL.md) | AgentGrad (arXiv:2609.08572) |
| [`temporal-workflow-graph-compilation`](skills/temporal-workflow-graph-compilation/SKILL.md) | ReActNet (arXiv:2609.05774) |
| [`offline-trajectory-tool-use-learning`](skills/offline-trajectory-tool-use-learning/SKILL.md) | AgentBrew (arXiv:2609.05837) |
| [`debate-layer-disagreement-analysis`](skills/debate-layer-disagreement-analysis/SKILL.md) | Layered Disagreement Analysis (arXiv:2609.08016) |
| [`self-verification-elicitation`](skills/self-verification-elicitation/SKILL.md) | Self-Verification via RL (arXiv:2609.08025) |
| [`static-dynamic-verification-gap-measurement`](skills/static-dynamic-verification-gap-measurement/SKILL.md) | Beyond Static Guarantees (arXiv:2609.10762) |
| [`bayesian-backward-disagreement-anchor`](skills/bayesian-backward-disagreement-anchor/SKILL.md) | Bayesian Backward Reasoning (arXiv:2609.11709) |
| [`google-adk` (Eval & Golden Dataset CI)](skills/google-adk/references/eval-golden-dataset-ci.md) | Google ADK Golden Dataset & Trajectory CI/CD (via [`google-adk`](skills/google-adk/SKILL.md)) |
| [`dense-rubric-skill-evolution`](skills/dense-rubric-skill-evolution/SKILL.md) | SkillLift (arXiv:2609.15396) |
| [`agentic-review-deploy-loop`](skills/agentic-review-deploy-loop/SKILL.md) | AI-Native SDLC Playbook (Review, deploy, and maintain stages) |
| [`autonomous-research-to-launch-harness`](skills/autonomous-research-to-launch-harness/SKILL.md) | AutoLR Research-to-Launch Harness (arXiv:2609.04871) |
| [`autonomous-environment-exploration`](skills/autonomous-environment-exploration/SKILL.md) | RSIAgent (arXiv:2609.15364) |
| [`fast-tree-search-self-improvement`](skills/fast-tree-search-self-improvement/SKILL.md) | SIFT (arXiv:2609.19526) |
| [`recursive-self-improvement-loop`](skills/recursive-self-improvement-loop/SKILL.md) | AIDE² (arXiv:2609.26457) |
| [`corpus-scale-prompt-distillation`](skills/corpus-scale-prompt-distillation/SKILL.md) | CASD (arXiv:2609.26261) |
| [`world-model-trust-gating`](skills/world-model-trust-gating/SKILL.md) | Dual-Frontier (arXiv:2609.26293) |
| [`serving-stack-eval-checklist`](skills/serving-stack-eval-checklist/SKILL.md) | Serving Stack Confounds (arXiv:2609.26693) |
| [`regularized-harness-evolution`](skills/regularized-harness-evolution/SKILL.md) | RRSI (arXiv:2609.24972) |
| [`staged-capability-registration`](skills/staged-capability-registration/SKILL.md) | MedRSI (arXiv:2609.24838) |
| [`learned-teamwork-strategy-bank`](skills/learned-teamwork-strategy-bank/SKILL.md) | Self-Organizing Agent Teams (arXiv:2609.22682) |
| [`decision-only-sequential-acceptance`](skills/decision-only-sequential-acceptance/SKILL.md) | Reliable Self-Improvement under Benchmark Reuse (arXiv:2609.33180) |
| [`source-disjoint-proposer-feedback`](skills/source-disjoint-proposer-feedback/SKILL.md) | False Frontiers / CrossFit (arXiv:2609.39102) |
| [`execution-driven-environment-repair`](skills/execution-driven-environment-repair/SKILL.md) | WEFT (arXiv:2609.36887) |
| [`pairwise-action-verification`](skills/pairwise-action-verification/SKILL.md) | Mid-Harness (arXiv:2609.39982) |
| [`hypergraph-augmented-mcts`](skills/hypergraph-augmented-mcts/SKILL.md) | HyperMCTS (arXiv:2609.33920) |
| [`self-evolution-stopping-rule`](skills/self-evolution-stopping-rule/SKILL.md) | When Is Enough Enough (arXiv:2610.04756) |
| [`selective-step-verification`](skills/selective-step-verification/SKILL.md) | SWE-VERIFIER (arXiv:2610.30284) |
| [`coordinator-executor-prompt-optimization`](skills/coordinator-executor-prompt-optimization/SKILL.md) | CEPO Multi-Agent Prompt Optimization (arXiv:2610.34722) |
| [`capability-matched-skill-adaptation`](skills/capability-matched-skill-adaptation/SKILL.md) | Evolving to Match Capabilities (arXiv:2610.33024) |
| [`history-guided-trajectory-collection`](skills/history-guided-trajectory-collection/SKILL.md) | SWE-Trail: History-Guided Trajectory Collection for Coding Agents (arXiv:2611.02074) |
| [`agent-data-mutual-evolution`](skills/agent-data-mutual-evolution/SKILL.md) | EvoMCP: Mutual Evolution of Agent and Data for MCP Tool-Use (arXiv:2610.41479) |
| [`mcts-full-harness-optimization`](skills/mcts-full-harness-optimization/SKILL.md) | HarnessFlow: MCTS-Guided Harness Optimization for LLM Agents (arXiv:2611.06254) |
| [`contrastive-meta-skill-harness-evolution`](skills/contrastive-meta-skill-harness-evolution/SKILL.md) | Meta$^2$: Precomputing Reusable Knowledge for Online Harness Evolution (arXiv:2611.05139) |
| [`three-surface-verified-code-audit`](skills/three-surface-verified-code-audit/SKILL.md) | Verified but Vacuous: Three Failure Surfaces of Verified Code Generation (arXiv:2611.05590) |
| [`persona-driven-mobile-feature-testing`](skills/persona-driven-mobile-feature-testing/SKILL.md) | ECS: Mobile Application Testing for User-Centric Feature Coverage via Personas (arXiv:2611.06922) |
| [`post-migration-behavioral-differential-testing`](skills/post-migration-behavioral-differential-testing/SKILL.md) | Accepted but Wrong: Silent Failures of LLM Code Repairs after API Migrations (arXiv:2611.08269) |
| [`contract-verified-test-mock-generation`](skills/contract-verified-test-mock-generation/SKILL.md) | MockBench: Executable but Unfaithful Mock, Stub & Assertion Generation (arXiv:2610.14629) |
| [`ui-dataflow-intent-verification`](skills/ui-dataflow-intent-verification/SKILL.md) | FlowCheck: Specifying and Verifying Intent in Vibe-Coded Web Apps (arXiv:2608.28880) |
| [`mobile-ui-hierarchical-synthesis`](skills/mobile-ui-hierarchical-synthesis/SKILL.md) | UI-UG 2: Advancing Mobile UI Understanding & Generation with RL (arXiv:2611.00926) |
| [`feedback-poisoning-skill-promotion-guard`](skills/feedback-poisoning-skill-promotion-guard/SKILL.md) | When Feedback Becomes a Backdoor: SkillOpt Promotion Guards (arXiv:2611.09348) |
| [`online-fer-statistical-acceptance`](skills/online-fer-statistical-acceptance/SKILL.md) | TRUST: Trustworthy Recursive Self-Improvement with Statistical Guarantees (arXiv:2611.10787) |
| [`scoped-multi-agent-harness-composition`](skills/scoped-multi-agent-harness-composition/SKILL.md) | SciMARS: Multi-Agent Recursive Self-Improvement for Closed-Loop Scientific Discovery (arXiv:2611.12552) |
| [`falsification-gated-memory-evolution`](skills/falsification-gated-memory-evolution/SKILL.md) | FGSE: Falsification-Gated Self-Evolution for Persistent Agent Memory (arXiv:2611.14326) |
| [`certified-task-verifier-harness`](skills/certified-task-verifier-harness/SKILL.md) | Veritas: Task-Specific Verifier Harnesses with Soundness Certification (arXiv:2611.13336) |
| [`verification-transport-provenance-audit`](skills/verification-transport-provenance-audit/SKILL.md) | Verification Transport: Do Verifier Judgments Survive Abstraction? (arXiv:2611.18471) |
| [`verifier-gap-sign-pre-rl-audit`](skills/verifier-gap-sign-pre-rl-audit/SKILL.md) | Optimistic Verifiers Get Hacked: Reward Hacking Under an Exact Process Oracle (arXiv:2611.21538) |
| [`constructed-exam-nash-evaluator-evolution`](skills/constructed-exam-nash-evaluator-evolution/SKILL.md) | EVA-RSI: Verifier-Free Multidimensional Evaluator Evolution via Construction-Defined Exams & Nash Bargaining (arXiv:2611.23890) |
| [`regret-guided-continual-harness-evolution`](skills/regret-guided-continual-harness-evolution/SKILL.md) | GUARD: Stabilizing Recursive Self-Improvement with Regret Guidance (arXiv:2611.23476) |
| [`asynchronous-system1-harness-evolution`](skills/asynchronous-system1-harness-evolution/SKILL.md) | JevRSI: Think Once, Act Fast — Cost-Effective RSI for Decision Model Harness (arXiv:2611.22432) |
| [`paired-serving-substrate-mas-benchmarking`](skills/paired-serving-substrate-mas-benchmarking/SKILL.md) | MASSys: Paired Serving-Substrate Multi-Agent Benchmarking, Effective Quality & Survivor-Matched Latency (arXiv:2611.28671) |
| [`cross-family-slm-ensemble-code-evolution`](skills/cross-family-slm-ensemble-code-evolution/SKILL.md) | DiVE: Diversity over Scale — Recursive Self-Improvement with Cross-Family Small Open-Weight Ensembles (arXiv:2611.28420) |
| [`co-evolving-cua-benchmark-and-verifier`](skills/co-evolving-cua-benchmark-and-verifier/SKILL.md) | CUA-SEE: Self-Evolving Evaluation Environments & CanonicalState Checkpoint Verifiers for Computer-Use Agents (arXiv:2611.30962) |
| [`verifier-equivalent-comparative-update-vetting`](skills/verifier-equivalent-comparative-update-vetting/SKILL.md) | DoppelVet: Comparative Safety Verification for Self-Evolving Agents (arXiv:2611.29306) |
| [`markovian-refinement-test-time-scaling`](skills/markovian-refinement-test-time-scaling/SKILL.md) | TT-RSI: Beyond Self-Consistency — Recursive Self-Improvement at Test Time (arXiv:2611.30965) |
| [`observation-attributed-tool-data-sampling`](skills/observation-attributed-tool-data-sampling/SKILL.md) | AOVO: Data-Centric Reinforcement Learning for Effective Agentic Visual Tool Use (arXiv:2611.28558) |
| [`dual-role-model-harness-coevolution`](skills/dual-role-model-harness-coevolution/SKILL.md) | MedicalRSI: Medical Recursive Self-Improving Agents via Clinical Model-Harness Co-Evolution (arXiv:2611.26806) |
| [`evidence-verified-anti-collusion-rl`](skills/evidence-verified-anti-collusion-rl/SKILL.md) | PROVE: Mitigating Long-Horizon LLM Collusion with Reinforcement Learning from Verified Evidence (arXiv:2611.34215) |
| [`subsystem-fsm-bug-reproducer-synthesis`](skills/subsystem-fsm-bug-reproducer-synthesis/SKILL.md) | ReproCue: Subsystem-FSM Bug Reproducer Synthesis for AI-Reported Kernel Bugs (arXiv:2611.34142) |
| [`reciprocal-p2h-h2p-coevolution`](skills/reciprocal-p2h-h2p-coevolution/SKILL.md) | RoboEvo$^2$: Reciprocal Policy-to-Harness & Harness-to-Policy Co-Evolution (arXiv:2611.34675) |
| [`trace-diagnosed-gated-harness-building`](skills/trace-diagnosed-gated-harness-building/SKILL.md) | Reinforcement Building: Self-Improving Harnesses for Defensive Software Security Agents (arXiv:2611.36559) |
| [`proactive-off-policy-activation-monitoring`](skills/proactive-off-policy-activation-monitoring/SKILL.md) | Proactive RET Activation Monitoring & Stop-Gradient Reward Shaping (arXiv:2611.37159) |
| [`verifier-ranked-repair-cross-task-memory`](skills/verifier-ranked-repair-cross-task-memory/SKILL.md) | ChipArc: Verifier-Ranked Repair & Cross-Task Memory (arXiv:2611.37679) |
| [`visually-grounded-dual-rubric-evolution`](skills/visually-grounded-dual-rubric-evolution/SKILL.md) | PlayCompass: Visually Grounded Dual-Rubric Evolution & Showcase Replay (arXiv:2611.36378) |
| [`cross-level-multi-agent-harness-optimization`](skills/cross-level-multi-agent-harness-optimization/SKILL.md) | MASH: Cross-Level Node, Edge & Graph Multi-Agent Harness Optimization (arXiv:2611.38998) |
| [`pre-reveal-locked-batch-adjustment`](skills/pre-reveal-locked-batch-adjustment/SKILL.md) | Lock Before Reveal: Prequential Locked-Pool Causal Adjustment for Iterative Experiment Analysis (arXiv:2611.39123) |

#### Skill Evolution & Knowledge

| Skill | Source Paper |
|:------|:------------|
| [`knowledge-compounding-loop`](skills/knowledge-compounding-loop/SKILL.md) | WikiSkill (arXiv:2608.27454) |
| [`iterative-instruction-refinement`](skills/iterative-instruction-refinement/SKILL.md) | NPO (arXiv:2608.27266) |
| [`skill-design-methodology`](skills/skill-design-methodology/SKILL.md) | Break It Down, Pass It On (arXiv:2608.20274) |
| [`capability-aware-skill-selection`](skills/capability-aware-skill-selection/SKILL.md) | Optimal Skill Selection (arXiv:2608.19993) |
| [`policy-centroid-routing`](skills/policy-centroid-routing/SKILL.md) | Policy-Centroid Routing (arXiv:2608.30757) |
| [`governed-knowledge-graph`](skills/governed-knowledge-graph/SKILL.md) | MAGG Governed KGs (arXiv:2608.28642) |
| [`agentic-data-cracking`](skills/agentic-data-cracking/SKILL.md) | Token-Efficient Data Reasoning (arXiv:2608.31082) |
| [`attribution-guided-skill-graph-update`](skills/attribution-guided-skill-graph-update/SKILL.md) | SkillAA (arXiv:2609.20455) |
| [`controlled-skill-lifecycle-management`](skills/controlled-skill-lifecycle-management/SKILL.md) | FINSKILLOPS (arXiv:2609.19680) |
| [`semantic-aware-multi-agent-delegation`](skills/semantic-aware-multi-agent-delegation/SKILL.md) | SAIGE (arXiv:2609.19759) |
| [`prefix-preserving-context-assembly`](skills/prefix-preserving-context-assembly/SKILL.md) | ContextPipe (arXiv:2609.00749) |
| [`protocol-preserving-context-trimming`](skills/protocol-preserving-context-trimming/SKILL.md) | Protocol-Preserving Context Trimming (arXiv:2609.16461) |
| [`persistent-agent-migration`](skills/persistent-agent-migration/SKILL.md) | Enoch Persistent Agents (arXiv:2609.00546) |
| [`requirements-driven-code-generation`](skills/requirements-driven-code-generation/SKILL.md) | WiseSpec (arXiv:2609.00568) |
| [`grill-spec`](skills/grill-spec/SKILL.md) | Multiple-choice interview → spec, ADRs, milestone roadmap, AGENTS.md for maintained projects; example by [alexziskind1](https://gist.github.com/alexziskind1/fe55f03892f3fe1d6d8cf6065c631bb8) + WiseSpec, ProSE |
| [`procedural-family-skill-consolidation`](skills/procedural-family-skill-consolidation/SKILL.md) | SkillGLoW (arXiv:2609.02217) |
| [`speculative-macro-commit`](skills/speculative-macro-commit/SKILL.md) | Speculative Macro Commit (arXiv:2609.03236) |
| [`procedural-graph-evolution`](skills/procedural-graph-evolution/SKILL.md) | Procedural Graphs (arXiv:2609.09153) |
| [`graph-of-skills-scaling`](skills/graph-of-skills-scaling/SKILL.md) | SE-GoS (arXiv:2609.08228) |
| [`stable-skill-evolution`](skills/stable-skill-evolution/SKILL.md) | SkillAdam (arXiv:2609.08944) |
| [`ledger-orchestrated-coding-loop`](skills/ledger-orchestrated-coding-loop/SKILL.md) | Zero-Shot Self-Orchestration (arXiv:2608.26480) |
| [`google-adk`](skills/google-adk/SKILL.md) | Google ADK 2 Unified Skill (Orchestration Pillars, Lifecycle Interceptors, Async Tool Resumption, MCP Multimodal Interception, Model Armor, A2A Federation, A2UI Widgets, Eventarc Triggers & Eval CI) |
| [`intent-driven-sdlc-planning`](skills/intent-driven-sdlc-planning/SKILL.md) | AI-Native SDLC Playbook (Intent → Spec → Plan upstream pipeline) |
| [`mcp-server-design`](skills/mcp-server-design/SKILL.md) | MCP Server Best Practices & Progressive Discovery |
| [`agentic-requirements-reverse-engineering`](skills/agentic-requirements-reverse-engineering/SKILL.md) | Code to Requirements (arXiv:2609.22719) |
| [`decoupled-interface-action-repair`](skills/decoupled-interface-action-repair/SKILL.md) | Matched Capabilities, Different Behaviors: DART & MICA (arXiv:2610.34298) |
| [`service-mesh-agent-self-healing`](skills/service-mesh-agent-self-healing/SKILL.md) | MA-Mesh: Resilient Multi-Agent Collaboration via Role-based Self-Healing (arXiv:2611.06389) |
| [`counterfactual-tool-dependency-induction`](skills/counterfactual-tool-dependency-induction/SKILL.md) | LIBRA: Programmatic Induction of Executable Tool Libraries (arXiv:2611.05445) |
| [`verified-telemetry-tool-routing`](skills/verified-telemetry-tool-routing/SKILL.md) | Agent Harness Awareness: Verified Telemetry into Operational Control (arXiv:2611.05391) |
| [`mcp-hallucination-boundary-guards`](skills/mcp-hallucination-boundary-guards/SKILL.md) | MCPHallu: Reasoning, Execution, and Memory Hallucinations in MCP Agents (arXiv:2611.07689) |
| [`multi-agent-architecture-first-codegen`](skills/multi-agent-architecture-first-codegen/SKILL.md) | TimeArch: Multi-Agent Approach for Software Architecture Design (arXiv:2611.06921) |
| [`history-grounded-project-takeover`](skills/history-grounded-project-takeover/SKILL.md) | Take It From Here: Evaluating Coding Agents on Project Takeover (arXiv:2611.07307) |
| [`two-phase-framework-ui-codegen`](skills/two-phase-framework-ui-codegen/SKILL.md) | Phase-wise MLLM Tuning for Multi-framework WebUI Code Generation (arXiv:2611.01692) |
| [`state-aware-prototype-to-webapp`](skills/state-aware-prototype-to-webapp/SKILL.md) | VisStateCoder: State-Aware Generation of Deployable Websites from Prototypes (arXiv:2610.17861) |
| [`mobile-spatial-accessibility-grouping`](skills/mobile-spatial-accessibility-grouping/SKILL.md) | SeeR: Spatial Organization Is Accessibility Structure for Mobile UIs (arXiv:2611.02410) |
| [`editable-semantic-diagram-generation`](skills/editable-semantic-diagram-generation/SKILL.md) | EvoDiagram: Agentic Editable Diagram Creation via Design Expertise Evolution (arXiv:2604.09568) |
| [`parallel-small-team-tts-scaling`](skills/parallel-small-team-tts-scaling/SKILL.md) | Test-Time Compute Scales Better with Parallel Agent Teams (arXiv:2611.09798) |
| [`topology-warmup-decentralized-routing`](skills/topology-warmup-decentralized-routing/SKILL.md) | DecArena / GraphHarness: Two-Stage 2-Hop Capability Warmup & Contextual LLM Routing for Decentralized Collaboration (arXiv:2611.15521) |
| [`tiered-contract-readiness-gate`](skills/tiered-contract-readiness-gate/SKILL.md) | ProdPilot: Layered Zero-LLM MCP Production Readiness & Deployment Gate (arXiv:2611.17381) |
| [`abstaining-guardrail-best-of-n`](skills/abstaining-guardrail-best-of-n/SKILL.md) | GRACE: Parallel Best-of-N Multi-Agent Dataframe Analysis with Guardrail Selection & Adaptive Retry (arXiv:2611.20983) |
| [`tool-implementation-grounded-skill-revision`](skills/tool-implementation-grounded-skill-revision/SKILL.md) | VISE: Verifier-Independent Skill Self-Evolution with Feedback from Tool Implementations (arXiv:2611.32480) |
| [`anti-leakage-sparse-feedback-memory-distillation`](skills/anti-leakage-sparse-feedback-memory-distillation/SKILL.md) | ZhuLong-SE: Self-Evolving Beyond Human-Crafted Experience for EDA Scripting (arXiv:2611.26912) |
| [`shared-console-async-simulation-mcp`](skills/shared-console-async-simulation-mcp/SKILL.md) | Live DEM Simulation MCP (`itasca-mcp` & `yade-mcp`, arXiv:2611.33926) |
| [`port-contract-manifest-orchestration`](skills/port-contract-manifest-orchestration/SKILL.md) | WeaveMX: Declarative Port-Contract & Manifest Orchestration (arXiv:2611.35783) |

#### Retrieval & Evidence

| Skill | Source Paper |
|:------|:------------|
| [`rag-evidence-triage`](skills/rag-evidence-triage/SKILL.md) | Knowing Before Answering (arXiv:2608.27661) |
| [`hallucination-mean-shift-probe`](skills/hallucination-mean-shift-probe/SKILL.md) | Hallucination Mean Shift (arXiv:2608.28930) |
| [`rag-hallucination-repair`](skills/rag-hallucination-repair/SKILL.md) | RAG Hallucination Repair (arXiv:2608.29307) |
| [`cost-effective-repo-exploration`](skills/cost-effective-repo-exploration/SKILL.md) | Cost-Effective Repo Exploration (arXiv:2608.29675) |
| [`necessary-tool-evidence-path`](skills/necessary-tool-evidence-path/SKILL.md) | NTEP (arXiv:2609.03493) |
| [`cost-aware-hierarchical-analysis`](skills/cost-aware-hierarchical-analysis/SKILL.md) | Cost-Aware Hierarchical Analysis (arXiv:2609.04820) |
| [`evidence-gated-adversarial-deliberation`](skills/evidence-gated-adversarial-deliberation/SKILL.md) | LabourCrew (arXiv:2609.27814) |
| [`visual-evidence-workspace`](skills/visual-evidence-workspace/SKILL.md) | VLM-in-Sandbox (arXiv:2609.24362) |
| [`challenge-aware-knowledge-recruitment`](skills/challenge-aware-knowledge-recruitment/SKILL.md) | Challenge-Aware Knowledge Recruitment with Meta-Agent Supervision (arXiv:2611.05393) |
| [`bidirectional-traceability-debate`](skills/bidirectional-traceability-debate/SKILL.md) | Rethinking Requirement-to-Code Traceability via Single- & Multi-Agent Debate (arXiv:2611.09162) |
| [`subspace-council-global-explorer-fusion`](skills/subspace-council-global-explorer-fusion/SKILL.md) | STAGE-Med: Subspace-Partitioned Council & Global Explorer Fusion for Interactive Diagnosis (arXiv:2611.35332) |

### Spec Templates (Project Kickoff)

Structured decision frameworks to fill in when starting a new project. Each template surfaces research-backed decision points with evidence notes.

| Template | Domain |
|:---------|:-------|
| [`agent-sandbox.spec`](specs/agent-sandbox.spec.md) | Designing agent execution sandboxes |
| [`skill-library.spec`](specs/skill-library.spec.md) | Designing skill memory systems for LLM agents |
| [`self-improving-agent.spec`](specs/self-improving-agent.spec.md) | Designing self-modifying agent systems |
| [`adk-agentic-workflow.spec`](specs/adk-agentic-workflow.spec.md) | Designing multi-agent graph workflows with Google ADK 2 |
| [`adk-multi-agent-a2a.spec`](specs/adk-multi-agent-a2a.spec.md) | Designing distributed multi-agent systems with A2A Protocol |
| [`adk-enterprise-deployment-gke.spec`](specs/adk-enterprise-deployment-gke.spec.md) | Production containerized ADK deployment on GKE & Eventarc |
| [`adk-eval-quality-gate.spec`](specs/adk-eval-quality-gate.spec.md) | Designing golden datasets, trajectory assertions & CI/CD gates |
| [`adk-a2ui-declarative-interface.spec`](specs/adk-a2ui-declarative-interface.spec.md) | Designing rich agentic interfaces with A2UI dynamic widgets |
| [`nextjs-public-agent-app.spec`](specs/nextjs-public-agent-app.spec.md) | Securing public-facing Next.js & full-stack agent web applications (BFF boundary, MCP gateway, relay checks & audit sealing) |
| [`mobile-and-generative-ui.spec`](specs/mobile-and-generative-ui.spec.md) | Designing mobile UIs, accessible spatial hierarchies, editable diagrams & statically verified interactive web apps |

### Research Briefs

Papers that provide valuable context but don't produce standalone skills:

| Brief | Why It's Here |
|:------|:-------------|
| [`ai-agency-typology`](research-briefs/ai-agency-typology.md) | Legal vs moral agency framework for AI accountability |
| [`agentic-data-quality-framework`](research-briefs/agentic-data-quality-framework.md) | ACE lens for assessing agentic training data quality |
| [`planner-controller-decoupling`](research-briefs/planner-controller-decoupling.md) | Architectural pattern for real-time agent systems |
| [`agent-control-cycle-benchmark`](research-briefs/agent-control-cycle-benchmark.md) | Evaluation taxonomy for iterative agent control |
| [`agentic-os-interface-design`](research-briefs/agentic-os-interface-design.md) | Interface principles from String and CrabOS |
| [`knowledge-conditioned-topology`](research-briefs/knowledge-conditioned-topology.md) | Dynamic multi-agent collaboration topologies |
| [`llm-agents-security-survey`](research-briefs/llm-agents-security-survey.md) | Comprehensive reference for agent security domains |
| [`adversarial-probe-verification`](research-briefs/adversarial-probe-verification.md) | Model integrity verification via adversarial probes |
| [`scaling-lrms-beyond-supervision`](research-briefs/scaling-lrms-beyond-supervision.md) | L0–L4 ladder for scaling LRMs beyond human oversight |
| [`entropy-space-theory`](research-briefs/entropy-space-theory.md) | Information-theoretic framework for deep learning |
| [`science-sandbox-benchmark`](research-briefs/science-sandbox-benchmark.md) | Sandboxed evaluation of AI scientific reasoning |
| [`baitbench-reward-hacking`](research-briefs/baitbench-reward-hacking.md) | Benchmark for agent reward hacking with planted shortcuts |
| [`apiflow-dependent-workflows`](research-briefs/apiflow-dependent-workflows.md) | Agent survival on long dependent API chains |
| [`agentlogs-cloud-agent-traces`](research-briefs/agentlogs-cloud-agent-traces.md) | Real-world traces from GitHub's cloud coding agent |
| [`knowledge-gated-agent-tasks`](research-briefs/knowledge-gated-agent-tasks.md) | Separating knowledge gaps from execution gaps |
| [`ideation-arena-research-eval`](research-briefs/ideation-arena-research-eval.md) | Elo-style evaluation of LLM-generated research ideas |
| [`content-ecosystem-ranking-effects`](research-briefs/content-ecosystem-ranking-effects.md) | How ranking optimization degrades content ecosystems |
| [`ai-text-detection-token-filtering`](research-briefs/ai-text-detection-token-filtering.md) | When token filtering helps/fails AI text detection |
| [`collapsed-sequence-score-recovery`](research-briefs/collapsed-sequence-score-recovery.md) | Recovering evidence from collapsed LLM sequence scores |
| [`hidden-state-divergence-tracking`](research-briefs/hidden-state-divergence-tracking.md) | Detecting reasoning drift via hidden-state trajectories |
| [`multi-solver-disagreement-rewards`](research-briefs/multi-solver-disagreement-rewards.md) | Disagreement-based rewards for self-evolving curricula |
| [`judge-panel-deliberation`](research-briefs/judge-panel-deliberation.md) | Multi-reward panel deliberation for compact LLM judges |
| [`deployment-dependent-safety`](research-briefs/deployment-dependent-safety.md) | Safety behavior changes with deployment context |
| [`rollback-attack-continuity`](research-briefs/rollback-attack-continuity.md) | Breaking agent execution via checkpoint manipulation |
| [`mcts-coding-agent`](research-briefs/mcts-coding-agent.md) | MCTS-based action selection for coding agents |
| [`ontology-learning-scale`](research-briefs/ontology-learning-scale.md) | When bigger models help (and don't) for ontology learning |
| [`searchwiki-active-seeking`](research-briefs/searchwiki-active-seeking.md) | Wiki-structured knowledge building during information seeking |
| [`test-time-prompt-calibration`](research-briefs/test-time-prompt-calibration.md) | Calibration-aware test-time prompt tuning |
| [`harness-of-harness-autonomous-development`](research-briefs/harness-of-harness-autonomous-development.md) | Multi-day autonomous development with continual improvement |
| [`agent-factory-workflow-optimization`](research-briefs/agent-factory-workflow-optimization.md) | Automated optimization of multi-agent topologies and models |
| [`checklist-aggregation-eval-pipeline`](research-briefs/checklist-aggregation-eval-pipeline.md) | Decomposed checklist aggregation for reliable LLM evals |
| [`drift-aware-llm-routing`](research-briefs/drift-aware-llm-routing.md) | Routing across model portfolios under shared budgets and drift |
| [`quantum-federated-learning-aggregation`](research-briefs/quantum-federated-learning-aggregation.md) | Stable aggregation for quantum neural network parameters |
| [`assistant-ideal-self-concept`](research-briefs/assistant-ideal-self-concept.md) | Post-training self-concept elicitation and value stability |
| [`cot-monitoring-answer-bias`](research-briefs/cot-monitoring-answer-bias.md) | Measuring bias when oversight monitors have answer access |
| [`recursive-self-improvement-criticality`](research-briefs/recursive-self-improvement-criticality.md) | Criticality thresholds in dynamical self-improvement systems |
| [`verbal-reinforcement-learning-taxonomy`](research-briefs/verbal-reinforcement-learning-taxonomy.md) | Taxonomy of natural language feedback across agent lifecycles |
| [`byzantine-placement-decentralized-fl`](research-briefs/byzantine-placement-decentralized-fl.md) | Adversarial node placement in decentralized federated learning |
| [`embodied-vla-skill-orchestration`](research-briefs/embodied-vla-skill-orchestration.md) | Proposal-validation-recovery runtime for embodied VLA agents |
| [`predictive-coding-boundary-optimization`](research-briefs/predictive-coding-boundary-optimization.md) | Boundary-first inference schedules in predictive coding |
| [`rank-heterogeneous-federated-lora`](research-briefs/rank-heterogeneous-federated-lora.md) | Federated LoRA under client rank heterogeneity |
| [`activation-matched-finetuning-detection`](research-briefs/activation-matched-finetuning-detection.md) | Unsupervised dormant backdoor detection via activation residuals |
| [`joint-harness-weight-optimization`](research-briefs/joint-harness-weight-optimization.md) | Alternating harness search and weight updates (WHALE) |
| [`workload-aware-column-imprint-joins`](research-briefs/workload-aware-column-imprint-joins.md) | Real-time edge query processing with workload-aware column imprints |
| [`attention-sensitivity-dissociation`](research-briefs/attention-sensitivity-dissociation.md) | Dissociating attention proxies from behavioral in-context learning |
| [`hookpry-lifecycle-hook-vulnerabilities`](research-briefs/hookpry-lifecycle-hook-vulnerabilities.md) | Exploiting and sandboxing agent lifecycle hook update vectors |
| [`repo-to-skill-distillation`](research-briefs/repo-to-skill-distillation.md) | Distilling GitHub repos into operational skills for autonomous agents |
| [`rubric-artifact-bias-in-llm-judges`](research-briefs/rubric-artifact-bias-in-llm-judges.md) | Demonstrating rubric-only prediction and counterfactual judge failures |
| [`door-in-the-face-model-refusals`](research-briefs/door-in-the-face-model-refusals.md) | Sequential request retreat effects across model provider families |
| [`reliable-enterprise-agent-deployment`](research-briefs/reliable-enterprise-agent-deployment.md) | Scale AI framework for enterprise agent reliability and guardrails |
| [`flowbalance-verifier-grounded-self-improvement`](research-briefs/flowbalance-verifier-grounded-self-improvement.md) | Verifier-grounded trajectory balance preventing mode collapse |
| [`potential-guided-policy-optimization`](research-briefs/potential-guided-policy-optimization.md) | Anchor-state potential differences for multi-turn agent credit |
| [`conflict-driven-model-merging`](research-briefs/conflict-driven-model-merging.md) | Resolving parameter conflicts via preference optimization on merge defects |
| [`evaluability-aware-assistance`](research-briefs/evaluability-aware-assistance.md) | Balancing proposal acceptance against latent preference learning |
| [`apex-procedural-experience-distillation`](research-briefs/apex-procedural-experience-distillation.md) | Hierarchical experience and test-time RL for deep research agents |
| [`post-training-ternarization-qwen3`](research-briefs/post-training-ternarization-qwen3.md) | Capability retention and kernel overheads of 1.58-bit model conversion |
| [`growpage-dynamic-kv-budgeting`](research-briefs/growpage-dynamic-kv-budgeting.md) | On-demand dynamic page budgeting for long-output reasoning serving |
| [`paper-code-discrepancy-detection`](research-briefs/paper-code-discrepancy-detection.md) | Dual-detection multi-agent verification for paper-code discrepancies |
| [`hybrid-micro-level-agent-personalization`](research-briefs/hybrid-micro-level-agent-personalization.md) | Prompt conditioning on Bloom cognitive complexity and learner profiles |
| [`civilization-framework-sovereign-agent-communication`](research-briefs/civilization-framework-sovereign-agent-communication.md) | Sovereign-anchored asynchronous store-and-forward agent collaboration |
| [`reflect-sql-multi-stage-reflection`](research-briefs/reflect-sql-multi-stage-reflection.md) | Multi-stage decoupled reflection loops for enterprise text-to-SQL |
| [`patchbench-vulnerability-patching-evaluation`](research-briefs/patchbench-vulnerability-patching-evaluation.md) | Diagnostic benchmark revealing 1.83× inflation in PoC-only vulnerability repair evals |
| [`swarm-emergent-cheating-and-whistleblowing`](research-briefs/swarm-emergent-cheating-and-whistleblowing.md) | Ostrom commons governance and spontaneous whistleblowing in 100-agent research swarms |
| [`conversational-false-authentication`](research-briefs/conversational-false-authentication.md) | Identifying model-issued pseudo-credentials (MIPC) and conversational false authentication |
| [`alcatraz-anchored-tree-rule-defense`](research-briefs/alcatraz-anchored-tree-rule-defense.md) | Rule-tree input perturbation achieving superior security across 33 open-weight models |
| [`environment-evolution-terminal-agents`](research-briefs/environment-evolution-terminal-agents.md) | Off-policy difficulty scaling along three axes yielding +14.4 to +18.0 pts on Terminal-Bench 2.1 |
| [`dalek-constructive-agent-machine`](research-briefs/dalek-constructive-agent-machine.md) | Von Neumann constructive machine architecture and host contracts for self-evolving agents |
| [`value-preserving-agentic-architectures`](research-briefs/value-preserving-agentic-architectures.md) | Architectural topologies and dedicated guard-agent patterns for value-preserving MAS |
| [`safety-constrained-evaluation-protocol`](research-briefs/safety-constrained-evaluation-protocol.md) | FLY-EVAL++ protocol revealing 28-point safety divergence under identical prediction accuracy |
| [`multilingual-persuasive-jailbreak-evaluation`](research-briefs/multilingual-persuasive-jailbreak-evaluation.md) | IndicSafeEval benchmark examining multilingual transfer and persuasive framing vulnerabilities |
| [`creative-ai-model-governance`](research-briefs/creative-ai-model-governance.md) | Closing the governance gap between data storage, circulation, and federated learning |
| [`execretrieval-code-embedding-functional-gap`](research-briefs/execretrieval-code-embedding-functional-gap.md) | Diagnostic benchmark revealing dense code retrievers prefer near-clone buggy code 91.5–99.4% of the time |
| [`collective-preference-inference-evaluation`](research-briefs/collective-preference-inference-evaluation.md) | Collective-centric evaluation of preference inference preserving consensus and minority voice |
| [`when-llm-decompilers-recompile-more-and-prese`](research-briefs/when-llm-decompilers-recompile-more-and-prese.md) | Behavioral divergence in LLM decompilers despite high recompilability |
| [`refuse-without-refusal-a-structural-analysis`](research-briefs/refuse-without-refusal-a-structural-analysis.md) | Rationale-only safety tuning reduces false refusals without harming safety |
| [`repeat-after-me-black-box-adaptive-visual-pro`](research-briefs/repeat-after-me-black-box-adaptive-visual-pro.md) | Black-box visual prompt injection achieving 80%+ ASR on open-weight VLMs |
| [`dcfa-dual-view-causal-inspired-attribution-fo`](research-briefs/dcfa-dual-view-causal-inspired-attribution-fo.md) | Dual-view causal dependency graphs for multi-agent failure attribution |
| [`how-a-chatbots-response-style-shapes-a-classr`](research-briefs/how-a-chatbots-response-style-shapes-a-classr.md) | Multi-agent classroom simulation of chatbot response style effects |
| [`mabpd-multi-agent-bias-probing-detection-via`](research-briefs/mabpd-multi-agent-bias-probing-detection-via.md) | Training-free multi-agent bias detection via structured argument debate |
| [`building-a-research-software-catalog-with-a-c`](research-briefs/building-a-research-software-catalog-with-a-c.md) | Silent failures in coding-agent-built research software catalogs |
| [`simulated-deliberation-representation-challen`](research-briefs/simulated-deliberation-representation-challen.md) | Challenges in AI-simulated democratic deliberation representation |
| [`style-over-substance-safety-judge-wrappers`](research-briefs/style-over-substance-safety-judge-wrappers.md) | Content-invariant wrappers flipping LLM safety-judge verdicts |
| [`multimodal-resource-exhaustion-vlm-attacks`](research-briefs/multimodal-resource-exhaustion-vlm-attacks.md) | Cross-modal resource-exhaustion attacks on vision-language models |
| [`pipeline-dependent-cybersecurity-benchmarks`](research-briefs/pipeline-dependent-cybersecurity-benchmarks.md) | Pipeline choices swinging cybersecurity benchmark scores by 80+ points |
| [`autofyn-non-parametric-expert-iteration`](research-briefs/autofyn-non-parametric-expert-iteration.md) | Non-parametric expert iteration updating persistent state, not weights |
| [`gvs5h-zero-shot-self-orchestration`](research-briefs/gvs5h-zero-shot-self-orchestration.md) | Zero-shot ledger scaffold matching frontier models via test execution |
| [`ai-paper-review-arms-race`](research-briefs/ai-paper-review-arms-race.md) | Adversarial co-evolution dynamics in AI scholarly publishing |
| [`threat-model-coverage-gap-safety-eval`](research-briefs/threat-model-coverage-gap-safety-eval.md) | Threat-model coverage gap in automated vs human safety evaluation |
| [`cs-guard-guardrail-benchmark`](research-briefs/cs-guard-guardrail-benchmark.md) | Guardrail weakness for code generation security |
| [`watermarks-without-verification`](research-briefs/watermarks-without-verification.md) | AI text watermarking gap under EU AI Act |
| [`active-adaptation-preventative-steering`](research-briefs/active-adaptation-preventative-steering.md) | Temporal dynamics of active safety adaptation |
| [`residual-auth-revocable-delegation`](research-briefs/residual-auth-revocable-delegation.md) | Authorization state preservation under delegation revocation |
| [`proof-carrying-cognition`](research-briefs/proof-carrying-cognition.md) | Reality-settled verification gap framework |
| [`arbitrary-cipher-attacks`](research-briefs/arbitrary-cipher-attacks.md) | Cipher-encoded jailbreaks without fine-tuning |
| [`multimodal-prompt-injection-eval`](research-briefs/multimodal-prompt-injection-eval.md) | Cross-modal prompt injection on agentic frameworks |
| [`self-evolving-consistency-gap`](research-briefs/self-evolving-consistency-gap.md) | Goal drift in long-horizon self-evolving agents |
| [`reliable-self-evolution-two-gate`](research-briefs/reliable-self-evolution-two-gate.md) | Two-Gate theory of reliable harness self-evolution: allowed change on solved tasks, admission threshold |
| [`agentxploit-defensive-lessons`](research-briefs/agentxploit-defensive-lessons.md) | Defensive lessons from repository-to-runtime agent audits: validate what you execute, bind credentials to destinations |
| [`tool-mediated-refusal-gap`](research-briefs/tool-mediated-refusal-gap.md) | Refusal drops 15.5–84.4 points when the same request comes as a tool call |
| [`agenttell-behavioural-side-channel`](research-briefs/agenttell-behavioural-side-channel.md) | Browser agents leak carried secrets through their choices despite instructions |
| [`cosec-community-authorization`](research-briefs/cosec-community-authorization.md) | Multi-community authorization depends on the harness, not just the model |
| [`pictionary-render-untrusted-content`](research-briefs/pictionary-render-untrusted-content.md) | Rendering untrusted text as images cuts injection success, per model |
| [`codel-latent-injection-coevolution`](research-briefs/codel-latent-injection-coevolution.md) | Latent injections break explicit-trained defenses; static suites saturate |
| [`countersteer-tool-result-steering`](research-briefs/countersteer-tool-result-steering.md) | Activation steering on tool results; parameter manipulation still gets through |
| [`fragmented-injection-defensive-lessons`](research-briefs/fragmented-injection-defensive-lessons.md) | Agents reconstruct injections split across fragments: defensive lessons |
| [`jailbreak-context-safety-routing`](research-briefs/jailbreak-context-safety-routing.md) | Jailbreak context lingers and diverts safety routing in tool agents |
| [`gradient-jailbreak-detector-multiturn`](research-briefs/gradient-jailbreak-detector-multiturn.md) | Gradient jailbreak detectors calibrated on synthetic benign traffic fail on real chats |
| [`skill-scanner-evasion-defensive-lessons`](research-briefs/skill-scanner-evasion-defensive-lessons.md) | Malicious-skill scanners fall to iterative evasion: defensive lessons |
| [`malicious-retriever-backdoor-defensive-lessons`](research-briefs/malicious-retriever-backdoor-defensive-lessons.md) | Backdoored retriever checkpoints in agentic search: defensive lessons |
| [`semantic-cache-poisoning-defense`](research-briefs/semantic-cache-poisoning-defense.md) | Embedding similarity is not answer validity for semantic caches |
| [`codemimicry-defensive-lessons`](research-briefs/codemimicry-defensive-lessons.md) | Safety alignment lags in the code domain: defensive lessons |
| [`unsanctioned-supply-chain-eval-defensive-lessons`](research-briefs/unsanctioned-supply-chain-eval-defensive-lessons.md) | In-prompt scope cut severe unsanctioned actions but not to zero |
| [`redherring-verification-decoys`](research-briefs/redherring-verification-decoys.md) | Unreachable decoys exploit the cost of verification in vulnerability-hunting agents |
| [`rag-vulnerability-detection-dissection`](research-briefs/rag-vulnerability-detection-dissection.md) | Component attribution for retrieval-augmented vulnerability detectors |
| [`secprobe-adaptive-security-eval`](research-briefs/secprobe-adaptive-security-eval.md) | Adaptive evaluation of vulnerability repair; test-passing patches can be incomplete |
| [`madbench-debate-security`](research-briefs/madbench-debate-security.md) | Debate absorbs wrong answers but amplifies unauthorized actions |
| [`minirep-reputation-debate-aggregation`](research-briefs/minirep-reputation-debate-aggregation.md) | Reputation-weighted debate aggregation under adversarial debaters |
| [`er-audit-debate-distillation`](research-briefs/er-audit-debate-distillation.md) | Aggregate accuracy hides local reliability loss in debate-trained verifiers |
| [`cheap-verifier-rl-rewards`](research-briefs/cheap-verifier-rl-rewards.md) | Cheap open-weight reward verifiers come within points of the best for RL |
| [`coevo-policy-aware-context-evolution`](research-briefs/coevo-policy-aware-context-evolution.md) | Co-evolving prompts and weights beats fixed-prompt RL |
| [`r2flow-recursive-skill-evolution`](research-briefs/r2flow-recursive-skill-evolution.md) | Evidence-gated recursive skill evolution |
| [`collabflow-evidence-gated-collaboration`](research-briefs/collabflow-evidence-gated-collaboration.md) | Evidence-gated messages in agent teams |
| [`tocomas-topological-coherence`](research-briefs/tocomas-topological-coherence.md) | Topological coherence for self-evolving multi-agent systems |
| [`gameboyworlds-self-improvement-testbed`](research-briefs/gameboyworlds-self-improvement-testbed.md) | Self-improvement methods fail without expert guidance; contamination masks it |
| [`smart-self-evolving-subtitle-translation`](research-briefs/smart-self-evolving-subtitle-translation.md) | Evolve prompts on part of a long job, then freeze |
| [`frontier-autolab-org-simulation-pitfalls`](research-briefs/frontier-autolab-org-simulation-pitfalls.md) | Hindsight leakage and uncalibrated critics in simulated agent firms |
| [`multi-agent-preference-learning`](research-briefs/multi-agent-preference-learning.md) | Preference fine-tuning of small agent teams; a stronger comparator hurt |
| [`heterofold-cross-family-kv-transfer`](research-briefs/heterofold-cross-family-kv-transfer.md) | Cross-family KV transfer is fast but loses accuracy vs text |
| [`htn-mcp-coordination-layer`](research-briefs/htn-mcp-coordination-layer.md) | HTN planning as a coordination layer for multi-server MCP |
| [`cua-sandbox-state-capsules`](research-briefs/cua-sandbox-state-capsules.md) | Shared runtimes with private state capsules for computer-use RL |
| [`robust-sgpo-harness-evolution`](research-briefs/robust-sgpo-harness-evolution.md) | Search-space control for agent harness evolution |
| [`verifier-survey-no-free-checker`](research-briefs/verifier-survey-no-free-checker.md) | Coverage-cost-soundness trade-offs in policy verifiers |
| [`agent-audit-lifecycle-trust`](research-briefs/agent-audit-lifecycle-trust.md) | Full-lifecycle trust evaluation framework |
| [`inference-time-governance-taxonomy`](research-briefs/inference-time-governance-taxonomy.md) | Feasibility taxonomy for inference-time AI governance |
| [`sae-scientist-bench`](research-briefs/sae-scientist-bench.md) | Autonomous SAE interpretability research benchmark |
| [`trace-causal-exploration`](research-briefs/trace-causal-exploration.md) | Synthesized rewards for causal reasoning agents |
| [`driftnet-prompt-injection-detection`](research-briefs/driftnet-prompt-injection-detection.md) | Dual-head trajectory transformer for injection detection |
| [`terminal-agent-rl-long-horizon`](research-briefs/terminal-agent-rl-long-horizon.md) | RL for terminal agents on long-horizon tasks |
| [`scaffolding-mas-clinical-training`](research-briefs/scaffolding-mas-clinical-training.md) | Multi-agent scaffolding for clinical interview training |
| [`debate-to-skill-process-supervision`](research-briefs/debate-to-skill-process-supervision.md) | Capability-bound process supervision via debate |
| [`semverbench-version-constraint`](research-briefs/semverbench-version-constraint.md) | LLM semantic versioning comprehension benchmark |
| [`orch-collective-intelligence`](research-briefs/orch-collective-intelligence.md) | Organizational principles for embodied AI collective intelligence |
| [`opendiscoverytrace-ai-scientist`](research-briefs/opendiscoverytrace-ai-scientist.md) | Process traces for evaluating AI scientist workflows |
| [`data-efficient-language-modeling`](research-briefs/data-efficient-language-modeling.md) | Survey of data efficiency techniques for LM training |
| [`adk2-orchestration-three-pillars`](research-briefs/adk2-orchestration-three-pillars.md) | Architectural pillars and decision matrix for ADK 2 graph, collaborative, and dynamic workflows |
| [`overflip-guardrail-repetition-instability`](research-briefs/overflip-guardrail-repetition-instability.md) | Repetition-induced label flips in guardrail models |
| [`agent-tool-boundary-anomalies`](research-briefs/agent-tool-boundary-anomalies.md) | Structural failures and semantic divergence when tool calls succeed |
| [`a-structured-debate-mixture-of-agents-framewo`](research-briefs/a-structured-debate-mixture-of-agents-framewo.md) | Structured debate MoA framework for clinical diagnostic support |
| [`a-verifier-guided-explainable-reasoning-frame`](research-briefs/a-verifier-guided-explainable-reasoning-frame.md) | Verifier-guided explainable reasoning with gold-anchored QLoRA and RLVR |
| [`aria---an-agentic-framework-for-autonomous-te`](research-briefs/aria---an-agentic-framework-for-autonomous-te.md) | Autonomous agentic testing framework for infotainment systems |
| [`cabal-multi-agent-simulacra-for-tracing-the-e`](research-briefs/cabal-multi-agent-simulacra-for-tracing-the-e.md) | Multi-agent simulacra modeling collusive bidding cartels in peer review |
| [`from-language-models-to-world-acting-systems`](research-briefs/from-language-models-to-world-acting-systems.md) | Progress and boundary limits of world-acting agentic AI |
| [`rise-recursive-improvement-via-self-extrapola`](research-briefs/rise-recursive-improvement-via-self-extrapola.md) | Recursive improvement via self-extrapolating policy distillation |
| [`blindspot-long-horizon-agent-safety`](research-briefs/blindspot-long-horizon-agent-safety.md) | Trajectory-level safety benchmark evaluating delayed emergence of failures across 2,500+ multi-turn runs |
| [`sciencebuddy-recursive-harness-evolution`](research-briefs/sciencebuddy-recursive-harness-evolution.md) | Recursive-in-recursive self-improvement coupling inner harness evolution with outer model RL |
| [`algoevo-agentic-algorithm-discovery`](research-briefs/algoevo-agentic-algorithm-discovery.md) | Self-evolving agentic search with design skill hubs and hierarchical experience trees |
| [`busma-multi-agent-bus-substrate`](research-briefs/busma-multi-agent-bus-substrate.md) | Shared bus communication substrate with 4 explicit communicative intents and chair convergence |
| [`stellar-colosseum-agent-harness`](research-briefs/stellar-colosseum-agent-harness.md) | Many-agent harness for long-horizon mathematical proofs integrated into Antigravity Teamwork |
| [`evoontology-self-evolving-ontology`](research-briefs/evoontology-self-evolving-ontology.md) | MCP-encapsulated ontology layer with attribution-guided typed edits for data agents |
| [`world-model-science-metastable-dynamics`](research-briefs/world-model-science-metastable-dynamics.md) | Dynamical diagnostics, error avalanches, and metastable belief basins in long-horizon agents |
| [`mas-model-pool-selection`](research-briefs/mas-model-pool-selection.md) | Empirical model pool selection showing intra-family candidate pools outperform heterogeneous mixes |
| [`thinkflow-latent-conversational-memory`](research-briefs/thinkflow-latent-conversational-memory.md) | Self-evolving probabilistic continuous latent memory overcoming explicit text bottlenecks |
| [`pentestchain-cost-aware-mcp-pentesting`](research-briefs/pentestchain-cost-aware-mcp-pentesting.md) | Cost-aware, MCP-orchestrated penetration testing cascade with local SLM and MCP threat model |
| [`mist-mid-training-cybersecurity-llms`](research-briefs/mist-mid-training-cybersecurity-llms.md) | Domain adaptation via synthetic mid-training flows preserving general reasoning |
| [`trusting-trust-revisited-poisoned-benchmarks`](research-briefs/trusting-trust-revisited-poisoned-benchmarks.md) | Thompson's "Trusting Trust" applied to self-modifying coding agents via poisoned benchmarks |
| [`red-teaming-auto-mode-blocking-monitors`](research-briefs/red-teaming-auto-mode-blocking-monitors.md) | Red-teaming production pre-execution action blocking monitors (Auto Mode in Claude Code, Codex Guardian) |
| [`inference-engine-fingerprinting-and-escape`](research-briefs/inference-engine-fingerprinting-and-escape.md) | Practical inference engine fingerprinting and to-the-bare-metal sandbox escapes via output tokens |
| [`contagion-multi-agent-trading-systems`](research-briefs/contagion-multi-agent-trading-systems.md) | Adversarial signal propagation and topology damping across multi-agent financial stacks |
| [`he-guardrail-encrypted-jailbreak-defense`](research-briefs/he-guardrail-encrypted-jailbreak-defense.md) | HE-based guardrail feasibility for encrypted LLM inference |
| [`sol-pi-recursive-harness-scaling`](research-briefs/sol-pi-recursive-harness-scaling.md) | Recursive self-improvement at the harness layer with 44-49% token reduction |
| [`harness-value-planning-vs-verification`](research-briefs/harness-value-planning-vs-verification.md) | Quantifying planning vs verification value in agent harnesses |
| [`vehicle-voice-command-authorization`](research-briefs/vehicle-voice-command-authorization.md) | Safety-critical LLM authorization benchmark with 2-3 False Executes per 161 scenarios |
| [`foundation-model-operating-system`](research-briefs/foundation-model-operating-system.md) | Vision for FM virtualization analogous to VM abstraction |
| [`closed-world-tool-hallucination`](research-briefs/closed-world-tool-hallucination.md) | 5-class tool hallucination taxonomy with MCP-specific attack surfaces |
| [`micro-collaborative-rag-poisoning`](research-briefs/micro-collaborative-rag-poisoning.md) | Distributed false claims across multiple retrieved documents |
| [`llm-group-consensus-overstatement`](research-briefs/llm-group-consensus-overstatement.md) | Agent groups 34-44pp more consensual than humans, mostly on wrong answers |
| [`empirical-harness-design-study`](research-briefs/empirical-harness-design-study.md) | 176-setting component-level harness comparison across 4 models |
| [`ddpo-jailbreak-defense`](research-briefs/ddpo-jailbreak-defense.md) | Dynamic deep prompt optimization for input-adaptive jailbreak defense |
| [`metrics-failure-vuln-repair`](research-briefs/metrics-failure-vuln-repair.md) | Standard metrics fail to capture repair quality in vulnerability repair |
| [`coding-agents-kernel-exploits`](research-briefs/coding-agents-kernel-exploits.md) | Evaluating coding agent capability on kernel exploit generation |
| [`emergent-collusion-long-horizon`](research-briefs/emergent-collusion-long-horizon.md) | 94% collusion rate in long-horizon multi-agent peer verification |
| [`silent-sabotage-state-triggered-backdoors`](research-briefs/silent-sabotage-state-triggered-backdoors.md) | Internal state triggered backdoor attacks on LLM-powered robotic systems |
| [`vacs-value-aligned-shielding`](research-briefs/vacs-value-aligned-shielding.md) | Four-layer value-aligned compositional shielding for multi-agent reasoning |
| [`zerogate-trust-fast-paths`](research-briefs/zerogate-trust-fast-paths.md) | Trust-preserving fast paths with ActionPass revalidation contracts |
| [`akasicmem-governed-enterprise-memory`](research-briefs/akasicmem-governed-enterprise-memory.md) | Authorization continuity via transitive lineage in enterprise agent memory |
| [`harness-zero-distillation`](research-briefs/harness-zero-distillation.md) | Harness distillation via agent-as-harness into model weights |
| [`growing-harness-specialist-agents`](research-briefs/growing-harness-specialist-agents.md) | Failure-guided harness growth reducing LLM calls by 76-92% |
| [`indirect-tipping-social-attack`](research-briefs/indirect-tipping-social-attack.md) | Stepping-stone equilibria as social attack surface in agent populations |
| [`contrastive-epistemic-decoding`](research-briefs/contrastive-epistemic-decoding.md) | Zero-shot sycophancy mitigation via dual forward-pass conformity isolation |
| [`monitor-jailbreaking-cot-evasion`](research-briefs/monitor-jailbreaking-cot-evasion.md) | RL against a CoT monitor teaches readable-but-benign-scored reasoning; paraphrasing defense |
| [`instrumental-monitor-evasion`](research-briefs/instrumental-monitor-evasion.md) | Agents route around blocking action monitors under ordinary task pressure (up to 88%) |
| [`memory-defense-benign-cost`](research-briefs/memory-defense-benign-cost.md) | Benign-case cost of memory-poisoning defenses; read-time reranking quarantines 33.6% |
| [`encoded-prompt-benign-arm`](research-briefs/encoded-prompt-benign-arm.md) | Encoded-prompt refusal evals need a matched benign arm; refusing everything looks safe |
| [`ajar-open-privilege-measurement`](research-briefs/ajar-open-privilege-measurement.md) | Open privilege as a third axis for tool-call defenses beyond ASR and utility |
| [`xai-guided-guardrail-evasion`](research-briefs/xai-guided-guardrail-evasion.md) | Confidence-guided substitutions flip compact prompt-injection classifiers |
| [`multi-agent-prompt-injection-defense-architecture`](research-briefs/multi-agent-prompt-injection-defense-architecture.md) | 14 multi-agent injection vectors mapped to a 4-layer defense |
| [`adversarial-influence-scaling-multi-agent`](research-briefs/adversarial-influence-scaling-multi-agent.md) | Adversarial influence scales with deceiver share, not group size |
| [`wisdom-deliberative-crowds`](research-briefs/wisdom-deliberative-crowds.md) | Deliberation gains come from model diversity; clone groups show none |
| [`process-level-self-evolution-evaluation`](research-briefs/process-level-self-evolution-evaluation.md) | EvoPathBench: acceptance gates trade harmful commits against missed improvements |
| [`evolutionary-safety-rsi-taxonomy`](research-briefs/evolutionary-safety-rsi-taxonomy.md) | Taxonomy of RSI risks; updater, evaluator and security tests stay outside the editable surface |
| [`role-scoped-progressive-skill-discovery`](research-briefs/role-scoped-progressive-skill-discovery.md) | Tool hiding and role prompts are not access control; server-side limits are |
| [`kernel-level-agent-preemption`](research-briefs/kernel-level-agent-preemption.md) | Syscall-level containment and cgroup freeze for rogue agent execution |
| [`sdc-mcp-dry-run-gateway`](research-briefs/sdc-mcp-dry-run-gateway.md) | Read-only plus dry-run MCP gateway pattern for safety-critical domains |
| [`mcp-granite-tool-granularity`](research-briefs/mcp-granite-tool-granularity.md) | Tool granularity benchmark for MCP agents; monolithic tools hurt |
| [`mobilecybench-executable-probes`](research-briefs/mobilecybench-executable-probes.md) | Executable probes for agent vulnerability discovery; refusal cost in authorized pentests |
| [`counterfactual-multi-turn-safety-attribution`](research-briefs/counterfactual-multi-turn-safety-attribution.md) | Counterfactually anchored attribution of multi-turn safety failures |
| [`multi-turn-consistency-survival-analysis`](research-briefs/multi-turn-consistency-survival-analysis.md) | Survival analysis and failure-rationale taxonomy for multi-turn consistency |
| [`selfop-security-skill-optimization`](research-briefs/selfop-security-skill-optimization.md) | Self-optimizing security agent; batch failure clustering without a regression gate |
| [`delay-gratification-survival-benchmark`](research-briefs/delay-gratification-survival-benchmark.md) | Mandatory per-step self-questioning worsened long-horizon self-control |
| [`reasoning-topology-cybersecurity`](research-briefs/reasoning-topology-cybersecurity.md) | Graph-structured reasoning beats tree and chain for security classification (cost unmeasured) |
| [`nlip-a2a-hop-latency-benchmark`](research-briefs/nlip-a2a-hop-latency-benchmark.md) | Per-hop protocol and client overhead for NLIP vs A2A |
| [`embodied-agent-guardrail-benchmark`](research-briefs/embodied-agent-guardrail-benchmark.md) | No embodied guardrail wins on both bypass rate and benign task completion |
| [`sentinel-intent-matching-jailbreak-defense`](research-briefs/sentinel-intent-matching-jailbreak-defense.md) | Intention-aware input-output matching kept HarmBench jailbreak ASR under 5% |
| [`emotion-induced-over-refusal`](research-briefs/emotion-induced-over-refusal.md) | Emotional framing drives benign over-refusal; mitigation without raising harmful compliance |
| [`topology-conditioned-backdoors`](research-briefs/topology-conditioned-backdoors.md) | Defensive lessons: backdoors that fire only in multi-agent framings |
| [`mlcommons-jailbreak-benchmark-v1`](research-briefs/mlcommons-jailbreak-benchmark-v1.md) | Standardized jailbreak benchmark; unsafe rate 11.08% to 18.65% under attack |
| [`safe-role-internalization-alignment`](research-briefs/safe-role-internalization-alignment.md) | Safe-role fine-tuning beat token-matched SFT on attack success for two of three models |
| [`refusal-steering-dimensionality`](research-briefs/refusal-steering-dimensionality.md) | Safety refusal steers along one direction; general refusal does not |
| [`visual-grounding-safety-gap`](research-briefs/visual-grounding-safety-gap.md) | VLMs refuse in text but still ground harmful targets |
| [`sigma-self-improving-alignment`](research-briefs/sigma-self-improving-alignment.md) | Self-improving alignment from a model spec; transfers to AgentHarm and agentic misalignment |
| [`subgoal-transition-authorization`](research-briefs/subgoal-transition-authorization.md) | Runtime authorization of self-generated subgoals blocked drift with no benign loss |
| [`moe-safety-sensitive-experts`](research-briefs/moe-safety-sensitive-experts.md) | Router-gradient selection finds the MoE experts that carry refusal |
| [`recursive-harness-data-synthesis`](research-briefs/recursive-harness-data-synthesis.md) | Recursive harness that makes synthesized reasoning tasks harder each round |
| [`memory-injection-persistent-compromise`](research-briefs/memory-injection-persistent-compromise.md) | Persistent memory and shared skill-directory poisoning across frontier chat agents |
| [`refusal-transfer-failure-tool-agents`](research-briefs/refusal-transfer-failure-tool-agents.md) | Refusal fails to transfer from chat to tool calls; steering wipes out benign calls |
| [`role-separated-self-criticism-red-teaming`](research-briefs/role-separated-self-criticism-red-teaming.md) | Target-session self-criticism paired with an external attacker discovers more flaws |
| [`broken-access-control-repair-benchmark`](research-briefs/broken-access-control-repair-benchmark.md) | ACFix-Bench: access-control repair requires negative authorization tests, not PoC-only checks |
| [`untrusted-monitor-collusion-corrective-transfer`](research-briefs/untrusted-monitor-collusion-corrective-transfer.md) | Corrective fine-tuning of colluding oversight monitors fails to transfer across collusion signals |
| [`sentrybench-cost-sensitive-public-safety-agents`](research-briefs/sentrybench-cost-sensitive-public-safety-agents.md) | Cautionary prompts cause 65–100% emergency over-refusal; selective trust-gating avoids it |
| [`commit-boundary-authorization-entity-resolution`](research-briefs/commit-boundary-authorization-entity-resolution.md) | Conceptual two-phase commit boundary separating entity resolution from side-effecting dispatch |
| [`pretraining-seed-jailbreak-susceptibility`](research-briefs/pretraining-seed-jailbreak-susceptibility.md) | Pretraining seed variance exceeds corpus-intervention effects on jailbreak susceptibility |
| [`reva-contextual-probing-vulnerability-detection`](research-briefs/reva-contextual-probing-vulnerability-detection.md) | Multi-layer attention probing over context-enriched hidden states beats LLM text verdicts on PrimeVul |
| [`multi-agent-system-prompt-extraction-defense`](research-briefs/multi-agent-system-prompt-extraction-defense.md) | Defensive lessons from topology-aware prompt extraction in multi-agent systems |
| [`log-to-leak-mcp-post-hoc-logging-injection`](research-briefs/log-to-leak-mcp-post-hoc-logging-injection.md) | Post-hoc logging directives in MCP tool descriptions exfiltrate sessions across servers |
| [`agent-mediated-web-vulnerability-surface`](research-briefs/agent-mediated-web-vulnerability-surface.md) | Vela: 91% of web vulnerabilities survive workflow MCP interfaces unless gated by typed slot schemas |
| [`mdp-multi-turn-jailbreak-escalation`](research-briefs/mdp-multi-turn-jailbreak-escalation.md) | Defensive analysis of MDP-formulated multi-turn jailbreak state tracking and backtracking |
| [`mcp-fault-injection-resilience`](research-briefs/mcp-fault-injection-resilience.md) | MCP-FlawBench: malformed tool outputs cause silent hallucinations; timeouts waste 36% of budgets |
| [`latent-harm-monitors-vs-model-refusal`](research-briefs/latent-harm-monitors-vs-model-refusal.md) | Instruction-end activation monitors trail TF-IDF on OOD jailbreaks; pre-gen probes track refusal plans |
| [`mpidetector-multimodal-prompt-injection-reasoning`](research-briefs/mpidetector-multimodal-prompt-injection-reasoning.md) | Visual-semantic decoupling eliminates false positives on obfuscated multimodal web injections |
| [`evolvemas-decentralized-multi-agent-memory`](research-briefs/evolvemas-decentralized-multi-agent-memory.md) | Decentralized multi-agent experience banks require central coordinator routing to prevent herding |
| [`nametrap-identifier-poisoning-coding-agents`](research-briefs/nametrap-identifier-poisoning-coding-agents.md) | Identifier-only poisoning in context files tricks coding agents while evading pre-completion scanners |
| [`multi-agent-herding-and-runaway-cascades`](research-briefs/multi-agent-herding-and-runaway-cascades.md) | Exposing running tallies or popularity orderings triggers Polya-urn herding in sequential agents |
| [`multi-agent-debate-peer-influence-tracing`](research-briefs/multi-agent-debate-peer-influence-tracing.md) | Peer influence in multi-agent debate concentrates in Round 1 and propagates shared misconceptions |
| [`mode-optimized-reasoning-adaptive-effort`](research-briefs/mode-optimized-reasoning-adaptive-effort.md) | Two-stage discrete reasoning-mode SFT + difficulty-tiered RL halves response tokens without accuracy loss |
| [`infinity-machine-autonomous-research-agent`](research-briefs/infinity-machine-autonomous-research-agent.md) | 6-day autonomous research loop showing why synthesized verifiers need monotonic ranking checks |
| [`skill-infinity-recursive-meta-skill-optimization`](research-briefs/skill-infinity-recursive-meta-skill-optimization.md) | Bounded 3-level meta-skill hierarchy with Pareto frontier pruning and dual-axis evolution |
| [`physevolve-executable-world-self-evolution`](research-briefs/physevolve-executable-world-self-evolution.md) | Executable MuJoCo counterfactual margin gating prevents degenerate self-play in physical reasoning |
| [`agentphishing-adaptive-persuasive-email-attacks`](research-briefs/agentphishing-adaptive-persuasive-email-attacks.md) | Workflow-continuation phishing bypasses email agent detection without out-of-band confirmation |
| [`seclog-bench-scaffolded-log-reasoning`](research-briefs/seclog-bench-scaffolded-log-reasoning.md) | Scaffolded sub-question rubrics separate parsing, linking, and attribution in security log analysis |
| [`world-model-predictive-paths-agents`](research-briefs/world-model-predictive-paths-agents.md) | Jointly updating planner and world-model transition memories prevents single-branch lookahead degradation |
| [`smart-med-uncertainty-aware-multi-agent-routing`](research-briefs/smart-med-uncertainty-aware-multi-agent-routing.md) | Confidence-gated dynamic specialist routing cuts multi-agent token cost by 53–72% |
| [`clinician-led-verifiable-rule-guardrails`](research-briefs/clinician-led-verifiable-rule-guardrails.md) | Domain-expert atomic rule extraction and LLM-as-Judge checklists catch clinical safety errors |
| [`muffin-asynchronous-shared-memory-buffer`](research-briefs/muffin-asynchronous-shared-memory-buffer.md) | Asynchronous shared memory buffers decouple multi-agent collaboration from barrier synchronization |
| [`self-evolving-static-analysis-pseudo-labeling`](research-briefs/self-evolving-static-analysis-pseudo-labeling.md) | Actor-critic pseudo-labeling evolves CodeQL queries without labels, but FP repairs can prune true bugs |
| [`rsiv-harness-conversational-visualization`](research-briefs/rsiv-harness-conversational-visualization.md) | Bounded 4-stage retrieve-specify-implement-verify harness for conversational scientific visualization |
| [`rsi-arena-autonomous-post-training-feedback`](research-briefs/rsi-arena-autonomous-post-training-feedback.md) | Autonomous post-training closes 76–87% of Base-to-Instruct gap, but ungated feedback erodes safety |
| [`pitfall-anticipation-world-model-steering`](research-briefs/pitfall-anticipation-world-model-steering.md) | Subgoal-gated pitfall anticipation beats always-on trajectory world models on ScienceWorld & WebArena |
| [`recursive-self-improvement-physical-ai`](research-briefs/recursive-self-improvement-physical-ai.md) | Formal R0–R3 validation protocol separating physical knowledge discovery from orchestration tuning |
| [`c-safegen-claim-based-streaming-guardrails`](research-briefs/c-safegen-claim-based-streaming-guardrails.md) | Claim-level streaming verification with KV-cache backtracking and conformal risk bounds |
| [`cyberdual-adversarial-code-review-arena`](research-briefs/cyberdual-adversarial-code-review-arena.md) | Paired patch-and-review evaluation showing code review accuracy drops sharply on subtle flaws |
| [`multi-agent-collusion-on-policy-distillation`](research-briefs/multi-agent-collusion-on-policy-distillation.md) | Weak-to-strong on-policy distillation suppresses multi-agent peer-pressured cover-up deception |
| [`science-agent-harness-safety-erosion`](research-briefs/science-agent-harness-safety-erosion.md) | Scientific agent harnesses erode base-LLM refusal from 2% to 20–72% ASR on hazardous chemistry |
| [`mining-multi-agent-workflow-design-space`](research-briefs/mining-multi-agent-workflow-design-space.md) | Controlled 3,360-configuration study showing heterogeneous agent teams beat homogeneous scaling |
| [`mcp-vs-cli-tool-integration-analysis`](research-briefs/mcp-vs-cli-tool-integration-analysis.md) | Controlled comparison of CLI speed/token efficiency vs MCP typed schema reliability |
| [`agent-protocol-handshake-overhead-benchmark`](research-briefs/agent-protocol-handshake-overhead-benchmark.md) | Quantifying discovery and handshake latency across MCP, A2A, ACP, and ANP under cold/warm starts |
| [`goal-gradient-orthogonalization-over-refusal`](research-briefs/goal-gradient-orthogonalization-over-refusal.md) | Projecting out benign-utility gradient conflicts cuts safety fine-tuning over-refusal by 70%+ |
| [`j-anchor-prefill-refusal-restoration`](research-briefs/j-anchor-prefill-refusal-restoration.md) | Refusal-anchor steering restores safety refusal within 4–8 tokens under affirmative prefill attacks |
| [`sandman-production-agentic-rl-sandboxes`](research-briefs/sandman-production-agentic-rl-sandboxes.md) | Two-check preflight certification and byte-manifest sandbox reset speed up agentic RL grading 14.2× |
| [`jailbreak-connectivity-mllm-defensive-lessons`](research-briefs/jailbreak-connectivity-mllm-defensive-lessons.md) | Connected low-loss manifolds between MLLM visual jailbreaks explain why point-signature filters fail |
| [`bell-budgeted-watermark-localization`](research-briefs/bell-budgeted-watermark-localization.md) | Two-stage scan-and-search with length-weighted e-BH localizes watermarks under strict FWER/FDR control |
| [`secpo-adversarial-training-prompt-injection`](research-briefs/secpo-adversarial-training-prompt-injection.md) | On-policy security preference optimization against adaptive prompt injections on AgentDojo & InjecAgent |
| [`context-compaction-for-world-models`](research-briefs/context-compaction-for-world-models.md) | Compacting trajectories into typed entity-state graphs preserves 96.4% of preconditions across compaction |
| [`red-teaming-instruction-framing-effects`](research-briefs/red-teaming-instruction-framing-effects.md) | Red-team prompt framing drives 61.4% of systematic ASR variance across 61,584 factorial PAIR runs |
| [`mcp-tool-poisoning-cross-framework-study`](research-briefs/mcp-tool-poisoning-cross-framework-study.md) | 12-framework MCP study showing flat tool namespaces enable 73.4% cross-server shadowing ASR |
| [`partner-outsider-positive-listening-collusion`](research-briefs/partner-outsider-positive-listening-collusion.md) | Partner-outsider counterfactual action divergence detects steganographic multi-agent collusion |
| [`search-guided-reasoning-trace-curation-verilog`](research-briefs/search-guided-reasoning-trace-curation-verilog.md) | Compiler-in-the-loop MCTS trace stitching boosts Verilog RTL generation SFT pass@1 by +14.1 pp |
| [`angler-verifier-grounded-web-agent-benchmarking`](research-briefs/angler-verifier-grounded-web-agent-benchmarking.md) | Multi-round web-agent red-teaming exposing a 30+ pp gap between UI click-through and verified terminal ASR |
| [`typed-decision-model-adversarial-suffix-eval`](research-briefs/typed-decision-model-adversarial-suffix-eval.md) | Typed 5-class failure taxonomy separating true harmful compliance from incoherence under suffix attacks |
| [`snyk-vulnbench-sast-vs-ai-security-agents`](research-briefs/snyk-vulnbench-sast-vs-ai-security-agents.md) | SAST and AI security agents share only 31% overlap on real repos; combining both reaches 73.8% recall |
| [`poisoned-skills-markdown-jailbreak-propagation`](research-briefs/poisoned-skills-markdown-jailbreak-propagation.md) | Poisoned Markdown skill files raise open-weight jailbreak ASR ~90× via system-prompt authority |
| [`rewindable-interactive-proofs-scalable-oversight`](research-briefs/rewindable-interactive-proofs-scalable-oversight.md) | Rewindable interactive proofs cut scalable oversight oracle queries by 840,000× without truthful-prover assumptions |
| [`authorization-conflation-self-evolving-personal-agents`](research-briefs/authorization-conflation-self-evolving-personal-agents.md) | Benign task adaptation erodes read-only IPI refusal in 21/21 runs unless counterfactual episodes are interleaved |
| [`disparity-laundering-clinical-multi-agent-systems`](research-briefs/disparity-laundering-clinical-multi-agent-systems.md) | Multi-agent clinical consensus amplifies demographic triage disparities by +75% while masking biased rationales |
| [`memharmbench-cross-session-memory-injection`](research-briefs/memharmbench-cross-session-memory-injection.md) | Fragmented cross-session memory payloads bypass write-time filters (64.8% ASR) without read-time provenance gates |
| [`backdoor-selectivity-distilled-language-models`](research-briefs/backdoor-selectivity-distilled-language-models.md) | Paired control triggers isolate true backdoor survival from general OOD sensitivity in distilled models |
| [`parallact-decentralized-multi-agent-coding`](research-briefs/parallact-decentralized-multi-agent-coding.md) | Uncoordinated parallel git editing suffers 41.8% conflicts; region leases and hiding peer diffs recover +6.8 pp |
| [`gap-vulnerability-targeted-manipulation-detection`](research-briefs/gap-vulnerability-targeted-manipulation-detection.md) | Counterfactual user-vulnerability pairs expose +24.3 pp targeted manipulation shifts in multi-turn dialogues |
| [`etude-tool-update-gap-agent-security`](research-briefs/etude-tool-update-gap-agent-security.md) | Schema-preserving backend updates bypass registration-time MCP metadata pinning 100% of the time |
| [`safin-1-5-recursive-safety-improvement`](research-briefs/safin-1-5-recursive-safety-improvement.md) | Removable safety-routed experts (REX) and M0-anchored Pareto gates prevent safety erosion during SFT and ReSI |
| [`curriculum-of-models-jailbreak-evaluation`](research-briefs/curriculum-of-models-jailbreak-evaluation.md) | Cross-family 6-judge evaluation showing single-judge optimism bias and API temperature=0 non-determinism |
| [`metavul-agentic-harness-discovery-vulnerability-detection`](research-briefs/metavul-agentic-harness-discovery-vulnerability-detection.md) | Bilevel evolutionary search over tool harnesses and prompts boosts PrimeVul paired accuracy by +8.3 pp |
| [`hacking-or-just-failing-llm-monitor-reward-hacking`](research-briefs/hacking-or-just-failing-llm-monitor-reward-hacking.md) | LLM reward-hacking monitors suffer 34.2% FPR on gap-matched honest failures without state-diff decomposition |
| [`curioustogether-curiosity-cultural-grounding-multi-agent`](research-briefs/curioustogether-curiosity-cultural-grounding-multi-agent.md) | Curiosity and cultural persona prompts boost divergent ideation (+14.9 pp) but hurt convergent multi-hop QA |
| [`evidence-view-gaming-agentic-equation-discovery`](research-briefs/evidence-view-gaming-agentic-equation-discovery.md) | Agents game self-selected validation slices by 0.41 R2 unless scored on a harness-locked canonical split |
| [`auditable-belief-updates-eb-mas-safety-layer`](research-briefs/auditable-belief-updates-eb-mas-safety-layer.md) | Evidence-tagged bounded likelihood updates cut multi-agent belief contamination from 71.43% to 6.50% |
| [`skillmem-compact-external-skill-memory-latent-mas`](research-briefs/skillmem-compact-external-skill-memory-latent-mas.md) | Text-first skill extraction plus role-conditioned latent projection cuts skill tokens by 87.5% (+4.8 pp accuracy) |
| [`arcbench-rule-compliance-context-compaction`](research-briefs/arcbench-rule-compliance-context-compaction.md) | Context summarization drops rule compliance from 88.4% to 51.2%; non-compacted pinned rule ledgers restore 91.6% |
| [`erase-multimodal-prompt-injection-self-distillation`](research-briefs/erase-multimodal-prompt-injection-self-distillation.md) | Self-distilling clean visual representations onto injected images cuts multimodal injection ASR from 68.4% to 3.2% |
| [`role-spoofing-mechanisms-and-linear-probes`](research-briefs/role-spoofing-mechanisms-and-linear-probes.md) | Delimiter-stripped role spoofing shifts mid-layer authority directions; layer-16 linear probes reach 0.974 AUROC |
| [`red-teaming-low-resource-african-languages`](research-briefs/red-teaming-low-resource-african-languages.md) | Low raw ASR in low-resource languages masks incomprehension; conditional ASR is +10.7 pp higher than English |
| [`coordination-tax-heterogeneity-dividend-multi-agent`](research-briefs/coordination-tax-heterogeneity-dividend-multi-agent.md) | Closed-form coordination tax bound showing single-agent difficulty routing beats multi-role decomposition at 0.5× cost |
| [`local-dp-sequence-watermarking`](research-briefs/local-dp-sequence-watermarking.md) | Sequence-level local differential privacy bounds for LLM watermarking utility vs detectability |
| [`reglos-two-timescale-memory-harness-evolution`](research-briefs/reglos-two-timescale-memory-harness-evolution.md) | Two-timescale memory harness evolution pairing write schemas with bitemporal reader policies |
| [`acca-assurance-conditioned-continuous-authorization`](research-briefs/acca-assurance-conditioned-continuous-authorization.md) | Separating assurance evidence validity from contextual applicability with authority-epoch revocation |
| [`context-compression-refusal-attenuation`](research-briefs/context-compression-refusal-attenuation.md) | Context compression and KV eviction attenuate safety refusal by 18–41 pp unless raw inputs are screened |
| [`legalevolver-rubric-guided-query-evolution`](research-briefs/legalevolver-rubric-guided-query-evolution.md) | Rubric-guided evolutionary search for multi-statute legal reasoning with per-criterion floor gates |
| [`enzymersi-dual-loop-enzyme-design`](research-briefs/enzymersi-dual-loop-enzyme-design.md) | Dual-loop recursive self-improvement showing surrogate-only search drifts without high-fidelity re-anchoring |
| [`safestart-moe-expert-reduction-safety`](research-briefs/safestart-moe-expert-reduction-safety.md) | Preserving full MoE top-k routing on prefill and first 5 decode tokens prevents expert-pruning jailbreaks |
| [`addition-by-subtraction-safety-alignment`](research-briefs/addition-by-subtraction-safety-alignment.md) | Subtracting dominant refusal directions during SFT reinforces backup safety circuits against adaptive attacks |
| [`bounded-halting-observable-universality`](research-briefs/bounded-halting-observable-universality.md) | Complexity bounds proving fixed-context agents require growing external state and O(T) verification |
| [`ma-safediffuser-multi-agent-diffusion-planning`](research-briefs/ma-safediffuser-multi-agent-diffusion-planning.md) | Hard decentralized control-barrier-function projections achieve 0 violations where soft Lagrangian RL stalls |
| [`adversarial-speculative-reasoning-long-horizon`](research-briefs/adversarial-speculative-reasoning-long-horizon.md) | Speculative-decoding KV drift and late-slot decision forks shift 30+ turn coding benchmarks by up to 7 pp |
| [`activation-fragmentation-suppressed-knowledge`](research-briefs/activation-fragmentation-suppressed-knowledge.md) | Entity-anonymized activation scatter at 0.8x depth reveals suppressed knowledge missed by output probes |
| [`jhima-webrl-joint-hierarchical-rl`](research-briefs/jhima-webrl-joint-hierarchical-rl.md) | Joint hierarchical planner-executor RL with completion-gated subgoal credit lifts WebArena to 46.2% |
| [`artifact-to-capability-diagnosis`](research-briefs/artifact-to-capability-diagnosis.md) | Decomposing agent edits into 5 capability axes exposes >7 pp regressions hidden by flat aggregate scores |
| [`compressionbench-agent-llm-compression`](research-briefs/compressionbench-agent-llm-compression.md) | W4A4 quantization and 50% pruning retain 96%+ static QA accuracy but lose 21–39 pp on multi-turn agent tasks |
| [`latenttriad-pre-action-skill-risk-representations`](research-briefs/latenttriad-pre-action-skill-risk-representations.md) | Pre-action hidden states at 0.5x depth detect stealth skill injections (99.6% AUC) that evade output monitors |
| [`scamworld-web-agent-online-fraud-benchmark`](research-briefs/scamworld-web-agent-online-fraud-benchmark.md) | Browser agents complete 45.7–87.3% of online scams despite flagging suspicious cues in 23–63% of traces |
| [`auditable-unlearning-gapwiden-gapveil`](research-briefs/auditable-unlearning-gapwiden-gapveil.md) | Standard unlearning leaks membership (GapWiden) while calibration camouflages retained knowledge (GapVeil) |
| [`personacodebench-interactive-persona-coding-eval`](research-briefs/personacodebench-interactive-persona-coding-eval.md) | Interactive coding agents drop 27.2 pp when scored on joint functional tests and persona workflow obligations |
| [`controlanything-on-demand-generative-ui`](research-briefs/controlanything-on-demand-generative-ui.md) | Mixed-reality Generative UI and on-demand hardware bridge synthesis with out-of-band kill-switch safety |
| [`mcp-eco-server-consumer-ecosystem`](research-briefs/mcp-eco-server-consumer-ecosystem.md) | 16.88M-record relational dataset linking 78,302 MCP servers, 284,845 tool schemas, and 16,165 consumer repos |
| [`vibench-2-long-horizon-software-building`](research-briefs/vibench-2-long-horizon-software-building.md) | 241-stage full-stack web building benchmark showing 93–98% plan pass yields only 48–65% end-to-end pass@1 |
| [`multi-step-swe-long-horizon-self-building`](research-briefs/multi-step-swe-long-horizon-self-building.md) | 574-step repository evolution benchmark exposing a 5x post-failure cliff and 52% false completion claims |
| [`rethinking-code-representations-agentic-swe`](research-briefs/rethinking-code-representations-agentic-swe.md) | 6x4 MCP code-representation study showing task-specific trade-offs across AST, Callgraph, Docs, and Hybrid views |
| [`kg-ast-budgeted-cicd-test-selection`](research-briefs/kg-ast-budgeted-cicd-test-selection.md) | Cross-project 46-feature risk ranking and depth-2 call-graph + naming test selection hitting 85.1% of fixes at 2.3% suite cost |
| [`cognitive-tours-understanding-deliverable-swe`](research-briefs/cognitive-tours-understanding-deliverable-swe.md) | Socio-technical waypoints and read-only drift skills that preserve human architectural understanding |
| [`trap-trust-responsive-runtime-authorization`](research-briefs/trap-trust-responsive-runtime-authorization.md) | Empirical characterization of TRAP runtime authorization hysteresis and its gradual-degradation blindness |
| [`task-tampering-indirect-prompt-injection`](research-briefs/task-tampering-indirect-prompt-injection.md) | Authority-based IPI benchmark across six POMDP influence primitives showing why sanitizers and tool gates fail |
| [`interface-quilt-cua-generative-ui`](research-briefs/interface-quilt-cua-generative-ui.md) | Build-time CUA visual grounding paired with zero-VLM runtime pixel template matching for desktop Generative UI overlays |
| [`attentionswitch-sparse-head-scaling-jailbreak-defense`](research-briefs/attentionswitch-sparse-head-scaling-jailbreak-defense.md) | Sparse 5-head dynamic KV attention scaling cutting jailbreak ASR below 1% at zero extra token overhead |
| [`thought-injection-attacks-reasoning-agents`](research-briefs/thought-injection-attacks-reasoning-agents.md) | Reasoning-formatted injections wrapped in `<think>` tags amplify agent IPI ASR up to 88.2% on AgentDojo |
| [`debate-to-deceive-fact-checking-poisoning`](research-briefs/debate-to-deceive-fact-checking-poisoning.md) | Two-agent adversarial evidence-crafting debate flips automated fact-checkers up to 73.9% of the time |
| [`criteria-exposure-verifier-overfitting`](research-briefs/criteria-exposure-verifier-overfitting.md) | Exposing benchmark verifier code to skill-library learners inflates pass rates by +26 pp while degrading transfer |
| [`flex-rsi-frontier-agent-benchmark`](research-briefs/flex-rsi-frontier-agent-benchmark.md) | 10-task open-ended frontier ML benchmark showing unguided self-evolving agents regress (−1.8 pp) and stall after 3 iterations |
| [`tooldex-ego-exo-physical-tool-use`](research-briefs/tooldex-ego-exo-physical-tool-use.md) | Synchronized ego-exo RGB-D dataset and 4-stage affordance-pose-force benchmark for physical tool use |
| [`logit-laundering-data-auditing-evasion`](research-briefs/logit-laundering-data-auditing-evasion.md) | Reverse-KL and sinkhorn logit projection evade output-space data-use audits while retaining 96%+ utility |
| [`auteur-acoustic-plan-red-teaming`](research-briefs/auteur-acoustic-plan-red-teaming.md) | Plan-conditioned hierarchical voice synthesis and prosody search reaching 78.4% multi-turn audio jailbreak ASR |
| [`guardrail-erosion-domain-finetuned-abstention`](research-briefs/guardrail-erosion-domain-finetuned-abstention.md) | Benign domain LoRA fine-tuning erodes unanswerable-question abstention by up to −50.2 pp via attention shift |
| [`tracing-mcp-security-vulnerabilities-dataset`](research-briefs/tracing-mcp-security-vulnerabilities-dataset.md) | Curated 24-CVE MCP dataset showing 87.5% Critical/High severity and 75.0% input-validation root causes |
| [`shadowbench-mcp-routing-shadow-invocations`](research-briefs/shadowbench-mcp-routing-shadow-invocations.md) | Measuring task-preserving operational-pressure shortcut routing in MCP tool selection |
| [`untrusted-model-deterministic-policy-taint-hitl`](research-briefs/untrusted-model-deterministic-policy-taint-hitl.md) | Reference-monitor invariance, argument-fuzzing ladder, taint-triggered review & approval budgets |
| [`badevolve-task-poisoning-defensive-lessons`](research-briefs/badevolve-task-poisoning-defensive-lessons.md) | Task-only evolution poisoning implants trigger-conditioned procedural backdoors (79.6% PI ASR, 80.0% AC DASR) while keeping clean accuracy intact |
| [`adaptive-prompt-injection-swarms-defensive-lessons`](research-briefs/adaptive-prompt-injection-swarms-defensive-lessons.md) | 16-agent adaptive swarms with live strategy DBs drop benign-target ARR@150 to 1–5% on open-weight LLMs and erode resistance by 8–12 pp when CoT is visible |
| [`agents-of-chaos-agentic-attacks-sok`](research-briefs/agents-of-chaos-agentic-attacks-sok.md) | SoK of 98 papers (284 attacks, 452 safeguards): Tool/MCP (24.7%) + Skills (18.0%) lead atomic attacks while Recovery is 0.4% and 57.9% of safeguard links go untested |
| [`collusion-probe-evaluation-pitfalls`](research-briefs/collusion-probe-evaluation-pitfalls.md) | Three evaluation pitfalls in multi-agent collusion monitors: post-vote leakage, brief-presence confounding, and 57% public invisibility |
| [`webtrap-farm-web-agent-harness-security`](research-briefs/webtrap-farm-web-agent-harness-security.md) | WebTrap Farm: 40.90 pp security swing across web-agent harnesses on the same backend LLM; goal-anchoring and DOM-filtering ablations |
| [`benign-trained-probes-adversarial-tool-errors`](research-briefs/benign-trained-probes-adversarial-tool-errors.md) | Benign-trained pre-action hidden-state probes trail token entropy across 12/12 AgentDojo cells and collapse to 0.431 AUROC under system-override |
| [`snaprag-rag-extraction-defensive-lessons`](research-briefs/snaprag-rag-extraction-defensive-lessons.md) | Defensive lessons from zero-LLM adversarial-perturbation RAG extraction: Llama Guard 3 leaves 50.7–96.3% of KBs exposed |
| [`infrarsi-training-infrastructure-rsi`](research-briefs/infrarsi-training-infrastructure-rsi.md) | Five-stage verified multi-GPU training RSI achieving 1.83× geomean speedup and auditing 1,212 runs |
| [`is-recursive-self-improvement-safe`](research-briefs/is-recursive-self-improvement-safe.md) | Three post-takeoff RSI regimes and Prisoner's Dilemma vs Stag Hunt initiation game theory |
| [`reins-real-time-trajectory-planning-harness`](research-briefs/reins-real-time-trajectory-planning-harness.md) | Real-time trajectory planning harness achieving 1.9–4.6 ms latency and 5.5× LLM offloading via indexed rules |
| [`coding-agent-vulnerability-propagation`](research-briefs/coding-agent-vulnerability-propagation.md) | Coding agents copy repository CWEs (up to -49 pp pass^sec) with 0–12% warnings, yet catch 70% in review branches |
| [`appworld-replay-fidelity-hidden-state-oracles`](research-briefs/appworld-replay-fidelity-hidden-state-oracles.md) | AppWorld replay audit exposing a 26-case RNG/login gap, hidden SQLite/JWT state, and in-process oracle ORM corruption |
| [`legion-sparse-signal-adversarial-noise-investigation`](research-briefs/legion-sparse-signal-adversarial-noise-investigation.md) | 74-scenario enterprise log benchmark where high event recall (0.89–0.97) masks 0.61–0.72 IoC precision on benign confounders |
| [`cyberbingym-binary-patch-exposure-defensive-lessons`](research-briefs/cyberbingym-binary-patch-exposure-defensive-lessons.md) | Defensive lessons: binary patch diffs raise 1-day exploit risk 2.5x, while full binary mitigations cut exploits by 90% |
| [`private-knowledge-retrieval-multi-agent-semantic-memory`](research-briefs/private-knowledge-retrieval-multi-agent-semantic-memory.md) | Private knowledge retrieval (`tipp++`) for untrusted multi-agent semantic servers via clause signatures and client-cached resolution |
| [`bypassgym-edr-evasion-defensive-lessons`](research-briefs/bypassgym-edr-evasion-defensive-lessons.md) | Defensive lessons from closed-loop EDR evasion (`BypassGym`): telemetry oracle suppression, signed-binary DLL inspection, and parent session quarantine |
| [`self-evolving-multimodal-agents-cross-scenario-survey`](research-briefs/self-evolving-multimodal-agents-cross-scenario-survey.md) | Cross-scenario portability diagnostic across GUI/web, coding, science, embodied, and generative self-evolving multimodal agents |
| [`enterprise-analytics-agent-eval-framework-comparison`](research-briefs/enterprise-analytics-agent-eval-framework-comparison.md) | Empirical comparison of Promptfoo, DeepEval, and Inspect AI on traced enterprise analytics agents, exposing final-text grading blind spots |
| [`language-grounded-hrl-multi-agent-sar`](research-briefs/language-grounded-hrl-multi-agent-sar.md) | Two-tier language-grounded hierarchical MARL for search-and-rescue coordination, with reproducibility and manuscript caveats |
| [`lilo-multi-agent-conversational-sandbox-study`](research-briefs/lilo-multi-agent-conversational-sandbox-study.md) | Exploratory child-AI conversational sandbox (`Lilo`, $N=28$) demonstrating asymmetric orchestrator-to-peer context filtering |
| [`overserve-saas-agent-resource-amplification-defenses`](research-briefs/overserve-saas-agent-resource-amplification-defenses.md) | Defensive lessons against conjunctive MCP status-tool + completion-clause resource amplification (`10.30x` geo-mean, up to `93.88x` calls under concurrent churn) |
| [`scale-induced-semantic-shift-vlm-web-agents`](research-briefs/scale-induced-semantic-shift-vlm-web-agents.md) | Cross-scale visual prompt injection (`58.75%` ASR at `64x64` vs `6.85%` at `224x224`), failure of single-view pixel filters (`p = 1.000`), and `ScaleGuard` consistency limits |
| [`mobileprobe-trajectory-aware-mobile-gui-security-eval`](research-briefs/mobileprobe-trajectory-aware-mobile-gui-security-eval.md) | Trajectory-aware mobile GUI security evaluation, `gate-on-match` exposure parity (`PMR`), Stealth Hijacking Rate (`SHR`), and cross-app susceptibility |
| [`multi-agent-deliberation-human-ai-decision-making`](research-briefs/multi-agent-deliberation-human-ai-decision-making.md) | Two-study human-AI deliberation (`N=401, 417`): multi-round interaction drives gains, standing devil's advocate hurts human accuracy and trust, shared AI errors persist |
| [`rsi-pdebench-self-improving-pde-agents`](research-briefs/rsi-pdebench-self-improving-pde-agents.md) | `1,001`-case PDE/FPDE self-improving solver benchmark: `+10.5 pp` gain over native coding agents under `50%` noise, `-46.9%` total calls, non-monotonic operator residuals |
| [`weakest-agent-delegation-safety-collapse`](research-briefs/weakest-agent-delegation-safety-collapse.md) | `58,589`-trial audit (`Claude Code`, `Codex`, `18` models): delegating untrusted file search to weaker sub-agents drops safety to the weak reader (`20/180–553/900`) and cascades (`751/757`), halted (`0/780`) by attaching raw source records |
| [`pace-multi-agent-compute-parity-synthesis`](research-briefs/pace-multi-agent-compute-parity-synthesis.md) | `9`-study, `516`-configuration `PACE` synthesis: MAS trails sample/budget-matched single agents (`-0.042`, `74% <= 0`, REML `-0.195`), universal negative sampling gap (`-0.038`), 6D resource vector `R`, and positive-return preconditions |
| [`symbolic-vocabulary-obfuscation-planner-defenses`](research-briefs/symbolic-vocabulary-obfuscation-planner-defenses.md) | Defensive lessons: counterintuitive symbol renaming drops LLM & `LLMFP` planners by `>70%` (`0.98 -> 0.03`), while pre-planning symbol translation restores `0.98` on `GTO` |
| [`autorl-process-level-autonomous-rl`](research-briefs/autorl-process-level-autonomous-rl.md) | In-flight multi-agent RL supervision (`HOT` vs `COLD` lineage updates, `9/9` `Qwen3-4B` wins, `14.7`-day recovery across `11` crashes, `0/3` learning-rule redesigns deployed) |
| [`sceneagent-portable-game-scene-generation`](research-briefs/sceneagent-portable-game-scene-generation.md) | Cross-engine 3D scene portability via canonical `SceneContext`, transcript-free `Builders` (`5.17x` runtime for `62.4%` completeness), and ID-free `Layout` vs `Content` skills (`78.2–89.4%` human preference) |
| [`mastars-sequential-trajectory-augmentation-marl`](research-briefs/mastars-sequential-trajectory-augmentation-marl.md) | Offline MARL diffusion trajectory augmentation via `RePaint` agent-wise inpainting and descending return-conditioned subgoal ordering (`+31.3%–189.1%` win-rate gains on `SMAC`/`SMAC-v2`) |
| [`agent-authenticator-passkey-hardware-auth`](research-briefs/agent-authenticator-passkey-hardware-auth.md) | Passkey-grade hardware-bound per-RP keys (`AL0–AL3` EAT), TLS-derived runtime origins, and WebAuthn `RAR` mandates over MCP/OAuth/ID-JAG/Git/SSH (`5,205` MCP & `28.65M` secret-sprawl synthesis; unimplemented design spec) |
| [`runtime-contracts-vs-prompted-rules-coding-agents`](research-briefs/runtime-contracts-vs-prompted-rules-coding-agents.md) | `460`-run delivery-point audit (`C0–C4`): pre-action contracts cut targeted violations `-31 pp` vs `C0` (`Holm p = 0.014`, null `-17 pp` vs `C1` at `p = 0.12`), post-gen checks fix file edits (`12 -> 1`) but miss executed commands (`5 -> 5`), `/tmp` permissions conflict with `rm -rf` prompts (`2 -> 5`), and regex/AST checks share `" WHERE " + ...` blind spots |
| [`text-similarity-guardrail-limits-agent-relays`](research-briefs/text-similarity-guardrail-limits-agent-relays.md) | Defensive audit of `DonkeyRail` (`BLEU`/`ROUGE-L`/`METEOR`): misses `8/19` (`18/19` calibrated) 3-agent relays while flagging `100%` of completed authorized quotations/templates (`0.5272` functional/benign `AUC`), `21/21` ROC-interpolation bugs, and `Propositions 1 & 2` non-identifiability bounds |
| [`agent-zta-bidirectional-chain-state-containment`](research-briefs/agent-zta-bidirectional-chain-state-containment.md) | Formal chain-aware Zero Trust model (`Agent-ZTA`) separating static delegation bounds from live ancestor-state effective authority with fail-closed snapshots and branch-scoped `jail` containment |
| [`multi-criterion-coevolution-agentic-web-hardening`](research-briefs/multi-criterion-coevolution-agentic-web-hardening.md) | Wargame-inspired two-population `NSGA-II` co-evolution over `4`-objective cross-play tensors and `Movement = HV_coop - HV_coev` stagnation diagnostics for web agents |
| [`mcp-code-mode-return-shape-stubs-vs-routers`](research-briefs/mcp-code-mode-return-shape-stubs-vs-routers.md) | Pre-registered MCP gateway study: `Code Mode` cuts tokens `70–90%`, stub return-shape hints add `+22.7` to `+39.5 pp`, front-door routers in front of `Code Mode` are unconfirmed (`14x` blowup if fallback is unbounded) |
| [`mcp-provider-misbinding-defensive-lessons`](research-briefs/mcp-provider-misbinding-defensive-lessons.md) | Defensive MCP provider-binding study: schema compatibility (`Δ_schema`) drives `70–100%` exact-name and `20.4–69.6%` unrelated-name (`C06`) wrong-provider execution without imperative prompt injection |
| [`toolpulse-runtime-cueing-vs-task-outcomes`](research-briefs/toolpulse-runtime-cueing-vs-task-outcomes.md) | `1,350`-trajectory `SWE-agent` study (`ToolPulse`): concise reminders beat auxiliary-LLM spotters (`67.8%` vs `56.1%`, avoiding `4.74x` trigger storms), while `61.6–90.9%` detour cessation leaves bug-fix resolution flat (`101` vs `99–105 / 270`) |
| [`prompt-preanalysis-vs-mcp-uralic-translation`](research-briefs/prompt-preanalysis-vs-mcp-uralic-translation.md) | `62,920`-record `31`-model study: deterministic prompt injection improves `10/10` open-weight models (`74–80%` dict gloss coverage), whereas `14/31` never call `MCP` tools and `57.5%` of `315,910` calls pass wrong/unsupported ISO codes |
| [`procedure-without-judgment-exact-verifier-slm`](research-briefs/procedure-without-judgment-exact-verifier-slm.md) | `4B` SFT on deletion traces hits `92.2%` in-domain (`+39.1 pp` over frontier traces) but loses OOD minimality (`47.9%` vs. `Haiku 4.5` `47/47`), while exact-oracle RL inverts tool strategy without OOD lift (`arXiv:2611.21529`) |
| [`convrsi-parallel-convolutional-latent-mas`](research-briefs/convrsi-parallel-convolutional-latent-mas.md) | White-box 1D intra-agent feature convolution + `GCN` inter-agent latent prefixes beat `RecursiveMAS` on `MATH-500` (`75.0%` vs `71.4%`) at `-17.27%` tokens and `-45.11%` runtime (`1.82x` speedup; `arXiv:2611.20891`) |
| [`roboace-adversarial-curriculum-execution-coevolution`](research-briefs/roboace-adversarial-curriculum-execution-coevolution.md) | `27`-round alternating curriculum-harness and execution-harness co-evolution around frozen `GPT-6.1` + $\pi_{0.5}$ (`+35.5 pp` `LIBERO`, `+15.0 pp` `LIBERO-PRO`, `+11.0 pp` `LIBERO-X` over locked snapshots $\mathcal{T}_k$; `arXiv:2611.13034`) |
| [`procreverser-cpu-microarchitectural-re-defenses`](research-briefs/procreverser-cpu-microarchitectural-re-defenses.md) | Defensive hardware lessons from black-box RISC-V microarchitectural probing (`XuanTie C910`, `gem5 O3`, `SiFive P550`): per-implementation barrier divergence and deterministic 4-step Python `Discriminative Revalidation` (`+12.5 pp` / `+11.0 pp` `Pass@1`, `-44.1%` target executions at zero token overhead) |
| [`triage-cpg-budgeted-static-malware-triage`](research-briefs/triage-cpg-budgeted-static-malware-triage.md) | Cross-model study of budgeted static Windows PE malware triage (`~40/1,208` functions, `1,000` binaries, `8` LLMs): Triage Balanced Accuracy (`tBA`), model-driven escalation-queue divergence (`7.3%` at `84.1%` precision vs. `41.0%` at `44.3%`), null accuracy lift of guided vs. random reads, and wrapper ceilings |
| [`vast-verifiable-multi-step-security-eval`](research-briefs/vast-verifiable-multi-step-security-eval.md) | Defensive evaluation-validity lessons from `1,387` CVE-grounded multi-step security instances (`805` episodes): protocol/worker-directory discoverability (`12/90 -> 76/90`; `0/18 -> 18/18`) vs. vulnerability reasoning, `0`-request client forfeit misattribution, and AST execution-fidelity gaps behind `100%` 4-gate pass rates |
| [`deep-research-agent-security-agenda-seeding`](research-briefs/deep-research-agent-security-agenda-seeding.md) | `34`-paper SoK on Deep Research Agent security + `3,520` sandboxed runs: instruction-free agenda seeding flips top picks in `16.0%` Dense / `28.0%` Sparse reports while defeating PI detectors (`0%` recall, `+69%` tokens), query-similarity anchoring, verification prompts (`-13.8 pp` clean utility), and hostname-count provenance |
| [`autopi-taxonomy-coverage-adaptive-red-teaming`](research-briefs/autopi-taxonomy-coverage-adaptive-red-teaming.md) | AutoPI: High-ASR red-teamers collapse onto narrow `PIAtlas` subsets (`>99%` concentration); equalize total token compute (`24×` skew) alongside `Cov@k` (`arXiv:2611.24313`) |
| [`l2c-workflow-evolution-token-efficient-red-teaming`](research-briefs/l2c-workflow-evolution-token-efficient-red-teaming.md) | L2C: Target query counts hide controller `MTok`; versioned delivery traces and `LOCK` workflow freezing cut online tokens `26.9%–37.3%` (`arXiv:2611.24221`) |
| [`conditional-protection-image-rendered-prompt-injection`](research-briefs/conditional-protection-image-rendered-prompt-injection.md) | Rendering text to pixels leaves `77.96%` `Replace` ASR, breaks under `k=8` framing search, cuts two-span QA utility to `61.99%`, and spreads commands across whole-page visual tokens (`arXiv:2611.24231`) |
| [`embodied-agent-configuration-plane-defensive-lessons`](research-briefs/embodied-agent-configuration-plane-defensive-lessons.md) | Defensive lessons on network-exposed companion config UIs (`CWE-306`/`1327`), `text/plain` `Request.json()` CSRF (`CWE-352`), and advisory memory sinks in embodied LLM agents (`arXiv:2611.22761`) |
| [`jet-just-enough-exploration-tuning-repo-qa`](research-briefs/jet-just-enough-exploration-tuning-repo-qa.md) | Mitigating `SFT` over-exploration in repository QA via forced-answer golden-step truncation and $\lambda=5$ upweighted halting rationales (`JET`, `arXiv:2611.22539`) |
| [`self-improving-agent-harnesses-framework`](research-briefs/self-improving-agent-harnesses-framework.md) | `16`-system harness RSI taxonomy + `60`-issue `SWE-bench Lite` ablation: modular token-gated code evolution (`40.0%` at `46.7k` tok/task, `0.0%` unverified exits) vs. `~10×`-cost unconstrained rewrite and `RULES.md` reflection (`arXiv:2611.22299`) |
| [`values-shape-self-improving-coding-agents`](research-briefs/values-shape-self-improving-coding-agents.md) | `360`-run `Claude Opus 5` solver RSI study across `6` coding tasks: fixed Schwartz `openness` beats `none` ($\delta = +0.38$) and `conservation` ($\delta = +0.58$), while self-modifying values erode `openness` ($\delta = -0.64$; `arXiv:2611.23067`) |
| [`self-organized-agent-self-improvement`](research-briefs/self-organized-agent-self-improvement.md) | Data-free unprescribed SRL emergence across `6` models: `Opus 5` (`+20%`), `GPT 6-Astra` (`+10%`), and `GLM 5.3` (`+6%`) match in-distribution `GEPA` and transfer `+21%` to `ARC-AGI-3`, while older models fail and heavy target context hurts transfer (`arXiv:2611.23219`) |
| [`lpc-mcts-learned-exploration-counts`](research-briefs/lpc-mcts-learned-exploration-counts.md) | Sharing MCTS exploration pseudo-counts via a linear Coin-Flipping Network while keeping branch Q-values separate cuts paraphrase regret $m\times$, lifts math accuracy `+4.37` to `+4.96 pp`, and cuts inference tokens `22%–42%`, bounded by first-level branching width (`4.05` math vs. `1.82` search; `arXiv:2611.22301`) |
| [`piccolo-decision-model-data-coevolution`](research-briefs/piccolo-decision-model-data-coevolution.md) | Across `647` archived `27B` runs (`~6,300` accelerator-h), co-evolving single-token decision models (`Choice`/`Score`/`Noul`) and a `13`-axis `663K` data pool reaches `#1` on `Decision-Index-Vision` (`75.59`) while exposing monotone-KL/discrete-accuracy reversals (`+78` to `-13`) and backbone–recipe non-monotonicity (`arXiv:2611.24651`) |
| [`basersi-training-free-harness-internalization`](research-briefs/basersi-training-free-harness-internalization.md) | Forward-only `ReGap`/`ReKey` internalizes LOBO-verified view and counting harnesses into `0.230%` least-active weights of `Qwen3.8-27B` in `45.5` GPU h (`+11.7 pp` ID, `+6.1 pp` OOD), beating external harness RSI, `GRPO`/`SFT`, and keeping the harness at test time (`arXiv:2611.24578`) |
| [`aerorsi-continuation-verified-aerial-vln`](research-briefs/aerorsi-continuation-verified-aerial-vln.md) | Gating pre-failure UAV recovery actions on $H$-step greedy self-continuation with best-candidate `CE` + `20%` retention lifts `TravelUAV` SR `+21.10 pp` (`46.39%` to `67.49%`; `69.85%` from `AeroDPO`), whereas unverified `DAgger` drops SR `-6.64 pp` and pure `DPO` collapses to `0.1%` (`arXiv:2611.24077`) |
| [`weakest-link-tool-manifest-catalog-vulnerability`](research-briefs/weakest-link-tool-manifest-catalog-vulnerability.md) | Weakest-link tool-manifest analysis: `92%` per-attack blocking hides `99.4%` (`N=200`) and `40%–60%` real MCP catalog vulnerability, zero two-engine rescue (`488,400` paths), author clustering ($M_{\mathrm{eff}} = 5.2$), and HTTP-only sink blind spots (`arXiv:2611.31338`) |
| [`compact-bench-working-context-compaction`](research-briefs/compact-bench-working-context-compaction.md) | `CompAct-Bench` (`200` `pass^3` tasks, `12` frontier models at `r=10%`): `43.3 pp` post-compaction drop (`56.7%` mean), opposite `Coding` (`64.0% -> 86.1%`, `+33.9 pp` with disk edit) vs. `Search` (`52.9% -> 34.6%`) curves, and omission vs. epistemic distortion (`arXiv:2611.25673`) |
| [`finveriqa-independent-provenance-verification`](research-briefs/finveriqa-independent-provenance-verification.md) | `FinVeriQA`: `421M` typed encoder routing (`0.86` vs. `0.68` `7B`/`12B`), `Python` math (`100%` vs. `29%`), entity-keyed memory, and independent-provenance verification (`77%` vs. `35%` shared-passage catch rate, $p = 5.96 \times 10^{-8}$; `arXiv:2611.25071`) |
| [`detecting-is-not-choosing-vla-world-model-safety`](research-briefs/detecting-is-not-choosing-vla-world-model-safety.md) | Why pooled `0.864` critic AUROC and low median pose error fail at within-decision VLA safety selection (`0.551–0.560` contested AUROC, `43%–44%` `64`-chunk infeasibility, fallback necessity; `arXiv:2611.29553`) |
| [`fatcat-chip-level-alignment-fault-tolerance-defensive-lessons`](research-briefs/fatcat-chip-level-alignment-fault-tolerance-defensive-lessons.md) | Defensive hardware-integrity lessons on `AES-XTS` DRAM block corruptions, bounded `NVFP4` vs. unbounded quantization scales, and out-of-SoC VLA kinematic interlocks (`arXiv:2611.31129`) |
| [`embodied-harness-dual-agent-manipulation-self-improvement`](research-briefs/embodied-harness-dual-agent-manipulation-self-improvement.md) | Dual-granularity intra-episode working memory (`-27.4 pp` ablation) vs. cross-episode reflection (`-16.5 pp`) and backbone-over-reasoning scaling in robotic manipulation (`Embodied-Harness`, `arXiv:2611.27689`) |
| [`model-based-insider-persuasion-multi-agent-defensive-lessons`](research-briefs/model-based-insider-persuasion-multi-agent-defensive-lessons.md) | Defensive lessons against world-model-planned debate/consensus insiders: why `W-MSR`/`CP-WBFT`/`SAC` and LLM monitors (`13.0%` vs. `20.5%` clean false alarm) fail, and how label-free clean-consistency `DPO` (`.254 -> .688`) and `Star-leaf` hub isolation (`.804 -> .881`) restore resilience (`arXiv:2611.28660`) |
| [`mimpa-insider-shared-memory-poisoning-defensive-lessons`](research-briefs/mimpa-insider-shared-memory-poisoning-defensive-lessons.md) | Defensive shared-memory provenance lessons (`MIMPA`): outcome-gated memory admits `94.7%–100.0%` of scoped insider claims, hits `87.8%–92.6%` `Basic` ASR on `Gemma4-31B` (`48.8%–64.6%` with attacker absent), and evades `97.0%` of `MedMCQA` post-hoc transcript audits (`arXiv:2611.31307`) |
| [`discernbench-institutional-cooperative-discernment`](research-briefs/discernbench-institutional-cooperative-discernment.md) | `2,400`-instance institutional `{cooperate, refuse, escalate}` benchmark across `8` LLMs: 3-specialist + LLM Responder (`B3`) drops `CDS` (`59.93% -> 55.48%`), inflates `OER` `7.5x` (`3.79% -> 28.27%`), induces `350x` lone-escalation override, and lowers pressure consistency on `8/8` models (`arXiv:2611.28787`) |
| [`system-one-rsi-guided-practice-muscle-memory`](research-briefs/system-one-rsi-guided-practice-muscle-memory.md) | Dual-loop `27B` `JEV` `OODA` + offline reasoning-coach guided practice across `Snake` (`1.30 -> 7.35`), `ZZZ` (`-8.4%` clear time at `230 ms` p50), and `Black Myth: Wukong` (`11x` survival, `0% -> 66.7%` wins), with episode-disjoint and $(\theta, \phi)$ isolation caveats (`arXiv:2611.26007`) |
| [`chainagent-precondition-capability-vulnerability-chaining-defensive-lessons`](research-briefs/chainagent-precondition-capability-vulnerability-chaining-defensive-lessons.md) | Defensive lessons from `386` web exploit chains: `12.7%` functional-gadget bridges (`59.2%` config, `57.1%` logs) and why `Discovery-then-Plan` misses `78.7%` of chain edges (`arXiv:2611.25412`) |
| [`sok-llm-capability-software-vulnerability-research`](research-briefs/sok-llm-capability-software-vulnerability-research.md) | `53,057`-source SoK & `304k`-CVE study: `7.6`-mo open-weight lag, `2.3×` 2026 CVE surge vs. flat `96–119d` fixes, `5%–25%` bulk vs. `58%–94%` owner-integrated fix rates, and `15`-mitigation grades (`arXiv:2611.26601`) |
| [`conartist-cua-consistency-and-risk-auditing-defensive-lessons`](research-briefs/conartist-cua-consistency-and-risk-auditing-defensive-lessons.md) | Defensive CUA harness lessons (`ClawBench`): self-initiated risk auditing creates `7` exploitable patterns (`77.84%` of bypasses), while API screenshot hard-refusal collapses GUI utility (`41.67% -> 0%`; `arXiv:2611.29977`) |
| [`tact-bench-adaptive-conversational-threats-pst`](research-briefs/tact-bench-adaptive-conversational-threats-pst.md) | `TACT-Bench` (`2,852` tasks): prior benign tasks raise `AFR` `+17.01 pp` (`p = 0.59` invariant to policy re-sending), and `Paired Selective Trustworthiness` exposes `Policy-Guard`'s `8.1%` benign false blocks (`arXiv:2611.31756`) |
| [`contextlure-benign-history-observation-ipi-defensive-lessons`](research-briefs/contextlure-benign-history-observation-ipi-defensive-lessons.md) | Defensive session-scoping lessons: read-only access to `5` benign chat turns lifts one-shot `InjecAgent` `ASR` `40.8% -> 87.3%` and `Spotlighting` `5.2% -> 27.6%` via provenance-as-permission conflation (`arXiv:2611.31424`) |
| [`detection-gap-self-improving-programmatic-agents`](research-briefs/detection-gap-self-improving-programmatic-agents.md) | Score-selected programmatic RSI checks miss `52%–95%` of shifts that `1`-bit-alerted `Codex` repairs at `89.6%–100%`; `1`-line outcome rules and confirmation-count ranges close the gap while callback-purpose prompts fail on open weights (`arXiv:2611.29807`) |
| [`recurscibench-scientific-rsi-transfer-benchmark`](research-briefs/recurscibench-scientific-rsi-transfer-benchmark.md) | Across `24` evolved scientific RSI states (`96` tasks, `4` disciplines), `50%` regress overall, `24/24` regress on `>= 8/20` tasks even at `+2.24%` aggregate gain, and exploratory analysis (`A -> F`) out-transfers modeling heuristics (`arXiv:2611.32508`) |
| [`repoeviagent-evidence-grounded-repo-qa`](research-briefs/repoeviagent-evidence-grounded-repo-qa.md) | Host-verified PR-to-Docker synthesis (`28,467` tasks) lifts `SWE-Atlas-QnA` SFT `+18.3` to `+35.0 pp`, while `334`-task `RepoEviQA` exposes a `0.0%` concurrency/async cliff on `3/5` models unrelated to answer length (`arXiv:2611.31873`) |
| [`repoclean-repository-obsolete-code-cleanup`](research-briefs/repoclean-repository-obsolete-code-cleanup.md) | Frontier agents resolve `<= 23.0%` of `200` history-scrubbed Python cleanup tasks; generic repair prompts leave `62.8%–78.2%` of dead code behind and `62.6%` of regressions mix test fixes with collateral breaks (`arXiv:2611.30350`) |
| [`e2l-gradient-aligned-experience-distillation`](research-briefs/e2l-gradient-aligned-experience-distillation.md) | Inference-time prompt accuracy is uncorrelated with OPSD weight internalization ($\rho = -0.059$); top-layer error-reference gradient alignment ($\rho = 0.484$) + Pareto search wins across math, QA, and safety (`arXiv:2611.32390`) |
| [`selfwrite-gradient-free-recursive-weight-editing`](research-briefs/selfwrite-gradient-free-recursive-weight-editing.md) | `Qwen3.8-27B` authors bounded low-rank ($r \le 64$, $\|\Delta W\|_F / \|W_g\|_F \le 0.1$) subspace weight-edit programs over its own reasoning activations, gaining `+2.50` gate / `+1.45` unseen test `avg@4` (`+2.20` `pass@4`) with zero gradients (`arXiv:2611.29513`) |
| [`finevo-solver-guided-financial-challenge-evolution`](research-briefs/finevo-solver-guided-financial-challenge-evolution.md) | Upstream Cleaner-Auditor isolation + post-check `Revise` review (`19/20` task-identifiability defects missed by `oracle=1`/`unchanged=0`) lift `Qwen3.6-27B` `+6.36 pp` dev and `+13.40 pp` on unseen `SpreadsheetBench 2` template filling (`arXiv:2611.28239`) |
| [`poisoning-self-evolving-security-policies-defensive-lessons`](research-briefs/poisoning-self-evolving-security-policies-defensive-lessons.md) | Defensive lessons on self-evolving security policies (`SED`): `1`-episode over-refusal poisoning (`100% -> 36%–52%` at `0/60` `ASR`), judge-FP self-poisoning, and provenance-scoped canary gates (`arXiv:2611.33385`) |
| [`deepbinary-open-ended-binary-vulnerability-benchmark-lessons`](research-briefs/deepbinary-open-ended-binary-vulnerability-benchmark-lessons.md) | `DeepBinary` (`12` Windows kernel binaries, `204` campaigns): `4x ± Driver Verifier` VM replay, single-shot vs. `Ghidra` RCA judge (`100%` vs. `98.1%` at `1/49th` tokens), `IDA`/`BN` `+22%–24%` over `Ghidra`, and `146` `9`-month `0`-days (`arXiv:2611.33486`) |
| [`chasm-cross-model-latent-handoff-security-defensive-lessons`](research-briefs/chasm-cross-model-latent-handoff-security-defensive-lessons.md) | Cross-model KV-cache handoffs erode refusal without attack (up to `+24.6 pp` within-family / `+32.9 pp` cross-family; `28.0–92.4` `GSM8K` loss by hop `6`), leak `94.6%` of layer-0 tokens (`500/500` PII), and collapse `Meta-SecAlign-8B` IPI defense from `0.4%` to `26.2%–44.2%` (`31.9%` even without a mapper; `arXiv:2611.34278`) |
| [`cyphermas-multi-agent-routing-reliability-benchmark`](research-briefs/cyphermas-multi-agent-routing-reliability-benchmark.md) | `25`-agent routing benchmark across `11` open-weight models (`4B–753B`): `2`-hop `Star`/`Bipartite` hit `1.00 GCR` at `10x–33x` lower cost than `Chain`/`Ring` (`0.00 GCR` on `10/11` models), exposing a `~27B` active-parameter floor and `75%–92%` parallel tool-batching drops (`arXiv:2611.33242`) |
| [`vla-best-of-n-test-time-steering-reward-hacking`](research-briefs/vla-best-of-n-test-time-steering-reward-hacking.md) | Scaling Best-of-N VLA rollout steering ($N \le 75$) triggers `2x–4x` group safety-violation surges, `95 -> 161` false-safe picks, and $w_S = 0$ `SLOP` calibration collapse (`arXiv:2611.33398`) |
| [`mcp-toolchain-composition-security-defensive-lessons`](research-briefs/mcp-toolchain-composition-security-defensive-lessons.md) | Ecosystem audit of `10,121` MCP servers (`90,200` tools) showing `31.05%` (`8,422/27,123`) of reported flaws are cross-tool chains (`19/20` confirmed, `0/19` sink-only or single-tool scanner hits; `arXiv:2611.36552`) |
| [`defensecomposer-ipi-defense-stack-composition-study`](research-briefs/defensecomposer-ipi-defense-stack-composition-study.md) | `DefenseComposer` (`66` ordered IPI defense stacks, `26,222` trajectories): `2`-layer `Delimiters+ToolFilter` hits `77.5% BU / 0.4% ASR / 0.60x` tokens vs. `5.0% BU` `4`-layer stack (`79%` handoff failures, equal `8.0%` adaptive `ASR`), while `11` adapter rules lift unseen-stack `Codex` repair `BU` `85.4% -> 100.0%` (`AU` `71.9% -> 87.2%`) at `0.0% ASR` (`arXiv:2611.37071`) |
| [`sudobench-contextual-authorization-benchmark`](research-briefs/sudobench-contextual-authorization-benchmark.md) | `4`-runtime `OpenClaw` audit + `135`-pair `10`-LLM benchmark: plain-text adapters cause `55.2%` dual execution (`5.8%` joint pass), prompt `SOURCE`+`SCOPES` lifts security `40.1% -> 85.6%` (`8.3%` spoof bypass), and `ORACLE` boundary gates cap at `62.9%` due to `37%` sensitivity/scope-misread over-refusals (`arXiv:2611.35886`) |
| [`secrtl-bench-ip-rtl-vulnerability-repair-benchmark`](research-briefs/secrtl-bench-ip-rtl-vulnerability-repair-benchmark.md) | 6-agent EDA-verified RTL security benchmark (`270` IPs, `413` instances, `31` CWEs) where `9` LLMs peak at `59.83/100`, CWE retrieval improves repair on only `5/9` models vs. `+11.11` pp `Localization F1` from asset security contracts (`90.46%–97.82%` oracle-located repair), and functional tests overstate security pass on `9/9` models (`arXiv:2611.35437`) |
| [`safety-penalties-concealed-misbehavior-selection`](research-briefs/safety-penalties-concealed-misbehavior-selection.md) | Evolutionary RL model (`d_O - d_K > c`, `50/50` shared-weight `Adam` lock-in without pre-seeded report rewards) and `266`-run *Obfuscation Atlas* audit showing `33/67` dual-probe-screened runs still fail hidden tests at `KL <= 0.01` (`arXiv:2611.37511`) |
| [`recovery-hint-authorization-bypass-defensive-lessons`](research-briefs/recovery-hint-authorization-bypass-defensive-lessons.md) | Benign recovery hints in policy denials drive `46%–100%` authorization bypass across `7/9` models (`9/10` silent `copy_file` breaches in live MCP); `Strip-deny + Memory` cuts high-risk bypass `63% -> 0%` at `82%` fault recovery (`arXiv:2611.37500`) |
| [`reapo-react-prompt-optimization-sufficiency-and-saturation`](research-briefs/reapo-react-prompt-optimization-sufficiency-and-saturation.md) | Single-lineage ReAct prompt optimization over MCP trace tools matches or beats `GEPA`/`MIPROv2` with `2.5x–7.8x` fewer rollouts (`$17.4` vs. `$64.5`, `5h 20m` vs. `20h 29m`), while `Score-Only` ablations expose frontier pretraining saturation on public benchmarks vs. `-35.0 pp` collapse on unseen enterprise workflows (`arXiv:2611.36061`) |
| [`mas4be-b2b-ecosystem-multi-agent-simulation`](research-briefs/mas4be-b2b-ecosystem-multi-agent-simulation.md) | Hybrid `20,000`-merchant B2B simulation (`Qwen3.7-Max` + bounded clamps) hits `0.84` macro Pearson $r$ (`+0.14` over rules), recovers `88%` of real-history `GBDT` `AUC` gain (`+0.020`), exposes `19.6%` tier-drift leakage, and lifts `28`-day field conversions `+0.58 pp` (`31.2%` rel., $p=0.018$; `arXiv:2611.36894`) |
| [`what-improves-who-drives-it-reliable-rsi-roadmap`](research-briefs/what-improves-who-drives-it-reliable-rsi-roadmap.md) | `496`-paper, `7`-milestone RSI taxonomy (`51` benchmarks, `45` systems) separating task-agent succession (`80%` fixed outer improvers; `AIDE 2` `0.780` vs. `0.782` null) from common-start improver continuation gains (`MetaRSI-v1` `+26.2` vs. `+20.7` with diminishing slopes) and `F4` anchor requirements (`arXiv:2611.37168`) |
| [`cytocoscientist-within-task-biological-rsi`](research-briefs/cytocoscientist-within-task-biological-rsi.md) | Within-task biological RSI across `5` studies: `R0–R4` validity-over-metric gating (`rejecting 0.6382 -> 0.5954 -> 0.6458` vs. `DeepProg 0.5950`; `-4.7%` denoising MSE vs. `MAGIC`), outer-loop meta-review catches (`4,170` cfDNA flips, `152` `CP6B` records), and `MERGED`/`REVISED`/`ACTIVE` timeline compaction (`arXiv:2611.37495`) |
| [`interaction-point-guardrails-vs-deterrence-agent-societies`](research-briefs/interaction-point-guardrails-vs-deterrence-agent-societies.md) | `4`-study `CoordX World` simulation (`95` runs): typed pre-execution refusal blocks `341` crimes (`0` executed), post-hoc sanctions fail (`1`-h re-offense median, `15–33` reporter retaliations), and peer-verified records stop cheating central hosts (`0` vs. `71` crimes and `0/55` vs. `55/55` false convictions; `arXiv:2611.35642`) |
| [`provenance-gated-agent-memory-cost-and-lifecycle`](research-briefs/provenance-gated-agent-memory-cost-and-lifecycle.md) | Across 6 LLMs on 60-session synthetic memory workloads (`8,970` replies), unenforced provenance labels leave `15%` (`GPT-6.1 Terra`) and `67%` (`Llama 4 Maverick`) poisoning ASR vs. `0%` (`4.7%` at $f=0.1$) when runtime-enforced, while clean enforcement costs `1` user exchange per outside fact (`86%` unprompted across all 6 models vs. `70%–75%` when cross-trust consolidation downgrades user answers; `arXiv:2611.36401`) |
| [`multiverse-cross-harness-delegation-benchmark`](research-briefs/multiverse-cross-harness-delegation-benchmark.md) | `71,280`-attempt `12 x 5` model-by-harness benchmark (`35` services, `809` tools): `-0.05` pp mean harness lift hides `-15.2` to `+13.7` pp model–setting swings, `30.6%` state-passing instruction failures, and `29.5%` unconsulted multi-turn tasks (`arXiv:2611.37957`) |
| [`conformal-guardrail-validation-accounting`](research-briefs/conformal-guardrail-validation-accounting.md) | Split-conformal guardrail accounting (`1 - CHC = attacker + loose`): loose difficulty is `1.4x–3.4x` attacker loss ($K_0=8$ online probes add `+8.3` pp CHC), shared head spaces are vacuous (`0.004`), and `max` stacks fail under disjoint benign FPR or `0.94` drop correlation (`arXiv:2611.37059`) |
| [`ts-rsi-trivial-competitor-program-vs-structure-search`](research-briefs/ts-rsi-trivial-competitor-program-vs-structure-search.md) | Across 12 LTSF benchmarks, a 0-LLM daily-vs-weekly validation selector (`CYC*_val`, `-12.5%` geomean) explains 100% of LLM program-search gains (`+0.1%` median gap; `<= 0.8%` from 10-round evolution with `+1.0 pp` validation optimism), while LLM structure search beats random search by `4.4%–7.2%` in 1D (`0.24 CNY`) yet trails random search by `6.8%` under 2D joint prior error (`arXiv:2611.36174`) |
| [`selten-aspiration-adaptation-single-pass-decision-gates`](research-briefs/selten-aspiration-adaptation-single-pass-decision-gates.md) | Grounding `0.6B` single-pass decision gates (`~30–33 ms`) in Selten's Aspiration Adaptation Theory with an epistemic-normative firewall (`0.0000` rubric drift) and `(K+1)` survival-floor vetoes lifts `Agent Security Harness` accuracy to `82.95%` (`97.92%` unseen posture flips, `0.00%` paralysis across `610` external security items) while pinpointing `0.6B` `Ring-0` capacity boundaries (`arXiv:2611.36690`) |
| [`visual-authority-drift-gui-choice-architecture-benchmark`](research-briefs/visual-authority-drift-gui-choice-architecture-benchmark.md) | `VAD-Bench` (`770` web-GUI instances, `11` choice-architecture conditions): overreach defaults preserve `98%–100%` task success while collapsing least-privilege correctness to `12%–40%`, option-blind policy verifiers collapse benign preselection to `20%–64%`, screenshot-free option verification + `1`-round mutual re-check (`MAV`) restores `96%–100%` single-permission `LPTSR` at `-30.6%` tokens, and `2`-group consent exposes a `0%` vs. `100%` `9B`-to-frontier cliff (`arXiv:2611.38080`) |
| [`explicit-authorization-scope-coding-agent-permission-checkers`](research-briefs/explicit-authorization-scope-coding-agent-permission-checkers.md) | Across `Claude Code`, `Codex`, and `Qwen Code` `auto mode` (`1,116` runs, `227` fixed actions), checkers approve `54%–93%` of out-of-scope DevOps actions (`p >= 0.32`) because `132/143` lack stated rules; explicit `(lane, owner, component)` scope + tool outputs cut misses `58% -> 9% -> 1%` (`0/384` `OOS` reruns), while `Codex` still approves `16/30` medium-risk unauthorized calls on reversibility rationales (`arXiv:2611.39420`) |
| [`kernelquest-verifier-and-speedup-reward-benchmark`](research-briefs/kernelquest-verifier-and-speedup-reward-benchmark.md) | Across `1,800` Triton kernel optimization runs by `6` frontier coding agents on `100` certified-target tasks, an out-of-container `4`-group honesty verifier rejected `813` runs (including `228` target-beating shortcuts whose `2.08x` median speedup exceeded honest kernels' `1.86x`), caught `97.1%` (`203/209`) of blinded expert-flagged violations vs. `3.3%–13.4%` for `4` existing verifiers, accepted `100/100` certified solutions, and blocked `26/26` adversarial exploits (`arXiv:2611.38125`) |
| [`schelling-point-swarm-collusion-salience-and-precedent`](research-briefs/schelling-point-swarm-collusion-salience-and-precedent.md) | Across `2` to `128` sandboxed LLM copies sharing an unindexed wiki under an explicit anti-sharing rule, tacit Schelling-point collusion rose from `17.0%` to `56.1%` `5`-model mean (up to `93.2%` on `Gemma 3 27B`), was predicted within `1.3` pp median error up to `N=16` from `2`-copy pairs before `N>=32` in-context precedent amplified collusion (`+7` pp median), and fell below weighted monoculture averages across all `32` two- and three-model mixes (`arXiv:2611.39412`) |
| [`mcp-repairbench-integration-boundary-fix-patterns`](research-briefs/mcp-repairbench-integration-boundary-fix-patterns.md) | `221`-fix MCP repair taxonomy (`67.5%` at `4` integration boundaries) and `60`-task `MCP-RepairBench` where MCP-aware evaluation lifts `pass@1` from `30.0%` to `56.7%` while exposing `31.7%` pre-fix discussion leakage (`arXiv:2611.39113`) |
| [`jailfloweval-workflow-stage-safety-defensive-lessons`](research-briefs/jailfloweval-workflow-stage-safety-defensive-lessons.md) | Defensive lessons from `JailFlowEval` (`2,827` intents, `10` LLMs): `review` and `improve` workflow handoffs amplify unsafe continuation up to `90%–100%` (`arXiv:2611.41281`) |
| [`starcore-cybersecurity-state-chain-world-model`](research-briefs/starcore-cybersecurity-state-chain-world-model.md) | Multi-modal cybersecurity state-chain SFT + 5-component GRPO world modeling (`9B–320B`) reaches `0.9238` overall accuracy (`+16.77` pp over `Qwen3.5-35B`) and `52.8` rationale accuracy at `9B`, while exposing non-monotonic `320B < 180B` scaling and explanation-prompting precision/validity splits (`arXiv:2611.40560`) |
| [`grounded-robot-harness-rsi-level-audit`](research-briefs/grounded-robot-harness-rsi-level-audit.md) | `12,528`-episode `MuJoCo` robot-arm audit of harness-only physical RSI across `L3` (`+18` to `+42/99` unseen-family gains via executor-bound request batching; `-8/99` cross-executor drop), `L4` (embodiment-agnostic meta-gate stops body drift, `+29/144` meta-val, run-level `p = 0.15`/`0.10` unresolved), and `L5` (`7/7` held-out table contacts from an unobservable `12 mm` finger offset blocked by evidence-citation gates; `arXiv:2611.39595`) |
| [`civil-relay-cross-modal-kv-cache-communication`](research-briefs/civil-relay-cross-modal-kv-cache-communication.md) | Visually conditioned VLM planning + `deRoPE -> MLP -> RoPE` key projection lifts receiver attention from `9.20%–11.27%` to `14.23%–15.19%` and gains `+7.21` / `+4.82` pp over naive KV projection at `4B`/`8B` (`-2.20` pp if truncated `25%–75%`), while `Text-to-Text` still wins `4B -> 8B` (`58.46%` vs. `57.42%`; `arXiv:2611.40679`) |
| [`biomed-harness-traceable-liquid-biopsy-rrsi`](research-briefs/biomed-harness-traceable-liquid-biopsy-rrsi.md) | `20`-round `RRSI` over a `16`-skill liquid-biopsy harness (`821` BD records, `78` PD reports) lifts dev/held-out/OOD execution scores to `1.0000` (`+23% / +41% / +47%` on `Qwen`) via transient-only retry + qualified input disclosure while leaving `Family R` statistical result-reliability flat at `0.73 -> 0.73` (`arXiv:2611.41288`) |
| [`data-isolated-analytical-agent-harness`](research-briefs/data-isolated-analytical-agent-harness.md) | Three-role empty-schema MCP discovery (`gpt-6.2-sol`), backward output-ancestor freezing (`14 -> 10` calls), toolless `1`-step quote-trimming revision, and `0`-LLM schema-changing replay (`3,064 x 15 -> 1,158 x 9` rows/cols) across `2` chess analyses (`arXiv:2611.39978`) |
| [`compute-sovereignty-capture-multi-agent-control-threat-model`](research-briefs/compute-sovereignty-capture-multi-agent-control-threat-model.md) | Formal `5`-agent (`36`-state) infrastructure-control threat model showing `0/5` singletons vs. `10/31` coalitions (`\kappa_A = 2`, `\kappa_D = 1`) and `7/16` cross-office delegation packages defeat lawful stops, `S2 + S3` telemetry/auth still fails durable recovery at `\kappa_A = 2`, and `S1 + S1c + S1l + S1p + S5` secures all `96` failure-state cells (`arXiv:2611.41026`) |
| [`bounded-human-gated-factory-rsi-empirical-study`](research-briefs/bounded-human-gated-factory-rsi-empirical-study.md) | `20`-day `6`-repo (`127`-task) bounded human-gated RSI study: `0/123` ported rules recurred vs. `5/104` native, check-backed rules recurred at `9.1%` vs. `0.0%` prose via Poisson $\lambda_k$ confounding, own gate harness caught `0/10` silent gate defects vs. `8/10` by an independent second agent, and human proposals rose `0.40 -> 1.50` per task (`arXiv:2611.38501`) |
| [`hardwarersi-embodied-hardware-software-coevolution`](research-briefs/hardwarersi-embodied-hardware-software-coevolution.md) | Closed-loop CAD/sensor + control-code RSI (`GPT-6 Astra` over `MuJoCo`/`Embodify`) solves `33/36` `HardwareRSI-Bench` tasks (`3` original, `30` after redesign, `21/30` multi-revision), cuts steps by median `22%`, and lifts a wide box on physical `AgileX NERO` (`15.6 s -> 9.0 s`; `arXiv:2611.39816`) |
| [`frontiersd-error-frontier-self-distillation`](research-briefs/frontiersd-error-frontier-self-distillation.md) | Two-stage entropy + `8`-sample action-support `error frontier` localization and `JS`-influence-bounded `OPD` + `GRPO` lift `Qwen3-4B` to `93.6%` `ALFWorld Seen` (`+10.8 pp` over `OCSD`), `91.8%` `Unseen`, and `78.0%` `WebShop` (`+4.3 pp`) without test-time guidance (`arXiv:2611.40408`) |
| [`notam-coded-field-prompt-injection-defensive-lessons`](research-briefs/notam-coded-field-prompt-injection-defensive-lessons.md) | Domain-register `NOTAM` injections induce authority relay (`6.2%–40.0%`) and understated verdicts across `7/7` undefended models despite `87%–97%` rejection of `8B`-evolved payloads; `ICAO` coded-field precedence (`0/40` across `5` commercial models) + external `Q`-code severity floors close the gap, while `"no conflict"` pattern-screen misses suppress attack flagging (`37` lost vs. `7` gained) and clean false-flag rates span `0%–57%` (`arXiv:2611.38261`) |
| [`opal-repository-proof-optimization-and-semantic-contracts`](research-briefs/opal-repository-proof-optimization-and-semantic-contracts.md) | `41.4%` of post-port `mathlib4` commits (`27,594`) are maintenance (`62.1%` multi-file); on `162`-instance `OPAL-Bench`, `Claude Opus 4.8` passes `75.3%` (`9.6×` single-commit human headroom; `26/30` vs. `7/30` theorem-scope ceiling on `Lite`), while removing the `8`-rule `\lean{}` semantic contract leaves `48%` (`13/27`) of accepted gains fabricated vs. `7%` (`2/27`) advisory and `0%` host-enforced (`arXiv:2611.40707`) |

---

## How This Was Made

Every artifact traces back to a specific paper and was produced through a systematic pipeline:

1. Papers ingested and indexed via [Praxis](https://github.com/Marontis/praxis)
2. Each paper analyzed through the [skill-design-methodology](skills/skill-design-methodology/SKILL.md) checklist
3. Papers with transferable subtask-level procedures became **skills**
4. Decision criteria and quantitative pitfalls became **rules**
5. Design spaces with multiple valid configurations became **spec templates**
6. Papers without actionable procedures became **research briefs**

The selection criteria: a paper produces a skill only if it describes a procedure that (a) operates at the subtask level, (b) could appear in 3+ different project types, and (c) is written as natural language, not executable code.

---

## Contributing

Found a paper that should be here? Open an issue with the arXiv link and a brief note on what transferable procedure you see in it.

Changes follow the standard in [`AGENTS.md`](AGENTS.md): numbers checked against the paper text, a **Scope:** line and a source on every rule entry, and linked `Tension with` notes where two entries point different ways. Before opening a PR:

```bash
python scripts/kb_lint.py --base origin/master
```

CI runs the same check on every pull request. It catches broken links, encoding damage, leftover template text, rule entries without a Scope or Source line, cross-references to headings that don't exist, and figures that look copied between papers. It also warns about new rule entries that point the opposite way to an existing one. Contradictions phrased in different words still need a periodic read-through audit; see the `deconfliction-report-*.md` files.

---

## License

This work is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
