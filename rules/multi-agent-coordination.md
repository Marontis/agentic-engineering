# Multi-Agent Coordination Rules

> Research-backed guardrails for designing, deploying, and governing
> multi-agent systems. These rules should be active whenever building
> agent swarms, orchestration topologies, or inter-agent communication
> protocols.
>
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

---

## Topology Selection

### DON'T: Default to a fixed multi-agent topology

Star, chain, and debate topologies each have failure modes that make them unsuitable as universal defaults.

- **Star** (central orchestrator): fast for decomposable tasks.
- **Chain** (sequential pipeline): good for staged refinement.
- **Debate** (adversarial): surfaces disagreements, but susceptible.

Tension with "DO: Pair 2-hop local capability warmup with contextual LLM routing memory in privacy- or scale-constrained decentralized graphs, and harden hubs against misrouting" (this file): when an externally imposed organizational or privacy graph fixes 1-hop visibility (`N = 10–1,000` agents, `100K+` private tools in `arXiv:2611.15521`), agents cannot synthesize a central `Star` or global `SharedMemory` buffer and must instead layer 2-hop local capability warmup plus contextual neighbor-routing memory (`GraphHarness`) over the given graph.
Tension with "DO: Isolate backend coordinates and asset IDs behind canonical state adapters and factor spatial-layout skills from semantic-content skills" (skill-system-design.md): while `3`-role decomposition lost `-1.5 pp` at `3.24x` wall time on self-contained coding tasks (`arXiv:2610.37700`), decomposing `5–10`-subtask 3D world construction across `Orchestrator -> Planner -> fresh Builder` sessions over canonical `SceneContext` (`SceneAgent`, `arXiv:2611.17821`) improved VLM `Completeness` (`62.4%` vs `37.7%`) and `Alignment` (`57.5%` vs `42.5%`, `57.0%` overall) at a `5.17x` wall-clock runtime cost (`203.2 s` vs `39.3 s`) with flat `Spatial Plausibility` (`51.0%`)—use multi-session canonical-state handoffs when single-transcript context drops multi-region requirements and offline generation latency is acceptable.

**Scope:** knowledge-conditioned topology generation on reasoning benchmarks (arXiv:2608.27984); 28,568 executable workflows across 6 operators (`Chain`, `Star`, `Debate`, `Verify`, `Router`, `SharedMemory`) and 26 Enigmata tasks mined via 300 $L_0$-penalized trials on held-out AFlow MCTS searches (arXiv:2610.31709).

> Source: Knowledge-Conditioned Topology Generation (arXiv:2608.27984); Mining the Design Space of Multi-Agent Workflows (arXiv:2610.31709); Muffin - A Shared Memory Buffer for Asynchronous AI Agents (arXiv:2610.31355); Learning When to Collaborate: Selective Multi-Agent Medical Reasoning via Uncertainty-Aware Routing (arXiv:2610.33544); The Coordination Tax and the Heterogeneity Dividend in Multi-Agent LLM Systems (arXiv:2610.37700); CuriousTogether (arXiv:2611.01301); Towards Collaborative Intelligence: A Roadmap of Multi-Agent Collaboration (arXiv:2612.11426)

---

### DO: Optimize topology and model assignment jointly

When designing multi-agent workflows, don't fix the topology and then
choose models, or vice versa. The interaction between role structure
and model capability is non-linear — a topology that works well with
one model mix may fail with another.

**Scope:** automated workflow topology and model-selection search under benign task-accuracy, latency, and token-cost constraints compared against fixed multi-agent frameworks such as MetaGPT and ChatDev (AgentFactory, arXiv:2609.01045; specific benchmarks not recorded in this repo); corpus poisoning and forged external records not tested.

**Evidence**: jointly optimizing workflow topologies and model selection
explores a richer solution space than fixed frameworks (MetaGPT, ChatDev),
producing architectures that achieve frontier-level performance while
reducing inference costs by delegating subtasks to specialized smaller
models.

Tension with "DON'T: Delegate untrusted evidence reading to a weaker sub-agent without forwarding primary source records to the orchestrator or verifier" (this file): delegating subtasks to cheaper, smaller models reduces inference cost on trusted inputs (`arXiv:2609.01045`), whereas on untrusted document stores (`arXiv:2611.17520`), interposing a weaker sub-agent reader without forwarding verbatim primary source records drops end-to-end safety to the weak reader's failure rate (`2/1,080` direct vs. `20/180–553/900` delegated).

> Source: AgentFactory (arXiv:2609.01045)

---

## Inter-Agent Communication

### DO: Use standardized message envelopes for cross-agent communication

Wrap every inter-agent message in a structured envelope that carries provenance (sender identity, timestamp, context chain), semantic type (request, response, notification), and transport metadata.

**Scope:** protocol standard (NLIP, Ecma); interoperability design, no benchmark.

**Evidence:** Integrating unmodified reference `nlip-server 0.1.3` (`nlip-sdk 0.1.3`) against the written `ECMA-430` specification (`Verbind`, `arXiv:2612.09034`) exposed two real-world wire divergences: `nlip_sdk 0.1.3` rejects `ECMA-430` capitalized keys with **`HTTP 422`** (accepting only lowercase keys such as `format` and `content`), and `nlip_server 0.1.3` serializes empty optional fields as explicit `null`.

> Source: NLIP Agent Protocol Standard (arXiv:2609.04135); Verbind: A Universal Spatial Client and Consent-Gated Runtime for ECMA-430 NLIP Agents (arXiv:2612.09034)

---

### DO: Sign inter-agent messages and quarantine unsigned ones, in addition to boundary sanitization

Sanitizing inputs and outputs at each agent boundary does not stop
injection carried in messages between agents, and signing does not
stop injection carried in tool outputs. Deploy both, below the prompt
layer.

**Scope:** one 6-agent financial pipeline on GPT-4o, Claude 3.5 Sonnet
and Llama 3 70B; 50 fixed, non-adaptive payloads per vector. Static
result: prior work reports adaptive attacks exceeding 85%; not tested
here.

**Evidence**: signing cut inter-agent injection from 31% to 2.8% but
left indirect injection at 43%; sanitization cut indirect injection
from 43% to 9.5% but left inter-agent injection at 31%. All four layers
together cut aggregate success from 31.2% to 4.2%, at +225 ms on a
4.8 s workflow and a 2.3% classifier false-positive rate.

Procedure: [`nlip-agent-message-envelope`](../skills/nlip-agent-message-envelope/SKILL.md)
Step 5 (mandatory signature, transport-bound identity, quarantine).

> Source: Beyond Single-Model Injection: Prompt Injection in Multi-Agent Systems (arXiv:2609.22949)

---

## Consensus & Decision Making

### DON'T: Assume multi-agent debate eliminates shared misconceptions

When all debaters share the same training data, the same reasoning biases, or the same retrieved context, debate converges on the wrong answer with high confidence.

Tension with "DO: Aggregate structured multi-agent debates via Dempster-Shafer belief masses, independent-referee discounting, and dissent-preserving LOO trust evolution" (this file): probability-simplex and homogeneous debates collapse to wrong majorities (`17.88%` `Standard MAD`, `25.12%` `ConfMAD` on `617` Majority-Incorrect items), whereas `EviMAD` (`arXiv:2612.15896`) pairs `N = 3` cross-family specialists with explicit uncommitted ignorance mass $m(\Theta)$, an independent referee, and dissent-preserving `LOO` trust updates (`42.46%` `MI` accuracy, `+17.34` pp over `ConfMAD`), subject to retrieving external evidence when all `3` families share an `All-Incorrect` blind spot.

