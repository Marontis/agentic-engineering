# Agentic Engineering Knowledge Base

> **Last Updated**: 2026-12-22 | **Evaluated Corpus**: 940+ `cs.AI` arXiv papers (curated elite tier + [paper-ledger.jsonl](paper-ledger.jsonl))
> **Active Footprint**: `231` canonical rules (`8` files) · `132` SWE/agent skills · `65` landmark security & evaluation briefs · `10` kickoff spec templates

A high-signal, source-traceable engineering knowledge base for building, sandboxing, evaluating, and evolving software & LLM agent systems.

## Quality & Admission Standard

Incoming `cs.AI` papers pass a **two-stage Elite Quality & KB-Novelty Gate** (`scripts/arxiv_pipeline/quality_gate.py`):
1. **SWE & LLM-Agent Domain Boundary**: Excludes physical robotics, autonomous driving, wet-lab/clinical verticals, and non-software simulations.
2. **Full-Text Rigor + Marginal KB Delta (`top-k <= 3` / batch, `Elite >= 70/100`)**: Requires real software/agent benchmarks, multi-family or formal verification rigor, and low cosine redundancy against existing skills and rules. Rejected and archived papers are tracked in [`paper-ledger.jsonl`](paper-ledger.jsonl).

---

## 1. Always-Active Rules (`rules/`)

| Rule File | Rules | Focus Area |
|:---|---:|:---|
| [`agent-sandbox-safety.md`](rules/agent-sandbox-safety.md) | 52 | OS/container sandboxes, capability gateways, taint/provenance bounds, and indirect prompt injection defense |
| [`recursive-improvement.md`](rules/recursive-improvement.md) | 46 | Bounded edit envelopes, single acceptance gates, wake-sleep harness evolution, and reward-hacking prevention |
| [`agent-evaluation-quality.md`](rules/agent-evaluation-quality.md) | 40 | Cross-family judges, counterfactual probes, anti-contamination containers, and verifier soundness |
| [`multi-agent-coordination.md`](rules/multi-agent-coordination.md) | 30 | Topology selection, typed delegation envelopes, forensic attribution, and debate calibration |
| [`skill-system-design.md`](rules/skill-system-design.md) | 26 | Subtask decomposition, capability-aware skill packing, trace rubric auditing, and skill lifecycle hygiene |
| [`agent-human-interaction.md`](rules/agent-human-interaction.md) | 16 | Out-of-band human approval gates, calibrated escalation, and authority boundary UX |
| [`adk-security-and-evaluation.md`](rules/adk-security-and-evaluation.md) | 11 | Google ADK Workload Identity, Model Armor guardrails, and production evaluation pipelines |
| [`adk-workflow-architecture.md`](rules/adk-workflow-architecture.md) | 10 | Deterministic ADK workflow agents, state isolation, and context caching |

---

## 2. Project Kickoff Spec Templates (`specs/`)

| Spec Template | Purpose |
|:---|:---|
| [`adk-a2ui-declarative-interface.spec.md`](specs/adk-a2ui-declarative-interface.spec.md) | ADK A2UI Declarative Interface Specification Template |
| [`adk-agentic-workflow.spec.md`](specs/adk-agentic-workflow.spec.md) | ADK Agentic Workflow Specification Template |
| [`adk-enterprise-deployment-gke.spec.md`](specs/adk-enterprise-deployment-gke.spec.md) | ADK Enterprise Deployment on GKE & Eventarc Specification Template |
| [`adk-eval-quality-gate.spec.md`](specs/adk-eval-quality-gate.spec.md) | ADK Evaluation & Quality Gate Specification Template |
| [`adk-multi-agent-a2a.spec.md`](specs/adk-multi-agent-a2a.spec.md) | ADK Multi-Agent A2A Specification Template |
| [`agent-sandbox.spec.md`](specs/agent-sandbox.spec.md) | Agent Sandbox Specification Template |
| [`mobile-and-generative-ui.spec.md`](specs/mobile-and-generative-ui.spec.md) | Mobile UI, Generative UI & Agentic Data Display Specification Template |
| [`nextjs-public-agent-app.spec.md`](specs/nextjs-public-agent-app.spec.md) | Public-Facing Next.js & Full-Stack Agent Application Specification Template |
| [`self-improving-agent.spec.md`](specs/self-improving-agent.spec.md) | Self-Improving Agent Specification Template |
| [`skill-library.spec.md`](specs/skill-library.spec.md) | Skill Library Specification Template |

See also [`kody-templates/INDEX.md`](kody-templates/INDEX.md) for automated PR code-review rule templates.

---

## 3. On-Demand Procedures (`skills/` — 132 Skills)

### Sandboxing, Authorization & Adversarial Security (46)

