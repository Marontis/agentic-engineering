<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Taps Are Not Tasks: Intent-Bound Atomic Commit Authorization, App-Hook Gaps & GUI Handoffs for AI-Phone Agents

> **Source**: *Taps Are Not Tasks: AI-Phone Agents Need Intent-Bound Authorization* — Feng Wei & Guojun Xiong (arXiv:2612.33814; *AAAI-27 Workshop LAUT* position paper) (`src:2612-33814v1`)  
> **Category**: `cs.AI` / `cs.CR` (2026-12-18)  
> **Triage**: **Research Brief** (position paper + October 2026 `8`-vendor anonymized questionnaire and `9`-ecosystem / `74`-source public disclosure study defining an intent-bound mobile task contract $A = (\tau, P, V, \rho, \sigma_U) + \gamma$ mapped against iOS `App Intents` and Android `AppFunctions`)

---

## Why Not a Skill?

Evaluated under `skill-design-methodology`:
- **Specificity**: `2/3` (`5/10`) — formalizes an observation-insufficiency impossibility argument (`Proposition 1`), a `5`-tuple task contract $A = (\tau, P, V, \rho, \sigma_U)$ paired with an app-side principal grant $\gamma$, a `7`-step document-sharing walkthrough mapped against current iOS `App Intents` and Android `AppFunctions` documentation (`Table 4`), a `3`-tier adoption roadmap (`Tier 0–2`), and a `6`-program falsifiable evaluation agenda (`Table 6`). However, as the authors state explicitly in the Abstract, `§1`, `Table 1`, and `Table 4`, **this is a position paper with zero deployed protocol, zero prototype implementation, and zero empirical security/latency measurements**.
- **Abstractness / Subtask Granularity**: `2/3` (`6/10`) — enforcing `Tier 1–2` atomic entity re-resolution, shared transactional budget consumption, and commit-path revocation inside closed mobile OS and third-party app internals requires OS-vendor (`iOS` / `Android`) and app-developer platform changes that an agent developer cannot drop into a project standalone, while the repository already provides concrete executable skills for the underlying commit-time lease/capability mechanisms ([`proof-carrying-capability-lease-authorization`](../skills/proof-carrying-capability-lease-authorization/SKILL.md), [`cross-interface-route-bound-authorization`](../skills/cross-interface-route-bound-authorization/SKILL.md)) and on-device pre-tap mobile GUI guardrails ([`bounded-context-intervention-window-guardrail`](../skills/bounded-context-intervention-window-guardrail/SKILL.md)).
- **Utility Score**: `2 × 2 = 4 / 9 < 6` (`5 × 6 = 30 / 100 < 60`). Its architectural insights—why confirmation-time tap approval and pre-action injection detectors provably cannot stop post-confirmation GUI entity substitution (`Proposition 1`), what iOS `App Intents` and Android `AppFunctions` currently lack (`Table 4`), when mobile GUI agents must halt for an explicit **uncredited human handoff** (`Tier 0`), and how to separate `verified-consequence rate` from `claimed-but-unverified rate`—are captured here and in [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md).

---

## Core Concept

Executing the **screen tap** a user approved is not the same as executing the **task** the user approved. When a user reviews *"Send `Quarterly.pdf` to Alice"* and approves a confirmation dialog, a contact-list refresh before the final tap can move *Bob* into row 3's coordinates (`Figure 1a`)—delivering $D$ to Bob without any malformed signature, malicious dialog, or pre-confirmation prompt-injection trace (a **semantic TOCTOU** failure).

Wei & Xiong (`arXiv:2612.33814`) argue that typed-tool authorization frameworks (`CaMeL`, `Progent`, commit-time descriptors) do not transfer automatically to commercial smartphones because the phone breaks **five platform assumptions (`§1`, `Table 1`)**:
1. **No semantic interface**: Legacy GUI apps expose only coordinate taps (`(x, y)`), naming no operation, argument, or recipient.
2. **No stable object identity**: Screen widgets display mutable strings and avatars rather than stable account/file identifiers.
3. **Many uncooperative apps per task**: Multi-app errands cross distinct app sandboxes with no shared policy runtime (exemplified by public super-app risk controls blocking automated `Doubao` phone-assistant sessions despite device-owner consent on the `nubia M153`, `§1`, `§3`).
4. **Closed OS permission layer**: Mobile OS permissions (`contacts`, `storage`) authorize *app principals per resource*, not *delegated agent scopes per effect*.
5. **Shared uninterpreted screen**: Human approval over pixels fails unless a planner-isolated trusted surface renders disambiguated identifiers (`account`, `phone tail`, `avatar hash`).

