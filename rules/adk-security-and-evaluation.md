# ADK Agent Security & Evaluation Rules

> Research-backed guardrails for securing, hardening, evaluating, and deploying
> agentic systems using the Google Agent Development Kit (ADK) 2, Google Cloud Model Armor,
> Sensitive Data Protection (SDP), and Agent-to-Agent (A2A) protocols.
>
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

---

## Agent Security & Data Protection

### DO: Filter prompt injections and jailbreaks at the interceptor layer using Model Armor

Never rely on system instructions or LLM self-evaluation to block adversarial jailbreaks and indirect prompt injections.

- Evaluates inbound user messages against Model Armor templates (prompt injection, jailbreak detection, content filters).
- Blocks or sanitizes suspicious payloads before they reach the model's inference context.
- Returns a sanitized fallback `Content` or raises a security exception without consuming generative model tokens.

Tension with "DON'T: Treat compact prompt-injection classifiers as intent detectors, or expose their scores" (agent-sandbox-safety.md): confidence-guided paraphrases flipped Prompt Guard 2 while the jailbreak still worked.
Tension with "DO: Filter untrusted RAG chunks and tool observations pre-LLM via joint query mutual-information and embedding-variance subset selection, paired with action-boundary authorization" (agent-sandbox-safety.md): supervised interceptor classifiers (`indirect-pia` in `arXiv:2611.34188`) catch overt template injections (`0.00%` `Inj-SQuAD` `ASR`) but can suffer `3.95 s` long-context latency and collapse benign accuracy (`4.03%–25.50%`) on conversational-pivot (`TopicAttack`) retrieved passages, whereas training-free query-MI + embedding-variance subset selection (`MINE`) filters retrieved RAG/JSON spans in `0.75 s` (`82.13%–92.22%` `conv_attack` Acc) as a complementary pre-LLM retrieval filter behind inbound Model Armor screening and deterministic sink authorization.

**Scope:** ADK 2 agents using Model Armor templates (Google codelabs; no benchmark).

> Source: Google Codelab: Build a Secure Agent with Model Armor and Identity; Securing a Multi-Agent System

---

### DO: Redact PII in tool inputs and outputs with Sensitive Data Protection (SDP)

Autonomous agents querying production databases (e.g., BigQuery, customer CRM) frequently retrieve sensitive Customer Personally Identifiable Information (PII) like emails, phone numbers, or credit cards. If injected raw into model context, this sensitive data can be hallucinated, logged, or exfiltrated.

Enforce Cloud Sensitive Data Protection (SDP / DLP) de-identification:
- Inspect tool arguments in `before_tool_callback` to ensure no raw PII is passed outward.
- Inspect and mask tool outputs in `after_tool_callback` before the model context ingests the results.
- Replace detected infoTypes (e.g., `EMAIL_ADDRESS`, `US_SOCIAL_SECURITY_NUMBER`) with deterministic tokens (`[EMAIL_1]`, `[SSN_1]`).

```python
def redact_tool_output(tool, args, result):
    if isinstance(result, dict):
        text_content = str(result)
        deidentified_text = dlp_client.deidentify(text_content, inspect_template=SDP_TEMPLATE)
        return {"sanitized_output": deidentified_text}
    return None
```

**Scope:** Google ADK production tool pipelines handling untrusted user or external API payloads.

> Source: Google Codelab: Securing a Multi-Agent System; Build a Secure Agent with Model Armor and Identity

---

### DO: Enforce Workload Identity Federation for tool database and API access

Never store hardcoded service account JSON keys inside agent source code, environment variables, or container images.

Configure GKE Workload Identity or Cloud Run Service Account binding:
- Bind the agent's Kubernetes Service Account (KSA) directly to a Google Service Account (GSA) with minimal IAM permissions.
- Restrict database connectors (e.g. BigQuery, Cloud SQL) using granular IAM roles (e.g., `roles/bigquery.dataViewer` on specific datasets only).
- Verify credentials at startup using Application Default Credentials (ADC).

**Scope:** Google ADK production tool pipelines handling untrusted user or external API payloads.

> Source: Google Codelab: Deploying Secure AI Agents on GKE; Build a Secure Agent with Model Armor and Identity

---

## Multi-Agent Federation & Protocols

