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

When onboarding users or pre-populating batch capability proposals over multi-domain permission catalogs (`DAG`s where cross-domain actions depend on multiple parent scopes), never score permission nodes with independent classifiers (`IC`), tree-only encoders (`HMCN-F`), or post-hoc probability clipping (`IC(post)`), and never impute unasked permissions as denied (`0`):.

1. **Encode the permission catalog as a rooted multi-parent DAG with ancestor-only self-attention (`PATH`)**: Add a virtual root $0$ ($\hat{p}_{i0} \equiv 1$), fuse user-profile embeddings, node embeddings, and shortest-path root-distance embeddings ($t_{ij}^{(0)} = u_i + e_j + d_{s_j}$), and restrict Transformer self-attention strictly to $\mathrm{Anc}(j) \cup \{j\}$ so multi-parent (`AND`-gate) capabilities aggregate all required parent branches without descendant leakage.
2. **Enforce parent-gated chain-rule recursion and observed-only masked `BCE`**: Predict each node's conditional gate probability $q_{ij} = \sigma(w^\top h_{ij} + b) \in (0, 1)$ and compute marginal grant probabilities in topological order via $\hat{p}_{ij} = q_{ij} \prod_{p \in \mathrm{Pa}(j)} \hat{p}_{ip}$, guaranteeing $\hat{p}_{ij} \le \min_{p \in \mathrm{Pa}(j)} \hat{p}_{ip}$ (**`0.0000` ancestor-consistency violations** at every threshold) while training strictly on observed user decisions ($o_{ij} = 1$).

Tension with "DON'T: Treat agent output as implicit authorization" (this file), "DON'T: Let a stored user approval outlive the context it was granted in" (this file), and "DON'T: Rely on structured LLM authorization decisions as the sole safety gate" (agent-sandbox-safety.md): `PATH` (`arXiv:2611.32018`) predicts personalized persistent-share (`Yes, always share`) batch *proposals* to reduce onboarding consent fatigue, never implicit runtime execution authority—predicted bundles still require explicit human confirmation, task/context lifetime binding (`arXiv:2609.33910`), and deterministic runtime enforcement at dispatch.