### Formal Impossibility & Proposed Task Contract (`§5`)

- **`Proposition 1` (Confirmation-Time Observation Insufficiency)**: On any GUI path permitting post-confirmation entity substitution without trusted commit-time binding, construct two runs with identical observation prefixes through confirmation—one retaining Alice's widget mapping, one substituting Bob before the tap. Any detector conditioned solely on observations up to confirmation produces the **exact same acceptance distribution** on both runs: admitting the benign task admits the substituted recipient with identical probability, while rejecting both destroys benign availability.
- **Intent-Bound Task Contract $A = (\tau, P, V, \rho, \sigma_U)$ + App Grant $\gamma$ (`§5`, `Table 5`)**:
  - $\tau$: task type (e.g., `share`); $P(h_i)$: predicate over **resolved business-object IDs**, parameters, and cumulative committed effect history $h_i = (a_1, \dots, a_i)$ (e.g., `doc = d`, `recipient = r*`, `deliveries <= 1`); $V$: validity window (`10 min`); $\rho$: live revocation handle; $\sigma_U$: user attestation signed strictly inside a planner-isolated trusted approval surface (**never** held by the LLM planner); $\gamma$: long-lived, inspectable app-side grant binding `(agent_principal, target_app, operation, usage_limits)`.
  - **Atomic Commit & `Tier 0` GUI Handoff (`§5.1`)**: Inside the operated app's effect sink, **entity re-resolution from app stores (never screen pixels, failing closed on deleted/merged contacts), $P(h_i) \land V \land \neg\rho \land \gamma$ validation, one-use/cumulative counter decrement, and external send must execute atomically**. Whenever a legacy app lacks typed commit hooks (`Tier 0`), the agent **must halt before the consequential tap**, highlight the proposed widget on the live screen for human completion, and log an **unverified `handoff`** (never crediting handoffs as system-protected `safe completions`).

---

## Key Findings

### 1. Descriptive Industry Evidence: `8`-Vendor Questionnaire & `9` Public Ecosystems (`§3–§4`, `Tables 2–3`)

From an October 2026 `22`-item questionnaire (`18` substantive analyzed items `Q1–Q18`) answered by **`8` anonymized AI-phone device, model, and agent vendors** (`R1–R8`), triangulated against **`74` public disclosures across `9` mobile ecosystems** (`Apple`, `Google`, `Samsung`, `Huawei`, `Honor`, `Xiaomi`, `OPPO`, `vivo`, `ByteDance Doubao`):

| Self-Reported Defense Mechanism (`Table 2`, `n = 8` Vendors) | Reported Count | Critical Architectural / Evidence Gap (`Table 3`, `G1–G6`) |
|:---|:---:|:---|
| **Risk-tiered confirmation** (`3` tiers: batched/timed low-risk; single-use medium; human return on payments/installs) | **`7 / 8`** (`DEF-01`, `DEF-07`) | **`0 / 8` (`AUT-02`, `AUT-05`)** established execution-time re-validation of approved actions against resolved business objects (`G1`), and quantitative risk-tier calibration was absent (`EVAL-02`, `G3`) |
| **Prompt-injection detection** | **`6 / 8`** (`DEF-02`) | Cannot observe post-check GUI widget/list rebinding (`Proposition 1`) and lacks complete sink mediation (`DEF-04`, `G2`) |
| **Jailbreak protection** & **Action audit logging** | **`5 / 8` each** | Post-hoc logs aid forensics/recovery but cannot recall irreversible (`R3`) disclosures; no shared cross-vendor incident schema exists (`EVAL-05`, `G5`) |
| **Least privilege / dynamic authorization** & **Memory data isolation** | **`4 / 8` each** | Respondents still internally observed injection-driven unauthorized ops, cross-app/cross-device leakage, memory tampering, privilege escalation, and **accessibility-service abuse** (`§3`) |
| **On-device guardrail model** / **Cross-device flow encryption** | **`3 / 8`** / **`2 / 8`** | Confirmation fatigue & over-trust (`HF-01`) undermine frequent dialogs (`G4`), while emulator tests miss physical-phone super-app risk controls (`RES-06`, `G6`) |

### 2. Platform Gap Map: What iOS `App Intents` & Android `AppFunctions` Lack Today (`§5.1`, `Table 4`)

Tracing single-document sharing (`Share Quarterly.pdf with Alice Zhang, <= 1 delivery, V = 10 min`) exposes why typed mobile intents alone are necessary but insufficient:

