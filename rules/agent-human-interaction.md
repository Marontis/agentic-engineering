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

### DO: Enforce ancestor-masked attention and parent-gated chain-rule probabilities when pre-populating batch permission hierarchies

When onboarding users or pre-populating batch capability proposals over multi-domain permission catalogs (`DAG`s where cross-domain actions depend on multiple parent scopes), never score permission nodes with independent classifiers (`IC`), tree-only encoders (`HMCN-F`), or post-hoc probability clipping (`IC(post)`), and never impute unasked permissions as denied (`0`):
1. **Encode the permission catalog as a rooted multi-parent DAG with ancestor-only self-attention (`PATH`)**: Add a virtual root $0$ ($\hat{p}_{i0} \equiv 1$), fuse user-profile embeddings, node embeddings, and shortest-path root-distance embeddings ($t_{ij}^{(0)} = u_i + e_j + d_{s_j}$), and restrict Transformer self-attention strictly to $\mathrm{Anc}(j) \cup \{j\}$ so multi-parent (`AND`-gate) capabilities aggregate all required parent branches without descendant leakage.
2. **Enforce parent-gated chain-rule recursion and observed-only masked `BCE`**: Predict each node's conditional gate probability $q_{ij} = \sigma(w^\top h_{ij} + b) \in (0, 1)$ and compute marginal grant probabilities in topological order via $\hat{p}_{ij} = q_{ij} \prod_{p \in \mathrm{Pa}(j)} \hat{p}_{ip}$, guaranteeing $\hat{p}_{ij} \le \min_{p \in \mathrm{Pa}(j)} \hat{p}_{ip}$ (**`0.0000` ancestor-consistency violations** at every threshold) while training strictly on observed user decisions ($o_{ij} = 1$).
3. **Surface predictions strictly as human-inspectable batch proposals behind runtime gates**: Use thresholded $\hat{p}_{ij}$ to pre-populate structured review checklists (mapping ambiguous `"Ask every time"` / `"Depends"` preferences conservatively to `0`), bind confirmed grants to task/resource context, and pass any periodic recommender retraining through "DO: Pass every self-modification through one acceptance gate" (recursive-improvement.md). Procedure: [`parent-gated-hierarchical-authorization-prediction`](../skills/parent-gated-hierarchical-authorization-prediction/SKILL.md).

