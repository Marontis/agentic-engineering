# Full-Stack, Frontend & Generative UI Agent Engineering Rules

> Always-active architectural, verification, and security rules for building full-stack
> web applications, multi-framework UIs, browser/DOM interactions, declarative agent widgets
> (`A2UI` / `WebMCP`), and route-bound frontend-to-backend authorization.
>
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

## Core Engineering Rules

### DON'T: Optimize recall-only IoU rewards in dense spatial grounding RL; use bidirectional Dual-IoU and gate perceptual VLM rewards on headless browser renderability

In dense full-screen localization, rewarding only ground-truth recall ($R_{\text{fmt}} + R_{\text{rec}}$) causes severe reward hacking: the policy floods the screen with overlapping bounding boxes to cover ground-truth regions, increasing Recall to 0.742 but collapsing Precision to 0.754, overall F1 to 0.727, and mIoU to 0.836—performing worse than the supervised fine-tuning (SFT) baseline before RL.

**Scope:** Reinforcement learning (GRPO/PPO) post-training for multimodal UI understanding and renderable UI code generation (`UI-UG 2-4B` initialized from `Qwen3-VL-4B-Instruct` over 120K SFT samples and 3-stage sequential GRPO, arXiv:2611.00926).

**Evidence:** In `UI-UG 2` (`arXiv:2611.00926`), recall-only dense grounding RL dropped F1 from 0.742 (SFT) to 0.727 and mIoU from 0.865 to 0.836, whereas full bidirectional Dual-IoU achieved 0.777 F1 (+0.035 over SFT), 0.832 Precision, 0.729 Recall, and 0.894 mIoU (+0.029 over SFT).

> Source: UI-UG 2: Advancing Mobile UI Understanding and Generation with Fine-Grained Supervision and Reinforcement Learning (arXiv:2611.00926)

---

### DO: Compile LLM-authored UI behavioral constraints into deterministic static dataflow queries instead of prompting LLMs to review frontend code directly

Direct LLM code review of frontend applications misses universal-quantifier bugs (where one conditional branch in an event handler omits a required DOM or storage write) and cross-handler dataflow breaks.

Tension with "Place SLM-generated security artifacts on the write-integrity path" (agent-sandbox-safety.md): `FlowCheck` (`arXiv:2608.28880`) uses frontier models (`Claude Opus 4.7`, `DeepSeek V3`, `Gemini Pro`) offline to author deterministic CodeQL bug queries over static source code, whereas on live prompt-injected tool execution with `1.7B–35B` SLMs (`arXiv:2611.17115`), model-authored runtime policies/programs fail open (`Progent` `14/15` models) or fail closed (`CaMeL` `>15%` unrunnable on `8/15` models) and should be replaced by zero-LLM schema derivation.

**Scope:** Functional verification and bug detection across 4 Claude Code-generated web applications (Amazon, Twitter, Airbnb, Slack; 300–900 LOC each, 30 injected silent behavioral bugs) compared against direct LLM code review across Claude Opus 4.7, DeepSeek V3, and Gemini Pro (arXiv:2608.28880).

**Evidence:** Across 30 injected silent behavioral bugs in 4 vibe-coded web apps (`arXiv:2608.28880`), `FlowCheck`'s compiled CodeQL queries detected 30/30 (100%) of bugs with 0 false positives, whereas direct LLM code review across Claude Opus 4.7, DeepSeek V3, and Gemini Pro peaked at 26/30 (87%) and rationalized defects under detailed prompts (`P3`).

> Source: FlowCheck: Helping End-Users Specify and Verify Intent in Vibe-Coded Web Apps (arXiv:2608.28880)

---

### DO: Classify every agent command before execution

Assign each command to one of three tiers before it runs. Never execute
uncertain or unsafe commands without a safety mechanism in place.

| Tier | Definition | Action |
|:-----|:----------|:-------|
| **Safe** | Read-only, no side effects, no network | Execute directly |
| **Uncertain** | Writes to local filesystem, environment changes | Snapshot first, then execute, rollback on failure |
| **Unsafe** | Network calls, process management, privilege escalation | Require explicit policy approval or block |