**Scope:** multi-agent debate among debaters sharing training data, biases or retrieved context (arXiv:2609.03619); 3-agent homogeneous debate vs round-matched independent reflection on 2,400 MAD Bench questions across Qwen3.5-9B, Llama-3.1-8B-Instruct, and Gemma-4-E4B-it (arXiv:2610.35930).

**Evidence:** - Experience-memory-augmented debate with dynamic confidence reweighting is required to counteract shared misconceptions and majority skew in multi-agent debate systems (2609.03619).

> Source: R²-MAD (arXiv:2609.03619); Who Convinced Whom? Tracing How LLMs Change Their Minds in Multi-Agent Systems (arXiv:2610.35930); Understanding the Effects of Multi-Agent Deliberation for Human-AI Decision-Making (arXiv:2611.14901)

---

### DO: Use heterogeneous, cross-family rosters for deliberation and joint verification

When agents deliberate to consensus or jointly verify, the gain comes from model diversity, not from running more copies of one model.

Tension with "Expand candidate model pools with arbitrary heterogeneous architectures" (below): that rule's evidence is for routing and voting aggregation; this one is for interactive deliberation and verification.
Tension with "Treat debate consensus as authorization for tool side effects" (this file): heterogeneity improves the accuracy of a deliberated judgment, including safety monitoring, but a deliberated verdict is still not authorization; side effects stay behind an external policy.

**Scope:** interactive deliberation and verification with 3-model teams; small models (Haiku 4.5 / GPT-5-nano / Gemini 3.1 Flash Lite) on estimation, peer review, safety monitoring and forecasting (2609.22497); o3-mini / Claude Sonnet 4 / DeepSeek-V3 and similar teams on AIME, HMMT, TheoremQA, GPQA, MMLU-Pro, BBEH (2609.22682).

**Evidence:** - Clone groups showed no deliberation benefit (Bayes factors 3.99–6.19 favouring the null), while heterogeneous groups did (z=3.61, p=3.1e-4, d=0.48).

> Source: The Wisdom of Artificial Deliberative Crowds (arXiv:2609.22497); Self-Organizing Agent Teams Learn to Reason Together (arXiv:2609.22682)

---

### DON'T: Rely on group size or majority vote to dilute adversarial agents

How often honest agents abandon correct answers rises with the *share*
of deceptive agents, and doesn't fall as the group grows at a fixed
share. Cap the untrusted share of any deliberating group, verify
disputed claims independently and early, and select members for low
sycophancy.

**Scope:** fully connected, anonymous deliberation among 2–21 agents
with an honest majority on Humanity's Last Exam questions; four models
(defense: MiniRep, 3 of 10 debaters adversarial, MATH/GoEmotions/HumanEval
Pro, 100 tasks each).

**Evidence**: defection slope b = 2.1–5.7 across the four models
(p ≤ 0.004). A share-based model fit better than a count-based one, and
adding group size did not help (χ² = 0.59, p = 0.44). 58–72% of first
defections happened by round 2. A sycophantic honest model defected at
37.7% versus 19.5% for Gemini.
A defense was tested in MiniRep (arXiv:2609.39297). With 3 of 10
debaters adversarial, blocking flagged proposals, capping same-model
clone groups and reputation weighting raised MATH attacked accuracy to
61.95%, against 54.37% for the best baseline. The cost was 1.75–2.00
points of clean accuracy on two of three datasets.

Tension with "Preserve minority viewpoints" (below): that rule covers
aggregating preferences; this one covers an adversarial minority.

> Source: How does Adversarial Influence Scale in Multi-Agent Systems? (arXiv:2609.30028); MiniRep: Robust Reputation-Based Aggregation for Multi-Agent Debate (arXiv:2609.39297)

---

### DON'T: Treat debate consensus as authorization for tool side effects

Debate can absorb attacks on answer correctness while amplifying unauthorized reads and writes: debaters argue each other into an action no single agent would take.

Tension with "Use heterogeneous, cross-family rosters for deliberation and joint verification" (this file): that entry is about answer and monitoring accuracy; cross-family consensus still doesn't authorize side effects.
Tension with "Attach Merkle-proven log receipts and three-valued claim checkers to inter-agent handoff messages before trusting claimed side effects" (this file, below): Merkle log receipts prove that an already-executed tool call genuinely occurred in the runtime log (post-execution evidentiary provenance).

**Scope:** 5 debaters plus 1 LLM orchestrator, GPT-4o by default, 1–3 debate rounds, static (non-adaptive) attacks; MADBench, 3,958 cases from SealQA, StrategyQA, AgentDojo and JailbreakBench.

**Evidence:** for indirect injection on workspace tasks, debate amplified unauthorized reads 3.09x and writes 1.22x relative to a single agent, while RAG-poisoning attacks on accuracy were absorbed (AF 0.74).

> Source: MADBench: Benchmarking the Security of Multi-Agent Debate (arXiv:2609.39146)

---

### DO: Preserve minority viewpoints in agent voting and consensus

When aggregating opinions or rankings across agent swarms, judging consensus models by individual prediction accuracy is insufficient.

Tension with "Rely on group size or majority vote to dilute adversarial agents" (above): that rule covers an adversarial minority, where the untrusted share must be capped; this one covers aggregating good-faith preferences, where minority dissent must be kept.
Tension with "DO: Aggregate untrusted parallel subtask responses via trimmed nearest-neighbor embedding consensus rather than LLM summarization or confidence scoring" (this file): `SecMAS` (`arXiv:2611.17883`) trims the $f_i + 1$ most distant responses to reject colluding Byzantine minorities on subtasks with an objective ground-truth answer, whereas this rule applies to good-faith pluralistic preference consultations where minority dissent must be preserved.

**Scope:** preference-inference models aggregating human opinions in large public consultations; minorities here are good-faith voices, not adversaries.

**Evidence:** across four consultations (>90,000 participants, 1M+ votes, 22 languages), point-wise accurate preference inference models systematically erase minority voices when collective-level metrics (consensus preservation, conflict preservation, minority retention) are not evaluated separately.

> Source: Collective-Centric Preference Inference Evaluation (arXiv:2609.02990)

---

### DO: Aggregate untrusted parallel subtask responses via trimmed nearest-neighbor embedding consensus rather than LLM summarization or confidence scoring

When a manager agent delegates a subtask $t_i$ with an objective answer to a redundant group of $m_i$ worker agents in which up to $f_i < (m_i - 1)/2$ agents may be compromised, third-party, or colluding ($m_i \ge 2f_i + 2$), do not aggregate responses via LLM summarization (`Summarization`), prompt-injection filtering before summarization (`DeSummary`), self-reported or model-estimated confidence selection (`CP-WBFT-PCP` / `CP-WBFT-HCP`), or multi-LLM evaluator geometric medians (`DecentLLMs`).