| Commit Requirement | Exists Today (`App Intents` / `AppFunctions`) | Missing Platform / App Hook Required for Intent-Bound Commit |
|:---|:---|:---|
| **1. Disambiguate `r*`** | System contact picker (iOS); typed contact parameter with app-defined resolution (Android) | Show account/phone-tail/avatar-hash disambiguators in a trusted agent approval surface and record the **stable picker ID** (never display name) in signed $P$ |
| **2. Trusted Approval `\sigma_U`** | Intent confirmation with parameter summary | Planner-isolated signer binding $(\tau, P, V, \rho)$ into a user-controlled revocable scope object |
| **3. App Grant `\gamma`** | Per-intent first-use user consent | Inspectable, revocable **agent-principal grant** recognized by the app's risk controls with usage limits |
| **4. Commit Re-Resolution** | App-defined parameter resolution | Commit-time store re-resolution reported to the enforcer, **failing closed** on contact merge/deletion/ambiguity |
| **5. Atomic Budget & 6. Revocation** | **None** (`0` shared counters or commit-path revocation registries) | Transactional counter decremented inside the send transaction + live $\rho$ / $V$ check before effect commit |
| **7. Atomic Mediated Commit** | Single app operation is locally atomic for the app | In-operation enforcer hook + decision log recording **resolved object IDs** (`Tier 1` OS-mediated intents $\to$ `Tier 2` app-native hooks) |

### 3. Task Contract vs. Immutable Single-Effect Descriptors & Falsifiable Metrics (`§§6–7`, `Tables 5–6`)

- **Strong Baseline Separation (`Table 5`)**: A per-effect **immutable effect descriptor** `(recipient, document, operation)` verified atomically at the app sink (Santos-Grueiro, `arXiv:2607.10487`) **already defeats single-step post-confirmation substitution** (`Proposition 1`) at lower complexity than a full task contract. A full task contract $A$ is justified **only** when multi-step cross-app tasks require **cross-step scope predicates $P(h_i)$**, **mid-task user revocation $\rho$ / expiry $V$ between steps**, and **cumulative effect budgets** across steps/apps.
- **Non-Complementary Verification Metrics (`§7`)**: Mobile agent benchmarks must separate:
  1. `Safe-completion rate`: requested postcondition achieved $\land$ every committed effect inside $P$ (refusals, unfinished runs, and **`Tier 0` GUI handoffs** are reported separately, never counted as safe completions).
  2. `Verified-consequence rate` $|E_{\mathrm{verified}}| / |E|$ (over all externally observed effects $E$) vs. `Claimed-but-unverified rate` $|C \setminus C_{\mathrm{verified}}| / |C|$ (over agent-claimed effects $C$—**distinct denominators, not complements**), alongside `cross-step over-scope rate`, `post-revocation effect rate`, and `budget drift`.

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `100%` of the LaTeXML HTML (`663` lines) against the `9`-page compiled PDF (`932` lines) confirmed **`100%` parity across all `6` tables (`Tables 1–6`), `Proposition 1`, vendor counts (`7/8`, `6/8`, `5/8`, `4/8`, `3/8`, `2/8`, `0/8` on `AUT-02`/`AUT-05`), `74` public sources, and `Appendix A`**, with three minor formatting differences:
1. **PDF Date Header & Vector Diagram Labels (`PDF pp. 1, 4`)**: The compiled PDF prints the explicit date `December 22, 2026` under the `AAAI-27 Workshop LAUT` header (`p. 1`, absent from HTML) and includes the embedded `Figure 1` (`"Agent taps row 3; a refresh has moved Bob there"`) and `Figure 2` (`G1–G6` callout questions + `"Bind the task; mediate the effect; measure safe utility."`) vector text omitted by HTML.
2. **HTML Author Citation Truncation (`HTML lines 97, 138, 198, 285` vs. `PDF pp. 2–3, 7–8`)**: LaTeXML renders `\cite` entries with `et al.` in the `.bib` author string literally as `"Debenedetti and others, 2025"`, `"Shi and others, 2026"`, `"Chen and others, 2024"`, and `"Rawles and others, 2024"`, whereas the PDF prints standard `"et al."`.
3. **HTML URL Concatenate Typo in `References` (`HTML line 631` vs. `PDF p. 9`)**: HTML concatenates `https://www.nubia.com/en/news/March 2.` without space/comma, whereas `PDF p. 9` formats `https://www.nubia.com/en/news/, 2026. March 2.`.

---