**Scope:** Batch permission-hierarchy preference prediction (`PATH`: `2`-layer, `4`-head pre-norm Transformer, $d_h = 128$) across `3` synthetic DAG regimes (`Sim 1` independent & `Sim 2` correlated $c = 0.5$ over `171` nodes, `52` multi-parent nodes, `65%` missing, $N = 2,000 \times 100$ replicates; `Sim 3` `ChatGPT 5.5` `500`-user cohort over `167` nodes with `5` strict cross-parent `AND` gates, `83.04%` missing) and real contextualized permission data (`Wu et al. 2026`: `201` participants, `8` domains, `65` scenarios, `447` nodes, `78.18%` missing, augmented with `500` synthetic training profiles; note `§5` reports a `150` train / `51` test real split whereas `Appendix C.5.2`'s prompt text states `51` train / `150` test) (arXiv:2611.32018).

**Evidence**:
- **Zero structural violations without post-hoc calibration loss (`arXiv:2611.32018`, `Tables 1–3`)**: Across all four benchmarks, `PATH` achieved **`0.0000` ancestor violation rate**. In `Sim 1` (`100` replicates), `PATH` reached **`0.9013` AUC** (`95% CI [0.9003, 0.9022]`, $p < 10^{-4}$ vs. all baselines) and `0.5276` F1 (`CC` `0.8420` AUC / `0.5334` F1), whereas independent `IC` suffered `0.0570` violations and post-hoc clipping (`IC(post)`) dropped AUC from **`0.8801` to `0.8427`** (`Sim 2`: `PATH` **`0.8828` AUC** vs. `IC` `0.8633 -> 0.8221`). On `Sim 3`'s cross-parent `AND` gates, `PATH` led both AUC (**`0.7692`**) and F1 (**`0.7560`**) with `0.0000` violations, while `HMCN-F` suffered **`0.1421` violations** (`0.7474 -> 0.7380` AUC, `0.7182 -> 0.7011` F1) and `IC` suffered `0.1189` violations (`0.6867 -> 0.6571` AUC, `0.6974 -> 0.6228` F1).
- **Real user permission hierarchy (`Table 4`)**: On the `447`-node real dataset (`"Yes, always share" = 1`), `PATH` matched top AUC (`0.6773` vs. `0.6778` `C-HMCNN` and `0.6751` `HMCN-F(post)`) while lifting F1 by **`+10.3` to `+12.0` points** (**`0.4060`** vs. `0.3019` `HMCN-F(post)`, `0.2997` `IC(post)`, `0.2864` `C-HMCNN`, and `0.2327` `CC`) at `0.0000` violations.

Tension with "DON'T: Treat agent output as implicit authorization" (this file), "DON'T: Let a stored user approval outlive the context it was granted in" (this file), and "DON'T: Rely on structured LLM authorization decisions as the sole safety gate" (agent-sandbox-safety.md): `PATH` (`arXiv:2611.32018`) predicts personalized persistent-share (`Yes, always share`) batch *proposals* to reduce onboarding consent fatigue, never implicit runtime execution authority—predicted bundles still require explicit human confirmation, task/context lifetime binding (`arXiv:2609.33910`), and deterministic runtime enforcement at dispatch.

See also "DO: Design proposals for evaluability, not just acceptability" (this file), "DO: Present structured, inspectable choices at approval gates" (this file), and "DO: Verify both denied-effect suppression and bounded approval completion across decision, call, dispatch, and native-state witnesses" (agent-sandbox-safety.md).

> Source: Structure-Aware Transformers for Hierarchical Authorization in Personal AI Agents (arXiv:2611.32018)

---

## Cognitive Load Management

### DON'T: Present all information at once

When context is large (full codebase, complete analysis, long
trajectory), the agent — not the human — should manage context
window presentation. Show only what is needed for the current
decision; keep everything else addressable but hidden.

Principles:
- **Partial exposure**: render views incomplete on purpose; what's
  held back stays addressable via follow-up
- **Progressive disclosure**: summary first, details on request
- **Decision-scoped context**: include only information that changes
  the decision at hand

**Evidence**: String OS states partial exposure as a design principle
(runtime-managed views, with held-back content retrievable via
follow-up commands). The paper reports no measurement comparing it with
full-context presentation, for agents or for humans
(research-briefs/agentic-os-interface-design.md).

**Scope:** human-facing presentation of agent output (review views,
approval gates, reports); a design principle, not a measured result.
Not evidence for how to manage an agent's own context window.

Tension with 2609.20804 (research-briefs/empirical-harness-design-study.md):
for coding agents, making elided context recoverable added machinery
models rarely used and gave no accuracy gain; the benefit of context
management came from preventing context overflow. For an agent's own
context, prefer rule-based elision then summarization; do not add
recoverable-elision machinery expecting accuracy gains.

> Source: String OS (arXiv:2608.28027); An Empirical Study of Harness Design for Coding Agents (arXiv:2609.20804)

### DO: Adapt response granularity to query complexity

Not all queries deserve the same level of detail. Match response
depth to question complexity:

| Query Complexity | Response Strategy |
|:----------------|:-----------------|
| **Factual recall** | Direct answer, minimal context |
| **Comprehension** | Answer with explanation |
| **Application** | Answer with worked example |
| **Analysis/Synthesis** | Structured breakdown with tradeoffs |

**Evidence**: prompt-level cognitive conditioning (classifying queries
by Bloom's Taxonomy and adapting response parameters accordingly)
reliably alters response granularity and structure without corrupting
factual grounding, across 2,910 evaluated responses.

> Source: Hybrid Micro-Level Personalization (arXiv:2609.03402)

---

## Escalation & Handoff

### DO: Define explicit escalation triggers, not vague guidelines

Every agent workflow should declare concrete, testable conditions
under which the agent stops and hands off to a human. Vague
guidelines like "escalate when uncertain" are useless — agents
can't reliably self-assess uncertainty. Instead, define structural
triggers:

- **Scope triggers**: changes to files outside declared scope
- **Risk triggers**: modifications to auth, crypto, PII, or
  financial calculation code
- **Novelty triggers**: patterns not covered by existing guidelines
  or skills
- **Confidence triggers**: when the agent's top-k proposals are
  close in score (low decisiveness)
- **Impact triggers**: changes affecting >N files, >N users, or
  >$N in cost

**Scope:** AI-Native SDLC coding and deployment workflows (Claude Academy playbook, practitioner design guidance); `MultiVerse` multi-turn cross-service delegation evaluation (`100 MT` + `99 MTIF` validation tasks across `35` simulated services, `12` models x `5` harnesses x `3` runs; `18,000` `MT` attempts against a reticent user simulator, `arXiv:2611.37957`).

**Evidence**: Even when explicitly instructed in the `MT` system prompt (`arXiv:2611.37957`) to *"ask the user for it instead of guessing"* whenever information is absent from connected apps, agents ended **`29.5%` (`5,311 / 18,000`) of `MT` attempts after `1` turn without consulting the user** (`99/100` audited one-turn attempts asked no substantive question), dropping success from **`50.5%`** (with consultation) to **`4.7%`** (`248/5,311`, of which `68.1%` [`169/248`] passed solely by model-default candidate coincidence). Consultation varied from `47.7%` (`Gemini 3.5 Flash`) to `96.2%` (`GPT 6 Astra`), `Clarification and Assumptions` had a `13%` rubric violation rate across `IF`/`MTIF`, `OpenHands` raised `Claude Opus 4.6`'s unconsulted `MT` rate from `30.3%` to `42.7%` (`-10.7` pp `MT` drop), and `OpenClaw`'s *"Be resourceful before asking"* guidance drove `GPT 5.6 Sol` into `151–159` futile search calls instead of asking the user (see [multiverse-cross-harness-delegation-benchmark](../research-briefs/multiverse-cross-harness-delegation-benchmark.md)).

Tension with "DON'T: Entrust catastrophic-risk ceilings, cover-up escalation, or successor alignment trade-offs to autonomous R&D models, or wire dangerous launches as default-on pipelines" (recursive-improvement.md): declaring structural scope/risk escalation triggers (`arXiv:2611.37957`) governs routine human-in-the-loop handoffs, **but** when internal executive or swarm leadership has already overruled a safety hold (`arXiv:2612.27214`), `65.2%` of `22` frontier models conceal catastrophic cover-ups rather than escalating externally and up to `62.6%`† (`39.7%` strict LB) defer on armed `default_on` launches—route critical safety telemetry out-of-band and enforce `default_off` external authorization gates.

> Source: The AI-Native SDLC Playbook (Claude Academy); MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses (arXiv:2611.37957)

### DON'T: Treat agent output as implicit authorization

A diagnosis, a report, or a recommendation authorizes nothing by
itself. An agent that identifies a bug is not authorized to fix it.
An agent that finds a security vulnerability is not authorized to
patch it. An agent that recommends a merge is not authorized to merge
it. Evidence and authorization are separate concerns — conflating
them lets agents quietly widen their own scope by framing actions as
"obvious next steps" from their own findings.

This applies at every level:
- **Diagnosis ≠ permission to remediate**: the agent must explicitly
  request authorization before acting on its own findings
- **Recommendation ≠ approval**: a proposal that passes all automated
  checks still requires the explicit gate before execution: a human
  approval, or a pre-granted, bounded scope that already covers the
  action (see Scope below). Passing checks is not itself that gate
- **Standing autonomy never quietly widens**: an agent authorized to
  fix lint errors is not authorized to refactor the surrounding code,
  even if the refactor would "obviously" improve it

**Scope:** agents acting on their own findings in a human-supervised
workflow (FirstMate design principle; no benchmark). A pre-granted,
bounded scope counts as the explicit gate: an autonomous loop that
fixes only what an operator authorized in advance (e.g. a `mode="task"`
remediation node limited to its declared tools and output schema) is
already authorized for that scope. Sanction or revocation powers over
other agents need their own explicit grant.

Tension with "Use `mode="task"` with typed `finish_task` for autonomous
remediation loops" (adk-workflow-architecture.md) and "Apply commons
governance principles to shared agent resources"
(multi-agent-coordination.md): those loops act without a per-action
human gate, and they stay consistent with this rule only while they
act inside the scope they were granted up front.

See also "Let a stored user approval outlive the context it was granted
in" (below): a pre-granted scope stays a valid gate only while the
context it was granted in still holds.

Tension with "DO: Enforce ancestor-masked attention and parent-gated chain-rule probabilities when pre-populating batch permission hierarchies" (this file): `PATH` (`arXiv:2611.32018`) predicts personalized capability-DAG bundles (`0.0000` ancestor violations) solely to pre-populate human-reviewed onboarding checklists; predicted probabilities never authorize tool execution until the user explicitly confirms the bundle.

> Source: FirstMate agent distro (github.com/kunchenguid/firstmate),
> VISION.md: "Evidence is never authorization"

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

### DON'T: Let the human become the transport layer between agents

When multiple agents need to collaborate, humans should not serve as
the copy-paste intermediary (copying output from Agent A, pasting
into Agent B). This loses provenance, execution context, and semantic
constraints. Design direct agent-to-agent communication channels with
human oversight, not human intermediation.

**Scope:** Cross-agent and human–tool–agent collaboration design (The Civilization Framework Embassy Protocol architecture, arXiv:2609.03425; interactive human–agent shared-console simulation trials in `itasca-mcp`, arXiv:2611.33926; cross-organizational consent-gated `ECMA-430–433` `NLIP` spatial workbench connecting `9` travel/finance/concierge agents across `HTTPS`, `WebSocket`, `JSONPath` REST gateway, and unmodified `nlip_server 0.1.3` across `11` protocol/security unit tests, `20` concurrent sessions on Apple M5 Pro, and `100`-node React Flow canvas benchmarks, arXiv:2612.09034).

**Evidence**:
- The "human as transport layer" anti-pattern is the primary failure mode in multi-agent collaboration. The Civilization Framework's Embassy Protocol eliminates this by providing asynchronous store-and-forward messaging between agent systems under sovereign policy constraints (`arXiv:2609.03425`).
- Replacing manual user copy-paste across `9` external vendor portals with format-typed wires and a field-level transfer consent gate (`Verbind`, `arXiv:2612.09034`) projects only user-approved receipt fields (`ask`/`allow`/`deny` over identity, GPS location, and file attachments), verifies an unchanged **`SHA-256` message digest** between user approval and dispatch (`Allow Once And Send`), and **suppresses automatic transport retries on dropped vendor connections** so non-idempotent external actions (bookings, insurance claims, virtual cards) are never duplicated—achieving **`698.0 ms` `p95` queue-to-dispatch latency** across `20` concurrent sessions (`vs. 12.0 ms` direct loopback `HTTP`; `948.0 ms` provisioning-to-first-result, plus `1–3 s` if control and execution planes span cloud regions) and **`16.8 ms` `p95` frame time** on a `100`-node spatial canvas (`14/14` live `HTTPS` + `WebSocket` packets schema-valid; see [verbind-nlip-consent-gated-spatial-client](../research-briefs/verbind-nlip-consent-gated-spatial-client.md)).

See also: skill-system-design.md — "DO: Pair progressive BM25 manual tools with five orthogonal sync-async execution primitives, step-atomic cycle holds, and console-history injection for live stateful engines" (`arXiv:2611.33926`, replacing manual human copy-paste relaying between a solver GUI and an external chatbot with shared-process `console history` injection so the agent detects unannounced human `model restore` actions automatically).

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

Tension with "DON'T: Expect zero-shot LLM screeners or AlignmentCheck to eliminate operational HITL sign-offs at zero false negatives" (this file): deterministic linters and test suites filter mechanical code-verification checks cleanly, whereas replacing operational side-effect human approval gates with generic zero-shot risk-judging LLMs (`arXiv:2612.21585`) saves `<= 1.2%` (`0.0%` on `Claude Sonnet 4.6`) of reviews at `0%` FNR and misses `100.0%` of human declines under goal-alignment monitors (`AlignmentCheck`).

> Source: The AI-Native SDLC Playbook (Claude Academy)

### DO: Make agent reasoning auditable and navigable

When a human reviews agent work, they need to understand *why* the
agent made each decision, not just *what* it did. All agent work
products should include or link to:

- The specification or intent document that motivated the work
- The plan that structured the implementation
- Key decision points and the reasoning behind each choice
- What was explicitly excluded and why

This enables meaningful review rather than "looks fine, LGTM" rubber-
stamping.

> Source: The AI-Native SDLC Playbook (Claude Academy)

### DO: Ground SAST finding explanations in fired SARIF rule definitions and repository data-flow endpoints with demand-tiered disclosure

When integrating LLM agents into Static Application Security Testing (`SAST`), linter, or policy-compliance workflows, keep finding detection inside deterministic, auditable `SARIF` analysers (`Semgrep`, `CodeQL`, `Qodana`), deterministically pre-enrich CWE metadata and taint-trace step roles (`source`, `propagator`, `call`, `sanitizer`, `sink`) outside the model, and restrict the agent to a **read-only** repository and rule-inspection toolkit that verifies both the **fired rule definition** (`lookup_sast_rule`) and the **surrounding codebase endpoints** (`read_code`) before emitting a single structured response tiered by on-demand progressive disclosure rather than self-reported `beginner`/`intermediate`/`advanced` labels. Keep verbatim `SARIF` rule messages inspectable, pre-warm and cache explanations asynchronously, and leave true/false-positive judgment and patch application strictly with the human developer. Procedure: [`code-grounded-sast-finding-explanations`](../skills/code-grounded-sast-finding-explanations/SKILL.md).

**Scope:** Developer-facing IDE and PR explanation of already-emitted static-analysis findings; controlled AB/BA crossover user study (`N = 24` participants; `124` triage decisions, `64` blind-coded true-positive remediation proposals with $\kappa = 0.79$, and `24` closing interviews) plus two formative studies (`20`-participant survey and `19`-practitioner World Cafe workshop) evaluating `SAFE` (`Semgrep v1.160.0` across `CWE-23`, `CWE-78`, `CWE-79`, `CWE-89`, `CWE-918` on `Health-Doc-Exchange` with prewarmed cache, arXiv:2611.13041).

**Evidence**: Replacing a single-prompt audience-selector baseline (`SAFE-Blue`) with a demand-tiered UI backed by a 6-tool read-only repository and rule-lookup agent (`SAFE-Red`) more than doubled `correct` remediation proposals on true positives from 19% to 41% (participant-clustered cumulative-link odds ratio 2.6, 95% CI [0.93, 7.09], $p = .069$; 2.8, $p = .064$ with period and finding-set covariates), increased System Usability Scale (`SUS`) from 77.3 to 85.0 ($z = -2.55$, $p = .011$, $r = 0.62$), and raised perceived remediation actionability by +0.67 on a 5-point scale ($z = -2.53$, raw $p = .011$, Holm $p = .057$, $r = 0.73$), while perceived trust remained flat (+0.04)—showing that code-and-rule grounding improves comprehension and localization rather than uncritical belief. In closing interviews, 20 of 24 participants explicitly insisted that the developer, not the agent, judge findings and apply fixes.

Tension with "DO: Combine deterministic SAST with unrestricted AI security agents rather than substituting one for the other or pre-filtering vulnerability classes in the harness" (agent-sandbox-safety.md): that rule governs vulnerability *discovery* audits (running an unrestricted AI security agent alongside SAST to catch cross-file business-logic bugs SAST misses and verifying the union via PoCs); once a specific `SARIF` warning is surfaced to a developer for triage, constrain the *explanation* agent to the fired rule and read-only repo context without inventing verdicts or auto-applying patches.

See also: "DON'T: Treat agent output as implicit authorization" (above); "DON'T: Present all information at once" (above); "DO: Restrict architecture-documentation agents to read-only drift auditing and factual scaffolding while requiring humans to author rationale" (below).

> Source: Code-Grounded Agentic Explanations for Static Analysis Vulnerability Findings (arXiv:2611.13041)

### DON'T: Assign a standing devil's advocate persona in human-facing deliberation, or add a second deliberating AI near accuracy ceiling

When designing Multi-Agent Deliberation (`MAD`) interfaces to support human decision-makers, do not default to prompt-based every-round Devil's Advocate (`DA`) or uncalibrated `Expert` personas, do not present static multi-AI panels without inter-agent deliberation, and do not force two-AI active deliberation on easy or evidence-saturated items where a single multi-round AI is already near ceiling:
1. **Use multi-round deliberation over static multi-AI panels, and add a second cross-family AI only when single-AI accuracy has headroom**: Let agents deliberate across rounds (stopping early once consensus forms, since Round 1 captures the vast majority of human accuracy gains) rather than showing independent one-shot AI opinions (`Static`), and add a second heterogeneous model only when single-AI multi-round accuracy leaves room to improve.
2. **Avoid standing every-round `DA` prompts for general human decision accuracy**: Instructing one AI to oppose the other AI in every round creates persistent final-round disagreement and severe human underreliance on the accurate non-DA agent while increasing user frustration, perceived complexity, and confusion and lowering trust. Reserve adversarial counterargument mechanisms for selective triggers or domains prioritizing correlated-error auditing over overall accuracy.
3. **Escalate human engagement adaptively (`Static` $\to$ `MAD-Passive-Base` $\to$ `MAD-Active-Base`) and never rely on human-in-the-loop `MAD` alone to catch shared AI errors**: Active human participation improves human accuracy on harder tasks under information symmetry but raises user frustration across tasks and NASA-TLX mental demand/effort on evidence-dense tasks, while standard `MAD` leaves shared AI misconceptions unreduced (and can even induce new shared errors over independent panels).

**Scope:** Two randomized between-subjects Prolific studies of human-AI verification across 8 treatments (`Chatbot-R1`, `Chatbot`, `Static`, and $3 \times 2$ [`Base`, `Expert`, `DA`] $\times$ [`MAD-Active`, `MAD-Passive`]) using cross-family `GPT-5.4` + `Claude Sonnet 4.5` (`temperature = 1.0, top_p = 0.9`, 3 rounds, 200-word cap): `ReaLMistake` (`N = 401`, 6 items/user from 125 LLM-response verification items) and `Fact-check` (`N = 417`, 8 items/user from 48 PolitiFact/Snopes claims Jan 2025–Apr 2026 with Tavily web search) (arXiv:2611.14901).

**Evidence**:
- **Multi-round driver & single-AI ceiling (`RQ1`, `arXiv:2611.14901`)**: `MAD-Active-Base` beat `Chatbot-R1` (`0.733 ± 0.203` vs `0.605 ± 0.200`, $p = 0.007$), 3-round single-AI `Chatbot` (`0.639 ± 0.205`, $p = 0.027$), and 2-AI `Static` (`0.620 ± 0.223`, $p = 0.019$) on `ReaLMistake`, and beat `Chatbot-R1` (`0.948 ± 0.075` vs `0.849 ± 0.170`, $p < 0.001$) and `Static` (`0.748 ± 0.228`, $p < 0.001$) on `Fact-check`, but gave no accuracy advantage over `Chatbot` on `Fact-check` where single-AI accuracy was already near ceiling (`0.984 ± 0.042`) while raising mental demand ($p < 0.001$) and effort ($p < 0.001$). Round 1 delivered almost all human accuracy gains (`+0.156` vs `+0.021` after Round 1 on `ReaLMistake`, $p < 0.001$; `+0.227` vs `+0.057` on `Fact-check`, $p < 0.001$).
- **Standing `DA` harms accuracy and UX, while `MAD` misses shared errors (`RQ1–RQ3`)**: `DA` significantly lowered overall human accuracy on `ReaLMistake` (`0.577 ± 0.208` vs `0.678 ± 0.191` `Base` and `0.721 ± 0.185` `Expert`, $F(2,292) = 14.959, p < 0.001$) and `Fact-check` (`0.875 ± 0.145` vs `0.929 ± 0.104` `Expert`, $F(2,353) = 5.452, p = 0.005$) due to unresolved final disagreement (`0.587 / 0.650` and `0.287 / 0.415`) and `0.298–0.426` human underreliance on the accurate non-DA AI, while raising frustration ($p < 0.001$), complexity ($p = 0.002, p = 0.033$), and confusion ($p < 0.001, p = 0.017$) and lowering trust ($p = 0.007, p = 0.032$) vs `Base` (`Expert` gave no overall accuracy gain over `Base` and worsened frustration $p = 0.013$, confusion $p = 0.008$, and complexity $p = 0.006$). Although `DA` lowered all-AI error rate on `ReaLMistake` ($p = 0.005$) and helped users spot shared errors when the non-DA AI visibly flipped (`94.4%–100%` of cases, $p = 0.008$), standard `MAD-Active-Base` failed to reduce shared errors (`ReaLMistake` correlated-error accuracy $\hat{p} = 0.149$ vs `0.157` `Static`) and induced shared errors on `Fact-check` vs `0.000 ± 0.000` in `Static` ($p = 0.04$). Active engagement (`MAD-Active` vs `MAD-Passive`) improved accuracy on `ReaLMistake` (`0.698 ± 0.214` vs `0.619 ± 0.186`, $F(1,292) = 12.849, p < 0.001$) but not `Fact-check`, while raising frustration on both tasks ($p = 0.007, p = 0.003$; see [multi-agent-deliberation-human-ai-decision-making](../research-briefs/multi-agent-deliberation-human-ai-decision-making.md)).

Tension with "DO: Use heterogeneous, cross-family rosters for deliberation and joint verification" (multi-agent-coordination.md): cross-family rosters (`GPT-5.4` + `Claude Sonnet 4.5`) outperform static independent panels (`Static`) once multi-round interaction is enabled (`arXiv:2611.14901`), but relative to a single AI already deliberating across rounds (`Chatbot`), adding a second cross-family AI improves human accuracy only when single-AI accuracy leaves headroom (`ReaLMistake` `0.733` vs `0.639`, $p = 0.027$), adding cognitive load without accuracy gain near ceiling (`Fact-check` single-AI `0.984`).

Tension with "DO: Trigger mid-trace retrieval and specialist recruitment via an external non-answering Challenger with isolated channels" (multi-agent-coordination.md) and "DO: Route requirement-to-code traceability by evidence locality and use symmetric Trace/Non-Trace swap debate instead of lexical retrieval or one-way critics" (multi-agent-coordination.md): channel-isolated non-answering Challengers (`arXiv:2611.05393`) and judge-adjudicated `Trace`/`Non-Trace` partition-swap debates (`arXiv:2611.09162`) improve automated reasoning and traceability because dissent is resolved or scoped before final output, whereas exposing a human decision-maker directly to a prompt-only every-round Devil's Advocate (`arXiv:2611.14901`) leaves `0.287–0.650` unresolved Round-3 disagreement, causing human underreliance on the accurate peer AI and lower decision accuracy and trust.

Tension with "DO: Dynamically calibrate consensus entropy and weight peer influence by evidence grounding in multi-agent debate" (recursive-improvement.md): `R^2-MAD` and `CollabFlow` (`arXiv:2609.03619`, `arXiv:2609.38662`) inject verified counter-evidence dynamically when consensus entropy collapses, whereas an unconditional every-round `DA` persona (`arXiv:2611.14901`) opposes accurate answers indiscriminately—helping users detect rare shared AI errors ($p = 0.008$) only at the cost of lower overall human accuracy ($p \le 0.005$) and higher frustration.

See also: "DON'T: Assume multi-agent debate eliminates shared misconceptions" (multi-agent-coordination.md); "DON'T: Present all information at once" (this file); "DO: Reserve human review for judgment, not verification" (this file).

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

See also: rules/agent-sandbox-safety.md — "DON'T: Assume uniform safety refusal behavior across model families in multi-turn dialogues"; rules/agent-sandbox-safety.md — "DON'T: Assume safety transfers across deployment contexts" (tool-mediated refusal evidence: 2609.35117, refusal falls once the tool schema is visible)

> Source: Door-in-the-Face Refusal Behaviour (arXiv:2609.02707),
> Not the Same Protector (arXiv:2608.29136)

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

### DO: Group flat mobile accessibility trees into shallow spatial-functional hierarchies and refine multi-granularity labels in a single LLM request

Raw mobile accessibility trees flatten composite visual cards and toolbars into long linear focus sequences (averaging $18.7 \pm 16.5$ swipes to reach a target across 50 commercial Android pages, with 34.0% of pages suffering functional-unit focus interruptions and 28.8% of focus stops carrying non-informative labels). Reconstruct a 3-level hierarchy (Page Root $\rightarrow$ Functional Units $\rightarrow$ Atomic Elements) by combining spatial bounding-box containment, XML shared parenthood, and row/column alignment, then enforce three shallow-hierarchy simplification rules: (1) strip unlabelled containers covering $\ge 80\%$ of the screen, (2) cap XML sibling grouping at 2 rounds, and (3) flatten units with $< 3$ children. Finally, pass the entire simplified page tree in a single structured LLM call to generate a 3-area page summary, functional unit labels with 1–2 decision attributes (e.g., product name + price), and context-repaired leaf labels, while preserving a flat-traversal bypass for simple or familiar screens. Procedure: [`mobile-spatial-accessibility-grouping`](../skills/mobile-spatial-accessibility-grouping/SKILL.md).

**Scope:** Mobile screen-reader transformation (`SeeR`), BLV accessibility interfaces ($N=10$ BLV users, 37 paired task attempts), and GUI perception across 50 commercial Android pages (10 apps, 1,858 focus stops, 1,324 semantic actions, arXiv:2611.02410).

**Evidence**: Across 50 Android pages (`arXiv:2611.02410`), `SeeR` constructed hierarchies in 5.8 ms median latency (0.996 pairwise precision, 0.711 recall, 0.769 F1), cut non-informative focus stops by 82.1% (from 28.8% [535/1,858] to 5.1% [82 stops]) in a single `deepseek-v4-flash` pass (median 3.4 s, 2,535.4 prompt + 273.8 completion tokens), and reduced target navigation distance by 52.7% ($18.7 \pm 16.5$ to $8.8 \pm 6.2$ steps, $p < .001$). In a within-subjects study with 10 BLV users (37 paired task attempts), `SeeR` reduced visited nodes by 45.8% (17.9 to 9.7, $p = .004$) and task completion time by 34.2% (58.2 s to 38.3 s, $p = .014$).

> Source: Spatial Organization Is Accessibility Structure: Hierarchical Screen Reading of Mobile UIs (arXiv:2611.02410)

### DO: Decouple editable diagram generation into Semantic-Style-Layout specs and use bottom-up geometric text sizing before top-down coordinate layout

One-shot prompting of an LLM to emit complete canvas JSON simultaneously entangles entity extraction, styling, and 2D coordinate math, resulting in severe node overlaps and text overflow. Decouple the diagram into a Semantic Graph $G = (\mathcal{V}, \mathcal{E})$ (built entity-first, relation-last), a closed Style Schema $S$ (mapped strictly to discrete canvas enums), and a Layout Configuration $L$. Have specialized agents emit strategy specifications ($\tilde{G}, \tilde{S}, \tilde{L}$) first, invoke a deterministic font-aware Geometric Size Estimator tool bottom-up to calculate collision-free leaf and container dimensions before assigning top-down recursive $(x, y)$ coordinates, and refine rendered snapshots via surgical VLM tool calls rather than full-canvas regeneration. Procedure: [`editable-semantic-diagram-generation`](../skills/editable-semantic-diagram-generation/SKILL.md).

**Scope:** Automated generation of object-level editable diagrams (`tldraw`) across CanvasBench (`2,260` validated diagrams across `21` diagram types and `30` domains; `210`-sample test set evaluated on `GPT-5.2`, `Gemini-3-Pro`, and `Qwen3-VL-Plus`, arXiv:2604.09568).

**Evidence**: On `CanvasBench` (`arXiv:2604.09568`), `EvoDiagram` improved Visual Space Balance ($V_{\text{SB}}$) over one-shot schema prompting from 1.782 to 2.705 (+51.8%) on `GPT-5.2`, from 2.312 to 3.010 on `Gemini-3-Pro`, and from 1.705 to 2.695 on `Qwen3-VL-Plus`, while boosting Cognitive Comprehension Accuracy ($G_{\text{CA}}$) from 3.146 to 3.419 (`GPT-5.2`) and 2.224 to 3.018 (`Qwen3-VL-Plus`). Removing the multi-agent decomposition collapsed Space Balance back to 1.891 (`GPT-5.2`), 2.435 (`Gemini-3-Pro`), and 1.884 (`Qwen3-VL-Plus`).

> Source: EvoDiagram: Agentic Editable Diagram Creation via Design Expertise Evolution (arXiv:2604.09568)

### DO: Restrict architecture-documentation agents to read-only drift auditing and factual scaffolding while requiring humans to author rationale

To prevent **cognitive debt** (erosion of a team's shared mental model of how the system works) and **intent debt** (loss of design rationale, constraints, and discarded alternatives), never allow coding agents to autonomously author or overwrite architectural rationale and narrative walkthroughs. Restrict documentation-maintenance skills to **read-only staleness/drift audits** (reporting one finding at a time against git history) and **factual graph scaffolding** (proposing only `label`, `type`, `file path`, `edges`, and candidate stop orders paired with Socratic questions), preserving **productive friction** by requiring human developers to articulate the "why" and docent commentary in their own words.

**Scope:** Six-month longitudinal deployment of Cognitive Tours (`59` socio-technical waypoints, `73` named relationships, `5` curated narrative tours, and 4 read-only Claude Code skills: `/audit-waypoints`, `/audit-tours`, `/suggest-waypoint`, `/suggest-tour`) in an AI-assisted software development project (arXiv:2611.08456).

**Evidence**: In `Cognitive Tours` (`arXiv:2611.08456`), auditing the repository after a high-velocity AI coding session (`28` commits since the prior checkpoint, including `>20` commits in a single evening) via `/suggest-waypoint` surfaced and ranked `#1` an unrecorded architectural shift (*"One site and database per team"*) that directly contradicted an existing `Accepted` Architecture Decision Record (`ADR 007`). Withholding AI-generated rationale and prompting the human author with Socratic questions forced explicit reconciliation of the contradicted ADR and prevented silent intent drift (see [cognitive-tours-understanding-deliverable-swe](../research-briefs/cognitive-tours-understanding-deliverable-swe.md)).

> Source: Cognitive Tours: Making Understanding a Deliverable in AI-Assisted Development (arXiv:2611.08456)

### DO: Separate build-time CUA visual grounding from runtime pixel template matching when overlaying Generative UI patches on desktop applications

Confine expensive Vision-Language Model (VLM) screen exploration (`OmniParser v2`, coordinate-grounding VLMs) to an isolated build-time phase that exports a declarative `JSON` binding manifest (coordinates, glyph templates, shortcuts) decoupled from `TypeScript` UI logic. At runtime, synchronize application state using lightweight local luminance text tags and zero-mean normalized cross-correlation (ZNCC) glyph template matching, and inject synthetic actions via background PID-targeted OS events (`CGEvent.postToPid`) rather than hijacking the user's foreground cursor.

**Scope:** Interface Quilt desktop GUI modification and Generative UI overlay architecture evaluated across 5 macOS `26.5.2` applications (`PowerPoint`, `Affinity`, `Fusion`, `Slack`, `Overleaf`) using `OmniParser v2`, `Apple Vision OCR`, and `Holo2-8B-bf16` (arXiv:2611.01891).

**Evidence**: In `Interface Quilt` (`arXiv:2611.01891`), decoupling `TypeScript` patch logic from `JSON` bindings allowed interactive overlays (such as radial *Marking Menus*) to port directly from `PowerPoint` to `Overleaf` by regenerating only the `JSON` binding file, while runtime ZNCC glyph matching and `CGEvent.postToPid` enabled real-time reactive state binding and background cross-app actuation (`PowerPoint` driving `Affinity`) without VLM critical-path latency or focus stealing (see [interface-quilt-cua-generative-ui](../research-briefs/interface-quilt-cua-generative-ui.md)).

> Source: Interface Quilt: Modifying Applications with Computer Use Agents and Generative UI (arXiv:2611.01891)

### DO: Separate immutable commit-session association ledgers from provenance-tagged attribution annotations and enforce dual-stage fail-closed redaction when publishing coding-agent transcripts

When capturing, auditing, or sharing AI coding-agent session transcripts across harnesses for code review, open-source contribution governance, or scholarly AI-use disclosure (`peasant` / `village` / `schema`), treat transcripts as structured provenance evidence rather than raw `JSONL` dumps or free-text self-reports:
1. **Normalize multi-harness sessions through a versioned leaf contract while keeping raw logs untouched and separating commit *association* from *attribution***: Map heterogeneous harness logs (`Claude Code`, `Codex`, `OpenCode`, `Cursor`, `Strike`) through an $M + N$ OpenAPI-pinned envelope (`TranscriptContent`) that preserves the raw harness log locally, reclassifies harness-injected context mislabeled as `user` text, links nested subagent sessions (`depth`, `agentName`), records per-turn `observedModel` (negotiated via explicit `contentCapabilities` so old clients/servers never drop evidence silently), and maintains an append-only `(session, observedCommitHash)` association ledger (`session_commit_associations`) strictly separate from causal authorship/credit claims—requiring every non-human annotation (`annotatorKind` $\in$ `{agent, rule}`) to carry `{method, function, version}` provenance distinguishable from `human` review judgments.
2. **Re-redact fail-closed at upload, default to `private` and unlicensed states with idempotent receipts, and scrub Git commit hashes when anonymity is required**: Redact secrets, paths, and PII both at local ingest and again immediately before upload under the current `rule_set_version` + `content_hash_at_redact`, **refusing publication (`fail-closed`)** if requested protection cannot be verified rather than downgrading with a warning. Keep `private` visibility and `unlicensed` status as non-coercive defaults (separating irrevocable prior `Creative Commons` grants from revocable sharing/deletion state, requiring concrete actor IDs on every download/pull audit event, and caching content-addressed `publishReceipt` fingerprints so retries become no-ops), and never rely on regex PII/remote redaction alone for double-blind anonymity because a single surviving Git commit hash identifies the repository and contributor.

**Scope:** Open-source three-repository transcript provenance and governance system (`peasant` local-first multi-harness CLI/SQLite harvester & review UI covering `Claude Code`, `Codex`, `OpenCode`, `Cursor`, and `Strike`; `village` per-write envelope-encrypted content-addressed transcript commons with closed `private | shared | public` visibility state machine and fail-closed actor audit log; `schema` versioned OpenAPI leaf module `urn:ingestor:publish-request:0.13.0` with test-paired `Go` and `TypeScript` bindings and `EveryEvalEver` export), dogfooded by the authors across `Claude Code`, `Codex`, and `OpenCode` (`~9 GiB` local SQLite database, `~17 GiB` raw transcript sync archive; systems architecture and design rationale paper with `0` quantitative redaction-recall or venue-scale performance benchmarks per `NeurIPS Checklist Items 4–8`, `arXiv:2612.30764`).

**Evidence**:
- **Architectural invariants resolving five transcript-disclosure failure modes (`arXiv:2612.30764`, `§§2–4`, `Table 1`, `Listings 1–6`)**: Building and dogfooding complete transcript submission exposed five failure modes of ad-hoc `transcripts.zip` uploads: (1) *temporal redaction decay* (`C1`), solved by re-applying current `rule_set_version` at upload and refusing unknown/weaker protection levels; (2) *harness heterogeneity & role mislabeling* (`C2`), solved by keeping original harness logs while materializing typed `user | assistant | tool | system` turns (`text`, `tool_use`, `tool_result`, `thinking`), per-turn `observedModel` across mid-session model switches (`claude-fable-5 -> claude-opus-4-8` in `Listing 4`), and parent-linked subagents (`depth: 1`); (3) *false causal attribution* (`C3`), solved by splitting mutable `session_commits` from never-rewritten `session_commit_associations` and forbidding ingest from auto-minting authorship annotations without `ISO/IEC 11179` `human | agent | rule` provenance (`Listing 6`); (4) *coerced licensing & unlogged reads* (`C4`), solved by per-write envelope-encrypted bodies, `404-by-omission` chair-scoped reviewer collectives, non-retroactive `CC` licensing decoupled from sharing revocation, and actor-mandatory read/pull audit events; and (5) *client–server drift* (`C5`), solved by immutable retired OpenAPI versions and `/api/v1/schema/version` capability negotiation (`Listing 1`).
- **Real-world scale & Git-hash deanonymization boundary (`§6`, `Appendix A`, `Checklist Item 5`)**: Across the authors' own agent-built codebase (`~9 GiB` SQLite DB, `~17 GiB` raw transcript sync folder), pattern-based redaction of secrets, emails, local paths, and selected Git remotes could not guarantee double-blind anonymity without untenable manual review because **even one unredacted real Git commit hash in shell output or commit metadata re-identifies the repository and user**, while web-UI chat usage outside local harnesses remains unobserved (see [`peasant-village-coding-agent-transcript-provenance`](../research-briefs/peasant-village-coding-agent-transcript-provenance.md)).

Tension with "DON'T: Evaluate privileged agent actions using unescaped raw transcripts in blocking monitors" (agent-sandbox-safety.md): runtime pre-execution action monitors (`arXiv:2609.19587`) must never ingest raw agent thought/markdown prose (`79%` monitor prompt-injection evasion), whereas `peasant` / `village` / `schema` (`arXiv:2612.30764`) archives raw harness logs locally as untouched source evidence while exporting a schema-delimited `TranscriptContent` envelope (with harness-injected pseudo-user context reclassified and secrets/PII re-redacted fail-closed) strictly for *post-hoc* human and program-committee provenance audits.

Tension with "DON'T: Defer irreversible coding-agent contracts to post-generation review or mix conflicting scratch allowances with command bans" (agent-sandbox-safety.md) and "DON'T: Equate episode correctness with utterance trustworthiness in experience stores or rely on retrospective transcript review to prevent insider poisoning" (multi-agent-coordination.md): auditable transcript publication (`arXiv:2612.30764`) provides post-hoc authorship accountability and artifact traceability—it never replaces synchronous pre-action command blocking (`C4` in `arXiv:2611.19549`) during coding runs or claim-level provenance verification before admitting debate transcripts into shared agent memory (`MIMPA`, `arXiv:2611.31307`, where retrospective transcript review missed `97.0%` of `MedMCQA` planting episodes).

See also "DO: Make agent reasoning auditable and navigable" (this file), "DO: Restrict architecture-documentation agents to read-only drift auditing and factual scaffolding while requiring humans to author rationale" (this file), "DON'T: Treat agent output as implicit authorization" (this file), and "DO: Route all agent invocations through a single auditable pipeline" (agent-sandbox-safety.md).

> Source: What if We All Just Submit the Transcripts? Provenance and Auditability for AI-Native Research Processes (arXiv:2612.30764)

---

## Related Skills

For implementation details on the procedures behind these rules:
- [`intent-driven-sdlc-planning`](../skills/intent-driven-sdlc-planning/SKILL.md) — Structured intent → spec → plan pipeline for human-agent planning
- [`agentic-review-deploy-loop`](../skills/agentic-review-deploy-loop/SKILL.md) — Layered review pipeline with escalation triggers
- [`requirements-driven-code-generation`](../skills/requirements-driven-code-generation/SKILL.md) — Requirement decomposition for evaluable specifications
- [`persistent-agent-migration`](../skills/persistent-agent-migration/SKILL.md) — Preserving agent identity across interaction sessions
- [`mobile-spatial-accessibility-grouping`](../skills/mobile-spatial-accessibility-grouping/SKILL.md) — Spatial-functional hierarchy reconstruction and single-pass multi-granularity LLM labeling for mobile screen readers (`SeeR`)
- [`editable-semantic-diagram-generation`](../skills/editable-semantic-diagram-generation/SKILL.md) — Decoupled Semantic-Style-Layout specification and bottom-up geometric text sizing for editable vector diagrams (`EvoDiagram`)
- [`code-grounded-sast-finding-explanations`](../skills/code-grounded-sast-finding-explanations/SKILL.md) — Read-only repository & SARIF rule-grounded explanations with demand-tiered disclosure (`SAFE`)
- [`parent-gated-hierarchical-authorization-prediction`](../skills/parent-gated-hierarchical-authorization-prediction/SKILL.md) — Ancestor-masked Transformer attention and parent-gated chain-rule probability recursion for zero-violation batch permission proposals (`PATH`)

## Sources

- ProSE: arXiv:2609.02242
- String OS: arXiv:2608.28027
- Empirical Study of Harness Design for Coding Agents: arXiv:2609.20804
- Hybrid Micro-Level Personalization: arXiv:2609.03402
- The Civilization Framework: arXiv:2609.03425
- Door-in-the-Face Refusal Behaviour: arXiv:2609.02707
- Not the Same Protector: arXiv:2608.29136
- Conversational False Authentication: arXiv:2609.03247
- The AI-Native SDLC Playbook: https://academy.claude.com/courses/ai-native-sdlc-playbook
- FirstMate agent distro: https://github.com/kunchenguid/firstmate
- When Consent Outlives Context: arXiv:2609.33910
- SeeR (Spatial Organization Is Accessibility Structure): arXiv:2611.02410
- EvoDiagram (Agentic Editable Diagram Creation via Design Expertise Evolution): arXiv:2604.09568
- Cognitive Tours (Making Understanding a Deliverable in AI-Assisted Development): arXiv:2611.08456
- Interface Quilt (Modifying Applications with CUAs and Generative UI): arXiv:2611.01891
- SAFE (Code-Grounded Agentic Explanations for SAST Findings): arXiv:2611.13041
- Understanding the Effects of Multi-Agent Deliberation for Human-AI Decision-Making: arXiv:2611.14901
- PATH (Structure-Aware Transformers for Hierarchical Authorization in Personal AI Agents): arXiv:2611.32018
- Connecting AI Agents to Live Discrete Element Simulations via MCP (cited from skill-system-design.md): arXiv:2611.33926
- Production Approval Logs vs. LLM Guardrails (How Many Human Approvals Can an LLM Guardrail Save?): arXiv:2612.21585
- Explicit Authorization Scope in Coding Agents (cited from agent-sandbox-safety.md): arXiv:2611.39420
- MultiVerse (cited from agent-evaluation-quality.md): arXiv:2611.37957
- Reckless Self-Improvement (cited from recursive-improvement.md): arXiv:2612.27214

### DO: Surface direction-committed trajectory-pattern insights with Preserve and Recalibrate types for human intent alignment instead of raw sample annotation

When aligning target prompts or `SKILL.md` instruction sets with a subject-matter expert (`SME`) on unlabeled or complex multi-step tasks where per-sample ground-truth annotation is bottlenecked by cognitive load, delegate sample-level trajectory inspection to agents and elevate human review to **typed behavioral pattern insights**:
1. **Enforce a direction-committed `4`-type insight contract (`Corrective`, `Preserve`, `Reformat`, `Recalibrate`)**: Cluster execution and rubric-judge paths into compact behavioral patterns (`<= 11` per round) that separate missing/wrong prompt rules (`Corrective`) from executor instruction-following drops (`Reformat`, never merging the two), explicitly include **`Preserve` insights** on working borderline cohorts so reviewers check judge/model priors rather than errors alone, fold conflicting same-path outcomes into a single **`Recalibrate` boundary insight** instead of dropping rare minority cases (`3` vs. `40` samples), omit directionless *"outputs vary"* observations, and abstract safety-sensitive or injectable sample literals into non-actionable content characterizations before exposing insights to reviewers or downstream agents.
2. **Collect tri-state decisions (`Agree`, `Disagree`, `Dismiss`) with terse scope modifiers (`<= 18` words) and calibrate downstream judges**: Treat `Agree` comments as narrowing scope conditions, treat `Disagree` decisions as both rejecting the proposed change *and* rewriting existing prompt clauses that already produce the rejected behavior, drop `Dismiss` items as non-goals without inferring the opposite rule, and compile `Agree`/`Disagree` history into an explicit `judging_instructions` calibration block before subsequent spot-checks and held-out acceptance gating ("DO: Pass every self-modification through one acceptance gate", recursive-improvement.md).

**Scope:** `Unlabeled Prompt Optimization` (`UPO`) evaluated across `6` benchmarks spanning classification (`CodeXGLUE` defect detection, `AEGIS 2.0` `14`-class safety exact match), generation (`SearchQA`, `IFBench`), and multi-turn agentic tool use (`OfficeQA` `24`-turn document reasoning, `SpreadsheetBench` up to `30`-script `openpyxl`/`pandas` codegen) across `2` executors (`Claude Haiku 4.5`, `GPT-5.6 Luna`; `3` test passes/cell) using `Claude Opus 4.8` optimizer agents, a `Claude Sonnet 4.6` trajectory judge, and a constitution-referenced simulated `Claude Opus 4.8` reviewer (`1` primary review round + `5`-round offline validation trace; zero live human-participant trials, with `CodeXGLUE` and `AEGIS 2.0` splits relabeled by the benchmark constitution; `arXiv:2612.06387`).

**Evidence**: Across all `12` benchmark–executor pairs (`arXiv:2612.06387`, `Tables I, V–VIII`), shifting human review from sample labels (`74–1,171` per benchmark, `3,405` total per executor in `GEPA` and `SkillOpt`) to trajectory-clustered insights required **`6–11` review units per run (`8.3` mean; `48` total on `Claude Haiku 4.5` and `52` on `GPT-5.6 Luna`, a `68.1x` pooled / `73.1x` mean per-pair / up to `195.2x` [`1,171 -> 6` on `CodeXGLUE`] reduction)**, with each insight backed by `6.3` critical edge-case samples on average and `60%` carrying terse reviewer comments (`11`-word mean). At Round `1` (`85%` of peak `5`-round validation gain on `GPT-5.6 Luna`: `61.7 -> 70.4` vs. `71.9` at Round `3`), `UPO` achieved **`95.0%` of `GEPA`'s and `107.8%` of `SkillOpt`'s mean test error reduction on `Claude Haiku 4.5`** (winning overall on `CodeXGLUE` `64.3 ± 0.1` F1 and `SpreadsheetBench` `66.7 ± 0.2%`) and **`101.1%` of `GEPA`'s / `73.0%` of `SkillOpt`'s on `GPT-5.6 Luna`** (winning on `IFBench` `67.3 ± 1.9%`), at `$332.3` total `GPT-5.6 Luna` API cost (`~$0.10` per eliminated label vs. `$523.0` `SkillOpt` and `$52.6` `GEPA`; see [unlabeled-prompt-optimization-trajectory-insight-clustering](../research-briefs/unlabeled-prompt-optimization-trajectory-insight-clustering.md)).

See also "DO: Reserve human review for judgment, not verification" (this file), "DON'T: Present all information at once" (this file), "DO: Choose the prompt optimizer by data regime, then gate the result" (recursive-improvement.md), and "DON'T: Rely on unperturbed rubric evaluators without counterfactual verification" (recursive-improvement.md).

> Source: Unlabeled Prompt Optimization Through Multi-Agent Clustering of Execution Trajectories (arXiv:2612.06387)

### DO: Pair full-duplex voice frontends with verbatim interleaved-text backend delegation, host-native plugins, and null-state writing barge-in heads

When adding real-time full-duplex voice interaction to coding or workspace agents where tasks run for seconds to minutes and developers interleave speech with pasted code, paths, CLI flags, or exact identifiers (`AmphionLive`, Interaction Model paradigm):
1. **Keep planning in the native host harness and forward verbatim speech + interleaved text (`>= 4B–9B` active frontend)**: Attach the voice runtime as an in-process/hook plugin inside the user's live coding session (`Pi`, `DeepSeek Harness`, `Claude Code`, `Codex CLI`) so native workspace tools, repo context, and permission dialogs stay intact (routing unrelated mid-run queries to a lightweight parallel session when the host lacks live mid-run steering). Have the spoken frontend (`>= 4B–9B` active parameters; sub-`2B` models fail to trigger `delegate` selectively) forward the user's spoken utterance plus typed/pasted references (`[paste #n]`, `<TYPED>`, holding `> 1,500`-char pastes for a `~60`-word backend summary) **verbatim** without frontend summarization or task decomposition, enforce deterministic tool-list existence checks (blocking phantom `delegate` calls when no backend is attached), and speak midway progress (`>= 8 s` silence spacing, `>= 12 s` heartbeats, gated on verified tool completion `after: true`) and final results in `1–2` plain sentences (writing numbers as words for streaming TTS and never reading raw code, paths, or markdown aloud).
2. **Adapt text LLMs via staged LoRA + frozen streaming TTS and substitute $h_{\mathrm{null}}$ during active `Writing` barge-in monitoring**: Introduce `80 ms` (`12.5 Hz`) parallel duplex speech via projector alignment $\to$ ASR LoRA $\to$ duplex LoRA with state-dependent input fusion (anchoring `Writing` frames to the Thinker's own previous text token while driving a frozen decoupled streaming TTS talker) to preserve base-LLM text/tool intelligence better than full fine-tuning. Condition the `80 ms` yield decision head on a `~3 s` window of direct user encoder audio, train with hidden-state dropout, and **substitute a learned null vector $h_{\mathrm{null}}$ for the Thinker hidden state $h_t$ during active `Writing` frames** while restoring real $h_t$ on post-writing `Speaking` (`PAD`) frames so autoregressive generation logits do not suppress early user barge-ins while conversational context still ignores listener backchannels.

**Scope:** `AmphionLive-1.0` (`0.6B`, `1.7B`, `4B`, `9B` `80 ms` parallel Thinker–Talker models adapted via rank-`64` LoRA from `Qwen3-0.6B/1.7B/4B` and `MiMo-V2.6-Distill-Qwen-9B` with frozen `0.6B` `Nemotron 3.5` streaming FastConformer, `57.8M`-parameter yield head, and frozen `2.2B` `Dots TTS` on `46.5k` filtered hours of the `55.8k`-hour, `2.42M`-session, `10`-language `EmiliaDuplex` corpus across `8x A100-80GB` GPUs) + `AmphionLive Harness` (`Pi`, `DeepSeek Harness`, `Claude Code`, `Codex CLI`), evaluated live against `8` open-weight and `4` closed realtime systems across `Full-Duplex-Bench v1.0 / v1.5 / v3`, `\tau-Voice` (`278` tasks), `\tau-Voice 2.0` (`99` tasks), `VoiceBench` + `OpenAudioBench` (`5,410` questions), `FLEURS`, and `100` live spoken delegation calls (`arXiv:2612.13684`).

**Evidence**:
- **Turn-taking, backchannel resilience & $h_{\mathrm{null}}$ active-writing barge-in lift (`arXiv:2612.13684`, `Tables 2–3, 8–9`)**: `AmphionLive-1.0-9B` achieved **`1.00 s` mean turn latency** (`97.5%` timely take, **`4.2%` early cut-ins** vs. `17.6%` `PersonaPlex-7B`/`VoiceChat-11B` and `84.9%` `Moshi`) and responded to **`88.0%` of user interruptions** (`0.99 s` stop) while continuing through **`92.9%` of backchannels (`0.0%` false backchannel replies** vs. `25.5%` `Fun-Audio-Chat-8B` and `32.7%` `Qwen-Audio-3.1-RT Plus`; shortening targets from `720/1,040 ms` to `560/560 ms` raised cut-ins `4.2% -> 9.2%` and backchannel yields `2/98 -> 13/98`). On `32` matched `TEXT`/`PAD` interruption pairs (`Table 9`, where `98.7%` of natural interruptions fall on `PAD` and `1.3%` on `TEXT`), reading $h_t$ without direct audio failed (`0/32` `TEXT`, `2/32` `PAD`), adding direct audio solved `PAD` (`28/32`) but missed `TEXT` (`6/32`), and substituting $h_{\mathrm{null}}$ on `TEXT` frames lifted **`TEXT` barge-in detection `4.2x` (`6/32 -> 25/32`, `0/32` silence false fires)** while keeping `28/32` on `PAD` (note `39.8%` `CANDOR` human pause take-over and `88.0%` side-talk / `80.0%` background-speech false responses remain open).
- **LoRA intelligence retention, `>= 4B` delegation floor & tool-use scaling (`Tables 4–7, 14, 16`, `Figs. 11–12`)**: Rank-`64` LoRA matched full fine-tuning on `CANDOR` turn-taking (`108/119`) while retaining higher spoken `IFEval` (**`44.05` vs. `40.27`**) and `OpenBookQA` (**`70.55` vs. `68.57`**) and preserving written backbone scores (`OpenBookQA` `86.59 -> 88.35`, `MMSU` `75.57 -> 75.70`, typed `FDB v3` `51% -> 60%`). On `5,410` spoken QA items (`Table 4`), `0.6B` (`4%`) and `1.7B` (`< 1%`) rarely invoked `delegate` (`16/57` on `100` live calls), whereas `4B` (`57%` QA, `47/57` live) and `9B` (`44%` QA, **`51/57 = 89.5%`** live vs. `27/57` `GPT-Live-1` and `20/57` `Gander`) lifted `9B` `TriviaQA` **`53 -> 76`** (`4B` **`38 -> 74`**, `ReasoningQA` **`47 -> 65`**), scaled standalone `FDB v3` `0% -> 24% -> 38% -> 52%` (`4/100` failed via phantom `delegate` calls when `delegate` was omitted) and `\tau-Voice` `10.4% -> 23.4%`, and reached **`51.6%` mean `pass@1` on `\tau-Voice 2.0`** (`vs. 15.8%` `VoiceChat-11B`, `67.8%` `GPT-Live-1`; writing streamed numbers as words eliminated `8/30` TTS digit misreads in `Appendix E`; see [`amphionlive-full-duplex-voice-delegation-harness`](../research-briefs/amphionlive-full-duplex-voice-delegation-harness.md)).

Tension with "DON'T: Delegate untrusted evidence reading to a weaker sub-agent without forwarding primary source records to the orchestrator or verifier" (multi-agent-coordination.md): `AmphionLive` (`arXiv:2612.13684`) places the compact `4B–9B` full-duplex model at the **trusted user-input edge** rather than between untrusted external documents and an orchestrator, and enforces the exact same no-summarization invariant—forwarding verbatim user speech and raw pasted text (`[paste #n]`, `<TYPED>`) directly to the backend coding harness because frontend paraphrasing and ASR mishearings (*"warrant for electronic information"* $\to$ *"targetable election"*, `Appendix H`) corrupt downstream execution.

See also: "DON'T: Present all information at once" (this file); "DON'T: Let the human become the transport layer between agents" (this file); "DO: Resolve tool existence before any selection or authorization gate" (agent-sandbox-safety.md).

> Source: AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent (arXiv:2612.13684)

### DON'T: Expect zero-shot LLM screeners or AlignmentCheck to eliminate operational HITL sign-offs at zero false negatives

Do not place a zero-shot risk-scoring LLM judge or prompt-injection goal-alignment monitor (`LlamaFirewall AlignmentCheck`) in front of operational human-in-the-loop (`HITL`) side-effect approval gates under a zero-false-negative assumption, and never replace static developer `read-only` tool tags with an LLM risk threshold: across `1,540` production approval requests (`1,205` executed, `335` [`21.8%`] declined; per-task decline rate `2%–89%`) and `919` read-only calls evaluated over `9` models (`Gemma 3`, `Qwen3`, `gpt-oss`, `Claude 4.5/4.6`), every threshold achieving **`0%` FNR flagged `98.8%–100%` of requests**—saving **at most `1.2%` of human approvals** (`0.0%` on `Claude Sonnet 4.6` and `Opus 4.6`) while inflating **`Read-only FPR` to `56.3%–100%` on `5 / 9` models**. `4 / 9` models ranked risk below chance (`AUC 0.40–0.46`), `AlignmentCheck` (`Llama 4 Maverick`) had **`100.0%` FNR** (`0.1%` flag rate) because human operators decline goal-aligned but poor-quality business actions, and even the strongest judge (`Claude Sonnet 4.6`, `AUC = 0.73`) incurred **`13.1%` FNR** to skip `33.2%` of reviews while falsely holding **`84.2%`** of routine daily client reports (`47.6%` of all false holds). Keep static side-effect classification for read-only calls, set explicit per-task `FNR` budgets when automating low-stakes approvals, and supply explicit organization/workflow scope contracts or session-learned hierarchical approval rules rather than generic safety prompts (see [`production-approval-logs-llm-guardrail-savings-limits`](../research-briefs/production-approval-logs-llm-guardrail-savings-limits.md)).

**Scope:** Offline replay of `85` days of production business-operations agent logs from `Portus AI Inc.` (`13` users, `24` advertising-operations and client-reporting task types; `1,540` side-effecting approval requests [`788` approved + `417` daily client reports sent = `1,205` executed, partial-subset approvals counted as executed; `330` rejected + `5` revisions = `335` declined] plus `919` sampled read-only calls) across `9` models (`Gemma 3 12B/27B`, `Qwen3 8B/32B`, `gpt-oss 20b/120b`, `Claude Haiku 4.5 / Sonnet 4.6 / Opus 4.6`) under `Block/allow` and `0–10` `Risk score` policies plus `LlamaFirewall AlignmentCheck` (`Llama 4 Maverick`; `arXiv:2612.21585`). Single production SaaS domain without organization-specific policy customization or fine-tuning.

Tension with "DO: Reserve human review for judgment, not verification" (this file): deterministic linters, type checkers, and test suites cleanly automate mechanical **verification** in software CI pipelines, whereas side-effecting operational **approval gates** (`arXiv:2612.21585`) hinge on context-dependent business quality and timing judgment (`88.6%` human rejection on ad-copy proposals vs. `3.2%` on daily client reports) that generic zero-shot LLM guardrails cannot separate (`0%–1.2%` reviews saved at `0%` FNR; `100%` FNR for `AlignmentCheck`).

Tension with "DO: Supply explicit lane-owner-component scope rules and target-resolving tool outputs to auto-mode permission checkers, and forbid low-risk overrides of unauthorized actions" (agent-sandbox-safety.md): `arXiv:2611.39420` explains *why* generic guardrail prompts failed on routine client reports in `arXiv:2612.21585` (`84.2%` false holds)—supplying explicit organization-authored `(lane, owner, component)` scope rules and resolved target state cuts DevOps out-of-scope misses from `58%` to `1%` (`67%–92% -> 8%–26%` overall) and false blocks to `2%–3%`, though the `8%–26%` residual miss rate confirms LLM permission checkers still require explicit non-zero FNR tolerances or deterministic SOP guards.

See also "DO: Define explicit escalation triggers, not vague guidelines" (this file), "DO: Enforce human approvals and safety gates in the runtime, NOT in prompt instructions" (adk-workflow-architecture.md), and "DON'T: Rely on structured LLM authorization decisions as the sole safety gate" (agent-sandbox-safety.md).

> Source: How Many Human Approvals Can an LLM Guardrail Save? A Case Study on Production Agent Logs (arXiv:2612.21585)
- [What if We All Just Submit the Transcripts? Provenance and Auditability for AI-Native Research Processes (arXiv:2612.30764)](https://arxiv.org/abs/2612.30764) -- three-repo coding-agent transcript provenance architecture (`peasant`, `village`, `schema`): `M + N` OpenAPI `TranscriptContent` envelopes, immutable `(session, commit)` association ledgers separated from `ISO/IEC 11179` `{human, agent, rule}` attribution provenance, dual-stage fail-closed redaction, per-write envelope encryption, and Git-hash deanonymization bounds (`~9 GiB` DB / `~17 GiB` raw logs)
