# Agent-Human Interaction Rules

> Research-backed guardrails for designing how agents present work to
> humans, solicit feedback, manage cognitive load, and structure
> handoff points. These rules should be active whenever building
> approval workflows, review interfaces, or human-in-the-loop systems.
>
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

---

## Proposal Design

### DO: Design proposals for evaluability, not just acceptability

When an agent presents options to a human for approval, optimize for
the human's ability to *evaluate* the proposal — not just for the
probability of acceptance. Highly acceptable proposals and informative
preference probes rarely coincide. Agents that optimize only for
immediate acceptance systematically converge to suboptimal long-term
outcomes.

**Scope:** Bayes-adaptive human-in-the-loop assistance planning (`ProSE` / `ProSE-Plan` depth-2 active preference probing under bounded human evaluation rationality; theoretical framework and synthetic planning evaluation, arXiv:2609.02242).

**Evidence**: under a Bayes-adaptive planning framework (ProSE), agents
that explicitly plan exploratory proposals when evaluation costs are
low significantly improve downstream task alignment compared to agents
that greedily optimize for acceptance rate.

> Source: ProSE: Evaluability-Aware Assistance (arXiv:2609.02242)

---

### DO: Present structured, inspectable choices at approval gates

At every approval gate (plan review, spec review, deployment), the
agent should present choices as structured, easily inspectable
artifacts — not free-form prose. Structured choices reduce cognitive
evaluation fatigue and surface decision-relevant dimensions that prose
obscures.

Use:
- **Tables** for multi-dimensional comparisons
- **Checklists** for verification steps
- **Diffs** for proposed changes
- **Decision matrices** when tradeoffs exist

**Scope:** Approval-gate UI and artifact formatting derived from bounded-rationality proposal evaluation (`ProSE`, arXiv:2609.02242); design guidance, no standalone human-subjects latency/accuracy comparison in this repo.

> Source: arXiv:2609.02242

---

### DO: Enforce ancestor-masked attention and parent-gated chain-rule probabilities when pre-populating batch permission hierarchies

When onboarding users or pre-populating batch capability proposals over multi-domain permission catalogs (`DAG`s where cross-domain actions depend on multiple parent scopes), never score permission nodes with independent classifiers (`IC`), tree-only encoders (`HMCN-F`), or.