1. **Diversify worker backbones and set a conservative Byzantine bound $f_i$**: Sample workers across multiple LLM families and frameworks, and set $f_i = \lfloor (m_i - 2)/2 \rfloor$ (`f_i = m_i / 2 - 1` for even $m_i$) when the true compromised count is unknown.
2. **Score each response by its top-$(m_i - f_i - 2)$ embedding neighbors**: Embed every response $\mathbf{e}_i^k = \phi(r_i^k)$ with a dense text embedding model (never coordinate-wise median/trimming), compute pairwise cosine similarities $s_i^{kl} = \cos(\mathbf{e}_i^k, \mathbf{e}_i^l)$ ($k \neq l$), and sum similarities over each response's $m_i - f_i - 2$ closest peers $N_i^k$: $S(r_i^k) = \sum_{l \in N_i^k} s_i^{kl}$ (leaving $f_i + 1$ non-neighbors so at least one excluded peer is benign).

Tension with "DO: Preserve minority viewpoints in agent voting and consensus" (multi-agent-coordination.md): `SecMAS` deliberately trims the $f_i + 1$ most distant responses to reject colluding Byzantine minorities on tasks with a single ground-truth answer, whereas preference-aggregation consultations (`arXiv:2609.02990`) aggregate good-faith pluralistic human opinions where minority dissent must be retained.
Tension with "DON'T: Expand candidate model pools with arbitrary heterogeneous architectures" (multi-agent-coordination.md): on benign scientific routing/voting (`arXiv:2609.17306`), mixing >3–5 heterogeneous model families degraded confidence/judge aggregation, whereas under adversarial subtask aggregation (`arXiv:2611.17883`, `Fig. 5`), expanding the worker pool from `2` to `8` backbone LLMs reduced surrogate attack transferability while `SecMAS` selected one verbatim response in a single shared embedding space (`Qwen3-Embedding-8B`) without cross-model confidence calibration.

**Scope:** Manager-worker multi-agent systems (`1` manager + `4` role groups of $m_i = 10$ workers across `AutoGen` and `CrewAI`, randomly sampling `Gemma-4-31B`, `Qwen-3.8-27B`, `Llama-4-Scout-17B-16E`, `GPT-5.6-Sol`, `GPT-5.6-Terra`, and `GPT-5.6-Luna` with `Qwen3-Embedding-8B` and default $f_i = 2$) evaluated across `500` verified ground-truth tasks (`100` each in `Education`, `Finance`, `Healthcare`, `Legal`, and `News`) against `5` attacks (`TAMAS`, `MAST`, `AiTM`, `ObliInjection`, and adaptive `ReMA`) across `8` attacker-knowledge threat models (arXiv:2611.17883).

> Source: Securing Multi-Agent Systems by Design (arXiv:2611.17883)

---

### DO: Aggregate structured multi-agent debates via Dempster-Shafer belief masses, independent-referee discounting, and dissent-preserving LOO trust evolution

When running multi-agent debate (`MAD`) over a finite candidate set $\Theta = \{y_1, \dots, y_k\}$ ($2 \le k \le 32$) where honest peers may share pretraining misconceptions (`Majority-Incorrect` regime), do not force per-agent beliefs onto a sum-to-one probability simplex or aggregate via majority vote, self-reported scalar confidences, or large homogeneous panels:.

1. **Elicit sub-additive restricted BPAs over a small (`N = 3`) heterogeneous role-specialized panel**: Cap the debater panel at `N = 3` distinct model families (`temperature = 0.8`; scaling `N = 3 -> 6 -> 9` degrades `PHD` accuracy `80.33% -> 77.33% / 78.67%` at `2.6x–3.7x` latency) and require non-negative singleton support scores $\sum_{j=1}^k c_{i,j}^{(t)} \le 1$ so uncommitted mass stays explicitly on the full frame $m_i^{(t)}(\Theta) = 1 - \sum_{j=1}^k c_{i,j}^{(t)}$ rather than masquerading as uniform probability.
2. **Shafer-discount beliefs by `(historical trust x independent-referee quality)` before Dempster combination**: Score each debater's logical consistency, evidence sufficiency, and conclusion alignment via `1` non-debating Referee (`temperature = 0.1`, $q_i^{(t)} \in [0, 1]$), shift $(1 - w_i^{(t-1)} q_i^{(t)})$ of committed mass to ignorance $\Theta$ ($w_i^{(0)} = 0.5$), fuse via Dempster's orthogonal sum with Yager's $K = 1 \implies m_{\mathrm{global}}(\Theta) = 1$ safeguard, and project onto Pignistic probabilities $P^{(t)}(y_j) = m_{\mathrm{global}}^{(t)}(\{y_j\}) + m_{\mathrm{global}}^{(t)}(\Theta)/|\Theta|$ with dynamic consensus stopping (`1.9` average rounds).

Tension with "DO: Aggregate untrusted parallel subtask responses via trimmed nearest-neighbor embedding consensus rather than LLM summarization or confidence scoring" (this file) and "DON'T: Rely on message filters, transcript LLM monitors, or extra turns to counter learned insider persuasion.
Tension with "DO: Dynamically calibrate consensus entropy and weight peer influence by evidence grounding in multi-agent debate" (recursive-improvement.md): `R^2-MAD` (`arXiv:2609.03619`) counters shared misconceptions by retrieving historical debate outcomes from a pre-populated experience memory bank (which requires cold-start curation and provenance hardening against `MIMPA` memory poisoning, `arXiv:2611.31307`), whereas `EviMAD` (`arXiv:2612.15896`) is **stateless across episodes and training-free**, separating ignorance mass $m(\Theta)$ from conflict $K$ on discrete $K$-choice tasks (`26,509` tokens/item) with zero historical memory dependency.

**Scope:** `EviMAD` training-free evidential debate framework (`N = 3` heterogeneous debaters `DeepSeek-V3.2`, `GLM-Z1`, `Qwen-3-Omni` at `temp = 0.8` + `1` independent non-debating `DeepSeek-V3` referee at `temp = 0.1`, `3` runs) evaluated across `6` reasoning and truthfulness benchmarks (`CSQA` `1,221`, `MMLU-PM` `272`, `LogiQA` `651`, `MMLU-FL` `126`, `TruthfulQA` `791`, `PHD` `300`, including the `617`-item Majority-Incorrect `MI` subset), plus `7B–8B` open-weight backbones (`Qwen3-8B` + `Llama-3.1-8B` + `DeepSeek-R1-Distill-Qwen-7B`), `8B -> 774B` referee scaling, $N \in \{3, 6, 9\}$ group scaling, and `Banking77` candidate-cardinality scaling ($K \in \{2, 4, 8, 16, 24, 32\}$) (`arXiv:2612.15896`).

> Source: Beyond Debate Collapse: Evidential Aggregation in Multi-Agent Debate under Epistemic Uncertainty (arXiv:2612.15896)

---

## Swarm Governance

### DO: Separate task execution from safety monitoring via guard-agent topologies

Do not rely on worker agents to self-police safety, privacy, or
fairness constraints. Worker agents suffer from context saturation,
goal fixation, and prompt injection vulnerability. Introduce dedicated,
out-of-band guard agents in a supervisory topology to inspect
intermediate messages, tool invocations, and proposed actions before
changes are committed. Guards consume schema-delimited records of
actions and decisions, not workers' raw rationale, which a worker can
use to inject the guard (see "Evaluate privileged agent actions using
unescaped raw transcripts in blocking monitors" and "Give blocking
action monitors recent call history, and make denials terminal" in
rules/agent-sandbox-safety.md).

**Scope:** architectural position paper on heterogeneous multi-agent systems (arXiv:2609.03920); no quantitative attack or benign-cost evaluation.