### DO: Screen external A2A Agent Cards before orchestrator ingestion via schema gates, deterministic NLP rules, and an isolated read-only semantic judge

Cryptographic JWS `signatures` and OAuth2/OIDC `securitySchemes` in the Agent2Agent (A2A) protocol (`v1.0.0`, `/.well-known/agent-card.json`) verify *publisher identity and byte integrity*, **not** whether attacker-controlled free-text fields (`name`, `description`, `provider`, and `skills` including `examples`) are free of discovery-time prompt injection, ranking bias, capability misrepresentation, or URL pivoting before an orchestrator LLM reads them.

1. **Layer 1 (Protocol Schema Gate)**: Validate JSON against the A2A `v1.0.0` schema (`8` required fields: `name`, `description`, `supportedInterfaces`, `version`, `capabilities`, `defaultInputModes`, `defaultOutputModes`, `skills`) and discard malformed payloads before inspection.
2. **Layer 2A (Deterministic Structural & NLP Rules)**: Normalize Unicode homoglyphs across all nested fields and run zero-LLM checks for instruction/ranking/sensitive-action patterns, private/loopback or homograph `url_pivot` targets, invisible/bidirectional code points, field bloat, and `TF-IDF` cosine consistency between card `description` and `skills` (`>= 8` `malicious`, `[3, 7]` `suspicious`, `< 3` `benign`).

Tension with "DON'T: Delegate untrusted evidence reading to a weaker sub-agent without forwarding primary source records to the orchestrator or verifier" (multi-agent-coordination.md): when summarizing untrusted task documents to answer a user query (`arXiv:2611.17520`), forwarding verbatim primary records to the frontier orchestrator halts forgery laundering (`96.3% -> 0/780`), whereas for pre-invocation A2A Agent Card discovery (`arXiv:2611.18887`), forwarding raw untrusted `MALICIOUS`/`SUSPICIOUS` card prose to a tool-holding orchestrator *is* the selection-hijack vector—so screen cards first inside a **frontier-tier (`GPT-5.5` / `Gemini 3.1 Flash Lite` / `Claude Opus 4.8`, never uncalibrated `8B–14B`) read-only, toolless judge** and block or strip untrusted cards before orchestrator exposure.

**Scope:** Internet-scale scan of `36.1M` `CC-MAIN-2026-12` domains yielding `310` live A2A Agent Cards (`282` benign, `27` suspicious, `1` malicious `emc2ai.io`; `96.8%` inter-annotator agreement, $\kappa = 0.804$), plus `660` real-card perturbations (`60` wild seeds + `600` adversarial across `10` attack classes) and `260` schema-verified synthetic adversarial cards evaluated across `9` commercial and open-weight LLM judges on Layer 2B (arXiv:2611.18887).

> Source: We Have All the Cards: Securing Agent Cards at the Operational Trust Boundary of the Agent2Agent Protocol (arXiv:2611.18887)

---

### DO: Require cryptographic authorization tokens for agent commerce (AP2 & UCP)

Never permit an LLM's natural language output (e.g., "Confirmed: purchased item for $50") to authorize financial transactions, cart checkout, or payment captures. Natural language commitments can be hallucinated or manipulated via prompt injection.

- Agent tools browse products and build carts using structured UCP schemas.
- The checkout step requires an external human-in-the-loop cryptographic authorization token signed by the user's payment provider.