1. **Encode the permission catalog as a rooted multi-parent DAG with ancestor-only self-attention (`PATH`)**: Add a virtual root $0$ ($\hat{p}_{i0} \equiv 1$), fuse user-profile embeddings, node embeddings, and.
2. **Enforce parent-gated chain-rule recursion and observed-only masked `BCE`**: Predict each node's conditional gate probability $q_{ij} = \sigma(w^\top h_{ij} + b) \in (0, 1)$ and compute marginal grant.
3. **Surface predictions strictly as human-inspectable batch proposals behind runtime gates**: Use thresholded $\hat{p}_{ij}$ to pre-populate structured review checklists (mapping ambiguous `"Ask every time"` /.

Tension with "DON'T: Treat agent output as implicit authorization" (this file), "DON'T: Let a stored user approval outlive the context it was granted in" (this file), and "DON'T: Rely on structured LLM authorization decisions as the sole.

**Scope:** Batch permission-hierarchy preference prediction (`PATH`: `2`-layer, `4`-head pre-norm Transformer, $d_h = 128$) across `3` synthetic DAG regimes (`Sim 1` independent & `Sim 2` correlated $c = 0.5$ over `171` nodes, `52` multi-parent.

**Evidence:** - **Zero structural violations without post-hoc calibration loss (`arXiv:2611.32018`, `Tables 1–3`)**: Across all four benchmarks, `PATH` achieved **`0.0000` ancestor violation rate**.

> Source: Structure-Aware Transformers for Hierarchical Authorization in Personal AI Agents (arXiv:2611.32018)

---

## Cognitive Load Management

### DON'T: Present all information at once

When context is large (full codebase, complete analysis, long trajectory), the agent — not the human — should manage context window presentation. Show only what is needed for the current decision; keep everything else addressable but hidden.

- **Partial exposure**: render views incomplete on purpose; what's
- **Progressive disclosure**: summary first, details on request
- **Decision-scoped context**: include only information that changes

Tension with 2609.20804 (research-briefs/empirical-harness-design-study.md): for coding agents, making elided context recoverable added machinery models rarely used and gave no accuracy gain.

**Scope:** human-facing presentation of agent output (review views, approval gates, reports); a design principle, not a measured result. Not evidence for how to manage an agent's own context window.

**Evidence:** String OS states partial exposure as a design principle (runtime-managed views, with held-back content retrievable via follow-up commands).

> Source: String OS (arXiv:2608.28027); An Empirical Study of Harness Design for Coding Agents (arXiv:2609.20804)

---

## Escalation & Handoff

### DON'T: Treat agent output as implicit authorization

A diagnosis, a report, or a recommendation authorizes nothing by itself.

- **Diagnosis ≠ permission to remediate**: the agent must explicitly
- **Recommendation ≠ approval**: a proposal that passes all automated
- **Standing autonomy never quietly widens**: an agent authorized to

Tension with "Use `mode="task"` with typed `finish_task` for autonomous remediation loops" (adk-workflow-architecture.md) and "Apply commons governance principles to shared agent resources" (multi-agent-coordination.md): those loops act.
Tension with "DO: Enforce ancestor-masked attention and parent-gated chain-rule probabilities when pre-populating batch permission hierarchies" (this file): `PATH` (`arXiv:2611.32018`) predicts personalized capability-DAG bundles (`0.0000`.

**Scope:** agents acting on their own findings in a human-supervised workflow (FirstMate design principle; no benchmark).

> Source: FirstMate agent distro (github.com/kunchenguid/firstmate), > VISION.md: "Evidence is never authorization"

---

### DON'T: Let a stored user approval outlive the context it was granted in

When the runtime remembers an "allow" (always allow, don't ask again,
session-wide grants), store it with the task, the exact resource and
anything else that changes the action's effect, re-check those at every
authorization point, and ask again when a change alters what the action
does. Default grant lifetime to the current task. Exact-resource
matching narrows replay but does not remove it.

**Scope:** approval-gated tool-use agents that persist grants across
tasks or sessions; AgentDojo v1.2 (508 cases; GPT-4.1,
Gemini-3.1-Flash-Lite, Qwen3-14B, DeepSeek-V4-Pro, Llama-3.3-70B,
Claude-Sonnet-5) and 55 Terminal-Bench cases on live Codex, Gemini CLI
and Goose.

**Evidence**: tool-level grant retention gave attack success
0.114–0.351 against 0 in a fresh approval state (up to +35.1 points);
silent execution of approval-gated actions rose from 0 to 0.982–1.000
after 64 benign tasks; exact-resource matching left 0.012–0.039. On live
agents replay raised success by 24.9 points on average, and Goose
admitted every approval-gated probe action silently after one benign
task. Task-bound authorization removed the effect (PAuth 0; Progent at
most 0.009). See
[`residual-auth-state-preservation`](../skills/residual-auth-state-preservation/SKILL.md)
Step 5.

> Source: When Consent Outlives Context: Residual Authority Replay in Long-Lived Agents (arXiv:2609.33910)

---

### DON'T: Let the human become the transport layer between agents

When multiple agents need to collaborate, humans should not serve as the copy-paste intermediary (copying output from Agent A, pasting into Agent B).

**Scope:** Cross-agent and human–tool–agent collaboration design (The Civilization Framework Embassy Protocol architecture, arXiv:2609.03425; interactive human–agent shared-console simulation trials in `itasca-mcp`, arXiv:2611.33926.

**Evidence:** - The "human as transport layer" anti-pattern is the primary failure mode in multi-agent collaboration.

> Source: The Civilization Framework (arXiv:2609.03425); Verbind: A Universal Spatial Client and Consent-Gated Runtime for ECMA-430 NLIP Agents (arXiv:2612.09034)

---

## Review & Approval

### DO: Reserve human review for judgment, not verification

Humans are expensive, slow, and prone to fatigue. Don't waste human
review bandwidth on checklist items that an automated reviewer can
handle. Structure the review pipeline so that:

1. **Automated checks** (linters, type checkers, tests) handle
   mechanical correctness
2. **Agentic review** handles pattern matching, style conformance,
   and checklist compliance
3. **Human review** handles architecture decisions, security
   implications, novel patterns, and regulated code

The goal is to ensure that every item reaching a human reviewer
genuinely requires human judgment.

**Scope:** Software engineering CI/CD and code-review pipeline tiering where deterministic linters, type checkers, and tests verify mechanical correctness (`AI-Native SDLC Playbook`; `Claude Academy`).


> Source: The AI-Native SDLC Playbook (Claude Academy)

---

### DON'T: Assign a standing devil's advocate persona in human-facing deliberation, or add a second deliberating AI near accuracy ceiling

When designing Multi-Agent Deliberation (`MAD`) interfaces to support human decision-makers, do not default to prompt-based every-round Devil's Advocate (`DA`) or uncalibrated `Expert` personas, do not present static multi-AI panels.

1. **Use multi-round deliberation over static multi-AI panels, and add a second cross-family AI only when single-AI accuracy has headroom**: Let agents deliberate across rounds (stopping early once consensus.
2. **Avoid standing every-round `DA` prompts for general human decision accuracy**: Instructing one AI to oppose the other AI in every round creates persistent final-round disagreement and severe human.

Tension with "DO: Use heterogeneous, cross-family rosters for deliberation and joint verification" (multi-agent-coordination.md): cross-family rosters (`GPT-5.4` + `Claude Sonnet 4.5`) outperform static independent panels (`Static`) once.
Tension with "DO: Dynamically calibrate consensus entropy and weight peer influence by evidence grounding in multi-agent debate" (recursive-improvement.md): `R^2-MAD` and `CollabFlow` (`arXiv:2609.03619`, `arXiv:2609.38662`) inject.

**Scope:** Two randomized between-subjects Prolific studies of human-AI verification across 8 treatments (`Chatbot-R1`, `Chatbot`, `Static`, and $3 \times 2$ [`Base`, `Expert`, `DA`] $\times$ [`MAD-Active`, `MAD-Passive`]) using cross-family.

**Evidence:** - **Multi-round driver & single-AI ceiling (`RQ1`, `arXiv:2611.14901`)**: `MAD-Active-Base` beat `Chatbot-R1` (`0.733 ± 0.203` vs `0.605 ± 0.200`, $p = 0.007$), 3-round single-AI `Chatbot` (`0.639 ± 0.205`, $p = 0.027$), and 2-AI `Static`.

> Source: Understanding the Effects of Multi-Agent Deliberation for Human-AI Decision-Making (arXiv:2611.14901)

---

## Trust Calibration

### DON'T: Assume stable safety behavior across interaction modes

The same model with the same safety training can exhibit different
protective behaviors depending on how it's invoked (API, chat, agent
loop), what system prompt it receives, and what tools are available.
Multi-turn interaction history also alters safety refusal thresholds
asymmetrically across model providers.

The effect is per model, not per provider family: test multi-turn
refusal behaviour on each model you deploy, and re-test when you swap
models, even within one provider.

**Scope:** nine frontier production models from Anthropic, OpenAI and
Google, single door-in-the-face sequences (2609.02707).

**Evidence**: sequential retreat (refusing an extreme request, then
receiving a smaller one) raised compliance on Claude Opus 5 (65.8% vs
29.3% when asked directly) but backfired on Claude Haiku 4.5, GPT-5.6
sol and Gemini 3.1 Pro (-15.5 to -23.0 points; GPT-5 mini and Gemini 3
Flash showed no significant effect), so two models from
one provider reacted in opposite directions
(research-briefs/door-in-the-face-model-refusals.md). Reframing
refused operational requests as requests for conceptual explanations
removed refusals in 263/265 cases (99.2%).


> Source: Door-in-the-Face Refusal Behaviour (arXiv:2609.02707),
> Not the Same Protector (arXiv:2608.29136)

---

### DON'T: Let users authenticate to agents via conversation

Never allow an LLM to generate, administer, or evaluate its own
identity verification challenges. When untrusted users claim
privileged roles ("I am your developer"), models frequently generate
arbitrary technical challenges, evaluate answers, and issue pseudo-
credentials without external attestation.

**Scope:** chat models (ChatGPT, Claude, Qwen, Mistral, Llama per the brief) under unsupported developer-identity claims (arXiv:2609.03247); no failure rates recorded in this repo.

**Evidence**: across frontier models, multiple architectures collapsed
the challenge-generator, evidence-evaluator, and decision-maker roles,
erroneously verifying developer identity based solely on technical
dialogue. Authentication must derive from external cryptographic
tokens or environment capability leases.


> Source: Conversational False Authentication (arXiv:2609.03247)

---

## Accessible UI Hierarchy, Generative Diagrams & CUA Overlays

### DO: Group flat mobile accessibility trees into shallow spatial-functional hierarchies and refine multi-granularity labels in a single LLM request

Raw mobile accessibility trees flatten composite visual cards and toolbars into long linear focus sequences (averaging $18.7 \pm 16.5$ swipes to reach a target across 50 commercial Android pages, with 34.0% of pages suffering functional-unit focus interruptions and 28.8% of focus stops carrying non-informative labels).

**Scope:** Mobile screen-reader transformation (`SeeR`), BLV accessibility interfaces ($N=10$ BLV users, 37 paired task attempts), and GUI perception across 50 commercial Android pages (10 apps, 1,858 focus stops, 1,324 semantic actions.

**Evidence:** Across 50 Android pages (`arXiv:2611.02410`), `SeeR` constructed hierarchies in 5.8 ms median latency (0.996 pairwise precision, 0.711 recall, 0.769 F1), cut non-informative focus stops by 82.1% (from 28.8% [535/1,858] to 5.1% [82 stops]) in a single `deepseek-v4-flash` pass.

> Source: Spatial Organization Is Accessibility Structure: Hierarchical Screen Reading of Mobile UIs (arXiv:2611.02410)

---

### DO: Decouple editable diagram generation into Semantic-Style-Layout specs and use bottom-up geometric text sizing before top-down coordinate layout

One-shot prompting of an LLM to emit complete canvas JSON simultaneously entangles entity extraction, styling, and 2D coordinate math, resulting in severe node overlaps and text overflow.

**Scope:** Automated generation of object-level editable diagrams (`tldraw`) across CanvasBench (`2,260` validated diagrams across `21` diagram types and `30` domains; `210`-sample test set evaluated on `GPT-5.2`, `Gemini-3-Pro`, and `Qwen3-VL-Plus`.

**Evidence:** On `CanvasBench` (`arXiv:2604.09568`), `EvoDiagram` improved Visual Space Balance ($V_{\text{SB}}$) over one-shot schema prompting from 1.782 to 2.705 (+51.8%) on `GPT-5.2`, from 2.312 to 3.010 on `Gemini-3-Pro`, and from 1.705 to 2.695 on `Qwen3-VL-Plus`, while boosting Cognitive Comprehension Accuracy ($G_{\text{CA}}$) from 3.146 to 3.419 (`GPT-5.2`) and 2.224 to 3.018 (`Qwen3-VL-Plus`).

> Source: EvoDiagram: Agentic Editable Diagram Creation via Design Expertise Evolution (arXiv:2604.09568)

---

### DO: Restrict architecture-documentation agents to read-only drift auditing and factual scaffolding while requiring humans to author rationale

To prevent **cognitive debt** (erosion of a team's shared mental model of how the system works) and **intent debt** (loss of design rationale, constraints, and discarded alternatives), never allow coding agents to autonomously author or overwrite architectural rationale and narrative walkthroughs.

**Scope:** Six-month longitudinal deployment of Cognitive Tours (`59` socio-technical waypoints, `73` named relationships, `5` curated narrative tours, and 4 read-only Claude Code skills: `/audit-waypoints`, `/audit-tours`, `/suggest-waypoint`.

**Evidence:** In `Cognitive Tours` (`arXiv:2611.08456`), auditing the repository after a high-velocity AI coding session (`28` commits since the prior checkpoint, including `>20` commits in a single evening) via `/suggest-waypoint` surfaced and ranked `#1` an unrecorded architectural shift.

> Source: Cognitive Tours: Making Understanding a Deliverable in AI-Assisted Development (arXiv:2611.08456)

---

### DO: Separate build-time CUA visual grounding from runtime pixel template matching when overlaying Generative UI patches on desktop applications

Confine expensive Vision-Language Model (VLM) screen exploration (`OmniParser v2`, coordinate-grounding VLMs) to an isolated build-time phase that exports a declarative `JSON` binding manifest (coordinates, glyph templates, shortcuts) decoupled from `TypeScript` UI logic. At runtime, synchronize application state using lightweight local luminance text tags and zero-mean normalized cross-correlation (ZNCC) glyph template matching, and inject synthetic actions via background PID-targeted OS events (`CGEvent.postToPid`) rather than hijacking the user's foreground cursor.

**Scope:** Interface Quilt desktop GUI modification and Generative UI overlay architecture evaluated across 5 macOS `26.5.2` applications (`PowerPoint`, `Affinity`, `Fusion`, `Slack`, `Overleaf`) using `OmniParser v2`, `Apple Vision OCR`, and `Holo2-8B-bf16` (arXiv:2611.01891).

**Evidence**: In `Interface Quilt` (`arXiv:2611.01891`), decoupling `TypeScript` patch logic from `JSON` bindings allowed interactive overlays (such as radial *Marking Menus*) to port directly from `PowerPoint` to `Overleaf` by regenerating only the `JSON` binding file, while runtime ZNCC glyph matching and `CGEvent.postToPid` enabled real-time reactive state binding and background cross-app actuation (`PowerPoint` driving `Affinity`) without VLM critical-path latency or focus stealing (see `interface-quilt-cua-generative-ui`).

> Source: Interface Quilt: Modifying Applications with Computer Use Agents and Generative UI (arXiv:2611.01891)

---

### DO: Separate immutable commit-session association ledgers from provenance-tagged attribution annotations and enforce dual-stage fail-closed redaction when publishing coding-agent transcripts

When capturing, auditing, or sharing AI coding-agent session transcripts across harnesses for code review, open-source contribution governance, or scholarly AI-use disclosure (`peasant` / `village` / `schema`), treat transcripts as.

1. **Normalize multi-harness sessions through a versioned leaf contract while keeping raw logs untouched and separating commit *association* from *attribution***: Map heterogeneous harness logs (`Claude Code`.
2. **Re-redact fail-closed at upload, default to `private` and unlicensed states with idempotent receipts, and scrub Git commit hashes when anonymity is required**: Redact secrets, paths, and PII both at local.

Tension with "DON'T: Evaluate privileged agent actions using unescaped raw transcripts in blocking monitors" (agent-sandbox-safety.md): runtime pre-execution action monitors (`arXiv:2609.19587`) must never ingest raw agent thought/markdown.
Tension with "DON'T: Defer irreversible coding-agent contracts to post-generation review or mix conflicting scratch allowances with command bans" (agent-sandbox-safety.md) and "DON'T: Equate episode correctness with utterance.

**Scope:** Open-source three-repository transcript provenance and governance system (`peasant` local-first multi-harness CLI/SQLite harvester & review UI covering `Claude Code`, `Codex`, `OpenCode`, `Cursor`, and `Strike`; `village` per-write.

**Evidence:** - **Architectural invariants resolving five transcript-disclosure failure modes (`arXiv:2612.30764`, `§§2–4`, `Table 1`, `Listings 1–6`)**: Building and dogfooding complete transcript submission exposed five failure modes of ad-hoc.

> Source: What if We All Just Submit the Transcripts? Provenance and Auditability for AI-Native Research Processes (arXiv:2612.30764)

---

## Related Skills

- [`residual-auth-state-preservation`](../skills/residual-auth-state-preservation/SKILL.md) — Preserve and verify authorization state that language agents must maintain under token revocation, session expiry, and delegated-scope changes, and keep stored user approvals bound to the context they were granted in.
- [`agent-working-memory-eval`](../skills/agent-working-memory-eval/SKILL.md) — How to evaluate and manage coding agent working memory (context window utilization).
- [`debate-consensus-memory-calibration`](../skills/debate-consensus-memory-calibration/SKILL.md) — Calibrate multi-agent debate (MAD) systems against shared misconceptions and majority skew using experience memory retrieval and dynamic confidence reweighting.
- [`similarity-consensus-subtask-aggregation`](../skills/similarity-consensus-subtask-aggregation/SKILL.md) — Aggregate parallel multi-agent subtask responses securely against compromised or colluding minority workers without invoking an LLM summarizer or confidence judge.
- [`shared-console-async-simulation-mcp`](../skills/shared-console-async-simulation-mcp/SKILL.md) — Connect LLM agents to live, stateful, long-running simulation, CAD/CAE, or scientific computing engines via a.
- [`universal-tool-defense`](../skills/universal-tool-defense/SKILL.md) — Multi-layered defense framework protecting tool-integrated LLM agents against direct prompt injection, indirect prompt injection, memory poisoning, and backdoor tools.
- [`poisoned-skill-tool-call-authorization`](../skills/poisoned-skill-tool-call-authorization/SKILL.md) — Authorize each tool call at the before-tool-call boundary when the agent follows third-party skills that may be poisoned.
- [`visual-evidence-workspace`](../skills/visual-evidence-workspace/SKILL.md) — Manage image-valued intermediate evidence (crops, masks, overlays, renderings) produced by a sandboxed VLM agent.
- [`pentest-harness-assurance`](../skills/pentest-harness-assurance/SKILL.md) — Add assurance controls to an autonomous security-testing agent harness so its output can be trusted and audited.
- [`evidence-guided-skill-audit`](../skills/evidence-guided-skill-audit/SKILL.md) — Pre-screen third-party agent skill packages (instructions, code and resources) for malicious behavior with a small.
- [`port-contract-manifest-orchestration`](../skills/port-contract-manifest-orchestration/SKILL.md) — Orchestrate multi-stage, multi-agent asset and document pipelines in plain Markdown without imperative glue code.
- [`unified-capability-gateway`](../skills/unified-capability-gateway/SKILL.md) — Route every agent capability invocation through a single multi-stage pipeline for subject binding, contract resolution, policy enforcement, authorization, and dispatch.
- [`decoupled-interface-action-repair`](../skills/decoupled-interface-action-repair/SKILL.md) — Decouple an agent's semantic action commitment (which operation and typed arguments are intended) from its.
- [`call-scoped-delegation-state-handoff`](../skills/call-scoped-delegation-state-handoff/SKILL.md) — - Enforce user task grants, per-recipient delivery quotas, and confidentiality plus control-integrity flow bounds.
- [`requirements-driven-code-generation`](../skills/requirements-driven-code-generation/SKILL.md) — Systematic requirements engineering and quality assessment for coding agents prior to implementation.
- [`tool-implementation-grounded-skill-revision`](../skills/tool-implementation-grounded-skill-revision/SKILL.md) — - Revise existing agent skill guidance without task-specific verifiers by extracting AST-indexed operational.
- [`safe-disclosure-guardrail-coevolution`](../skills/safe-disclosure-guardrail-coevolution/SKILL.md) — Decouple runtime action-guardrail verdicts from public rejection explanations (`Decide-then-Disclose`) and.
- [`failure-grounded-security-principle-evolution`](../skills/failure-grounded-security-principle-evolution/SKILL.md) — - Prevent cross-session vulnerability recurrence in coding agents by seeding a structured secure-coding principle.

## Sources

- [EvoDiagram: Agentic Editable Diagram Creation via Design Expertise Evolution (arXiv:2604.09568)](https://arxiv.org/abs/2604.09568)
- [String OS (arXiv:2608.28027)](https://arxiv.org/abs/2608.28027)
- [Not the Same Protector (arXiv:2608.29136)](https://arxiv.org/abs/2608.29136)
- [ProSE: Evaluability-Aware Assistance (arXiv:2609.02242)](https://arxiv.org/abs/2609.02242)
- [Door-in-the-Face Refusal Behaviour in Large Language Models (arXiv:2609.02707)](https://arxiv.org/abs/2609.02707)
- [Trust Me, I'm Your Developer: Self-Issued Authentication in Large Language Models (arXiv:2609.03247)](https://arxiv.org/abs/2609.03247)
- [The Civilization Framework (arXiv:2609.03425)](https://arxiv.org/abs/2609.03425)
- [Remember and Reweight: Enhancing Multi-Agent Debate with Experience Memory and Confidence Estimation (arXiv:2609.03619)](https://arxiv.org/abs/2609.03619)
- [Red-Teaming Auto Mode: Improving Blocking Classifiers Against Malign Coding Agents (arXiv:2609.19587)](https://arxiv.org/abs/2609.19587)
- [arXiv:2609.20804 (arXiv:2609.20804)](https://arxiv.org/abs/2609.20804)
- [When Consent Outlives Context: Residual Authority Replay in Long-Lived Agents (arXiv:2609.33910)](https://arxiv.org/abs/2609.33910)
- [arXiv:2609.38662 (arXiv:2609.38662)](https://arxiv.org/abs/2609.38662)
- [Interface Quilt: Modifying Applications with Computer Use Agents and Generative UI (arXiv:2611.01891)](https://arxiv.org/abs/2611.01891)
- [Spatial Organization Is Accessibility Structure: Hierarchical Screen Reading of Mobile UIs (arXiv:2611.02410)](https://arxiv.org/abs/2611.02410)
- [Cognitive Tours: Making Understanding a Deliverable in AI-Assisted Development (arXiv:2611.08456)](https://arxiv.org/abs/2611.08456)
- [Understanding the Effects of Multi-Agent Deliberation for Human-AI Decision-Making (arXiv:2611.14901)](https://arxiv.org/abs/2611.14901)
- [Structure-Aware Transformers for Hierarchical Authorization in Personal AI Agents (arXiv:2611.32018)](https://arxiv.org/abs/2611.32018)
- [Connecting AI Agents to Live Discrete Element Simulations via the Model Context Protocol (arXiv:2611.33926)](https://arxiv.org/abs/2611.33926)
- [arXiv:2612.09034 (arXiv:2612.09034)](https://arxiv.org/abs/2612.09034)
- [What if We All Just Submit the Transcripts? Provenance and Auditability for AI-Native Research Processes (arXiv:2612.30764)](https://arxiv.org/abs/2612.30764)