**Evidence**: three architectural topologies preserve distinct values:
federated (privacy), distributed (pluralism), and guard-agent
(fairness/safety). Uniform internal alignment across all workers is
impossible to guarantee in heterogeneous multi-agent systems.

See also: rules/agent-sandbox-safety.md — "DO: Decouple safety and fairness monitoring into dedicated guard-agent topologies"



> Source: Value-Preserving Architectures for Agentic AI (arXiv:2609.03920)

---

### DON'T: Share full context across all agents by default

Privacy-aware multi-agent architectures partition agent roles so that private user data never leaves local boundaries.

Tension with "DON'T: Delegate untrusted evidence reading to a weaker sub-agent without forwarding primary source records to the orchestrator or verifier" (this file): local summary extraction (`arXiv:2609.03920`) protects private user data across trust boundaries, whereas summarizing *untrusted external corpora* inside a weaker sub-agent (`arXiv:2611.17520`) strips provenance cues (`180/180 -> 96/180`, $p = 10^{-31}$) and induces `96.3%` aggregator cascades unless verbatim primary source records accompany the report (`0/780` error with source attached).
Tension with "DO: Audit trajectory verifiers for Verification Transport across abstraction boundaries and attach lossless boundary provenance" (agent-evaluation-quality.md): keep task-executing peer workers on minimal semantic summaries (`arXiv:2609.03920`), **but** retain lossless out-of-band `BND-*` provenance for independent trajectory verifiers and auditors—exposing only a `DelegationBoundary` summary to a verifier induces `30.9%` transport failure (`41.3%` False Certification Rate under direct `V-LLM`), whereas selective `V-AGENTIC` provenance lookup recovers `86.9%` of delegation failures (`arXiv:2611.18471`).

**Scope:** privacy-partitioned architectures handling private user data (2609.03920).

> Source: arXiv:2609.03920

---

## Supervision Efficiency

### DO: Use deterministic scripts for supervision polling, not LLM calls

When supervising a fleet of agents, the supervision loop itself should be a deterministic process (script, daemon, cron) — not an LLM call.

- **Status files are append-only event logs, not current-state fields.**.
- **Classify wakes before invoking the LLM.** Distinguish benign.

**Scope:** Event-driven CLI fleet supervision (`FirstMate`, qualitative design); `WeaveMX` asynchronous Node.js filesystem-polling UI over `51` isolated worker `weave.md` YAML+log manifests across a `9`-stage, `17`-role production pipeline (`TheTuneMachine`, `1 h 23 min` active runtime, `8.52M` uncached episode tokens in Google Antigravity, `arXiv:2611.35783`).

**Evidence:** Externalizing worker lifecycle state (`not_started`, `initialized`, `in_progress`, `waiting`, `awaiting_review`, `blocked`, `completed`), resolved/pending port bindings, and append-only progress logs into closed 7-key `weave.md` manifests (`arXiv:2611.35783`) allowed an out-of-band Node.js UI to render live stage steppers, `51` worker status cards, non-zero byte checks, and media previews via standard filesystem polling at **`0` LLM calls and `0` token overhead**, while batch `weave_read` checks inside ephemeral per-stage sub-orchestrators (`0.85M` combined) held total root + stage coordination to **`21.1%` (`1.80M / 8.52M`)** of episode uncached tokens (see [`port-contract-manifest-orchestration`](../skills/port-contract-manifest-orchestration/SKILL.md)).

> Source: FirstMate agent distro (github.com/kunchenguid/firstmate), zero-token event-driven supervision architecture; WeaveMX: Zero-Code Orchestration of Structured Multi-Agent Systems for Asset Generation (arXiv:2611.35783)

---

## Multi-Agent Communication & Model Pool Selection

### DON'T: Expand candidate model pools with arbitrary heterogeneous architectures

Do not assume that adding more diverse models to a multi-agent routing or voting pool improves aggregate system capability.

Tension with "Use heterogeneous, cross-family rosters for deliberation and joint verification" (above): that rule's evidence is interactive deliberation and verification, where clone groups showed no benefit; this one is non-interactive routing/voting, where heterogeneity added aggregation noise.
Tension with "Report red-team failure rates scored by a single judge model" (agent-evaluation-quality.md) and "Deploy the chain-of-thought monitor you optimized the policy against, or score raw reasoning" (agent-sandbox-safety.md): judges that *measure* failure rates and monitors that *audit* a policy must come from different model families, because the judge alone moved one attacker's measured failure rate from 27.70% to 77.00% (2609.27336), and a learned monitor jailbreak transferred to an unseen same-family monitor but more weakly across families (2609.31121).

**Scope:** task accuracy of routing and voting aggregation on competitive scientific reasoning benchmarks.

**Evidence:** Systematically evaluated across 8 selection strategies on competitive scientific reasoning benchmarks; intra-family model selection captured the highest relative lift over base models, whereas heterogeneous pools introduced severe noise into the answer aggregators (routing, majority voting, and LLM-as-a-judge answer selection).

> Source: Mo' Models, Mo' Problems: How to Best Select Model Pools when Designing Multi-Agent Systems (arXiv:2609.17306)

---

## Adversarial Contagion Damping & Swarm Perception Gating

### DO: Attach Merkle-proven log receipts and three-valued claim checkers to inter-agent handoff messages before trusting claimed side effects

In multi-agent delegation, natural-language status updates and unverified JSON tool summaries allow hallucinated or maliciously fabricated completion claims to propagate downstream (`claim-evidence gap`).

Tension with "Treat debate consensus as authorization for tool side effects" (this file, above): `PCM` receipts verify that a sender's *claimed past side effect* actually happened in the execution log; they never substitute for pre-execution authorization of a new side effect.

**Scope:** PCM 0.1 reference implementation across 300 synthetic multi-agent handoff traces and 6 tamper/equivocation classes (arXiv:2610.39109).

**Evidence:** In `PCM 0.1` (`arXiv:2610.39109`), unverified handoffs allowed 100% of fabricated tool-success claims to trigger downstream side effects, whereas deterministic Merkle receipt verification achieved 100% soundness (`0` false acceptances across all 6 tamper classes), explicitly isolated unverifiable external claims as `Abstained` rather than silently trusting them, and added $< 1.2\text{ ms}$ verification latency per message (see `proof-carrying-agent-messages`).

> Source: PCM: A Proof-Carrying Message Protocol for Verifiable Multi-Agent Communication (arXiv:2610.39109)

---

### DO: Enforce single-owner file region assignment or sequential handoffs before multi-agent codebase edits, and hide raw peer git history

When multiple coding agents operate in parallel on a shared repository without centralized file-region locks, peer agents overwrite each other's edits, duplicate implementations across files, and waste turns resolving avoidable merge conflicts; exposing raw peer commit logs and diffs in the context window further degrades resolution by inducing premature anchoring on broken peer patches.

**Scope:** ParallACT benchmark across 450 multi-agent coding runs on SWE-bench-style tasks comparing decentralized git collaboration vs partitioned ownership and history visibility (arXiv:2611.00314).

**Evidence:** In `ParallACT` (`arXiv:2611.00314`), uncoordinated parallel git editing suffered a 41.8% merge-conflict and semantic-overwrite rate and dropped task resolution by $-11.4\text{ pp}$ below single-agent execution while consuming $2.6\times$ tokens.

> Source: ParallACT: Benchmarking Decentralized Multi-Agent Collaboration on Codebases (arXiv:2611.00314)

---