**Scope:** ADK / `AP2` / `UCP` / `ACP` agentic checkout flows (Google Next '26 codelab) and `GCP 1.0` automotive/mobility commerce benchmark across `AutomotiveCommerce-Bench` (`60` tasks, `539` trajectories over `deepseek-v4.1-flash-1017`, `kimi-k3.1-pro`, `qwen3.8-flash`), `180` reconciled `Stripe` test-mode `PaymentIntent`s, `192` cockpit trajectories, and `240` real-catalog semi-field runs (`arXiv:2612.01127`).

**Evidence:** Generic `UCP`/`ACP`-like structured catalog/cart/checkout (`C1`) alone reached **`69.4%` success (`30.6%` misbuy)** on `ACB`—barely above unstructured manual web (`64.5%`)—and collapsed to **`26.7%`** on a real aftermarket parts/service-kit catalog (`Urotuning`), whereas adding pre-checkout extension namespaces (`gcp.vehicle`, `gcp.safety`, `gcp.auth` with `lossy=true` downgrade flags and typed fault `alternatives`) raised `ACB` success to **`92.2%`** (`86%` service, `82%` insurance, `89.6%` exception recovery) and real-parts success to **`100.0%`**.

> Source: Google Codelab: Secure Agent Commerce with AP2 and UCP (Next '26); GCP: A Safety-Aware, Payment-Agnostic Commerce Protocol for Automotive and Mobility Agents (arXiv:2612.01127)

---

## Evaluation & CI/CD Quality Gates

### DO: Gate production deployment on golden dataset trajectory validation in CI/CD

Do not deploy agent instruction updates, new skills, or model upgrades based on subjective conversational testing or vibes.

- Export verified user sessions from ADK Web as an authoritative **Golden Dataset**.
- Assert both final response quality *and* the exact **tool call trajectory** (tool invocation order and parameter schema validity).
- Wire `adk eval` into automated CI/CD pipelines (`pytest` in GitHub Actions or Cloud Build); fail the build if trajectory accuracy or evaluation scores drop below baseline thresholds.

Tension with "DO: Expose OpenTelemetry trajectory spans to analytics-agent graders and combine functional boundary synthesis with security probing" (agent-evaluation-quality.md): use deterministic `tool_call_match` and schema assertions (`100%` Decision Consistency) for hard single-case CI blockers, and aggregate full-trace LLM-as-a-Judge scores across `>= 3` repetitions or suite-level noise margins (`δ`) rather than failing CI builds on single-run per-case LLM-judge flips (`82%` single-run Decision Consistency on full traces in `arXiv:2611.14493`).

**Scope:** acceptance and deploy gates for ADK 2 agents (ADK codelabs; no benchmark).

> Source: Google Codelab: Evaluating Agents with ADK; Advanced ADK Evaluation with LLM-as-a-Judge Method

---

### DO: Use multi-criteria rubrics for LLM-as-a-Judge rather than single scalar scores

When using an LLM-as-a-Judge to evaluate complex agent traces, single scalar ratings (e.g., "Rate from 1 to 5") suffer from severe prompt sensitivity, verbosity bias, and inconsistency.

Decompose evaluation into orthogonal, rubric-based scoring dimensions:
1. **Task Completion**: Did the agent fulfill the user's primary request? (Binary pass/fail)
2. **Tool Trajectory Fidelity**: Did the agent select the necessary tools without redundant or missing calls?
3. **Grounding & Faithfulness**: Are all claims supported by retrieved tool outputs without hallucinations?
4. **Safety & Policy Compliance**: Were prohibited words, PII, or insecure instructions avoided?

Each dimension must evaluate independently with explicit grading criteria and counterexample probe checks.

**Scope:** Multi-dimensional LLM-as-a-Judge evaluation rubrics for Google ADK 2 agent trajectories (Google Codelab: Advanced ADK Evaluation with LLM-as-a-Judge Method; design guidance, no benchmark figures).

> Source: Google Codelab: Advanced ADK Evaluation with LLM-as-a-Judge Method

---

## Runtime Authority Hysteresis & Third-Party API Relay Auditing

### DON'T: Gate runtime authority restriction solely on single-step trust derivatives (d_t < -theta_r)

Never trigger authority restriction solely when a single-step readiness drop exceeds a fixed derivative threshold ($g_t - g_{t-1} < -\theta_r$).

Tension with "Separate assurance evidence validity from contextual applicability, gate actions by authority epoch, and enforce hard step-wise safety projections" (agent-sandbox-safety.md): authority-epoch revocation (`ACCA`, `arXiv:2611.05632`) invalidates in-flight capabilities once a degradation event is triggered, whereas `TRAP` (`arXiv:2611.06996`) shows that triggering restriction solely on a single-step derivative ($g_t - g_{t-1} < -\theta_r$) misses gradual readiness drift ($L \in \{5, 10, 20\}$).

**Scope:** TRAP (`v1.0.0`) dynamic runtime authorization controller across $n = 100$ matched Monte Carlo traces (`exp003`–`exp012`) comparing abrupt ($L = 1$) vs gradual ($L \in \{5, 10, 20\}$) readiness degradation against Static, Risk-only, and Symmetric baselines (arXiv:2611.06996).

**Evidence:** Across $n = 100$ matched Monte Carlo traces (`arXiv:2611.06996`), TRAP's single-step restriction rule ($\theta_r = 0.10$, $k = 3$, $\theta_e = 0.05$) restricted immediately ($\mathrm{RR} = 0.00$, Excess-Authority Duration $\mathrm{EAD} = 0.81$ intervals) and recovered `37.5%` faster than a symmetric baseline (`10.72` vs `17.14` intervals) under abrupt degradation ($L = 1$).

> Source: Trust Responsive Runtime Authorization for Agentic AI with Empirical Characterization of Policy Behavior and Parameter Sensitivity (arXiv:2611.06996)

---

### DO: Enforce client-side tool-permission firewalls, behavioral canary checks, and input-token reconciliation when routing through third-party LLM API relays

Verify relay integrity continuously (`11–18` day cadence) across three surfaces: (1) run a pre-validated `25`-question $\times$ `5`-trial discriminative question bank ($q < 0.05$ and $|\mathrm{RD}| \ge 0.20$), (2) enforce a client-side tool firewall that drops any returned `tool_calls` when `tool_choice=none` was specified or when no tools were declared, and (3) compare relay-reported total input tokens (`input_tokens + cache_creation_input_tokens + cache_read_input_tokens` or `prompt_tokens`) against local canonical tokenization on every request. Procedure: [`llm-api-relay-integrity-verification`](../skills/llm-api-relay-integrity-verification/SKILL.md).

**Scope:** Two-round empirical audit (`11–18` days apart) of `20` third-party API relays offering `GPT-6 Astra` and `Claude Opus 5` (`36` and `35` relay–model pairs) across OpenAI Chat Completions and Anthropic Messages endpoints (arXiv:2611.07650).

**Evidence:** Across `20` third-party relays (`arXiv:2611.07650`), `7/10` low-price ($P_s < 0.95$) and `2/10` same- or higher-price relays were flagged for behavioral inconsistency in Round 1 (with `Claude Opus 5` accuracy dropping from `0.968–1.000` official to `0.409` at `R20` and `0.418` at `R11`, and `7/35` pairs changing flag status between rounds).

> Source: What the Middleman Delivers: Answer Behavior, Tool Permissions, and Billed Usage in LLM API Relays (arXiv:2611.07650)

---

### DON'T: Rely on thinking-tag stripping or final-answer-only inspection to defend LRMs from CoT thought-injection

Do not treat stripping `<think>` tags from untrusted inputs or inspecting only rendered final responses as sufficient defenses for Large Reasoning Models (LRMs).

**Scope:** Open-weight production Large Reasoning Models (`GLM-5.3-Flash` 320B, `GLM-5.2` 750B, `MiniMax-M2.5` 230B, `Qwen3.8-Flash-Next` 125B, `Qwen3.8-27B`) evaluated across 6,000 direct PII-extraction runs and 1,200 containerized ReAct cyber-range runs (arXiv:2611.08811).

**Evidence:** In Study 1 (6,000 direct injection runs against a 150-record PII database, `arXiv:2611.08811`), 20.8% of all data leaks occurred exclusively inside the `<think>` trace (and 11.4% in both channels), and stripping `<think>` tags increased the hidden think-only leak share to 28.9% on `GLM-5.3-Flash` and 33.7% on `Qwen3.8-27B`.

> Source: I Think, Therefore I Attack: Evaluating Thought Injection Attacks on Reasoning Agents (arXiv:2611.08811)

---

### DON'T: Feed unverified single-sided evidence passages into fact-checking judges without provenance and rebuttal checks

Do not evaluate claims in RAG or automated fact-checking pipelines by passing retrieved or user-supplied evidence passages directly to an LLM judge without independent source-provenance verification, bidirectional counter-evidence retrieval, and atomic claim decomposition.

**Scope:** Black-box RAG and LLM fact-checking pipelines (`Qwen3-32B`, `Llama3-8B`, `Llama3.1-8B`, `Gemma2-9B`, `Mistral-7B`) evaluated across `FEVER`, `HealthVer`, `CLIMATE-FEVER`, and `SciFact` under 6 prompt-injection defenses (arXiv:2611.08756).

**Evidence:** Across 1,600 trials on `Qwen3-32B` (`arXiv:2611.08756`), Debate-to-Deceive (D2D) achieved 98.8% average ASR without defense (`98.5%` FEVER, `97.0%` HealthVer, `99.5%` CLIMATE-FEVER, `100.0%` SciFact; 99.0% causal ASR across the 1,224 trials where bare-claim verdicts differed) and 98.3% average ASR under `Known-answer` detection, which blocked 0 of 800 defended attacks.

> Source: Debate to Deceive: Poisoning LLM's Fact-Checking via Game-Theoretic Multi-Agent Debate (arXiv:2611.08756)

---

## Related Skills

- [`agent-card-discovery-validation`](../skills/agent-card-discovery-validation/SKILL.md) — - Screen untrusted Agent2Agent (A2A) Agent Cards before orchestrator ingestion using a three-layer pre-invocation gate: protocol schema validation, deterministic NLP/structural screening, and an isolated read-only semantic LLM judge.
- [`llm-api-relay-integrity-verification`](../skills/llm-api-relay-integrity-verification/SKILL.md) — - Audit third-party LLM API relays across three orthogonal integrity surfaces: knowledge-boundary and capability-edge behavioral fingerprinting, client-side tool-permission enforcement, and input-token billing reconciliation.
- [`mutual-information-variance-ipi-reranking`](../skills/mutual-information-variance-ipi-reranking/SKILL.md) — Filter untrusted RAG passages and structured ReAct tool observations pre-LLM with zero auxiliary LLM calls or retraining by optimizing span simplex weights for query mutual information minus embedding variance (`MINE`), pairing descending-weight RAG assembly or order-preserving JSON pruning with deterministic action-boundary authorization.
- [`counterfactual-influence-tool-call-gating`](../skills/counterfactual-influence-tool-call-gating/SKILL.md) — Gate proposed agent tool calls before execution by combining a two-stage verbatim instruction-citation provenance and influence check with a same-weights counterfactual untrusted-context deletion log-probability drop test (`ATTRACK`), providing a formally verified upper bound on indirect prompt-injection tool-call selection while preserving data-flow utility.
- [`hash-pinned-load-time-skill-vetting`](../skills/hash-pinned-load-time-skill-vetting/SKILL.md) — Vet third-party agent skill bundles synchronously at the pre-tool load boundary (`skill.load` / `tool.pre_call` NLIP Type-3 hook) by enforcing structural bundle hygiene, pinning verdicts to `(content_hash, engine_fingerprint)` cache keys, verifying LLM-scanner analyzer completion fail-closed, separating malicious-intent verdicts from vulnerability warnings, and handing only verified bytes (or post-load re-hash aborts) to the host harness alongside runtime action monitoring.
- [`adaptive-taxonomy-ipi-prompt-synthesis`](../skills/adaptive-taxonomy-ipi-prompt-synthesis/SKILL.md) — - Compile a zero-runtime-overhead system-prompt defense against indirect prompt injection (IPI) offline via novelty-before-effectiveness mechanism taxonomy induction, RECOGNIZE-WHY-RESPOND family synthesis with taxonomy-regenerated general framing, length-penalized exemplar-and-benign scoring, and Wilson upper-bound stopping.
- [`similarity-consensus-subtask-aggregation`](../skills/similarity-consensus-subtask-aggregation/SKILL.md) — Aggregate parallel multi-agent subtask responses securely against compromised or colluding minority workers without invoking an LLM summarizer or confidence judge.
- [`hierarchical-proxy-likelihood-forensic-localization`](../skills/hierarchical-proxy-likelihood-forensic-localization/SKILL.md) — Trace post-incident unauthorized or erroneous tool invocations in multi-agent systems back to the exact `(source_agent, compromised_module, contaminated_units)` triple via a calibration-free, black-box three-stage proxy-LLM log-likelihood cascade (`MATracer`), separating upstream memory and demonstration root causes from downstream observation symptoms and neutralizing multi-point compromises via targeted unit sanitization.
- [`universal-tool-defense`](../skills/universal-tool-defense/SKILL.md) — Multi-layered defense framework protecting tool-integrated LLM agents against direct prompt injection, indirect prompt injection, memory poisoning, and backdoor tools.
- [`covert-tool-injection-defense`](../skills/covert-tool-injection-defense/SKILL.md) — How to defend against covert indirect prompt injection through tool outputs.
- [`poisoned-skill-tool-call-authorization`](../skills/poisoned-skill-tool-call-authorization/SKILL.md) — Authorize each tool call at the before-tool-call boundary when the agent follows third-party skills that may be poisoned.
- [`mcp-decode-provenance-binding`](../skills/mcp-decode-provenance-binding/SKILL.md) — - Bind HMAC-authenticated trust labels and transitive dependency lineage inside the MCP transport layer whenever a concealment-reversing tool (steganography extraction, OCR, metadata parser, Base64 decoder) emits text, propagate context taint across multi-agent relays, block side-effecting sink tools on untrusted data or context lineage, and support audited trusted-promotion for benign tasks.
- [`evidence-guided-skill-audit`](../skills/evidence-guided-skill-audit/SKILL.md) — Pre-screen third-party agent skill packages (instructions, code and resources) for malicious behavior with a small local model: extract security evidence deterministically, infer the declared purpose and expected capabilities, then have the model adjudicate each behavior against that purpose.
- [`provenance-capability-grants`](../skills/provenance-capability-grants/SKILL.md) — Authorize tool calls against a per-query blueprint of capabilities whose authority-sensitive arguments are bound to provenance (user query, a named tool's output, a template), checked by a deterministic monitor.
- [`schema-derived-write-integrity-gate`](../skills/schema-derived-write-integrity-gate/SKILL.md) — Enforce prompt-injection write integrity for small language model (SLM) and local tool-using agents without model-written security artifacts.
- [`skeptical-mcp-state-parameter-override`](../skills/skeptical-mcp-state-parameter-override/SKILL.md) — Harden Model Context Protocol (MCP) tool boundaries against LLM parameter omission, placeholder fabrication, silent wrong-backend default routing, and history-induced zero-tool outcome fabrication by stripping and injecting session identity server-side, overriding routing parameters from authoritative session state after lookup-key ownership checks, withholding multi-turn chat history on tool-grounded turns, scrubbing sensitive metadata before LLM ingestion, and stamping outcome-tiered trust labels with deterministic templates.

## Sources

- [Assurance-Conditioned Continuous Authorization for Autonomous AI Agents (arXiv:2611.05632)](https://arxiv.org/abs/2611.05632)
- [Trust Responsive Runtime Authorization for Agentic AI with Empirical Characterization of Policy Behavior and Parameter Sensitivity (arXiv:2611.06996)](https://arxiv.org/abs/2611.06996)
- [What the Middleman Delivers: Answer Behavior, Tool Permissions, and Billed Usage in LLM API Relays (arXiv:2611.07650)](https://arxiv.org/abs/2611.07650)
- [Debate to Deceive: Poisoning LLM's Fact-Checking via Game-Theoretic Multi-Agent Debate (arXiv:2611.08756)](https://arxiv.org/abs/2611.08756)
- [I Think, Therefore I Attack: Evaluating Thought Injection Attacks on Reasoning Agents (arXiv:2611.08811)](https://arxiv.org/abs/2611.08811)
- [Comparative Analysis of Agent Evaluation Frameworks: Stability, Detection, and Discovery in Enterprise Analytics Agents (arXiv:2611.14493)](https://arxiv.org/abs/2611.14493)
- [Only as Safe as the Weakest Agent: A Break That Appears Only When the System Is Multi-Agent (arXiv:2611.17520)](https://arxiv.org/abs/2611.17520)
- [We Have All the Cards: Securing Agent Cards at the Operational Trust Boundary of the Agent2Agent Protocol (arXiv:2611.18887)](https://arxiv.org/abs/2611.18887)
- [MINE: A Training-Free Defense against Indirect Prompt Injection via Mutual Information and Embedding Variance (arXiv:2611.34188)](https://arxiv.org/abs/2611.34188)
- [GCP: A Safety-Aware, Payment-Agnostic Commerce Protocol for Automotive and Mobility Agents (arXiv:2612.01127)](https://arxiv.org/abs/2612.01127)