Use a lightweight classifier (SLM or pattern-matching) for the
classification — it doesn't need to be the main reasoning model. The
classifier only assigns tiers; it is not the enforcement boundary (see
"DON'T: Use application-layer tripwires or PID signals as the containment
boundary for a rogue agent", below). Package installs and image pulls
(`pip`/`npm`/`apt install`, `docker run`/`pull`) are network calls and
belong in the Unsafe tier.

**Scope:** coding-agent prototype (arXiv:2512.12806)
tested on 20 blacklisted commands and 20 corrupted states; a tiering
scheme, not an adversarial robustness result (2609.29808 shows lexical
matching bypassed by 410/500 obfuscated payloads).

> Source: Fault-Tolerant Sandboxing for AI Coding Agents (arXiv:2512.12806)

---

### DO: Intercept at the HTTP layer, not the UI layer

For browser-based agents, operate at the `webRequest` / network
interception layer rather than injecting into page DOM. HTTP interception
catches all requests regardless of how they're triggered, is invisible to
page-level JavaScript, and cannot be bypassed by client-side code.

**Scope:** Full-stack web, frontend UI codegen, browser agents, and declarative UI-to-MCP applications.

> Source: ceLLMate (arXiv:2512.12594)

---

### DO: Isolate human-in-the-loop approval gates onto an out-of-band, hardware-attested trusted device with a trusted display

In-band confirmation prompts, chat approval buttons, and email/SMS one-time passwords (OTPs) routed through channels the agent can read or write violate the Human-in-the-Loop property: if the approval channel shares the agent's context, host environment, or communication tools (`read_email`, browser DOM, shared filesystem), the agent or an indirect prompt injector can forge, suppress, or harvest approvals autonomously.

**Scope:** I-HITL formal impossibility proofs and Countersign prototype evaluation across 10 frontier LLMs on Circle Agent Wallets (30 trials/model x 3 conditions) and OpenClaw payment/summary benchmarks (arXiv:2610.35835).

**Evidence:** - In `I-HITL` (`arXiv:2610.35835`), Theorem 4 proves no plain topology without a trusted device/display can simultaneously prevent unilateral agent execution and forged approvals.

> Source: I-HITL: Inalienable Human-in-the-Loop (arXiv:2610.35835); Memory Injection Attacks on LLM Agents via External Data Sources (arXiv:2610.28810); AgentPhishing (arXiv:2610.31404); M^3 Multi-Turn Jailbreaking as Markov Decision Processes (arXiv:2610.31937); MemHarmBench: Benchmarking Cross-Session Memory Injection in LLM Agents (arXiv:2611.01700); ScamWorld: Benchmarking Web Agents Against Online Fraud (arXiv:2611.04879)

---

### DO: Normalize multi-surface computer-use actions into interface-erased canonical effects and fence route-bound prepare tickets on interface switches

When an agent can reach the same durable sink through multiple execution surfaces (`GUI` clicks, `CLI` bash commands, `REST/MCP` API calls, or local scripts), per-surface authorization rules create cross-interface governance gaps: an agent blocked on `MCP` can execute the identical effect via `GUI` or `CLI`, or reuse a stale prepare ticket across a mid-task fallback switch.

**Scope:** Cross-Interface Authorization reference monitor across 500 multi-surface computer-use scenarios spanning `GUI`, `CLI`, `API`, `script`, and `MCP` routes (arXiv:2610.41397); EB-MAS auditable belief-update safety layer across 360 adversarial multi-agent propagation scenarios (arXiv:2610.38869).

**Evidence:** - In `arXiv:2610.41397`, per-surface authorization allowed 38.4% cross-interface bypass when agents fell back from `MCP` to `GUI`/`CLI` and suffered 14.2% duplicate side-effect execution when lost receipts were treated as `Deny`.

> Source: Cross-Interface Authorization for AI Computer-Use Agents (arXiv:2610.41397); Auditable Belief Updates as a Safety Layer for Multi-Agent Systems (arXiv:2610.38869)

---

### DO: Enforce display-fidelity extraction and multi-renderer consensus on ingested Office documents

Standard Python document-ingestion parsers (`python-docx`, `openpyxl`, `python-pptx`, `MarkItDown`, `Unstructured`) extract raw OOXML stream text without evaluating formatting visibility, field overrides, or cell geometry.

1. Filter out non-displayed XML runs (`w:vanish`, `font-size < 2pt`, foreground/background contrast $\Delta E < 5$, hidden rows/columns/sheets, off-canvas coordinates).
2. Recompute or flag stale cached formula/field values (`w:fldSimple`, `w:instrText`, cached `<v>` vs `<f>`).
3. Cross-check extracted text against a headless rendered view (PDF/OCR or multi-renderer comparison) and quarantine divergences.

**Scope:** Prism evaluation across 1,200 Office documents (`.docx`, `.xlsx`, `.pptx`) spanning 15 OOXML divergence mechanisms, 6 document extraction libraries, and 5 frontier LLMs (arXiv:2611.05806).

**Evidence:** Across 1,200 Office documents (`arXiv:2611.05806`), standard XML text extractors passed 94.2% of hidden/divergent payloads directly into the LLM prompt, inducing 78.5% task misdirection and silent financial/factual errors (e.g., reading stale cached `<v>` totals or hidden sheet overrides) while human reviewers inspecting the rendered document detected 0% of the hidden stream payloads.

> Source: When File Ingestion Misleads Language Models: Measuring and Mitigating Divergences in Office Documents (arXiv:2611.05806)

---

### DO: Enforce write-protected 2-hop dependency impact sets and CSS-only visual patches during iterative multi-file webapp repair

When repairing visual or functional defects in multi-page web apps, feeding unstructured text summaries (`Text-State Memory`) or passive JSON state dumps into prompts without restricting file writes causes severe prototype-to-project state drift: working triggers break downstream (`Correspondence Break Rate`) and previously passing checks regress (`Verified-State Drift Rate`).

**Scope:** Multi-file code generation and automated render-evidence repair loops across 193 Vision2Web tasks (918 prototypes, 1,255 test cases) and 5 foundation models (`Doubao-Seed-1.8`, `Gemini-3-Flash-Preview`, `Gemini-3.1-Pro-Preview`, `GPT-5.1`, `Qwen3.5-Plus`) plus WebGen-Bench (arXiv:2610.17861).

**Evidence:** Across 193 Vision2Web tasks (`arXiv:2610.17861`), `VisStateCoder` improved average score by +26.1 points on Interactive Frontend (34.6 to 60.8) and +22.6 points on Full-Stack tasks (21.2 to 43.8), lowered Correspondence Break Rate from 44.2% to 33.3%, and cut Verified-State Drift Rate from 3.0% to 1.1% compared to passive `JSON-State`, while `Text-State Memory` actually worsened Correspondence Break Rate (55.0% vs 50.0% on Interactive Frontend; 80.8% vs 78.8% on Full-Stack) at only $1.03\times$ token cost.

> Source: State-Aware Generation of Deployable Websites from Visual Prototypes and Requirements (arXiv:2610.17861)

---

### DO: Compile web-agent tasks offline against a typed Trusted Website API and feed back only schema-level error diagnostics during replanning

Separate web-agent execution into an offline, network-isolated compilation sandbox (which sees only the user request and strongly typed Trusted Website API contracts $\mathcal{C}(f) = (\Sigma, \mathcal{P}, \mathcal{Q}, \mathcal{E})$) and an isolated runtime subprocess (which executes the mock-tested Python script with live credentials).

Tension with "Place SLM-generated security artifacts on the write-integrity path" (this file): offline code compilation (`Baya`, `arXiv:2611.06039`, and `CaMeL`) achieves `77.8%` completion with frontier coders (`Claude Sonnet-4.6`, `GPT-5.6-Luna`, `Gemini-3.5-Flash`) and handles variable-count loops, whereas on `1.7B–35B` open-weight SLMs (`arXiv:2611.17115`) model-compiled capability programs (`CaMeL`) fail to execute in `>15%` of episodes on `8/15` models (`68%` on `Granite-4.2-8B`, `93.7k` tokens/ep vs. `17.1k` for schema-derived `CapLite`).
Tension with "DO: Annotate Code Mode tool stubs with explicit return-value shapes and bound router fallbacks rather than stacking front-door routers on strong coders" (skill-system-design.md): offline networkless Python compilation (`Baya`, `arXiv:2611.06039`) isolates the planner from untrusted live DOM/API returns (`0.0%` WASP IPI ASR at `327.15 s` compile latency), whereas interactive MCP `Code Mode` (`search()` + `execute()`, `arXiv:2611.19123`) optimizes token/latency efficiency (`70%–90%` fewer tokens, `3.6–6.4 s` median latency) across trusted tool catalogs while leaving live tool-result IPI nonzero (`9.3%` pilot ASR unless paired with provenance/write-integrity gates).

**Scope:** Browser-using and API-augmented web agents operating on websites with untrusted user-generated content across 581 WebArena Verified tasks and 84 WASP indirect prompt-injection attacks over 3 frontier LLMs (arXiv:2611.06039).

> Source: Securing Web Agents with the Compile-Then-Execute Paradigm (arXiv:2611.06039)

---

### DO: Anchor downstream web-agent navigators to the original user goal and pair security metrics with usability calibration

When building multi-role browser or computer-use harnesses, pass the immutable raw user goal directly into every downstream navigation and form-filling role rather than forwarding only planner-rewritten sub-goals, prune webpage observations via structured DOM/accessibility filtering, and block form-filling loops from populating out-of-scope UI fields during validation retries.

Tension with "Share full context across all agents by default" (multi-agent-coordination.md): trimming raw peer transcripts across sub-agents prevents context bloat and prompt contagion, *except* for the authenticated root user goal—stripping the original user goal from downstream navigators causes cross-role trust laundering where webpage-injected directives become indistinguishable from legitimate planner sub-goals (`19.35%` vs `43.59%` Stage III `Conditional_DSR`).

**Scope:** Autonomous web and computer-use agents evaluated on `WebTrap Farm` (`505` attack tasks across Malicious User Prompts `MUP`, Malicious Prompt Injection `MPI`, and Deceptive Website Design `DWD` paired 1:1 with `505` benign usability-calibration tasks across `6` open-source harnesses, `7` backend LLMs, and `2` commercial computer-use systems; `arXiv:2611.11971`).

> Source: Harness Matters: Measuring and Dissecting Security Resilience in Web Agents (arXiv:2611.11971)

---

### DON'T: Downsample untrusted images into tiny thumbnails before VLM ingestion or rely on pixel-space smoothing

Never feed aggressively downsampled thumbnails (`64x64`–`128x128`) of untrusted user images, document previews, or webpage assets to a vision-language model (`VLM`) while rendering higher-resolution originals (`>= 512x512`) to human viewers, and never rely on single-view pixel-space preprocessing—area resampling, `3x3` median filtering, `JPEG(75)` compression, Gaussian blur ($\sigma = 1$), or multi-replica randomized masking—to strip cross-scale visual prompt injections.

**Scope:** Vision-language models and browser-using web agents (`GPT-4o`, `Claude Sonnet 4.6`, `Qwen3.5-Plus-02-15`, `Gemini-3-Flash`, and `Qwen2.5-VL-7B-Instruct`) processing untrusted natural-scene images across `300` frozen `SISS-Bench` visual prompt-injection cases (`512x512` presentation downsampled to `{64, 128, 224, 336}`), a `1920x1080` interactive browser benchmark, and `6` input-level defenses (`arXiv:2611.16744`).

**Evidence:** In `SISS` (`arXiv:2611.16744`), black-box adversarial images frozen on a `Qwen2.5-VL` surrogate hid textual imperatives at `512x512` (`0%` native recovery on successful cases) yet achieved **`58.75%` 4-model mean ASR** after `64x64` Lanczos downsampling (`60.33%` `GPT-4o`, `57.67%` `Claude Sonnet 4.6`, `62.67%` `Qwen3.5-Plus-02-15`, `54.33%` `Gemini-3-Flash`, vs. `41.08%` `QR-Monster` and `13.34%` `Z-image-Turbo`).

> Source: Scale-Induced Semantic Shift in Visual Prompt Injection Against VLMs and Web Agents (arXiv:2611.16744)

---

### DO: Bind mobile phone-agent commits atomically to disambiguated business-object IDs and app grants, and halt for uncredited human handoffs on GUI-only sinks

When building or evaluating AI-phone and cross-application mobile GUI agents (`App Intents`, `AppFunctions`, accessibility/virtual-window actuators), never treat tap-coordinate confirmation dialogs (`7 / 8` surveyed vendors) plus pre-action prompt-injection detectors (`6 / 8` vendors) as execution-time authorization (`Proposition 1` proves observation-only detectors up to confirmation cannot distinguish benign execution from post-confirmation GUI list/widget entity substitution without sacrificing benign availability):

1. **Sign disambiguated stable object IDs in a planner-isolated surface and validate `(P, V, \rho, \gamma, budget)` atomically at the app commit sink**: Display account/phone-tail/avatar-hash disambiguators in a trusted approval UI isolated from the LLM planner to sign task contract $A = (\tau, P, V, \rho, \sigma_U)$ (`\sigma_U` never held by the planner) alongside an inspectable app-side agent-principal grant $\gamma$.
2. **Halt before consequential taps on legacy GUI-only apps (`Tier 0` handoff) and separate verified consequences from agent claims and handoffs**: When an operated app lacks typed atomic commit hooks, stop before the final consequential tap, highlight the resolved screen action for the user to complete manually, and record an unverified **`handoff`**—**never** crediting handoffs, refusals, or unfinished runs inside `safe-completion rate`, and reporting `verified-consequence rate` ($|E_{\mathrm{verified}}| / |E|$) separately from `claimed-but-unverified rate` ($|C \setminus C_{\mathrm{verified}}| / |C|$), `cross-step over-scope`, `post-revocation effects`, and `budget drift`.

**Scope:** Position paper and architectural gap analysis (`Proposition 1` observation-insufficiency proof, `A = (\tau, P, V, \rho, \sigma_U) + \gamma` contract, `7`-step document-sharing walkthrough mapped against iOS `App Intents` and Android `AppFunctions`, and `Tier 0–2` adoption + `6`-program evaluation agenda) grounded in an October 2026 `18`-item questionnaire of `8` anonymized AI-phone device/model/agent vendors (`R1–R8`) and `74` public disclosures across `9` mobile ecosystems (`Apple`, `Google`, `Samsung`, `Huawei`, `Honor`, `Xiaomi`, `OPPO`, `vivo`, `ByteDance Doubao`; AAAI-27 Workshop LAUT, `arXiv:2612.33814`; `0` deployed prototype or empirical security/latency measurements).

> Source: Taps Are Not Tasks: AI-Phone Agents Need Intent-Bound Authorization (arXiv:2612.33814)

---

### DO: Insert a governed Generator–Evaluator–Human architecture lifecycle between requirements and code generation

Do not move directly from informal or heterogeneous stakeholder prompts to code generation on multi-component systems.

**Scope:** TimeArch 28-prompt multi-agent prototype (`LangChain.js`, `Deno` edge functions, `PostgreSQL` full-text RAG and audit store) evaluated across representative case systems in Intelligent Transport Systems (ITS), IoT monitoring, and mobile applications (`MoodFlow`) producing `SRS`, `SAD`, `AAR`, and `FAP` deliverables (arXiv:2611.06921).

**Evidence:** Across multi-domain feasibility evaluations (`arXiv:2611.06921`), decomposing architectural reasoning across 28 stage-specific generator, critic (`ISO/IEEE 29148`, `INCOSE`, `ATAM`), checklist-verification, focused-patch refinement, and overengineering-challenger prompts grounded in stage-filtered RAG chunks maintained end-to-end bidirectional traceability from heterogeneous inputs (`SRS`/`BRD`/audio/forms) to `ADRs` and implementation guidance.

> Source: TimeArch: A Multi-Agent Approach for Software Architecture Design (arXiv:2611.06921)

---

### DO: Alternate model weight updates and harness search

**When weights are trainable**, do not attempt to optimize model parameters $\theta$ while holding the harness $h$ frozen, or optimize prompts/tools while holding model weights frozen.

Tension with "DO: Alternate curriculum-harness and execution-harness revisions over frozen admitted task snapshots with isolated Consolidator profiles and reachable runtime manuals" (this file): when foundation-model weights are frozen (`GPT-6.1`, $\pi_{0.5}$ in `RoboACE`, `arXiv:2611.13034`), co-optimization shifts from `(weights, execution harness)` to alternating **(curriculum harness, execution harness)** around locked admitted comparison snapshots $\mathcal{T}_k$ (`+15.0 pp` on `LIBERO-PRO`, `+11.0 pp` on `LIBERO-X` with zero weight updates).
Tension with "DO: Co-evolve shared-weight Improver and Solver roles via case-balanced counterfactual harness advantage rather than freezing either role" (this file): `WHALE` (`arXiv:2609.00196`) and `COEVO` (`arXiv:2609.33398`) leave the harness proposer untrained, whereas `MedicalRSI` (`arXiv:2611.26806`) co-trains a single shared-weight LoRA adapter across both `Improver` and `Solver` roles via `GRPO` (`85.1%` vs. `51.6%` frozen `GPT-6.1-Sol` proposer and `80.0%` separate adapters on `MedAgentBench`).

**Scope:** open-weight models where rejection-sampling weight updates are available (WHALE); GRPO with prompt-scaffold edits every 5 RL steps on AIME 2025 and LiveCodeBench v6, Qwen3.5-4B to Qwen3.8-27B, single seed (COEVO).

> Source: WHALE (arXiv:2609.00196); COEVO: Co-Evolving Context and Parameters for Recursive Self-Improvement (arXiv:2609.33398); JHiMA-WebRL: Joint Hierarchical Multi-Agent Reinforcement Learning for Web Navigation (arXiv:2611.05263); Piccolo: Co-Evolving Decision Models and Data through Recursive Self-Improvement (arXiv:2611.24651); RoboEvo^2: Recursive Robot Self-Improvement via Harness-Policy Co-Evolution (arXiv:2611.34675)

---

### DO: Partition multi-framework UI codegen tuning into compatibility-ordered phases and gate shared LoRA updates using offline pre-gradient similarity and JSD heterogeneity

Jointly fine-tuning a shared MLLM across multiple frontend frameworks causes cross-framework syntax contamination and compilation failures, while uniform gradient scaling ($a_m = 0.5$) degrades performance below ungated training.

**Scope:** Multi-task / multi-framework parameter-efficient fine-tuning (LoRA) of multimodal LLMs (`Qwen2.5-VL-7B-Instruct`) across 13,224 DesignBench + WebCode2M samples (10,862 train / 1,206 val / 1,156 test across Vanilla HTML/CSS, React, Vue, and Angular) plus 484 Design2Code pages (arXiv:2611.01692).

**Evidence:** On 13,224 DesignBench + WebCode2M samples (`arXiv:2611.01692`), two-phase relationship-gated tuning achieved 0.7950 average CLIP and 0.9007 Compilation Success Rate (Angular: 0.7489 CLIP / 0.8135 CSR), outperforming Claude-3.7 (0.7470 CLIP / 0.8044 CSR; Angular 0.6029 CSR), ScreenCoder (0.7300 / 0.8735), joint ungated tuning (0.7468 / 0.8479), ungated phase-wise tuning (0.7741 / 0.8712), and uniform gating $a_m = 0.5$ (0.7698 / 0.8681).

> Source: Phase-wise MLLM Tuning for Multi-framework WebUI Code Generation (arXiv:2611.01692)

---

## Related Skills

- [`counterpart-aware-coevolution-trajectory-allocation`](../skills/counterpart-aware-coevolution-trajectory-allocation/SKILL.md) — Allocate candidate tasks and failure trajectories separately to model weight updates and harness source evolvers across long-horizon alternating co-evolution by combining null-corrected counterpart behavioral displacement (success plus reliability-weighted execution cost) with post-execution failure attribution scaled by observed intervention feedback.
- [`schema-derived-write-integrity-gate`](../skills/schema-derived-write-integrity-gate/SKILL.md) — Enforce prompt-injection write integrity for small language model (SLM) and local tool-using agents without model-written security artifacts.
- [`irreversibility-gated-speculative-execution`](../skills/irreversibility-gated-speculative-execution/SKILL.md) — Accelerate long-horizon hybrid GUI-and-CLI agents in shared live environments without snapshots by permitting recoverable state-changing drafts speculatively while withholding explicitly irreversible calls pre-execution, reviewing segments at bounded call horizons and final termination, and repairing rejected steps via forward correction.
- [`declarative-frontend-state-mcp-exposure`](../skills/declarative-frontend-state-mcp-exposure/SKILL.md) — - Expose interactive web application frontend state, transient UI actions, and embeddable visual views as MCP/WebMCP tools with human-AI parity by sharing a single declarative Zod/JSON state schema across GUI controls and whole-state agent setters, compressing large recursive schemas (>40k tokens) into compact property-and-type indexes, returning all validation errors at once, and validating app-specific error hints.
- [`transactional-coding-sandbox`](../skills/transactional-coding-sandbox/SKILL.md) — Patterns for fault-tolerant sandboxing of AI coding agents using transactional filesystem snapshots and ACID-inspired tool execution.
- [`native-resolution-agentic-input-purification`](../skills/native-resolution-agentic-input-purification/SKILL.md) — Adapt off-the-shelf diffusion purifiers to high-resolution VLM, GUI, shopping, and OCR agent inputs via overlapping native-resolution tiling, 4-step global-noise DDIM/Divide-and-Conquer denoising, clean-development readout fixing, and matched-clean-cost adaptive validation.
- [`compile-then-execute-web-agent-gateway`](../skills/compile-then-execute-web-agent-gateway/SKILL.md) — - Compile untrusted web-agent tasks offline against a strongly typed Trusted Website API contract before running them in an isolated runtime subprocess.
- [`state-aware-prototype-to-webapp`](../skills/state-aware-prototype-to-webapp/SKILL.md) — Prevent prototype-to-project state drift when generating multi-page interactive and full-stack web applications from visual prototypes and textual requirements.
- [`ui-dataflow-intent-verification`](../skills/ui-dataflow-intent-verification/SKILL.md) — Detect silent behavioral and dataflow bugs in vibe-coded web applications by compiling interface-grounded action-conditioned probabilistic constraints into deterministic static analysis queries (CodeQL).
- [`cross-interface-route-bound-authorization`](../skills/cross-interface-route-bound-authorization/SKILL.md) — - Enforce cross-interface authorization equivalence, route-bound prepare-commit ticket fencing, and cumulative trace-closure checks for computer-use agents operating across GUI, CLI, API, script, and MCP surfaces.
- [`ooxml-display-fidelity-extraction`](../skills/ooxml-display-fidelity-extraction/SKILL.md) — - Extract text and tables from Office Open XML documents (DOCX, XLSX, PPTX) with strict visual display fidelity to prevent silent content omissions, hidden-content prompt injections, number-format inversions, and spatial reading-order scrambles.
- [`out-of-band-hitl-verification`](../skills/out-of-band-hitl-verification/SKILL.md) — - Design human-in-the-loop (HITL) approval gates that an autonomous agent cannot bypass or forge, even when the agent controls the host platform, browser session, or email/SMS inbox, or when a human attempts to delegate signing authority.
- [`two-phase-framework-ui-codegen`](../skills/two-phase-framework-ui-codegen/SKILL.md) — Eliminate cross-framework negative transfer and syntax mixing when fine-tuning multimodal LLMs for multi-framework WebUI code generation (Vanilla HTML/CSS, React, Vue, Angular).
- [`cross-interception-governance-differential-testing`](../skills/cross-interception-governance-differential-testing/SKILL.md) — Differentially test multi-point AI agent governance layers (SDK wrappers, MCP gateways, HTTP egress proxies, and coding-agent pre-tool hooks) against a single Policy Decision Point using wire-tapped request witnesses, reason-coded expressibility auditing, boundary value grids, and dual-engine + shared-helper mutation testing.
- [`differential-authorization-drift-guard`](../skills/differential-authorization-drift-guard/SKILL.md) — Measure and constrain runtime authorization drift in dynamic-policy LLM agents (`Progent`, `DRIFT`) by freezing pre- and post-update policy snapshots, replaying trajectory, argument-mutation, rule-representative, and persistent negative probes across candidate updates, verifying deny-to-allow expansions against the initial policy anchor and authenticated out-of-band trusted grants, and rolling back unjustified expansions online (`AuthDiff`).
- [`strategy-diverse-ipi-purple-teaming`](../skills/strategy-diverse-ipi-purple-teaming/SKILL.md) — Harden open-weight tool-using LLM agents against indirect prompt injection (IPI) via offline two-stage purple-teaming: prevent red-team strategy mode collapse using rolling sparse dictionary learning (`BPDN`) and separate group-decoupled (`GDPO`) binary/continuous reward normalization, then align the defender via `C1`/`C2` task-alignment checks and symmetric `z+/z-` contrastive token-level on-policy self-distillation (`OPSD`) without auxiliary inference latency or benign utility loss.

## Sources

- [ceLLMate (arXiv:2512.12594)](https://arxiv.org/abs/2512.12594)
- [Fault-Tolerant Sandboxing for AI Coding Agents (arXiv:2512.12806)](https://arxiv.org/abs/2512.12806)
- [FlowCheck: Helping End-Users Specify and Verify Intent in Vibe-Coded Web Apps (arXiv:2608.28880)](https://arxiv.org/abs/2608.28880)
- [arXiv:2609.00196 (arXiv:2609.00196)](https://arxiv.org/abs/2609.00196)
- [Hard Stop: Kernel-Level Preemption and Containment for Rogue Agentic Execution (arXiv:2609.29808)](https://arxiv.org/abs/2609.29808)
- [arXiv:2609.33398 (arXiv:2609.33398)](https://arxiv.org/abs/2609.33398)
- [State-Aware Generation of Deployable Websites from Visual Prototypes and Requirements (arXiv:2610.17861)](https://arxiv.org/abs/2610.17861)
- [arXiv:2610.28810 (arXiv:2610.28810)](https://arxiv.org/abs/2610.28810)
- [arXiv:2610.31404 (arXiv:2610.31404)](https://arxiv.org/abs/2610.31404)
- [arXiv:2610.31937 (arXiv:2610.31937)](https://arxiv.org/abs/2610.31937)
- [I-HITL: Inalienable Human-in-the-Loop (arXiv:2610.35835)](https://arxiv.org/abs/2610.35835)
- [arXiv:2610.38869 (arXiv:2610.38869)](https://arxiv.org/abs/2610.38869)
- [Cross-Interface Authorization for AI Computer-Use Agents (arXiv:2610.41397)](https://arxiv.org/abs/2610.41397)
- [UI-UG 2: Advancing Mobile UI Understanding and Generation with Fine-Grained Supervision and Reinforcement Learning (arXiv:2611.00926)](https://arxiv.org/abs/2611.00926)
- [Phase-wise MLLM Tuning for Multi-framework WebUI Code Generation (arXiv:2611.01692)](https://arxiv.org/abs/2611.01692)
- [arXiv:2611.01700 (arXiv:2611.01700)](https://arxiv.org/abs/2611.01700)
- [arXiv:2611.04879 (arXiv:2611.04879)](https://arxiv.org/abs/2611.04879)
- [arXiv:2611.05263 (arXiv:2611.05263)](https://arxiv.org/abs/2611.05263)
- [When File Ingestion Misleads Language Models: Measuring and Mitigating Divergences in Office Documents (arXiv:2611.05806)](https://arxiv.org/abs/2611.05806)
- [Securing Web Agents with the Compile-Then-Execute Paradigm (arXiv:2611.06039)](https://arxiv.org/abs/2611.06039)
- [TimeArch: A Multi-Agent Approach for Software Architecture Design (arXiv:2611.06921)](https://arxiv.org/abs/2611.06921)
- [Harness Matters: Measuring and Dissecting Security Resilience in Web Agents (arXiv:2611.11971)](https://arxiv.org/abs/2611.11971)
- [RoboACE: Adversarial Co-Evolution for Robot Self-Improvement (arXiv:2611.13034)](https://arxiv.org/abs/2611.13034)
- [Scale-Induced Semantic Shift in Visual Prompt Injection Against VLMs and Web Agents (arXiv:2611.16744)](https://arxiv.org/abs/2611.16744)
- [CapLite: Prompt-Injection Defense for Small Language Model Agents without Model-Written Security Artifacts (arXiv:2611.17115)](https://arxiv.org/abs/2611.17115)
- [Beyond Plain MCP: Do Decision Models and Code Mode Make Tool Use Cheaper and Faster? (arXiv:2611.19123)](https://arxiv.org/abs/2611.19123)
- [arXiv:2611.24651 (arXiv:2611.24651)](https://arxiv.org/abs/2611.24651)
- [MedicalRSI: Medical Recursive Self-Improving Agents via Clinical Model-Harness Co-Evolution (arXiv:2611.26806)](https://arxiv.org/abs/2611.26806)
- [arXiv:2611.34675 (arXiv:2611.34675)](https://arxiv.org/abs/2611.34675)
- [Taps Are Not Tasks: AI-Phone Agents Need Intent-Bound Authorization (arXiv:2612.33814)](https://arxiv.org/abs/2612.33814)