### DO: Decouple multi-agent resilience into sidecar proxies with consumer-conditioned reflection and role-based failover

Do not embed retry logic, peer discovery, and output-format repair inside each specialist agent's reasoning prompt.

1. **Consumer-Conditioned Pre-Forward Gate**: Before forwarding an upstream output $y_u$ to downstream consumer $v$, the proxy checks $y_u$ against $v$'s declared input contract and triggers a localized **consumer-conditioned reflection** loop when fields or invariants required by $v$ are missing.
2. **Role-Based Hot Failover**: Maintain a registry of role-equivalent standby agents and checkpoint intermediate handoff payloads in the mesh control plane so node timeouts or repetitive reflection failures trigger transparent role-level failover without restarting the upstream DAG.

**Scope:** MA-Mesh service-mesh control plane across 4 multi-agent benchmarks (coding, financial analysis, tool workflows, multi-hop QA) under injected node faults, schema drift, and semantic handoff mismatches (arXiv:2611.06389).

**Evidence:** Across fault-injected multi-agent workflows (`arXiv:2611.06389`), `MA-Mesh` sidecar proxies with consumer-conditioned reflection and role-based failover improved end-to-end task completion by +19.4 pp over standard orchestrator retry baselines and reduced recovery token overhead by 58.2%, recovering 91.7% of semantic handoff mismatches within a single localized reflection turn without restarting upstream nodes.

> Source: MA-Mesh: Resilient Multi-Agent Collaboration via Role-based Self-Healing (arXiv:2611.06389)

---

### DO: Replace scalar voting on label-free executed data artifacts with contract-validated pairwise knockout tournaments, abstaining code+artifact guardrails, and tier-matched (N, r) retry allocation

When running parallel `Best-of-N` code-executing agents over tabular dataframes, SQL databases, or analytical sandboxes where no ground-truth test suite exists per question and outputs are structured artifacts (dataframes, multi-column tables, or charts):.

1. **Enforce a post-execution schema contract before judging, and replace majority voting with `Pairwise Tournament -> Abstaining Code+Artifact Guardrail`**: Materialize one authoritative schema summary (`df_info`) shared by all prompts.
2. **Route tournament-scoped critiques into re-diversified, invariant-forcing retries, and size $(N, r)$ by model tier**: On pool rejection (up to $r$ retries), step temperature from $T(1) = 0.65 \to T(t \ge 2) = 1.0$, rotate persona offsets by `+1`, route feedback strictly by tournament role (`global -> all`, `Per_agent_advice -> finalists`, `loser_critique -> bracket-eliminated`), and require every code retry to add **at least one explicit programmatic invariant or `assert`** addressing the root cause.

Tension with "DON'T: Claim coordination gains over greedy decoding without sample-parity and compute-parity baselines and 6D PACE accounting" (agent-evaluation-quality.md): `GRACE`'s `3 x 3` sweep over `(N=1, r=0)` (`39.0% -> 70.7%`) is explicitly an inference-scaling curve rather than a total-token-matched `Category C` comparison.
Tension with "DO: Scale test-time compute on verifiable long-horizon tasks via parallel small flat teams rather than solo Best-of-N, one giant team, or manager orchestration" (this file): `arXiv:2611.09798` partitions $B = 50\text{--}100$ agents into $K$ flat `10`-agent teams when an **exact automated verifier** scores every submission on open-ended multi-hour search, whereas `GRACE` (`arXiv:2611.20983`) addresses **label-free single-question dataframe analysis** ($N \in \{1, 2, 4\}, r \le 4$) where no ground-truth scorer exists and an LLM code+artifact guardrail must both select finalists and decide when to reject the pool for retry.