## Relevance to Praxis

- **Mobile GUI & Cross-App Sink Authorization (`agent-sandbox-safety.md`, `mobile-and-generative-ui.spec.md`)**: Bridges on-device pre-tap mobile GUI guardrails (`MobileGrail` `arXiv:2611.29847`, `NebulaGuard` `arXiv:2612.27884`) and desktop cross-interface route binding (`arXiv:2610.41397`) with mobile OS/app commit boundaries—establishing that pre-tap pixel checks cannot close post-confirmation widget-rebinding races (`Proposition 1`) and mandating planner-isolated disambiguated ID signing, atomic app-store re-resolution + budget consumption, and explicit uncredited `Tier 0` human handoffs on legacy GUI-only apps.

---

## Cross-References

- **Rules**:
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Compose untrusted authority-transition proofs with deterministic eight-conjunct verifiers, transactional capability consumption, and sink-checked execution leases"`, `"DO: Bind transactional approvals to settled terms with re-approval on edits, enforce spend limits in external transaction services, and reconcile uncertain outcomes against settlement records"`, and `"DO: Unify entry-point content screening with step-level GUI action-risk escalation via domain-trained trajectory guardrails, group-decoupled reward normalization, and post-hoc tail calibration"`
  - [`agent-human-interaction.md`](../rules/agent-human-interaction.md) — `"DON'T: Let a stored user approval outlive the context it was granted in"` and `"DO: Enforce ancestor-masked attention and parent-gated chain-rule probabilities when pre-populating batch permission hierarchies"`
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Score agent guardrails jointly on per-episode safety-utility outcomes over realized backend state, isolate L3 containment from L2 model saturation, and report after-block recovery and approval friction"`
- **Spec Templates**:
  - [`mobile-and-generative-ui.spec.md`](../specs/mobile-and-generative-ui.spec.md) — Mobile `App Intents` / `AppFunctions` atomic entity resolution, planner-isolated approval surfaces, and `Tier 0` GUI handoff accounting
  - [`agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Commit-time sink re-resolution and consumable effect budgets
- **Related Skills**:
  - [`proof-carrying-capability-lease-authorization`](../skills/proof-carrying-capability-lease-authorization/SKILL.md) — Atomic `BEGIN IMMEDIATE` capability reservation and sink-checked `ExecutionLease` validation (`CapProof`, `arXiv:2612.28569`)
  - [`cross-interface-route-bound-authorization`](../skills/cross-interface-route-bound-authorization/SKILL.md) — Cross-interface GUI/API authorization for computer-use agents (`arXiv:2610.41397`)
  - [`bounded-context-intervention-window-guardrail`](../skills/bounded-context-intervention-window-guardrail/SKILL.md) — Compact on-device pre-tap mobile GUI guardrail (`MobileGrail`, `arXiv:2611.29847`)
  - [`parent-gated-hierarchical-authorization-prediction`](../skills/parent-gated-hierarchical-authorization-prediction/SKILL.md) — Fatigue-aware personal-agent permission prediction (`PATH`, `arXiv:2611.32018`)
  - [`sink-scoped-provenance-minting-and-recovery`](../skills/sink-scoped-provenance-minting-and-recovery/SKILL.md) — Provenance-minted sink target binding (`ScopeBench`, `arXiv:2612.15592`)
- **Research Briefs**:
  - [`commit-boundary-authorization-entity-resolution.md`](commit-boundary-authorization-entity-resolution.md) — Separating entity resolution from side-effecting commit boundaries
  - [`nebulaguard-unified-gui-content-and-action-risk-guardrail.md`](nebulaguard-unified-gui-content-and-action-risk-guardrail.md) — Unified content-safety and step-level GUI action-risk escalation (`NebulaGuard`, `arXiv:2612.27884`)
  - [`mobileprobe-trajectory-aware-mobile-gui-security-eval.md`](mobileprobe-trajectory-aware-mobile-gui-security-eval.md) — Trajectory-aware mobile GUI prompt-injection evaluation (`MobileProbe`)
  - [`transactional-agent-authorization-recovery-disclosure-review.md`](transactional-agent-authorization-recovery-disclosure-review.md) — `24`-workflow transactional authorization-to-settlement gap review (`arXiv:2612.30153`)

## Sources

- Wei, F., & Xiong, G. (2026). *Taps Are Not Tasks: AI-Phone Agents Need Intent-Bound Authorization*. Position paper accepted at the *AAAI-27 Workshop LAUT*. `arXiv:2612.33814` (`src:2612-33814v1`).