**Scope:** Batch permission-hierarchy preference prediction (`PATH`: `2`-layer, `4`-head pre-norm Transformer, $d_h = 128$) across `3` synthetic DAG regimes (`Sim 1` independent & `Sim 2` correlated $c = 0.5$ over `171` nodes, `52` multi-parent nodes, `65%` missing, $N = 2,000 \times 100$ replicates; `Sim 3` `ChatGPT 5.5` `500`-user cohort over `167` nodes with `5` strict cross-parent `AND` gates, `83.04%` missing) and real contextualized permission data (`Wu et al. 2026`: `201` participants, `8` domains, `65` scenarios, `447` nodes, `78.18%` missing, augmented with `500` synthetic training profiles; note `§5` reports a `150` train / `51` test real split whereas `Appendix C.5.2`'s prompt text states `51` train / `150` test) (arXiv:2611.32018).

> Source: Structure-Aware Transformers for Hierarchical Authorization in Personal AI Agents (arXiv:2611.32018)

---

## Cognitive Load Management

### DON'T: Present all information at once

When context is large (full codebase, complete analysis, long trajectory), the agent — not the human — should manage context window presentation.

- **Partial exposure**: render views incomplete on purpose; what's.
- **Progressive disclosure**: summary first, details on request.
- **Decision-scoped context**: include only information that changes.

Tension with 2609.20804 (research-briefs/empirical-harness-design-study.md): for coding agents, making elided context recoverable added machinery models rarely used and gave no accuracy gain; the benefit of context management came from preventing context overflow.

**Scope:** human-facing presentation of agent output (review views, approval gates, reports); a design principle, not a measured result.

**Evidence:** String OS states partial exposure as a design principle (runtime-managed views, with held-back content retrievable via follow-up commands).

> Source: String OS (arXiv:2608.28027); An Empirical Study of Harness Design for Coding Agents (arXiv:2609.20804)

---

## Escalation & Handoff

### DO: Define explicit escalation triggers, not vague guidelines

Every agent workflow should declare concrete, testable conditions under which the agent stops and hands off to a human.

- **Scope triggers**: changes to files outside declared scope.
- **Risk triggers**: modifications to auth, crypto, PII.
- **Novelty triggers**: patterns not covered by existing guidelines.

**Scope:** AI-Native SDLC coding and deployment workflows (Claude Academy playbook, practitioner design guidance); `MultiVerse` multi-turn cross-service delegation evaluation (`100 MT` + `99 MTIF` validation tasks across `35` simulated services, `12` models x `5` harnesses x `3` runs; `18,000` `MT` attempts against a reticent user simulator, `arXiv:2611.37957`).

**Evidence:** Even when explicitly instructed in the `MT` system prompt (`arXiv:2611.37957`) to *"ask the user for it instead of guessing"* whenever information is absent from connected apps, agents ended **`29.5%` (`5,311 / 18,000`) of `MT` attempts after `1` turn without consulting the user** (`99/100` audited one-turn attempts asked no substantive question), dropping success from **`50.5%`** (with consultation) to **`4.7%`** (`248/5,311`, of which `68.1%` [`169/248`] passed solely by model-default candidate coincidence).

> Source: The AI-Native SDLC Playbook (Claude Academy); MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses (arXiv:2611.37957)

---

### DON'T: Treat agent output as implicit authorization

A diagnosis, a report, or a recommendation authorizes nothing by itself.

- **Diagnosis ≠ permission to remediate**: the agent must explicitly.
- **Recommendation ≠ approval**: a proposal that passes all automated.
- **Standing autonomy never quietly widens**: an agent authorized.

Tension with "Use `mode="task"` with typed `finish_task` for autonomous remediation loops" (adk-workflow-architecture.md) and "Apply commons governance principles to shared agent resources" (multi-agent-coordination.md): those loops act without a per-action human gate, and they stay consistent with this rule only while they act inside the scope they were granted up front.
Tension with "DO: Enforce ancestor-masked attention and parent-gated chain-rule probabilities when pre-populating batch permission hierarchies" (this file): `PATH` (`arXiv:2611.32018`) predicts personalized capability-DAG bundles (`0.0000` ancestor violations) solely to pre-populate human-reviewed onboarding checklists.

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

**Scope:** Cross-agent and human–tool–agent collaboration design (The Civilization Framework Embassy Protocol architecture, arXiv:2609.03425; interactive human–agent shared-console simulation trials in `itasca-mcp`, arXiv:2611.33926; cross-organizational consent-gated `ECMA-430–433` `NLIP` spatial workbench connecting `9` travel/finance/concierge agents across `HTTPS`, `WebSocket`, `JSONPath` REST gateway, and unmodified `nlip_server 0.1.3` across `11` protocol/security unit tests, `20` concurrent sessions on Apple M5 Pro, and `100`-node React Flow canvas benchmarks, arXiv:2612.09034).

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

### DO: Ground SAST finding explanations in fired SARIF rule definitions and repository data-flow endpoints with demand-tiered disclosure

When integrating LLM agents into Static Application Security Testing (`SAST`), linter, or policy-compliance workflows, keep finding detection inside deterministic, auditable `SARIF` analysers (`Semgrep`, `CodeQL`, `Qodana`), deterministically pre-enrich CWE metadata and taint-trace step roles (`source`, `propagator`, `call`, `sanitizer`, `sink`) outside the model, and restrict the agent to a **read-only** repository and rule-inspection toolkit that verifies both the **fired rule definition** (`lookup_sast_rule`) and the **surrounding codebase endpoints** (`read_code`) before emitting a single structured response tiered by on-demand progressive disclosure rather than self-reported `beginner`/`intermediate`/`advanced` labels.

Tension with "DO: Combine deterministic SAST with unrestricted AI security agents rather than substituting one for the other or pre-filtering vulnerability classes in the harness" (agent-sandbox-safety.md): that rule governs vulnerability *discovery* audits (running an unrestricted AI security agent alongside SAST to catch cross-file business-logic bugs SAST misses and verifying the union via PoCs).

**Scope:** Developer-facing IDE and PR explanation of already-emitted static-analysis findings; controlled AB/BA crossover user study (`N = 24` participants; `124` triage decisions, `64` blind-coded true-positive remediation proposals with $\kappa = 0.79$, and `24` closing interviews) plus two formative studies (`20`-participant survey and `19`-practitioner World Cafe workshop) evaluating `SAFE` (`Semgrep v1.160.0` across `CWE-23`, `CWE-78`, `CWE-79`, `CWE-89`, `CWE-918` on `Health-Doc-Exchange` with prewarmed cache, arXiv:2611.13041).

> Source: Code-Grounded Agentic Explanations for Static Analysis Vulnerability Findings (arXiv:2611.13041)

---

### DON'T: Assign a standing devil's advocate persona in human-facing deliberation, or add a second deliberating AI near accuracy ceiling

When designing Multi-Agent Deliberation (`MAD`) interfaces to support human decision-makers, do not default to prompt-based every-round Devil's Advocate (`DA`) or uncalibrated `Expert` personas, do not present static multi-AI panels without inter-agent deliberation, and do not force two-AI active deliberation on easy or evidence-saturated items where a single multi-round AI is already near ceiling:.

1. **Use multi-round deliberation over static multi-AI panels, and add a second cross-family AI only when single-AI accuracy has headroom**: Let agents deliberate across rounds (stopping early once consensus forms, since Round 1 captures the vast majority of human accuracy gains) rather than showing independent one-shot AI opinions (`Static`), and add a second heterogeneous model only when single-AI multi-round accuracy leaves room to improve.
2. **Avoid standing every-round `DA` prompts for general human decision accuracy**: Instructing one AI to oppose the other AI in every round creates persistent final-round disagreement and severe human underreliance on the accurate non-DA agent while increasing user frustration, perceived complexity, and confusion and lowering trust. Reserve adversarial counterargument mechanisms for selective triggers or domains prioritizing correlated-error auditing over overall accuracy.

Tension with "DO: Use heterogeneous, cross-family rosters for deliberation and joint verification" (multi-agent-coordination.md): cross-family rosters (`GPT-5.4` + `Claude Sonnet 4.5`) outperform static independent panels (`Static`) once multi-round interaction is enabled (`arXiv:2611.14901`), but relative to a single AI already deliberating across rounds (`Chatbot`), adding a second cross-family AI improves human accuracy only when single-AI accuracy leaves headroom (`ReaLMistake` `0.733` vs `0.639`, $p = 0.027$), adding cognitive load without accuracy gain near ceiling (`Fact-check` single-AI `0.984`).
Tension with "DO: Dynamically calibrate consensus entropy and weight peer influence by evidence grounding in multi-agent debate" (recursive-improvement.md): `R^2-MAD` and `CollabFlow` (`arXiv:2609.03619`, `arXiv:2609.38662`) inject verified counter-evidence dynamically when consensus entropy collapses, whereas an unconditional every-round `DA` persona (`arXiv:2611.14901`) opposes accurate answers indiscriminately—helping users detect rare shared AI errors ($p = 0.008$) only at the cost of lower overall human accuracy ($p \le 0.005$) and higher frustration.

**Scope:** Two randomized between-subjects Prolific studies of human-AI verification across 8 treatments (`Chatbot-R1`, `Chatbot`, `Static`, and $3 \times 2$ [`Base`, `Expert`, `DA`] $\times$ [`MAD-Active`, `MAD-Passive`]) using cross-family `GPT-5.4` + `Claude Sonnet 4.5` (`temperature = 1.0, top_p = 0.9`, 3 rounds, 200-word cap): `ReaLMistake` (`N = 401`, 6 items/user from 125 LLM-response verification items) and `Fact-check` (`N = 417`, 8 items/user from 48 PolitiFact/Snopes claims Jan 2025–Apr 2026 with Tavily web search) (arXiv:2611.14901).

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

See also: rules/agent-sandbox-safety.md — "DON'T: Permit dialogue-driven identity authentication or self-issued credentials"

> Source: Conversational False Authentication (arXiv:2609.03247)

---

## Accessible UI Hierarchy, Generative Diagrams & CUA Overlays

### DO: Decouple editable diagram generation into Semantic-Style-Layout specs and use bottom-up geometric text sizing before top-down coordinate layout

One-shot prompting of an LLM to emit complete canvas JSON simultaneously entangles entity extraction, styling, and 2D coordinate math, resulting in severe node overlaps and text overflow.

**Scope:** Automated generation of object-level editable diagrams (`tldraw`) across CanvasBench (`2,260` validated diagrams across `21` diagram types and `30` domains; `210`-sample test set evaluated on `GPT-5.2`, `Gemini-3-Pro`, and `Qwen3-VL-Plus`, arXiv:2604.09568).

**Evidence:** On `CanvasBench` (`arXiv:2604.09568`), `EvoDiagram` improved Visual Space Balance ($V_{\text{SB}}$) over one-shot schema prompting from 1.782 to 2.705 (+51.8%) on `GPT-5.2`, from 2.312 to 3.010 on `Gemini-3-Pro`, and from 1.705 to 2.695 on `Qwen3-VL-Plus`, while boosting Cognitive Comprehension Accuracy ($G_{\text{CA}}$) from 3.146 to 3.419 (`GPT-5.2`) and 2.224 to 3.018 (`Qwen3-VL-Plus`).

> Source: EvoDiagram: Agentic Editable Diagram Creation via Design Expertise Evolution (arXiv:2604.09568)

---

### DO: Separate immutable commit-session association ledgers from provenance-tagged attribution annotations and enforce dual-stage fail-closed redaction when publishing coding-agent transcripts

When capturing, auditing, or sharing AI coding-agent session transcripts across harnesses for code review, open-source contribution governance, or scholarly AI-use disclosure (`peasant` / `village` / `schema`), treat transcripts as structured provenance evidence rather than raw `JSONL` dumps or free-text self-reports:.

1. **Normalize multi-harness sessions through a versioned leaf contract while keeping raw logs untouched and separating commit *association* from *attribution***: Map heterogeneous harness logs (`Claude Code`, `Codex`, `OpenCode`, `Cursor`, `Strike`) through an $M + N$ OpenAPI-pinned envelope (`TranscriptContent`) that preserves the raw harness log locally, reclassifies harness-injected context mislabeled as `user` text, links nested subagent sessions (`depth`, `agentName`), records per-turn `observedModel` (negotiated via explicit `contentCapabilities` so old clients/servers never drop evidence silently), and maintains an append-only `(session, observedCommitHash)` association ledger (`session_commit_associations`) strictly separate from causal authorship/credit claims—requiring every non-human annotation (`annotatorKind` $\in$ `{agent, rule}`) to carry `{method, function, version}` provenance distinguishable from `human` review judgments.
2. **Re-redact fail-closed at upload, default to `private` and unlicensed states with idempotent receipts, and scrub Git commit hashes when anonymity is required**: Redact secrets, paths, and PII both at local ingest and again immediately before upload under the current `rule_set_version` + `content_hash_at_redact`, **refusing publication (`fail-closed`)** if requested protection cannot be verified rather than downgrading with a warning.

Tension with "DON'T: Evaluate privileged agent actions using unescaped raw transcripts in blocking monitors" (agent-sandbox-safety.md): runtime pre-execution action monitors (`arXiv:2609.19587`) must never ingest raw agent thought/markdown prose (`79%` monitor prompt-injection evasion), whereas `peasant` / `village` / `schema` (`arXiv:2612.30764`) archives raw harness logs locally as untouched source evidence while exporting a schema-delimited `TranscriptContent` envelope (with harness-injected pseudo-user context reclassified and secrets/PII re-redacted fail-closed) strictly for *post-hoc* human and program-committee provenance audits.
Tension with "DON'T: Defer irreversible coding-agent contracts to post-generation review or mix conflicting scratch allowances with command bans" (agent-sandbox-safety.md) and "DON'T: Equate episode correctness with utterance trustworthiness in experience stores or rely on retrospective transcript review to prevent insider poisoning" (multi-agent-coordination.md): auditable transcript publication (`arXiv:2612.30764`) provides post-hoc authorship accountability and artifact traceability—it never replaces synchronous pre-action command blocking (`C4` in `arXiv:2611.19549`) during coding runs or claim-level provenance verification before admitting debate transcripts into shared agent memory (`MIMPA`, `arXiv:2611.31307`, where retrospective transcript review missed `97.0%` of `MedMCQA` planting episodes).

**Scope:** Open-source three-repository transcript provenance and governance system (`peasant` local-first multi-harness CLI/SQLite harvester & review UI covering `Claude Code`, `Codex`, `OpenCode`, `Cursor`, and `Strike`; `village` per-write envelope-encrypted content-addressed transcript commons with closed `private | shared | public` visibility state machine and fail-closed actor audit log; `schema` versioned OpenAPI leaf module `urn:ingestor:publish-request:0.13.0` with test-paired `Go` and `TypeScript` bindings and `EveryEvalEver` export), dogfooded by the authors across `Claude Code`, `Codex`, and `OpenCode` (`~9 GiB` local SQLite database, `~17 GiB` raw transcript sync archive; systems architecture and design rationale paper with `0` quantitative redaction-recall or venue-scale performance benchmarks per `NeurIPS Checklist Items 4–8`, `arXiv:2612.30764`).

> Source: What if We All Just Submit the Transcripts? Provenance and Auditability for AI-Native Research Processes (arXiv:2612.30764)

---

## Related Skills

- [`grill-spec`](../skills/grill-spec/SKILL.md) — Interview the user with rapid multiple-choice questions (AskUserQuestion: up to 4 options, one recommended, plus the automatic "Other" free-text choice) to turn a project idea into a foundation for a long-lived, maintained codebase: a living spec with ID'd domain rules, decision records, a milestone roadmap of small verifiable slices, and a harness-neutral AGENTS.md operating manual (CLAUDE.md just points to it).
- [`residual-auth-state-preservation`](../skills/residual-auth-state-preservation/SKILL.md) — Preserve and verify authorization state that language agents must maintain under token revocation, session expiry, and delegated-scope changes, and keep stored user approvals bound to the context they were granted in. Derived from "ResidualAuth" (arXiv:2609.08062).
- [`code-grounded-sast-finding-explanations`](../skills/code-grounded-sast-finding-explanations/SKILL.md) — Explain static analysis and policy findings with a read-only repository and rule-inspection agent, deterministic CWE and taint-role pre-enrichment, and a demand-tiered single-response schema while keeping detection auditable and remediation judgment with the developer.
- [`agent-working-memory-eval`](../skills/agent-working-memory-eval/SKILL.md) — How to evaluate and manage coding agent working memory (context window utilization).
- [`editable-semantic-diagram-generation`](../skills/editable-semantic-diagram-generation/SKILL.md) — Generate object-level editable, visually balanced diagrams on an interactive canvas (tldraw) via a decoupled Semantic-Style-Layout schema, Spec-to-Instance multi-agent pipeline, bottom-up geometric text sizing with top-down recursive layout, closed-loop VLM surgical refinement, and three-tier design knowledge memory.
- [`debate-consensus-memory-calibration`](../skills/debate-consensus-memory-calibration/SKILL.md) — Calibrate multi-agent debate (MAD) systems against shared misconceptions and majority skew using experience memory retrieval and dynamic confidence reweighting.
- [`irreversibility-gated-speculative-execution`](../skills/irreversibility-gated-speculative-execution/SKILL.md) — Accelerate long-horizon hybrid GUI-and-CLI agents in shared live environments without snapshots by permitting recoverable state-changing drafts speculatively while withholding explicitly irreversible calls pre-execution, reviewing segments at bounded call horizons and final termination, and repairing rejected steps via forward correction.
- [`shared-console-async-simulation-mcp`](../skills/shared-console-async-simulation-mcp/SKILL.md) — Connect LLM agents to live, stateful, long-running simulation, CAD/CAE, or scientific computing engines via a 7-tool Model Context Protocol (`MCP`) server pairing zero-embedding BM25/hierarchical manual discovery with step-atomic live inspection, safe cycle-boundary interruption, and bidirectional human console-history coexistence.
- [`similarity-consensus-subtask-aggregation`](../skills/similarity-consensus-subtask-aggregation/SKILL.md) — Aggregate parallel multi-agent subtask responses securely against compromised or colluding minority workers without invoking an LLM summarizer or confidence judge.
- [`universal-tool-defense`](../skills/universal-tool-defense/SKILL.md) — Multi-layered defense framework protecting tool-integrated LLM agents against direct prompt injection, indirect prompt injection, memory poisoning, and backdoor tools.
- [`hierarchical-proxy-likelihood-forensic-localization`](../skills/hierarchical-proxy-likelihood-forensic-localization/SKILL.md) — Trace post-incident unauthorized or erroneous tool invocations in multi-agent systems back to the exact `(source_agent, compromised_module, contaminated_units)` triple via a calibration-free, black-box three-stage proxy-LLM log-likelihood cascade (`MATracer`), separating upstream memory and demonstration root causes from downstream observation symptoms and neutralizing multi-point compromises via targeted unit sanitization.
- [`agentic-review-deploy-loop`](../skills/agentic-review-deploy-loop/SKILL.md) — Structure the downstream SDLC stages (test, review, deploy, maintain) for agentic software development.
- [`poisoned-skill-tool-call-authorization`](../skills/poisoned-skill-tool-call-authorization/SKILL.md) — Authorize each tool call at the before-tool-call boundary when the agent follows third-party skills that may be poisoned.
- [`intent-driven-sdlc-planning`](../skills/intent-driven-sdlc-planning/SKILL.md) — Structure upstream planning for agentic software development as a three-artifact pipeline: intent.md → spec.md → plan.md.
- [`pentest-harness-assurance`](../skills/pentest-harness-assurance/SKILL.md) — Add assurance controls to an autonomous security-testing agent harness so its output can be trusted and audited.
- [`mcp-server-design`](../skills/mcp-server-design/SKILL.md) — Best practices for designing MCP servers in the era of progressive tool discovery and programmatic tool calling (code mode).

## Sources

- [EvoDiagram: Agentic Editable Diagram Creation via Design Expertise Evolution (arXiv:2604.09568)](https://arxiv.org/abs/2604.09568)
- [String OS (arXiv:2608.28027)](https://arxiv.org/abs/2608.28027)
- [Not the Same Protector (arXiv:2608.29136)](https://arxiv.org/abs/2608.29136)
- [ProSE: Evaluability-Aware Assistance (arXiv:2609.02242)](https://arxiv.org/abs/2609.02242)
- [Door-in-the-Face Refusal Behaviour (arXiv:2609.02707)](https://arxiv.org/abs/2609.02707)
- [Conversational False Authentication (arXiv:2609.03247)](https://arxiv.org/abs/2609.03247)
- [The Civilization Framework (arXiv:2609.03425)](https://arxiv.org/abs/2609.03425)
- [R²-MAD (arXiv:2609.03619)](https://arxiv.org/abs/2609.03619)
- [Red-Teaming Auto Mode: Improving Blocking Classifiers Against Malign Coding Agents (arXiv:2609.19587)](https://arxiv.org/abs/2609.19587)
- [arXiv:2609.20804 (arXiv:2609.20804)](https://arxiv.org/abs/2609.20804)
- [When Consent Outlives Context: Residual Authority Replay in Long-Lived Agents (arXiv:2609.33910)](https://arxiv.org/abs/2609.33910)
- [arXiv:2609.38662 (arXiv:2609.38662)](https://arxiv.org/abs/2609.38662)
- [Code-Grounded Agentic Explanations for Static Analysis Vulnerability Findings (arXiv:2611.13041)](https://arxiv.org/abs/2611.13041)
- [Understanding the Effects of Multi-Agent Deliberation for Human-AI Decision-Making (arXiv:2611.14901)](https://arxiv.org/abs/2611.14901)
- [Beyond Prompts: Runtime Contracts for Coding Agents (arXiv:2611.19549)](https://arxiv.org/abs/2611.19549)
- [When Successful Collaboration Becomes an Attack Surface: Insider Memory Poisoning in Multi-Agent Systems (arXiv:2611.31307)](https://arxiv.org/abs/2611.31307)
- [Structure-Aware Transformers for Hierarchical Authorization in Personal AI Agents (arXiv:2611.32018)](https://arxiv.org/abs/2611.32018)
- [Connecting AI Agents to Live Discrete Element Simulations via the Model Context Protocol (arXiv:2611.33926)](https://arxiv.org/abs/2611.33926)
- [MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses (arXiv:2611.37957)](https://arxiv.org/abs/2611.37957)
- [arXiv:2612.09034 (arXiv:2612.09034)](https://arxiv.org/abs/2612.09034)
- [What if We All Just Submit the Transcripts? Provenance and Auditability for AI-Native Research Processes (arXiv:2612.30764)](https://arxiv.org/abs/2612.30764)