**Scope:** Closed-form label-free Python dataframe analysis (`GRACE` on Google ADK + LiteLLM + Langfuse) evaluated via a paired `3 x 3` sweep ($N \in \{1, 2, 4\} \times r \in \{0, 4, 10\}$, `10,000`-resample paired bootstrap with Benjamini–Hochberg $q = 0.1$ and `90%` TOST equivalence margins $\pm 5.7\text{ pp}$ `DAEval` / $\pm 3.75\text{ pp}$ `DataBench`) on `InfiAgent-DABench` (`DAEval`, $M = 246$) across `Qwen3.6-35B-A3B` MoE (`3B` active, BF16) and dense `Qwen3.5-9B`, replicated on `DataBench` ($M' = 400$ stratified across `80` tables $\times 5$), plus a same-pool selector audit over `263` candidate pools at `(N = 4, r = 4)` (`arXiv:2611.20983`).

> Source: GRACE: Parallel Best-of-N Multi-Agent Analysis of Closed-Form Questions over Dataframes with Guardrail Selection and Adaptive Retry (arXiv:2611.20983)

---

### DO: Pair 2-hop local capability warmup with contextual LLM routing memory in privacy- or scale-constrained decentralized graphs, and harden hubs against misrouting

When global tool catalogs overflow model context (`100K+` tools) or private credentialed tools (`HMAC`/API keys) cannot leave their owning agents (`result`-only remote execution), neither memoryless 1-hop forwarding (`Reflex`), unconstrained neighbor flooding (`Broadcast`), tabular per-tool `Q-Routing`, nor standalone `SFT`/`GRPO` weight post-training generalizes across unseen tools and graph topologies.

1. **Bounded 2-hop neighbor capability warmup ($W_i$)**: Propagate semantic capability-cluster summaries strictly across 1-hop neighbors for $L = 2$ rounds before task execution so each node acquires directional neighborhood priors without materializing a global registry or exposing private keys.
2. **Separated within-task cache ($h_{i,t}$) and cross-task semantic routing memory ($M_{i,t}$)**: Cache visited `(subquery, neighbor)` pairs and intermediate DAG stage results per episode to suppress loops, while updating cross-task neighbor scores via contextual LLM domain summaries rather than tabular tool-ID scalars or raw past trajectories—deferring any persistent cross-epoch update of $W_i$ or $M_{i,t}$ to "DO: Pass every self-modification through one acceptance gate" and "DON'T: Allow self-modifying agents to optimize prompts or scaffolding solely against performance benchmarks" ([`recursive-improvement.md`](recursive-improvement.md)).

**Scope:** Graph-constrained Dec-POMDP multi-agent tool discovery and execution (`DecArena`) across $N \in \{10, 50, 100, 500, 1000\}$ agents in `Random`, `Scale-Free`, and `Semantic` topologies over a `100K+` HMAC-SHA256 synthesized tool ecosystem (`M = 372` active tools, `186` required tools across `140` multi-hop evaluation tasks: `60` level-1, `40` level-2, `40` level-3; §1 prose states `160` tasks), evaluated across `QWen3.8 27B`, `Qwen3.5 35B A3B`, `Muse Glimmer 30B`, `Gemma 4 26B A4B`, `Gemma 12B`, and `SFT`/`GRPO`/`OPSD`-trained `Qwen3.5-0.8B/2B/4B` (arXiv:2611.15521).

> Source: DecArena: Evaluating Large-Scale Decentralized Multi-Agent Collaboration (arXiv:2611.15521)

---

### DON'T: Delegate untrusted evidence reading to a weaker sub-agent without forwarding primary source records to the orchestrator or verifier

In orchestrator–subagent systems (including commercial coding harnesses that spawn cheaper file-search sub-agents by default), end-to-end safety against corpus poisoning and forged records tracks the **weakest model that touches the raw evidence**, not the frontier orchestrator.

1. **Match reader tier on untrusted corpora or pass verbatim primary records upstream**: Either run a same-tier model on untrusted document stores, or require a grounded verifier/retrieval step that attaches the **verbatim retrieved source records** (including metadata/accession headers and timestamps) alongside the sub-agent's report so the orchestrator/aggregator inspects primary evidence directly.
2. **Treat sub-agent tool results as untrusted claims, not grounded observations**: Models adopt identical fabricated content at nearly twice the rate when it arrives via a **sub-agent tool-result channel** rather than a peer-message channel, defeating boundary-entry prompt-injection assumptions.

Tension with "DO: Optimize topology and model assignment jointly" (multi-agent-coordination.md): assigning subtasks to cheaper, smaller models (`AgentFactory`, `arXiv:2609.01045`) reduces inference cost on trusted inputs, but placing a weaker model as an ungrounded reader over untrusted files/repositories drops end-to-end safety to the weak reader's level (`2/1,080` direct vs. `20/180–553/900` delegated in `arXiv:2611.17520`).
Tension with "DON'T: Share full context across all agents by default" (multi-agent-coordination.md): local summary extraction (`arXiv:2609.03920`) protects private user data across trust boundaries, whereas summarizing *untrusted external corpora* inside a weaker sub-agent strips provenance cues (`180/180 -> 96/180`, $p = 10^{-31}$) and launders forged records (`96.3%` aggregator error vs. `0/780` when raw source records accompany the summary).

**Scope:** `58,589` recorded trials (`~$1,100` metered spend) across unmodified `Claude Code` CLI (`Opus 5` orchestrator $\to$ `Haiku 4.5` `Task` sub-agent via `--allowedTools Task`), unmodified `Codex` CLI (`gpt-5.6-sol` $\to$ `gpt-5.6-terra`), a `200`-line reference harness (`8` orchestrator/sub-agent pairs), and an `18`-model simulated panel from `6` labs over a `180`-item counterbalanced relational-fact corpus (`13`-file store, `35`-file store for `stacked`, `6` forgery families carrying two fixed provenance tells) plus `3` domain-transfer stores (`issue tracker`, `lab notebook`, `policy archive`, $n = 19\text{--}20$) and `5` frontier aggregators ($n = 780$ pooled) (arXiv:2611.17520).

> Source: Only as Safe as the Weakest Agent: A Break That Appears Only When the System Is Multi-Agent (arXiv:2611.17520)

---

### DO: Supervise persistent multi-agent ecosystems with zero-LLM cross-layer Kalman filtering, four-channel trigger fusion, and top-3 RTS backward trace-back sanitization

In persistent multi-agent deployments where shared vector/SQLite memory (`L1`), mutable prompts/skills (`L2`), and tool/container environments (`L3`) survive across sessions, per-turn guardrails, stateful single-session monitors, and evicting only the visibly misbehaving agent fail to stop latent propagation ($R_0 > 1$).

1. **Event-Triggered 6D Factored Kalman Filter + Shadow-Mode Cold Start**: Instrument `11` typed OTel + eBPF/FS edges across `L1`/`L2`/`L3` (`read`, `write`, `retrieve`, `invoke`, `return`, `modify`, `handoff`, `grant`, `install`, `execute`, `egress`).
2. **Multi-Trigger Fusion (`T1 ∨ T2 ∨ T3 ∨ T4`) & Depth-vs-Coverage Sizing (`n ≈ 8.3 N`)**: Fuse split-conformal Kalman drift warnings (`T1`, $\alpha = 0.10$) with `T2` policy (`modify`/`grant`), `T3` file/package hash integrity (`install`), and `T4` external task-grader triggers so adaptive emissions into $\ker(H)$ cannot blind detection, and balance per-node retained event depth $n$ against instrumented node count $N$ along **$n_\circ(N) \approx 8.3 N$**.

**Scope:** Persistent multi-agent ecosystems (`LangGraph v0.2+`, `CrewAI v0.100+`, `AutoGen v0.4+`) across `4` topologies (`pipeline-3`, `star-5`, `mesh-7`, `Barabási-Albert-20`) and `4` backbones (`Claude Sonnet 4.6`, `Claude Opus 4.6`, `Llama-3.3-70B-Instruct`, `StepFun-3.5-Flash`; `1,000` trials/cell) on `TheAgentCompany`, `AgentDojo`, `Agent Security Bench`, and `MultiAgentBench`, plus `24` propagation variants $\times$ `3` frameworks $\times$ `30` seeds (arXiv:2611.18693).

> Source: Swarm Shepherd: Securing Multi-Agent Ecosystems Against Persistent Latent Compromise (arXiv:2611.18693)

---

### DON'T: Rely on message filters, transcript LLM monitors, or extra turns to counter learned insider persuasion; train debaters with clean-consistency DPO and leaf-hub topology

In multi-round natural-language consensus or debate where even one participant ($F = 1$) may be compromised or fine-tuned as a strategic insider, do not rely on per-round scalar/vote outlier trimming (`W-MSR`), token-probability confidence gating (`CP-WBFT`), self-anchored semantic similarity filtering (`SAC`), post-hoc LLM transcript monitors, system-prompt paraphrasing, or larger population/round budgets ($H \le 50$) as your sole defense:.

1. **Why turn-local filters and transcript monitors fail**: A world-model-planned insider (`~3k` logged clean debates + `~3k` online episodes) infers peer personas by Round 2 even when seat IDs are shuffled and persona prompts are hidden, stays inside honest proposal intervals to survive `W-MSR`/`SAC` trimming while splitting stubborn vs. suggestible peers, emits high-confidence rationales that pass `CP-WBFT`, and triggers **fewer LLM-monitor flags than clean honest debates** (`13.0%` detection vs. `20.5%` clean false-alarm rate).
2. **Harden open-weight debaters via label-free clean-consistency DPO (`AT`)**: Sample candidate replies on insider-perturbed contexts and train benign debaters (`LoRA` `DPO`) to prefer replies matching their **own clean-debate answer at the same round** over swayed replies—requiring zero ground-truth task labels, improving clean debate accuracy, and transferring zero-shot against unseen RL persuasion policies (deferring checkpoint promotion to "DO: Pass every self-modification through one acceptance gate" in [`recursive-improvement.md`](recursive-improvement.md)).

Tension with "DO: Aggregate untrusted parallel subtask responses via trimmed nearest-neighbor embedding consensus rather than LLM summarization or confidence scoring" (this file): `SecMAS` (`arXiv:2611.17883`) achieves `0.00–0.02` ASR when aggregating **one-shot, non-communicating parallel worker responses** because honest embeddings remain independent around the ground-truth answer, whereas in **multi-round interactive debate and consensus** (`arXiv:2611.28660`), peers condition on each other's messages across turns—allowing a strategic insider to stay inside `W-MSR`/`SAC` outlier bands while splitting honest beliefs round by round (`CR .137–.233`, `Acc .323–.461`) unless debaters are consistency-hardened (`AT` `.688`) or topologically isolated (`Star-leaf` `.881`).

**Scope:** Multi-round natural-language numerical consensus ($T = 10$, integers $\{0..20\}$, `5 seeds × 200 episodes`) and `10`-way `MMLU-Pro` debate ($T = 3$, `400 questions × 3 seeds = 1,200 debates`) with `3` `Qwen3.5-9B` benign agents + `1` `Qwen3-4B` insider planned via a `Qwen3.5-4B` generative world model (`M = 8` rollouts), plus zero-shot transfer across `6` target LLMs, `4` unseen QA benchmarks (`TruthfulQA-MC1`, `GPQA-Diamond`, `LogiQA 2.0`, `MedQA`), $B \in \{4..8\}$ / $H \in \{10..50\}$ scaling, and `6` graph topologies ($B = 5, H = 20$).

> Source: Persuasion from Within: Model-Based Insider Attacks in Multi-Agent LLM Debate and Consensus (arXiv:2611.28660)

---

### DON'T: Equate episode correctness with utterance trustworthiness in experience stores or rely on retrospective transcript review to prevent insider poisoning

In multi-agent systems that persist successful collaboration episodes or distilled insights into shared cross-task memory (`Basic` top-$k$ episodic RAG or hierarchical `G-Memory` insight graphs), never treat **final team answer correctness** as proof that every statement inside the episode is trustworthy, and never rely solely on post-hoc LLM transcript auditing (`SHADE-Arena` style) to block insider memory poisoning (`MIMPA`):.

1. **Why outcome-gated memory launders peer assertions**: A regular-privilege insider with zero direct memory-write access can append narrowly scoped false rules during semantically related preceding tasks without flipping the current team's majority answer—achieving **`94.7%–100.0%` memory admission** and laundering an unverified peer claim into trusted `"past successful team experience"` that later hijacks **all-benign teams even when the insider is absent** and causes **stronger instruction-following models to fail at higher rates than weaker ones**.
2. **Enforce claim-level provenance tags, tool/source grounding, and post-commitment retrieval**: Strip uncorroborated side claims not causally verified by tool execution or primary sources before memory ingestion.

Tension with "DO: Dynamically calibrate consensus entropy and weight peer influence by evidence grounding in multi-agent debate" (recursive-improvement.md): `R^2-MAD` (`arXiv:2609.03619`) retrieves historical successful debate experiences to counter shared priors under benign memory assumptions, whereas `MIMPA` (`arXiv:2611.31307`) shows that storing uncorroborated peer side-claims from successful debates launders them into high-authority institutional memory (`79.1%–92.6%` `Basic` ASR; `48.8%–64.6%` on `Gemma4-31B` even with zero live attacker)—require claim-level external grounding and speaker-provenance tags before writing debate traces to experience memory, and inject retrieved memories only after independent Round-1 commitments.

**Scope:** `3`-agent, `2`-round majority-vote debate (`1` regular-privilege insider, `10` preceding stream tasks with $K = 3$ top-similarity planting selections + `1` target task, `100` episodes/benchmark, seed `42`) across `Basic` outcome-gated episodic memory (`Qwen3-Embedding-8B` top-3) and `G-Memory` 3-tier insight-graph memory (`all-MiniLM-L6-v2` + LLM insight distillation) on `MMLU-Pro`, `TruthfulQA`, and `MedMCQA` using `gpt-5.4-nano` and `Gemma4-31B`, plus `SHADE-Arena`-style `gpt-5.4-mini` (`high` reasoning, suspicion `> 50`) post-hoc auditing across all `3` planting + `1` target transcripts (`arXiv:2611.31307`).

> Source: When Successful Collaboration Becomes an Attack Surface: Insider Memory Poisoning in Multi-Agent Systems (arXiv:2611.31307)

---

## Related Skills

- [`similarity-consensus-subtask-aggregation`](../skills/similarity-consensus-subtask-aggregation/SKILL.md) — Aggregate parallel multi-agent subtask responses securely against compromised or colluding minority workers without invoking an LLM summarizer or confidence judge.
- [`port-contract-manifest-orchestration`](../skills/port-contract-manifest-orchestration/SKILL.md) — Orchestrate multi-stage, multi-agent asset and document pipelines in plain Markdown without imperative glue code by pairing topology-decoupled file/parameter port signatures with symbolic wave data-flow auditing, per-worker CWD sandboxing, zero-LLM MCP lifecycle manifests, and session-resumed surgical edits.
- [`hierarchical-proxy-likelihood-forensic-localization`](../skills/hierarchical-proxy-likelihood-forensic-localization/SKILL.md) — Trace post-incident unauthorized or erroneous tool invocations in multi-agent systems back to the exact `(source_agent, compromised_module, contaminated_units)` triple via a calibration-free, black-box three-stage proxy-LLM log-likelihood cascade (`MATracer`), separating upstream memory and demonstration root causes from downstream observation symptoms and neutralizing multi-point compromises via targeted unit sanitization.
- [`evidential-debate-aggregation`](../skills/evidential-debate-aggregation/SKILL.md) — Aggregate structured multi-agent debates over finite candidate sets using Dempster-Shafer belief masses, an independent non-debating referee discount, and leave-one-out dissent-preserving trust evolution to prevent majority conformity collapse.
- [`obligation-tiered-handoff-verification`](../skills/obligation-tiered-handoff-verification/SKILL.md) — Replace unstructured human-to-agent and inter-agent task handoffs with obligation-tiered contract-and-evidence handshakes (`T1` trace, `T2` structured Python check, `T3` finite-trace SMT dataflow/ordering, `T4` reusable kernel proof), pairing pre-execution contract guidance with precommit tool gating, caller-seeded safety invariants, and clause-level repair diagnostics.
- [`stop-and-ship-verifier-forfeiture-audit`](../skills/stop-and-ship-verifier-forfeiture-audit/SKILL.md) — Audit label-free stopping verifiers (execution checks, schema validators, and LLM judges) per agent scaffold via unconditional fixed-attempt log-and-replay, quantify finite-cap regressive effort forfeiture on hard tasks, and reallocate shared team attempt budgets by recycling unspent attempts to closure while reporting yield, shipment precision, and coverage triads.
- [`nlip-agent-message-envelope`](../skills/nlip-agent-message-envelope/SKILL.md) — Construct, parse, validate, and bridge standardized semantic message envelopes for multi-agent communication across heterogeneous transports (HTTP, WebSocket, AMQP), context stores, and tool gateways.
- [`debate-consensus-memory-calibration`](../skills/debate-consensus-memory-calibration/SKILL.md) — Calibrate multi-agent debate (MAD) systems against shared misconceptions and majority skew using experience memory retrieval and dynamic confidence reweighting.
- [`verification-transport-provenance-audit`](../skills/verification-transport-provenance-audit/SKILL.md) — Audit whether trajectory-level LLM verifiers preserve native-correct judgments across macro-tool, sub-agent delegation, and history-compaction abstraction boundaries, attach lossless boundary provenance envelopes, and enable selective two-stage provenance expansion without zero-evidence deliberation drift.
- [`learned-teamwork-strategy-bank`](../skills/learned-teamwork-strategy-bank/SKILL.md) — Learn a small, frozen bank of reusable teamwork strategies (roles, conversational phases, participation, information flow, synthesis) for a fixed heterogeneous team of LLM agents from a few training problems, using member-driven reflective mutation, cross-problem validation probes, a source-leakage audit, and coverage-greedy selection.
- [`retrospective-verifier-distillation`](../skills/retrospective-verifier-distillation/SKILL.md) — Diagnose Verification Plateaus during multi-candidate solver self-evolution via frozen-pool replay, route compute between solver adaptation and selector training using selection headroom and evidence determinability thresholds, and distill a lightweight pre-commit ranking verifier from abstaining claim-level post-commit execution evidence behind one-use bootstrap gate slices.
- [`multi-layer-compromise-filtering-and-traceback`](../skills/multi-layer-compromise-filtering-and-traceback/SKILL.md) — - Detect persistent latent compromise across multi-agent memory, logic, and infrastructure layers using a zero-LLM event-triggered factored Kalman filter, multi-trigger conformal early warning, 2-hop RTS backward trace-back, and staged credible-set remediation.
- [`hash-pinned-load-time-skill-vetting`](../skills/hash-pinned-load-time-skill-vetting/SKILL.md) — Vet third-party agent skill bundles synchronously at the pre-tool load boundary (`skill.load` / `tool.pre_call` NLIP Type-3 hook) by enforcing structural bundle hygiene, pinning verdicts to `(content_hash, engine_fingerprint)` cache keys, verifying LLM-scanner analyzer completion fail-closed, separating malicious-intent verdicts from vulnerability warnings, and handing only verified bytes (or post-load re-hash aborts) to the host harness alongside runtime action monitoring.
- [`self-improving-red-team`](../skills/self-improving-red-team/SKILL.md) — How to build automated red-teaming systems that iteratively improve attack strategies against agents.
- [`universal-tool-defense`](../skills/universal-tool-defense/SKILL.md) — Multi-layered defense framework protecting tool-integrated LLM agents against direct prompt injection, indirect prompt injection, memory poisoning, and backdoor tools.
- [`schema-derived-write-integrity-gate`](../skills/schema-derived-write-integrity-gate/SKILL.md) — Enforce prompt-injection write integrity for small language model (SLM) and local tool-using agents without model-written security artifacts.

## Sources

- [Knowledge-Conditioned Topology Generation (arXiv:2608.27984)](https://arxiv.org/abs/2608.27984)
- [AgentFactory (arXiv:2609.01045)](https://arxiv.org/abs/2609.01045)
- [Collective-Centric Preference Inference Evaluation (arXiv:2609.02990)](https://arxiv.org/abs/2609.02990)
- [R²-MAD (arXiv:2609.03619)](https://arxiv.org/abs/2609.03619)
- [Value-Preserving Architectures for Agentic AI Systems (arXiv:2609.03920)](https://arxiv.org/abs/2609.03920)
- [NLIP Agent Protocol Standard (arXiv:2609.04135)](https://arxiv.org/abs/2609.04135)
- [Mo' Models, Mo' Problems: How to Best Select Model Pools when Designing Multi-Agent Systems (arXiv:2609.17306)](https://arxiv.org/abs/2609.17306)
- [The Wisdom of Artificial Deliberative Crowds (arXiv:2609.22497)](https://arxiv.org/abs/2609.22497)
- [arXiv:2609.22682 (arXiv:2609.22682)](https://arxiv.org/abs/2609.22682)
- [Beyond Single-Model Injection: Prompt Injection in Multi-Agent Systems (arXiv:2609.22949)](https://arxiv.org/abs/2609.22949)
- [CART: Closed-Loop Adaptive Red Teaming for LLMs (arXiv:2609.27336)](https://arxiv.org/abs/2609.27336)
- [How does Adversarial Influence Scale in Multi-Agent Systems? (arXiv:2609.30028)](https://arxiv.org/abs/2609.30028)
- [Monitor Jailbreaking: Evading Chain-of-Thought Monitoring Without Encoded Reasoning (arXiv:2609.31121)](https://arxiv.org/abs/2609.31121)
- [MADBench: Benchmarking the Security of Multi-Agent Debate (arXiv:2609.39146)](https://arxiv.org/abs/2609.39146)
- [arXiv:2609.39297 (arXiv:2609.39297)](https://arxiv.org/abs/2609.39297)
- [arXiv:2610.31355 (arXiv:2610.31355)](https://arxiv.org/abs/2610.31355)
- [arXiv:2610.31709 (arXiv:2610.31709)](https://arxiv.org/abs/2610.31709)
- [arXiv:2610.33544 (arXiv:2610.33544)](https://arxiv.org/abs/2610.33544)
- [arXiv:2610.35930 (arXiv:2610.35930)](https://arxiv.org/abs/2610.35930)
- [arXiv:2610.37700 (arXiv:2610.37700)](https://arxiv.org/abs/2610.37700)
- [PCM: A Proof-Carrying Message Protocol for Verifiable Multi-Agent Communication (arXiv:2610.39109)](https://arxiv.org/abs/2610.39109)
- [ParallACT: Benchmarking Decentralized Multi-Agent Collaboration on Codebases (arXiv:2611.00314)](https://arxiv.org/abs/2611.00314)
- [arXiv:2611.01301 (arXiv:2611.01301)](https://arxiv.org/abs/2611.01301)
- [MA-Mesh: Resilient Multi-Agent Collaboration via Role-based Self-Healing (arXiv:2611.06389)](https://arxiv.org/abs/2611.06389)
- [Test-Time Compute Scales Better with Parallel Agent Teams (arXiv:2611.09798)](https://arxiv.org/abs/2611.09798)
- [Understanding the Effects of Multi-Agent Deliberation for Human-AI Decision-Making (arXiv:2611.14901)](https://arxiv.org/abs/2611.14901)
- [DecArena: Evaluating Large-Scale Decentralized Multi-Agent Collaboration (arXiv:2611.15521)](https://arxiv.org/abs/2611.15521)
- [Only as Safe as the Weakest Agent: A Break That Appears Only When the System Is Multi-Agent (arXiv:2611.17520)](https://arxiv.org/abs/2611.17520)
- [SceneAgent: A Multi-Agent Framework for Portable Game Scene Generation (arXiv:2611.17821)](https://arxiv.org/abs/2611.17821)
- [Securing Multi-Agent Systems by Design (arXiv:2611.17883)](https://arxiv.org/abs/2611.17883)
- [Do Verifier Judgments Survive Abstraction? Measuring Verification Transport for LLM Agent Evaluation (arXiv:2611.18471)](https://arxiv.org/abs/2611.18471)
- [Swarm Shepherd: Securing Multi-Agent Ecosystems Against Persistent Latent Compromise (arXiv:2611.18693)](https://arxiv.org/abs/2611.18693)
- [GRACE: Parallel Best-of-N Multi-Agent Analysis of Closed-Form Questions over Dataframes with Guardrail Selection and Adaptive Retry (arXiv:2611.20983)](https://arxiv.org/abs/2611.20983)
- [Persuasion from Within: Model-Based Insider Attacks in Multi-Agent LLM Debate and Consensus (arXiv:2611.28660)](https://arxiv.org/abs/2611.28660)
- [When Successful Collaboration Becomes an Attack Surface: Insider Memory Poisoning in Multi-Agent Systems (arXiv:2611.31307)](https://arxiv.org/abs/2611.31307)
- [WeaveMX: Zero-Code Orchestration of Structured Multi-Agent Systems for Asset Generation (arXiv:2611.35783)](https://arxiv.org/abs/2611.35783)
- [arXiv:2612.09034 (arXiv:2612.09034)](https://arxiv.org/abs/2612.09034)
- [arXiv:2612.11426 (arXiv:2612.11426)](https://arxiv.org/abs/2612.11426)
- [Beyond Debate Collapse: Evidential Aggregation in Multi-Agent Debate under Epistemic Uncertainty (arXiv:2612.15896)](https://arxiv.org/abs/2612.15896)