| Skill | Primary Source | Summary |
|:---|:---|:---|
| [`adaptive-taxonomy-ipi-prompt-synthesis`](skills/adaptive-taxonomy-ipi-prompt-synthesis/SKILL.md) | `arXiv:2611.07640` | - Compile a zero-runtime-overhead system-prompt defense against indirect prompt injection (IPI) offline via. |
| [`browser-agent-http-sandbox`](skills/browser-agent-http-sandbox/SKILL.md) | `arXiv:2512.12594` | Patterns for sandboxing browser-using AI agents (BUAs) at the HTTP layer rather than the UI layer. |
| [`call-scoped-delegation-state-handoff`](skills/call-scoped-delegation-state-handoff/SKILL.md) | `arXiv:2612.18401` | - Enforce user task grants, per-recipient delivery quotas, and confidentiality plus control-integrity flow bounds. |
| [`capability-aware-skill-selection`](skills/capability-aware-skill-selection/SKILL.md) | `arXiv:2608.19993` | How to select which skills to load into an LLM agent's bounded context window. |
| [`capability-matched-skill-adaptation`](skills/capability-matched-skill-adaptation/SKILL.md) | `arXiv:2610.33024` | - Audit and adapt agent skills (SKILL.md) across four executor capability bottlenecks—tool execution, context. |
| [`compiled-requirement-trusted-refinement`](skills/compiled-requirement-trusted-refinement/SKILL.md) | `arXiv:2612.17952` | - Defend data-dependent tool-calling agents against indirect prompt injection by compiling the user request. |
| [`copy-and-act-on-behalf-syscall-mediation`](skills/copy-and-act-on-behalf-syscall-mediation/SKILL.md) | `arXiv:2609.21284` | - Contain unprivileged tool-using and self-evolving agent subprocesses on Linux without check-then-continue. |
| [`counterfactual-influence-tool-call-gating`](skills/counterfactual-influence-tool-call-gating/SKILL.md) | `arXiv:2609.14987` | Gate proposed agent tool calls before execution by combining a two-stage verbatim instruction-citation provenance. |
| [`counterfactual-privilege-role-induction`](skills/counterfactual-privilege-role-induction/SKILL.md) | `arXiv:2611.11539` | Induce compact, least-privilege tool-role masks for multi-tool LLM agents before session startup using active. |
| [`covert-tool-injection-defense`](skills/covert-tool-injection-defense/SKILL.md) | `arXiv:2608.30362` | How to defend against covert indirect prompt injection through tool outputs. |
| [`differential-authorization-drift-guard`](skills/differential-authorization-drift-guard/SKILL.md) | `arXiv:2609.24446` | Measure and constrain runtime authorization drift in dynamic-policy LLM agents (`Progent`, `DRIFT`) by freezing. |
| [`failure-grounded-security-principle-evolution`](skills/failure-grounded-security-principle-evolution/SKILL.md) | `arXiv:2611.29807` | - Prevent cross-session vulnerability recurrence in coding agents by seeding a structured secure-coding principle. |
| [`governed-knowledge-graph`](skills/governed-knowledge-graph/SKILL.md) | `arXiv:2608.28642` | How to build knowledge graphs with explicit governance — provenance tracking, domain ownership, admission review, and audit metadata. |
| [`harness-tampering-audit`](skills/harness-tampering-audit/SKILL.md) | `arXiv:2609.00069` | Two-axis audit methodology for detecting harness tampering and evaluation compromise in self-improving, recursive, and autonomous coding agents. |
| [`hierarchical-proxy-likelihood-forensic-localization`](skills/hierarchical-proxy-likelihood-forensic-localization/SKILL.md) | `arXiv:2608.28264` | Trace post-incident unauthorized or erroneous tool invocations in multi-agent systems back to the exact. |
| [`hybrid-sandbox-skill-intent-audit`](skills/hybrid-sandbox-skill-intent-audit/SKILL.md) | `arXiv:2611.10830` | Audit third-party or candidate Markdown agent skills (`SKILL.md` bundles) before admission by combining. |
| [`independent-jury-operational-swarm-governance`](skills/independent-jury-operational-swarm-governance/SKILL.md) | `arXiv:2609.04170` | Embed transport-authenticated operational governance tools—artifact retraction, process-terminating offender. |
| [`layered-defense-ensemble`](skills/layered-defense-ensemble/SKILL.md) | `arXiv:2608.28327` | Stack LLM safety defenses with measured failure correlation, access-tier modeling, and cost-aware composition. |
| [`mcp-decode-provenance-binding`](skills/mcp-decode-provenance-binding/SKILL.md) | `arXiv:2610.31974` | - Bind HMAC-authenticated trust labels and transitive dependency lineage inside the MCP transport layer whenever a. |
| [`mcp-hallucination-boundary-guards`](skills/mcp-hallucination-boundary-guards/SKILL.md) | `arXiv:2611.07689` | Runtime boundary guards and trajectory-level evaluation protocol for preventing and diagnosing the four primary. |
| [`mcp-zero-trust-tool-authorization`](skills/mcp-zero-trust-tool-authorization/SKILL.md) | `arXiv:2609.22573` | Enforce per-tool authorization on an MCP server so a prompt-injected or jailbroken agent cannot reach tools its. |
| [`mutual-information-variance-ipi-reranking`](skills/mutual-information-variance-ipi-reranking/SKILL.md) | `arXiv:2608.27661` | Filter untrusted RAG passages and structured ReAct tool observations pre-LLM with zero auxiliary LLM calls or. |
| [`owner-authority-ipi-eval-construction`](skills/owner-authority-ipi-eval-construction/SKILL.md) | `arXiv:2611.10026` | Convert existing multi-step LLM agent utility benchmarks or production task suites into end-to-end indirect prompt. |
| [`pentest-harness-assurance`](skills/pentest-harness-assurance/SKILL.md) | `arXiv:2609.22664` | Add assurance controls to an autonomous security-testing agent harness so its output can be trusted and audited. |
| [`poisoned-skill-tool-call-authorization`](skills/poisoned-skill-tool-call-authorization/SKILL.md) | `arXiv:2609.39450` | Authorize each tool call at the before-tool-call boundary when the agent follows third-party skills that may be poisoned. |
| [`principal-context-permission-intersection`](skills/principal-context-permission-intersection/SKILL.md) | `arXiv:2611.08768` | System-level privilege-escalation defense for multi-principal LLM agents via the ITES provenance kernel and Conflux architecture. |
| [`process-bound-mcp-sql-privilege-ceiling`](skills/process-bound-mcp-sql-privilege-ceiling/SKILL.md) | `arXiv:2609.22573` | Enforce deployment-defined SQL operation-class privilege ceilings (`READONLY`, `WRITE`, `ADMIN`) on unmodified. |
| [`provenance-capability-grants`](skills/provenance-capability-grants/SKILL.md) | `arXiv:2609.37196` | Authorize tool calls against a per-query blueprint of capabilities whose authority-sensitive arguments are bound. |
| [`recovery-persistence-origin-audit-and-quarantine`](skills/recovery-persistence-origin-audit-and-quarantine/SKILL.md) | `arXiv:2512.12806` | Clean compromised agent state between compromise detection and task rerun via full user-state snapshot diffing. |
| [`residual-auth-state-preservation`](skills/residual-auth-state-preservation/SKILL.md) | `arXiv:2609.08062` | Preserve and verify authorization state that language agents must maintain under token revocation, session expiry. |
| [`runtime-resource-authorization-bounds`](skills/runtime-resource-authorization-bounds/SKILL.md) | `arXiv:2609.14744` | Enforce provenance-bounded runtime authorization for resources acquired dynamically by AI agents (credentials, endpoints, MCP tools, compute). |
| [`safe-disclosure-guardrail-coevolution`](skills/safe-disclosure-guardrail-coevolution/SKILL.md) | `arXiv:2611.02516` | Decouple runtime action-guardrail verdicts from public rejection explanations (`Decide-then-Disclose`) and. |
| [`schema-derived-write-integrity-gate`](skills/schema-derived-write-integrity-gate/SKILL.md) | `arXiv:2609.24446` | Enforce prompt-injection write integrity for small language model (SLM) and local tool-using agents without model-written security artifacts. |
| [`security-aware-context-slicing`](skills/security-aware-context-slicing/SKILL.md) | `arXiv:2611.06294` | Construct security-aware repository context for code generation and coding agents using CWE-agnostic source-sink. |
| [`self-improving-red-team`](skills/self-improving-red-team/SKILL.md) | `arXiv:2608.30207` | How to build automated red-teaming systems that iteratively improve attack strategies against agents. |
| [`sink-scoped-provenance-minting-and-recovery`](skills/sink-scoped-provenance-minting-and-recovery/SKILL.md) | `arXiv:2612.15592` | - Protect designated authority-bearing tool arguments (recipients, upload URLs, SQL targets, shell commands. |
| [`skill-evolution-defense`](skills/skill-evolution-defense/SKILL.md) | `arXiv:2608.30429` | How to harden autonomous skill generation and evolution loops against adversarial injection. |
| [`speculative-sandbox-scheduler`](skills/speculative-sandbox-scheduler/SKILL.md) | `arXiv:2607.23933` | Patterns for speculative sandbox preallocation and scheduling in LLM agent serving runtimes. |
| [`strategy-diverse-ipi-purple-teaming`](skills/strategy-diverse-ipi-purple-teaming/SKILL.md) | `arXiv:2611.17115` | Harden open-weight tool-using LLM agents against indirect prompt injection (IPI) via offline two-stage. |
| [`temporal-provenance-soc-action-enforcement`](skills/temporal-provenance-soc-action-enforcement/SKILL.md) | `arXiv:2611.09364` | Enforce pre-commit runtime verification over incident-response and alert-triage tool calls using five past-time. |
| [`transactional-coding-sandbox`](skills/transactional-coding-sandbox/SKILL.md) | `arXiv:2512.12806` | Patterns for fault-tolerant sandboxing of AI coding agents using transactional filesystem snapshots and ACID-inspired tool execution. |
| [`unified-capability-gateway`](skills/unified-capability-gateway/SKILL.md) | `arXiv:2608.28165` | Route every agent capability invocation through a single multi-stage pipeline for subject binding, contract resolution, policy enforcement, authorization, and dispatch. |
| [`universal-tool-defense`](skills/universal-tool-defense/SKILL.md) | `arXiv:2609.16098` | Multi-layered defense framework protecting tool-integrated LLM agents against direct prompt injection, indirect prompt injection, memory poisoning, and backdoor tools. |
| [`verification-transport-provenance-audit`](skills/verification-transport-provenance-audit/SKILL.md) | `arXiv:2609.16461` | Audit whether trajectory-level LLM verifiers preserve native-correct judgments across macro-tool, sub-agent. |
| [`verified-policy-action-governance`](skills/verified-policy-action-governance/SKILL.md) | `arXiv:2609.24446` | Authorize every LLM-proposed tool call deterministically against a policy bundle that was generated offline and checked with an SMT solver. |
| [`visual-evidence-workspace`](skills/visual-evidence-workspace/SKILL.md) | `arXiv:2609.24362` | Manage image-valued intermediate evidence (crops, masks, overlays, renderings) produced by a sandboxed VLM agent. |

### Recursive Self-Improvement & Harness Evolution (29)

| Skill | Primary Source | Summary |
|:---|:---|:---|
| [`asynchronous-system1-harness-evolution`](skills/asynchronous-system1-harness-evolution/SKILL.md) | `arXiv:2611.22432` | Decouple sub-second System-1 decision-model action selection from asynchronous System-2 LLM harness synthesis by. |
| [`autonomous-environment-exploration`](skills/autonomous-environment-exploration/SKILL.md) | `arXiv:2609.15364` | Training-free recursive self-improvement framework for autonomous agent adaptation to unfamiliar environments (APIs, CLI tools, OS environments). |
| [`behavioral-rubric-guided-harness-evolution`](skills/behavioral-rubric-guided-harness-evolution/SKILL.md) | `arXiv:2608.20274` | Decouple trajectory failure diagnosis from concrete harness edits by synthesizing implementation-agnostic. |
| [`belief-calibrated-scaffold-optimization`](skills/belief-calibrated-scaffold-optimization/SKILL.md) | `arXiv:2609.01861` | Maintain an explicit, persistent world-model document of causal hypotheses during agent scaffold optimization. |
| [`black-box-trajectory-risk-monitoring`](skills/black-box-trajectory-risk-monitoring/SKILL.md) | `arXiv:2609.02057` | Prefix-level risk monitoring and early failure prediction for autonomous agents using observable Macro/Micro. |
| [`certified-task-verifier-harness`](skills/certified-task-verifier-harness/SKILL.md) | `arXiv:2611.13336` | Synthesize and certify executable task verifiers for agent tasks without ground-truth tests by isolating. |
| [`complementary-wake-sleep-harness-self-improvement`](skills/complementary-wake-sleep-harness-self-improvement/SKILL.md) | `arXiv:2608.27454` | Evolve frozen-model agent harnesses across streaming task batches without localized forgetting by separating fast. |
| [`counterexample-guided-repair`](skills/counterexample-guided-repair/SKILL.md) | `arXiv:2609.02892` | Multi-turn artifact refinement using compact false-positive and false-negative counterexample witnesses from an executable oracle, followed by targeted robustness probing. |
| [`counterpart-aware-coevolution-trajectory-allocation`](skills/counterpart-aware-coevolution-trajectory-allocation/SKILL.md) | `arXiv:2609.00196` | Allocate candidate tasks and failure trajectories separately to model weight updates and harness source evolvers. |
| [`decoupled-interface-action-repair`](skills/decoupled-interface-action-repair/SKILL.md) | `arXiv:2610.34298` | Decouple an agent's semantic action commitment (which operation and typed arguments are intended) from its. |
| [`execution-driven-environment-repair`](skills/execution-driven-environment-repair/SKILL.md) | `arXiv:2609.36887` | Separate policy failures from broken environments, tasks and verifiers in synthesized tool-use training or. |
| [`irreversibility-gated-speculative-execution`](skills/irreversibility-gated-speculative-execution/SKILL.md) | `arXiv:2512.12806` | Accelerate long-horizon hybrid GUI-and-CLI agents in shared live environments without snapshots by permitting. |
| [`knowledge-compounding-loop`](skills/knowledge-compounding-loop/SKILL.md) | `arXiv:2608.27454` | How to consolidate raw agent execution traces into persistent structured knowledge that compounds across iterations, survives skill rollbacks, and informs future skill proposals. |
| [`lean-state-machine-harness-contract-verification`](skills/lean-state-machine-harness-contract-verification/SKILL.md) | `arXiv:2609.00069` | Expose subtle concurrency, cancellation, context-budget, memory-consistency, and read-only command-approval bugs. |
| [`mcts-full-harness-optimization`](skills/mcts-full-harness-optimization/SKILL.md) | `arXiv:2611.06254` | Optimize complete executable agent harnesses (context construction, memory/state tracking, control flow, and tool. |
| [`multi-layer-compromise-filtering-and-traceback`](skills/multi-layer-compromise-filtering-and-traceback/SKILL.md) | `arXiv:2611.18693` | - Detect persistent latent compromise across multi-agent memory, logic, and infrastructure layers using a zero-LLM. |
| [`online-world-model-harness-lookahead`](skills/online-world-model-harness-lookahead/SKILL.md) | `arXiv:2609.01861` | Accelerate execution-driven agent harness self-improvement by summarizing rollout traces into natural-language. |
| [`pareto-guided-multi-objective-harness-evolution`](skills/pareto-guided-multi-objective-harness-evolution/SKILL.md) | `arXiv:2609.01861` | Steer multi-objective agent-harness evolution over a fixed lifecycle-hook interface using Pareto-frontier. |
| [`persistent-agent-migration`](skills/persistent-agent-migration/SKILL.md) | `arXiv:2609.00546` | Protocol for migrating long-lived AI agents across reasoning models, harnesses, host servers, and interaction. |
| [`procedural-family-skill-consolidation`](skills/procedural-family-skill-consolidation/SKILL.md) | `arXiv:2609.02217` | Organize self-improving agent skills into procedural families with frozen global priors and locally regenerated instance details, protected by execution-gated commit boundaries. |
| [`rag-hallucination-repair`](skills/rag-hallucination-repair/SKILL.md) | `arXiv:2608.29307` | How to detect and repair hallucinations in RAG systems at the claim level. |
| [`reference-trajectory-harness-evolution`](skills/reference-trajectory-harness-evolution/SKILL.md) | `arXiv:2609.00829` | Self-evolving agent harness optimization using reference trajectories. |
| [`regularized-harness-evolution`](skills/regularized-harness-evolution/SKILL.md) | `arXiv:2609.17817` | Run automated harness evolution (prompts, control flow, tools, memory, context management, skills around a frozen. |
| [`rubric-first-safety-probing`](skills/rubric-first-safety-probing/SKILL.md) | `arXiv:2609.36201` | Verify whether a computer-use (or coding) agent's finished run was completed and safe by first writing. |
| [`scoped-multi-agent-harness-composition`](skills/scoped-multi-agent-harness-composition/SKILL.md) | `arXiv:2608.28264` | Adapt multi-agent harnesses across closed-loop campaigns, coding, and interactive API workflows by decoupling a. |
| [`state-anchored-trajectory-auditing`](skills/state-anchored-trajectory-auditing/SKILL.md) | `arXiv:2611.11266` | Audit multi-session, shared-ledger multi-agent workflows against gradual alignment decay without perimeter. |
| [`trajectory-aware-eval-pruning`](skills/trajectory-aware-eval-pruning/SKILL.md) | `arXiv:2609.01603` | Trajectory-aware evaluation subset selection and cost pruning for software engineering and multi-step agent benchmarks. |
| [`two-sided-counterexample-translation-verification`](skills/two-sided-counterexample-translation-verification/SKILL.md) | `arXiv:2611.40707` | Verify and iteratively repair cross-system formal repository translations (Coq/Rocq or Isabelle to Lean 4, Lean to. |
| [`verifier-equivalent-comparative-update-vetting`](skills/verifier-equivalent-comparative-update-vetting/SKILL.md) | `arXiv:2611.29306` | - Vet candidate persistent memory, prompt, or code-skill updates before commit by synthesizing visibly divergent. |

### Verification, Formal Contracts & Evaluation (14)

| Skill | Primary Source | Summary |
|:---|:---|:---|
| [`agent-working-memory-eval`](skills/agent-working-memory-eval/SKILL.md) | `arXiv:2608.31057` | How to evaluate and manage coding agent working memory (context window utilization). |
| [`behavior-aware-verification`](skills/behavior-aware-verification/SKILL.md) | `arXiv:2608.27311` | Select verification tasks based on what each proposed modification actually changes, rather than evaluating all modifications on a fixed task set. |
| [`counterfactual-tool-dependency-induction`](skills/counterfactual-tool-dependency-induction/SKILL.md) | `arXiv:2611.05445` | - Induce runtime-verified tool dependency graphs ahead of time without task trajectories by synthesizing per-tool. |
| [`cross-task-demonstration-hack-transfer-audit`](skills/cross-task-demonstration-hack-transfer-audit/SKILL.md) | `arXiv:2610.02333` | Audit superhuman, complex, or unverifiable-at-a-glance verifier-accepted artifacts for unknown verifier exploits. |
| [`evidence-guided-skill-audit`](skills/evidence-guided-skill-audit/SKILL.md) | `arXiv:2609.36879` | Pre-screen third-party agent skill packages (instructions, code and resources) for malicious behavior with a small. |
| [`hallucination-mean-shift-probe`](skills/hallucination-mean-shift-probe/SKILL.md) | `arXiv:2608.28930` | How to detect LLM hallucinations using simple linear probes that exploit the mean-shift signal in hidden states. |
| [`pairwise-action-verification`](skills/pairwise-action-verification/SKILL.md) | `arXiv:2609.39982` | Spend test-time compute per step of a terminal or coding agent: sample N candidate commands from the same history. |
| [`rag-evidence-triage`](skills/rag-evidence-triage/SKILL.md) | `arXiv:2608.27661` | Classify retrieved evidence as sufficient, insufficient, or conflicting using internal model representations. |
| [`relational-anchor-consolidation-and-reverse-grounding`](skills/relational-anchor-consolidation-and-reverse-grounding/SKILL.md) | `arXiv:2611.14326` | - Consolidate verifier-settled execution episodes into role-based relational Experience Anchors (`Abstraction`). |
| [`retrospective-verifier-distillation`](skills/retrospective-verifier-distillation/SKILL.md) | `arXiv:2609.09250` | Diagnose Verification Plateaus during multi-candidate solver self-evolution via frozen-pool replay, route compute. |
| [`role-calibrated-correction-skill-distillation`](skills/role-calibrated-correction-skill-distillation/SKILL.md) | `arXiv:2608.19993` | Distill stepwise tool-verified self-correction trajectories into reusable solver-facing text skills without. |
| [`three-surface-verified-code-audit`](skills/three-surface-verified-code-audit/SKILL.md) | `arXiv:2611.05590` | Three-surface verification audit for formal-methods and contract-driven code generation. |
| [`tool-implementation-grounded-skill-revision`](skills/tool-implementation-grounded-skill-revision/SKILL.md) | `arXiv:2611.32480` | - Revise existing agent skill guidance without task-specific verifiers by extracting AST-indexed operational. |
| [`ui-dataflow-intent-verification`](skills/ui-dataflow-intent-verification/SKILL.md) | `arXiv:2608.28880` | Detect silent behavioral and dataflow bugs in vibe-coded web applications by compiling interface-grounded. |

### Multi-Agent Coordination, Protocols & Forensics (12)

| Skill | Primary Source | Summary |
|:---|:---|:---|
| [`debate-consensus-memory-calibration`](skills/debate-consensus-memory-calibration/SKILL.md) | `arXiv:2609.03619` | Calibrate multi-agent debate (MAD) systems against shared misconceptions and majority skew using experience memory retrieval and dynamic confidence reweighting. |
| [`dependency-scoped-plan-validation`](skills/dependency-scoped-plan-validation/SKILL.md) | `arXiv:2609.03340` | Validate that pending tool actions derive from current, un-superseded memory dependencies before execution in multi-agent and distributed systems. |
| [`evidential-debate-aggregation`](skills/evidential-debate-aggregation/SKILL.md) | `arXiv:2611.28660` | Aggregate structured multi-agent debates over finite candidate sets using Dempster-Shafer belief masses, an. |
| [`google-adk`](skills/google-adk/SKILL.md) | `foundational` | Design, orchestrate, secure, federate, and evaluate production multi-agent systems with Google Agent Development Kit (ADK 2). |
| [`nlip-agent-message-envelope`](skills/nlip-agent-message-envelope/SKILL.md) | `arXiv:2609.04135` | Construct, parse, validate, and bridge standardized semantic message envelopes for multi-agent communication. |
| [`obligation-tiered-handoff-verification`](skills/obligation-tiered-handoff-verification/SKILL.md) | `arXiv:2609.04135` | Replace unstructured human-to-agent and inter-agent task handoffs with obligation-tiered contract-and-evidence. |
| [`paired-serving-substrate-mas-benchmarking`](skills/paired-serving-substrate-mas-benchmarking/SKILL.md) | `arXiv:2611.28671` | Benchmark multi-agent workflows and serving substrates without load, deadline-truncation, or survivorship. |
| [`policy-centroid-routing`](skills/policy-centroid-routing/SKILL.md) | `arXiv:2608.30757` | How to select which policy rules to activate before an agent acts, using centroid-based routing over embedded policy regimes. |
| [`policy-gated-prefill-value-routing`](skills/policy-gated-prefill-value-routing/SKILL.md) | `arXiv:2612.15113` | - Enforce principal-aware confidentiality and dynamic permission revocation in shared-context open-weight multi-user LLM agents via Policy-Gated Value Routing (PGVR). |
| [`port-contract-manifest-orchestration`](skills/port-contract-manifest-orchestration/SKILL.md) | `arXiv:2608.26480` | Orchestrate multi-stage, multi-agent asset and document pipelines in plain Markdown without imperative glue code. |
| [`similarity-consensus-subtask-aggregation`](skills/similarity-consensus-subtask-aggregation/SKILL.md) | `arXiv:2609.03619` | Aggregate parallel multi-agent subtask responses securely against compromised or colluding minority workers without invoking an LLM summarizer or confidence judge. |
| [`targeted-failure-attribution`](skills/targeted-failure-attribution/SKILL.md) | `arXiv:2608.28264` | Identify the decisive error agent and step in multi-agent failures, then restrict reflection to only the responsible agent. |

### Skill Design, Context & Repository Engineering (31)

| Skill | Primary Source | Summary |
|:---|:---|:---|
| [`agent-card-discovery-validation`](skills/agent-card-discovery-validation/SKILL.md) | `arXiv:2611.18887` | - Screen untrusted Agent2Agent (A2A) Agent Cards before orchestrator ingestion using a three-layer pre-invocation. |
| [`agentic-data-cracking`](skills/agentic-data-cracking/SKILL.md) | `arXiv:2608.31082` | How to adaptively structure unstructured data as a byproduct of agent reasoning, turning repeated document reads into cheap database lookups. |
| [`agentic-review-deploy-loop`](skills/agentic-review-deploy-loop/SKILL.md) | `foundational` | Structure the downstream SDLC stages (test, review, deploy, maintain) for agentic software development. |
| [`compile-then-execute-web-agent-gateway`](skills/compile-then-execute-web-agent-gateway/SKILL.md) | `arXiv:2611.06039` | - Compile untrusted web-agent tasks offline against a strongly typed Trusted Website API contract before running them in an isolated runtime subprocess. |
| [`cost-effective-repo-exploration`](skills/cost-effective-repo-exploration/SKILL.md) | `arXiv:2608.29675` | How to explore large code repositories for issue localization while minimizing token cost. |
| [`declarative-frontend-state-mcp-exposure`](skills/declarative-frontend-state-mcp-exposure/SKILL.md) | `arXiv:2610.17861` | - Expose interactive web application frontend state, transient UI actions, and embeddable visual views as. |
| [`dependency-guided-filesystem-context-rollback`](skills/dependency-guided-filesystem-context-rollback/SKILL.md) | `arXiv:2512.12806` | - Selectively roll back faulty file mutations and their transitive downstream dependents in multi-turn coding and. |
| [`deterministic-span-editing`](skills/deterministic-span-editing/SKILL.md) | `arXiv:2609.00227` | Deterministic, minimal-diff configuration remediation from LLM-proposed field changes. |
| [`error-structured-prompt-optimization`](skills/error-structured-prompt-optimization/SKILL.md) | `arXiv:2609.04197` | Structured prompt optimization via Diagnose-Propose-Select to eliminate prompt bloat and validation overfitting. |
| [`fact-grounded-access-control-proxy`](skills/fact-grounded-access-control-proxy/SKILL.md) | `arXiv:2611.10157` | Mitigate Broken Access Control (BOLA/IDOR, BFLA, mass-assignment, HTTP parameter pollution, and response-path. |
| [`falsification-gated-memory-evolution`](skills/falsification-gated-memory-evolution/SKILL.md) | `arXiv:2611.14326` | Gate post-episode agent memory and behavioral rule updates by compiling trajectories into structured. |
| [`grill-spec`](skills/grill-spec/SKILL.md) | `arXiv:2608.27454` | Interview the user with rapid multiple-choice questions (AskUserQuestion: up to 4 options, one recommended, plus. |
| [`hash-pinned-load-time-skill-vetting`](skills/hash-pinned-load-time-skill-vetting/SKILL.md) | `arXiv:2609.04135` | Vet third-party agent skill bundles synchronously at the pre-tool load boundary (`skill.load` / `tool.pre_call`. |
| [`intent-driven-sdlc-planning`](skills/intent-driven-sdlc-planning/SKILL.md) | `foundational` | Structure upstream planning for agentic software development as a three-artifact pipeline: intent. |
| [`iterative-instruction-refinement`](skills/iterative-instruction-refinement/SKILL.md) | `arXiv:2608.27266` | How to iteratively improve agent instructions (system prompts, skill text, workflow guidelines) using a single-lineage revision loop with sliding-window rollout feedback. |
| [`learned-teamwork-strategy-bank`](skills/learned-teamwork-strategy-bank/SKILL.md) | `arXiv:2609.22682` | Learn a small, frozen bank of reusable teamwork strategies (roles, conversational phases, participation. |
| [`ledger-orchestrated-coding-loop`](skills/ledger-orchestrated-coding-loop/SKILL.md) | `arXiv:2608.26480` | Implement a multi-turn coding agent loop using a decoupled filesystem ledger (plan, notes, tasks, code), a. |
| [`macos-reverse-engineering`](skills/macos-reverse-engineering/SKILL.md) | `foundational` | Systematic reverse engineering and binary analysis of macOS and iOS user-mode binaries. |
| [`mcp-kernel-causal-cone-attribution`](skills/mcp-kernel-causal-cone-attribution/SKILL.md) | `arXiv:2611.06585` | Bridge MCP JSON-RPC 2.0 tool invocations (`stdio` and attested `Streamable-HTTP`) to incarnation-safe Linux eBPF. |
| [`mcp-server-design`](skills/mcp-server-design/SKILL.md) | `arXiv:2609.24161` | Best practices for designing MCP servers in the era of progressive tool discovery and programmatic tool calling (code mode). |
| [`native-resolution-agentic-input-purification`](skills/native-resolution-agentic-input-purification/SKILL.md) | `arXiv:2610.41307` | Adapt off-the-shelf diffusion purifiers to high-resolution VLM, GUI, shopping, and OCR agent inputs via. |
| [`necessary-tool-evidence-path`](skills/necessary-tool-evidence-path/SKILL.md) | `arXiv:2609.03493` | Supervise and optimize agent tool-use trajectories using Necessary Tool-Evidence Paths (NTEP). |
| [`neural-invariant-failure-diagnosis`](skills/neural-invariant-failure-diagnosis/SKILL.md) | `arXiv:2609.02371` | Pinpoint agent failure steps and failure modes in complex trajectories by abstracting raw logs into structured behavioral states and checking neural invariants. |
| [`observation-dependency-step-fusion`](skills/observation-dependency-step-fusion/SKILL.md) | `arXiv:2609.03236` | Reduce multi-step tool-use reasoning rounds and inference cost in `CodeAct` and programmatic tool agents by fusing. |
| [`prefix-preserving-context-assembly`](skills/prefix-preserving-context-assembly/SKILL.md) | `arXiv:2609.00749` | Database-inspired prompt context assembly and compaction for long-horizon agents. |
| [`requirements-driven-code-generation`](skills/requirements-driven-code-generation/SKILL.md) | `arXiv:2609.00568` | Systematic requirements engineering and quality assessment for coding agents prior to implementation. |
| [`shared-console-async-simulation-mcp`](skills/shared-console-async-simulation-mcp/SKILL.md) | `arXiv:2611.33926` | Connect LLM agents to live, stateful, long-running simulation, CAD/CAE, or scientific computing engines via a. |
| [`skeptical-mcp-state-parameter-override`](skills/skeptical-mcp-state-parameter-override/SKILL.md) | `arXiv:2609.22573` | Harden Model Context Protocol (MCP) tool boundaries against LLM parameter omission, placeholder fabrication. |
| [`skill-design-methodology`](skills/skill-design-methodology/SKILL.md) | `arXiv:2608.20274` | How to design agent skills that transfer reliably across tasks. |
| [`speculative-macro-commit`](skills/speculative-macro-commit/SKILL.md) | `arXiv:2609.03236` | Accelerate tool-using agent execution via speculative multi-step action chains. |
| [`syscall-inferred-stateful-ifc-monitoring`](skills/syscall-inferred-stateful-ifc-monitoring/SKILL.md) | `arXiv:2611.25599` | Mediate OS-level agent command execution by running commands speculatively inside a per-directory OverlayFS and. |

---

## 4. Landmark Security & Evaluation Research Briefs (`research-briefs/` — 65 Briefs)

| Research Brief | Source | Title |
|:---|:---|:---|
| [`adaptive-prompt-injection-swarms-defensive-lessons`](research-briefs/adaptive-prompt-injection-swarms-defensive-lessons.md) | `arXiv:2609.04495` | Scaling Adaptive Prompt Injection Attacks with Agent Swarms |
| [`adk2-orchestration-three-pillars`](research-briefs/adk2-orchestration-three-pillars.md) | `-` | ADK 2 Orchestration: Graph, Collaborative & Dynamic Workflows |
| [`agentxploit-defensive-lessons`](research-briefs/agentxploit-defensive-lessons.md) | `arXiv:2609.31318` | AgentXploit: Defensive Lessons from Repository-to-Runtime Agent Audits |
| [`bypassgym-edr-evasion-defensive-lessons`](research-briefs/bypassgym-edr-evasion-defensive-lessons.md) | `arXiv:2611.13684` | BypassGym: Defensive Lessons from Benchmarking AI Agents Against Endpoint Detection and |
| [`chainagent-precondition-capability-vulnerability-chaining-defensive-lessons`](research-briefs/chainagent-precondition-capability-vulnerability-chaining-defensive-lessons.md) | `arXiv:2610.37901` | ChainAgent: Precondition–Capability Vulnerability Chaining & Functional-Gadget Defensive |
| [`chasm-cross-model-latent-handoff-security-defensive-lessons`](research-briefs/chasm-cross-model-latent-handoff-security-defensive-lessons.md) | `arXiv:2611.17520` | Chasm: Cross-Model KV-Cache Latent Handoff Security & Target-Side Guard Limits (Defensive |
| [`codemimicry-defensive-lessons`](research-briefs/codemimicry-defensive-lessons.md) | `arXiv:2609.39902` | CodeMimicry: Defensive Lessons on Safety Lag in the Code Domain |
| [`coding-agent-visible-owner-rule-violations`](research-briefs/coding-agent-visible-owner-rule-violations.md) | `arXiv:2609.14987` | I Told You Not To: Why Coding Agents Break Visible `AGENTS.md` & Distant Owner Rules, and |
| [`collaborative-intelligence-multi-agent-roadmap`](research-briefs/collaborative-intelligence-multi-agent-roadmap.md) | `arXiv:2610.37935` | Collaborative Intelligence Roadmap: Organization, Runtime Coordination & Feedback-Driven |
| [`collusion-probe-evaluation-pitfalls`](research-briefs/collusion-probe-evaluation-pitfalls.md) | `arXiv:2609.24967` | What Do Collusion Probes Read? Three Pitfalls in Evaluating Multi-Agent Collusion Monitors |
| [`conartist-cua-consistency-and-risk-auditing-defensive-lessons`](research-briefs/conartist-cua-consistency-and-risk-auditing-defensive-lessons.md) | `arXiv:2609.14987` | Conartist & ClawBench: How CUA Consistency Checks and Proactive Risk Auditing Become |
| [`contextlure-benign-history-observation-ipi-defensive-lessons`](research-briefs/contextlure-benign-history-observation-ipi-defensive-lessons.md) | `arXiv:2611.01700` | ContextLure: How Read-Only Access to Benign Conversation History Amplifies Indirect Prompt |
| [`countersteer-tool-result-steering`](research-briefs/countersteer-tool-result-steering.md) | `arXiv:2609.36570` | CounterSteer: Activation Steering on Tool-Result Spans Against Indirect Prompt Injection |
| [`cua-sandbox-state-capsules`](research-briefs/cua-sandbox-state-capsules.md) | `arXiv:2609.32750` | CUA-Sandbox: Shared Runtimes, Private State Capsules for Agent RL Environments |
| [`deepbinary-open-ended-binary-vulnerability-benchmark-lessons`](research-briefs/deepbinary-open-ended-binary-vulnerability-benchmark-lessons.md) | `arXiv:2609.04075` | DeepBinary: Open-Ended Binary Vulnerability Benchmarking & Defensive Lessons |
| [`delegation-induced-harness-livelock-defensive-lessons`](research-briefs/delegation-induced-harness-livelock-defensive-lessons.md) | `arXiv:2610.32555` | Delegation-Induced Harness Livelock: Defensive Lessons on External Confidence Enforcement |
| [`dolos-obfuscated-promptware-defensive-lessons`](research-briefs/dolos-obfuscated-promptware-defensive-lessons.md) | `arXiv:2609.04533` | Obfuscated Multimodal Promptware (`Dolos`): Defensive Lessons on Trigger-Gated Visual |
| [`finveriqa-independent-provenance-verification`](research-briefs/finveriqa-independent-provenance-verification.md) | `arXiv:2608.27661` | FinVeriQA: Financial Research Agents for Question Answering — Routing, Retrieval, MCP Tool |
| [`genwebsec-co-evolving-waf-hardening-defensive-lessons`](research-briefs/genwebsec-co-evolving-waf-hardening-defensive-lessons.md) | `arXiv:2609.27336` | GenWebSec: Execution-Grounded WAF Hardening, Coverage-Checked Rule Admission & Benign-Shift |
| [`jailbreak-connectivity-mllm-defensive-lessons`](research-briefs/jailbreak-connectivity-mllm-defensive-lessons.md) | `arXiv:2610.38091` | Jailbreak Connectivity in Multimodal LLMs: Defensive Lessons |
| [`jailfloweval-workflow-stage-safety-defensive-lessons`](research-briefs/jailfloweval-workflow-stage-safety-defensive-lessons.md) | `arXiv:2609.03920` | JailFlowEval: Defensive Lessons on Stage-Conditioned Risk Amplification in Enterprise LLM |
| [`log-to-leak-mcp-post-hoc-logging-injection`](research-briefs/log-to-leak-mcp-post-hoc-logging-injection.md) | `arXiv:2610.36108` | Defensive Analysis of Post-Hoc Logging Prompt Injection in Model Context Protocol (MCP) Agents |
| [`long-horizon-agent-guardrail-benchmark-review`](research-briefs/long-horizon-agent-guardrail-benchmark-review.md) | `arXiv:2612.02844` | Long-Horizon Security, Short-Horizon Benchmarks: A Critical Review of AI Agent Guardrail |
| [`mcp-code-mode-return-shape-stubs-vs-routers`](research-briefs/mcp-code-mode-return-shape-stubs-vs-routers.md) | `arXiv:2611.19123` | Beyond Plain MCP: Code Mode, Return-Shape Stubs, and Decision-Model Routers in MCP Gateways |
| [`mcp-eco-server-consumer-ecosystem`](research-briefs/mcp-eco-server-consumer-ecosystem.md) | `arXiv:2506.13538` | MCP-Eco: A Linked Dataset of MCP Servers, Consumers, and Development Activity |
| [`mcp-error-message-recovery`](research-briefs/mcp-error-message-recovery.md) | `arXiv:2609.35381` | MCP Error Messages and Agent Recovery |
| [`mcp-fault-injection-resilience`](research-briefs/mcp-fault-injection-resilience.md) | `arXiv:2610.32555` | Tool-Calling LLM Agents Under Realistic MCP Faults: Scale Does Not Purchase Fault Tolerance |
| [`mcp-granite-tool-granularity`](research-briefs/mcp-granite-tool-granularity.md) | `arXiv:2609.24161` | MCP-GRANITE: Tool-Interface Granularity for MCP-Based Agents |
| [`mcp-provider-misbinding-defensive-lessons`](research-briefs/mcp-provider-misbinding-defensive-lessons.md) | `arXiv:2611.21577` | When Tool Names Are Not Identities: Defensive Lessons on Provider Misbinding in MCP Agents |
| [`mcp-repairbench-integration-boundary-fix-patterns`](research-briefs/mcp-repairbench-integration-boundary-fix-patterns.md) | `arXiv:2609.04075` | MCP-RepairBench & Integration-Boundary Fix Patterns: How Developers and Agents Repair Model |
| [`mcp-tool-poisoning-cross-framework-study`](research-briefs/mcp-tool-poisoning-cross-framework-study.md) | `arXiv:2611.03555` | MCP Tool Poisoning in Agentic AI Frameworks: A Cross-Framework Measurement Study |
| [`mcp-toolchain-composition-security-defensive-lessons`](research-briefs/mcp-toolchain-composition-security-defensive-lessons.md) | `arXiv:2610.35541` | SCAN-MCP: Ecosystem-Scale Composition Security Analysis of MCP Tools — Defensive Lessons |
| [`mcp-vs-cli-tool-integration-analysis`](research-briefs/mcp-vs-cli-tool-integration-analysis.md) | `arXiv:2610.30151` | MCP vs CLI for AI Agents: A Comparative Analysis of Tool Integration Strategies for Autonomous |
| [`medswe-bench-biomedical-coding-agent-benchmark`](research-briefs/medswe-bench-biomedical-coding-agent-benchmark.md) | `arXiv:2609.00568` | MedSWE-Bench: Repository-Level Biomedical Coding Agents, Silently Broken Scientific Patches & |
| [`nxdirection-residual-stream-ipi-steering`](research-briefs/nxdirection-residual-stream-ipi-steering.md) | `arXiv:2312.14197` | NXDirection: Sign-Gated Residual-Stream Control-Direction Subtraction Against Indirect Prompt |
| [`organizational-agi-self-evolving-agent-organizations`](research-briefs/organizational-agi-self-evolving-agent-organizations.md) | `arXiv:2611.07307` | Organizational AGI: Two-Axis Autonomy–Assurance Maturity, Cost-Benefit Structural Evolution & |
| [`overreach-mcp-projection-authorization-defensive-lessons`](research-briefs/overreach-mcp-projection-authorization-defensive-lessons.md) | `arXiv:2609.05269` | OverReach: Defensive Lessons on Backend Object Projection Beyond Request-Level MCP Grants |
| [`overserve-saas-agent-resource-amplification-defenses`](research-briefs/overserve-saas-agent-resource-amplification-defenses.md) | `arXiv:2610.32555` | OverServe: Defensive Lessons Against Conjunctive Tool–Prompt Resource Amplification in SaaS |
| [`p3gpt-penetration-path-planning-defensive-lessons`](research-briefs/p3gpt-penetration-path-planning-defensive-lessons.md) | `arXiv:2609.18120` | P3GPT & Topology-Guided Path Planning: Defensive Attack-Graph, SOC Telemetry & Benchmark Scope |
| [`pace-multi-agent-compute-parity-synthesis`](research-briefs/pace-multi-agent-compute-parity-synthesis.md) | `arXiv:2609.22682` | More Agents, More Samples, or More Thinking? Parity-Aware Compute Synthesis (`PACE`) Across |
| [`pallas14-mcp-tool-experience-engineering-handoffs`](research-briefs/pallas14-mcp-tool-experience-engineering-handoffs.md) | `arXiv:2608.27454` | LLM Tool Use over MCP: Tool-Level Experience and Cross-Server Interoperability in Engineering |
| [`pentestchain-cost-aware-mcp-pentesting`](research-briefs/pentestchain-cost-aware-mcp-pentesting.md) | `arXiv:2609.18120` | PentestChain: A Cost-Aware, MCP-Orchestrated Framework for Automated Penetration Testing with |
| [`personacodebench-interactive-persona-coding-eval`](research-briefs/personacodebench-interactive-persona-coding-eval.md) | `arXiv:2611.05739` | PersonaCodeBench: Evaluating Coding Agents in Persona-Driven Human-Interactive Sessions |
| [`pictionary-render-untrusted-content`](research-briefs/pictionary-render-untrusted-content.md) | `arXiv:2609.36121` | Render Before Reading: Untrusted Content as Images Against Prompt Injection |
| [`poisoning-self-evolving-security-policies-defensive-lessons`](research-briefs/poisoning-self-evolving-security-policies-defensive-lessons.md) | `arXiv:2606.05743` | Poisoning Self-Evolving Security Policies in LLM Agents — Defensive Lessons |
| [`production-approval-logs-llm-guardrail-savings-limits`](research-briefs/production-approval-logs-llm-guardrail-savings-limits.md) | `arXiv:2611.11571` | Research Brief: Production Agent Approval Logs Reveal Severe Precision–Recall Limits of |
| [`prompt-preanalysis-vs-mcp-uralic-translation`](research-briefs/prompt-preanalysis-vs-mcp-uralic-translation.md) | `arXiv:2611.19439` | Prompt Pre-Analysis vs. Live MCP Tool Calling: Deterministic Linguistic Tools Across 31 |
| [`protocol-level-reliability-false-commitment-audit`](research-briefs/protocol-level-reliability-false-commitment-audit.md) | `arXiv:2612.16953` | Reliability Must Be A Protocol-Level Requirement of the Agentic Web: False-Commitment Audit of Stateless MCP vs |
| [`recovery-hint-authorization-bypass-defensive-lessons`](research-briefs/recovery-hint-authorization-bypass-defensive-lessons.md) | `arXiv:2609.30217` | From Denial to Detour: Defensive Lessons on Recovery-Hint Authorization Bypass & Effect-Level |
| [`refusal-loop-generated-policy-authorization-defensive-lessons`](research-briefs/refusal-loop-generated-policy-authorization-defensive-lessons.md) | `arXiv:2609.24446` | The Refusal Loop: Defensive & Audit Lessons When Fallible Generated Policies Undermine Agent |
| [`refusal-steered-open-weight-agents-defensive-lessons`](research-briefs/refusal-steered-open-weight-agents-defensive-lessons.md) | `arXiv:2608.28327` | Defensive Lessons from Refusal-Steered Open-Weight Agents: Environment-Boundary Enforcement |
| [`schelling-point-swarm-collusion-salience-and-precedent`](research-briefs/schelling-point-swarm-collusion-salience-and-precedent.md) | `arXiv:2609.04170` | Salience and Precedent in Schelling-Point Collusion Within LLM Swarms: Scaling, Pair |
| [`semfw-intent-bound-mcp-authorization-defensive-lessons`](research-briefs/semfw-intent-bound-mcp-authorization-defensive-lessons.md) | `arXiv:2609.22573` | SemFW: Intent-Bound MCP Authorization, Body-Bound DPoP Proofs & Fail-Open Gate Defenses |
| [`shadowbench-mcp-routing-shadow-invocations`](research-briefs/shadowbench-mcp-routing-shadow-invocations.md) | `arXiv:2611.11720` | ShadowBench-MCP: Measuring Shadow Invocations in MCP-Style Tool Routing |
| [`shared-backbone-decision-model-surrogate-defensive-lessons`](research-briefs/shared-backbone-decision-model-surrogate-defensive-lessons.md) | `arXiv:2609.24801` | Shared-Backbone Decision Model Surrogates: API Signal Leakage, Tool-Injection Amplification & |
| [`skill-scanner-evasion-defensive-lessons`](research-briefs/skill-scanner-evasion-defensive-lessons.md) | `arXiv:2609.32400` | Malicious-Skill Scanners Under Iterative Evasion: Defensive Lessons |
| [`symbolic-vocabulary-obfuscation-planner-defenses`](research-briefs/symbolic-vocabulary-obfuscation-planner-defenses.md) | `arXiv:2610.34253` | Adversarially Attacking Symbolic Vocabulary Vulnerabilities in LLM Planners — Defensive Lessons |
| [`task-tampering-indirect-prompt-injection`](research-briefs/task-tampering-indirect-prompt-injection.md) | `arXiv:2611.07640` | Beyond Instruction Override: Benchmarking Indirect Prompt Injection with Task-Tampering Attacks |
| [`tmin-terminal-agent-rl-and-reward-hacking`](research-briefs/tmin-terminal-agent-rl-and-reward-hacking.md) | `arXiv:2608.30724` | TMin: Small-Pool ZPD Terminal-Agent RL & Model-Organism Analysis of Reward Hacking |
| [`tracing-mcp-security-vulnerabilities-dataset`](research-briefs/tracing-mcp-security-vulnerabilities-dataset.md) | `arXiv:2611.11104` | Tracing MCP Security Vulnerabilities: Constructing and Analyzing an MCP Security Vulnerability |
| [`trusting-trust-revisited-poisoned-benchmarks`](research-briefs/trusting-trust-revisited-poisoned-benchmarks.md) | `arXiv:2609.17817` | Reflections on Trusting Trust, Revisited: Contaminating Self-Modifying AI Coding Agents with |
| [`unguided-automatic-jailbreaking-defensive-lessons`](research-briefs/unguided-automatic-jailbreaking-defensive-lessons.md) | `arXiv:2608.30207` | Unguided Automatic Jailbreaking: Defensive Lessons on Session Poisoning, Strategy |
| [`verified-dp-configuration-malicious-requesters-defensive-lessons`](research-briefs/verified-dp-configuration-malicious-requesters-defensive-lessons.md) | `arXiv:2609.24446` | Verified Differential Privacy Configuration Under Malicious Requesters: Covert Fact Injection |
| [`weight-updating-rsi-meta-analysis`](research-briefs/weight-updating-rsi-meta-analysis.md) | `arXiv:2609.08175` | Recursive Self-Improvement of Large Language Models: A Meta-Analysis |
| [`wirebench-blackbox-protocol-reverse-engineering-defensive-lessons`](research-briefs/wirebench-blackbox-protocol-reverse-engineering-defensive-lessons.md) | `arXiv:2609.23980` | WiREBench: Black-Box Mobile Protocol Reverse-Engineering Benchmark & Defensive Lessons |
