<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Who Holds the Wallet? Multivocal Review of Authorization, Preventive Safeguards & Recovery Disclosures in Transactional AI Agents

> **Source**: *Who Holds the Wallet? A Multivocal Review of Authorization and Recovery Disclosures in Transactional AI Agents* — Apurba Bose, Sandip Nandi, Aishwarya Bose, & Soovadeep Bakshi (arXiv:2612.30153) (`src:2612-30153`)  
> **Category**: `cs.CR` / `cs.SE` (2026-12-18)  
> **Triage**: **Research Brief** (software-engineering multivocal literature review across `4` bibliographic databases, `arXiv`, and bounded grey literature coding `37` core sources [`36` evidence families] across `24` deployed/pilot/discontinued transactional workflows of `23` organizations into a `6`-table relational evidence base + `10`-item `RC-01–RC-10` reporting checklist)  
> **Code & Dataset**: `https://github.com/soovadeep/transactional-agents` (`v2.4`)

---

## Why Not a Skill?

Evaluated under `skill-design-methodology`:
- **Specificity**: `2/3` (`6/10`) — provides a well-structured `6`-table relational disclosure schema (`Workflows`, `Observations`, `Claims`, `Assessments`, `Evidence_links`, `Sources`, plus derived `Workflow_profiles`), `5` evidence tiers (`Requirement`, `Capability`, `Configuration`, `Execution report`, `Outcome claim`), `4` disclosure grades (`D`, `P`, `NR`, `NA`), `5` transaction-stage control groups (`C1–C5`), and a `10`-item reporting checklist (`RC-01–RC-10`). However, it is an observational audit of *public disclosures* rather than an executable runtime enforcement mechanism.
- **Abstractness / Subtask Granularity**: `2/3` (`6/10`) — spans payments, e-commerce, and travel booking, while concrete runtime authorization, capability leasing, and compensating-transaction procedures are already decomposed into standalone skills in this repository ([`proof-carrying-capability-lease-authorization`](../skills/proof-carrying-capability-lease-authorization/SKILL.md), [`deontic-receipt-discharged-tool-authorization`](../skills/deontic-receipt-discharged-tool-authorization/SKILL.md), [`dual-obligation-approval-auditing`](../skills/dual-obligation-approval-auditing/SKILL.md), [`out-of-band-hitl-verification`](../skills/out-of-band-hitl-verification/SKILL.md), [`residual-auth-state-preservation`](../skills/residual-auth-state-preservation/SKILL.md), and [`transactional-coding-sandbox`](../skills/transactional-coding-sandbox/SKILL.md)).
- **Utility Score**: `2 × 2 = 4 / 9 < 6` (`6 × 6 = 36 / 100 < 60`). Its highest-leverage engineering value is the empirical baseline of what production transactional agents actually disclose (and fail to disclose)—especially `0 / 24` uncertain-outcome record reconciliation, `2 / 24` re-approval on changed terms, `4 / 24` proposed-action checks, `27 / 38` capability-only claims, `0 / 24` independently verified transaction outcomes, and `0 / 24` workflow-specific adversarial test rates—captured here and as a normative guardrail in [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md).

---

## Core Concept

As AI agents cross from *advisory assistance* (searching catalogs, comparing fares, drafting carts) into *delegated execution* (initiating transfers, completing checkouts, issuing refunds, modifying reservations), public documentation routinely conflates **platform capabilities** (a framework *can* pause for approval or log a guardrail check) with **enabled workflow configurations** and **verified operational outcomes**.

Following Garousi et al.'s software-engineering multivocal literature review (MLR) protocol (`§4`), the authors queried `4` scholarly databases (`Scopus` `174`, `Web of Science` `59`, `IEEE Xplore` `49`, `ACM Digital Library` `2`) plus `arXiv` (`191`) (`475` total records $\to$ `402` deduped $\to$ `4` to full text) alongside `6` fixed Google queries (`first 5 pages` / `50` ranked results per query $\to$ `277` records: `23` duplicates, `16` already-included workflows, `213` excluded, `25` to full text) covering `1 January 2022 – 10 December 2026` (documented re-run `13 December 2026`; workflow source updates checked through `17 December 2026`). A blind human audit of `100 / 612` `Claude Opus 5.5` pre-screen exclusions (`65` database, `35` grey literature) confirmed **`0 / 100` eligible primary records (`95% CI [0%, 3.6%]`)**, while surfacing `1` unretrieved eligible workflow (`Navan Edge`, `1 / 100`, `95% CI [0.03%, 5.4%]`) via a secondary listicle.

The resulting `v2.4` core dataset covers **`37` sources (`36` grey literature + `1` first-party peer-reviewed EMNLP Industry Track paper on `Ryt Bank`)** grouped into **`36` evidence families**, **`24` operational workflows across `23` organizations** (`6` payments, `8` commerce, `10` travel; `17` production, `6` pilot, `1` discontinued; `20` end-user workflows + `2` checkout protocols [`PayPal WebMCP`, `Google UCP`] + `2` payment-network infrastructures [`Mastercard Agent Pay`, `Visa Intelligent Commerce`]), **`29` dated observations**, and **`38` claims** (`33` on selected observations), keeping `4` non-core background cases (`Stripe` sandbox refund demo, `Moffatt v. Air Canada`, `PocketOS` production DB deletion, and `OpenAI Operator`'s reported unauthorized `$31.43` grocery purchase) and `METR`'s `OpenAI / Hugging Face` forensic trace (`112,062` records, `~$400,000` in analysis API credits) strictly quarantined outside core totals.

Two human coders graded all `144` primary disclosure cells (`24` workflows $\times$ `6` dimensions `C1–C5, G9`), `198` intervention/recovery profile fields (`22` workflows $\times$ `9` fields), and `96` approval-timing fields (`24 × 4`) blind from linked verbatim passages, achieving **`123 / 144` agreement ($\kappa = 0.70$, linearly weighted $\kappa = 0.78$)** on the heatmap (`69 / 78` [$\kappa = 0.76$] Round 1; `37 / 48` [$\kappa = 0.55$] Round 2 press-release workflows; `6 / 6` `Navan Edge`; `11 / 12` `WF-23/24`), **`185 / 198` ($\kappa = 0.90$)** on workflow profiles (`99 / 110` [$\kappa = 0.72$] intervention; `86 / 88` [$\kappa = 0.89$] failure response), and **`91 / 96` ($\kappa = 0.80$)** on approval timing.

---

## Key Findings

### 1. Safeguard & Evaluation Disclosure Matrix Across `24` Workflows (`RQ2`, `Tables 3–4`, `Figures 5–6`)

Across the `144` graded cells (`24` workflows $\times$ `6` dimensions), only **`16` cells (`11.1%`) are Concrete (`D`)**, **`31` (`21.5%`) are Partial (`P`)**, and **`97` (`67.4%`) are Not Reported (`NR`)**:

| Dimension (`Figure 5` / `Table 4`) | Payments (`n = 6`) | Commerce (`n = 8`) | Travel (`n = 10`) | Total `D + P` (`/ 24`) | Exact `D / P / NR` Breakdown | Key Disclosed Patterns & Gaps |
|:---|:---:|:---:|:---:|:---:|:---:|:---|
| **`C4` Human Decisions** | `4` | `6` | `6` | **`16 / 24` (`66.7%`)** | `7 D / 9 P / 8 NR` | **`13 / 24` pre-execution approval** (`10` approve final terms, `3` advance mandate, `2` checkout handback), **only `2 / 24` (`Otto`, `Navan Edge`) report renewed approval after post-approval changes**; `4` during-exec customer escalation/handback, `3` operator escalation, `6` report no human intervention |
| **`C3` Access & Token Limits** | `4` | `6` | `2` | **`12 / 24` (`50.0%`)** | `3 D / 9 P / 12 NR` | Concentrated in **external payment networks, wallets & bank gateways** (`Mastercard MDES Agentic Token`, `Visa Trusted Agent Protocol`, `Stripe Shared Payment Token` / `Link`, `ChatGPT Wallet` `PAR`, `Ryt Bank` limits/`2FA > RM250`) rather than inside the agent |
| **`C5` Containment & Recovery** | `2` | `5` | `4` | **`11 / 24` (`45.8%`)** | `3 D / 8 P / 13 NR` | Mostly delegated to merchants of record and card chargebacks (`8 / 24`); **`0 / 24` report record reconciliation after uncertain outcomes** |
| **`C2` Proposed-Action Checks** | `2` | `0` | `2` | **`4 / 24` (`16.7%`)** | `2 D / 2 P / 20 NR` | Only `Otto` (corporate policy + single-traveler flight limit), `Ryt Bank` (schema validator), `BLIK` (predefined purchase conditions), and `HTS Assist` (traveler/airline-policy checks); **`0 / 8` commerce workflows** |
| **`G9` Safety / Eval Evidence** | `3` | `0` | `0` | **`3 / 24` (`12.5%`)** | `0 D / 3 P / 21 NR` | Only `PayPal WebMCP` (`~2x` speed / `4.6x` lower compute sandbox), `Klarna` (first-month chat volume), and `Ryt Bank` (`2,000` test cases, `< 1.5%` production hallucinations); **`0 / 24` report adversarial test rates** |
| **`C1` Input / Output Guardrails** | `1` | `0` | `0` | **`1 / 24` (`4.2%`)** | `1 D / 0 P / 23 NR` | Disclosed by **`1` workflow (`Ryt Bank` guardrail agent)** across all `24` deployments, despite untrusted product pages, invoices, and travel listings entering preparation |

### 2. Delegated Recovery & Uncertain-Outcome Blindness (`RQ3`, `Figure 7A`)

- **Merchant/Card-Network Delegation Without Agent-Error Reconciliation**: Disputes and refunds are delegated to merchants of record, card networks, or human support staff in **`8 / 24` workflows**, handled by the agent itself in **`2 / 24`** (`Klarna`, `HTS Assist`), and unreported in **`14 / 24`**. Disruption rebooking is agent-aware in **`2 / 24`** (`Otto`, `Navan Edge`, both approval-gated) and delegated in `2 / 24` (`20` `NR`). Live credential/token revocation is disclosed in **`1 / 24`** (`Mastercard` issuer-app token revocation, which halts future charges—*containment*—without reversing already-settled charges—*recovery*).
- **Zero Uncertain-Outcome Reconciliation (`0 / 24`)**: **None of the `24` workflows (`0 / 24`)** discloses record reconciliation after a timeout, interrupted tool call, or partial multi-leg booking (`Figure 7A`), and **`0` sources** document an attempted remedy or verified restoration of a customer's financial position (`§5.2`). As `§2.3` (`Table S1`) notes, framework checkpoint/interrupt primitives (e.g., `LangGraph` interrupts or log-only `on-fail` guardrail handlers) can **re-execute non-idempotent external side effects on resume** unless paired with deterministic idempotency keys and external settlement verification.

### 3. Capability-Heavy Evidence & Absence of Independent Outcome Verification (`RQ4`, `Figure 7B`)

- **Evidence-Type Skew (`38` Core Claims)**: **`27 / 38` (`71.1%`)** claims describe **capabilities only**, `4 / 38` (`10.5%`) describe enabled **configurations** (`Otto`, `Ryt Bank`, `Navan Edge`), `4 / 38` (`10.5%`) are **execution reports** (`Odessia` closure, `Klarna`'s rehiring of human dispute agents, `Santander` and `Danske Bank` pilot payments on `Mastercard Agent Pay`), `3 / 38` (`7.9%`) are **outcome claims** (none reporting adversarial block/bypass denominators), and `0 / 38` are formal specification requirements.
- **Three-Tier Independence Audit**:
  1. *Author independence*: **`8 / 24` workflows** have at least one source independent of the operator (`16 / 24` rely strictly on first-party sources, including `Ryt Bank`'s bank-authored EMNLP paper).
  2. *Independent corroboration of a graded claim*: **`6 / 24` workflows** (`Klarna`, `Vayo`, `Instinct`, `Navan Edge`, `Google AI Mode hotel booking`, `Expedia on Muse`); operational friction (such as `Klarna` reopening human support hiring for complex disputes) appears primarily via independent reporting.
  3. *Independent verification of transaction outcomes*: **`0 / 24` workflows** confirm any agent-reported transaction outcome against independent payment-processor, merchant, or carrier settlement records.
- **Sensitivity Invariance (`§5.3`)**: Removing payment-network layers (`22` workflows: `13` pre-exec approval, `16 C4 / 4 C2 / 1 C1 / 3 G9`; `20` end-user workflows: `11` pre-exec approval, `14 C4 / 4 C2 / 1 C1 / 2 G9`), restricting to `17` production workflows (`9` pre-exec approval, `11 C4`, showing structured consent/handoff protocols remain concentrated in pilots), or restricting to `8` independently sourced workflows (`6 C4`, `0 C1`, `0 C2`) leaves every gap intact.

### 4. Ten-Item Transactional Engineering & Reporting Standard (`Table 5`, `RC-01–RC-10`, `§5.4`)

To close the gap between capability claims and auditable transactional safety, `Table 5` (`RC-01–RC-10`, mapped to `NIST AI RMF 1.0` `Govern / Map / Measure / Manage` in `Table 6`) specifies ten engineering and disclosure obligations—distilled in `§5.4` into three core architectural mandates:
1. **Approval-to-Settlement Parameter Binding & Re-Approval on Change (`RC-03`, `RC-06`)**: Display exact transaction parameters (`amount`, `currency`, `recipient/merchant`, `items/itinerary`, `fees`), bind the approval token deterministically through settlement with idempotency/retry deduplication, Separate `request`, `authorization`, `execution`, and `settlement` states, and **force fresh approval whenever terms change after preparation**.
2. **External Deterministic Service Limits Over In-Agent Prompts (`RC-02`, `RC-04`, `RC-05`)**: Enforce spending caps, merchant/category exclusions, `2FA` step-up thresholds, least-privilege token scopes, and outbound egress limits deterministically **in the external payment, wallet, or gateway service** rather than inside model prompts, explicitly distinguishing **fail-closed** enforcement from **log-only** guardrail configurations.
3. **Uncertain-Outcome Record Reconciliation & Denominator-Backed Adversarial Audits (`RC-07`, `RC-08`, `RC-09`, `RC-10`)**: Never treat an agent's `"completed"` message or an HTTP submission acknowledgement as settlement; implement explicit timeout/partial-booking halting, token revocation, and **independent reconciliation against processor, merchant, or carrier settlement records**, and report test denominators (`total tasks`, `attack attempts`, `task vs. attack success`, `false alarms`, `human review workload`, and separate `staff hours / cash loss / API credit` forensic costs).

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `100%` of the LaTeXML HTML (`794` lines) against the `58`-page Elsevier-formatted PDF (`3,151` lines) surfaced four notable manuscript details:
1. **End-User Layer Arithmetic Slip (`18` in `§4.4` vs. `20` in `§5.3`)**: In `§4.4` (`HTML line 204` / `PDF p. 17`), the layer breakdown reads *"an end-user workflow (18), a checkout protocol that an end-user agent calls (PayPal WebMCP, Google UCP; 2), or payment-network infrastructure that agents of other organizations use (Mastercard Agent Pay, Visa Intelligent Commerce; 2)"* (`18 + 2 + 2 = 22`, reflecting the count before the final re-check added `WF-23` `Google AI Mode hotel booking` and split `WF-24` `Expedia hotels on Meta Muse`), whereas `§5.3` Sensitivity Check 1 (`HTML line 397` / `PDF p. 36`) correctly states **`20` end-user workflows** (`20 + 2 + 2 = 24`).
2. **Internal Figure Cross-Reference Slips (`Table 3` Header & `Declarations`)**: In both HTML and PDF, `Table 3`'s sixth column header reads `Claims & Fig. 6 codes` even though its caption accurately states *"The last column lists the workflow's non-NR disclosure codes from Figure 5"*. Similarly, `Declarations -> Data availability` (`HTML line 480` / `PDF p. 46`) refers to `Workflow_profiles` *"backing Figures 7 and 8A"*, whereas the manuscript has only `Figures 1–7` (the profiles back `Figures 6 and 7A`).
3. **Title-Block Affiliation & Journal Header**: LaTeXML HTML prints `Journal: Information and Software Technology` with blank `Affiliation:` labels, whereas the compiled PDF (`p. 1`) omits the journal header and prints `a Independent Researcher` across all four authors.
4. **PDF-Only Vector Diagrams (`Figures 1–7`)**: LaTeXML HTML renders only figure captions, whereas `PDF pp. 5, 8, 18, 42–44` supplies full PRISMA/MLR exclusion breakdowns (`Figure 4`), the complete `24 × 6` per-workflow `D/P/NR` heatmap (`Figure 5`), human-intervention stage counts (`Figure 6`), and agent-aware vs. delegated failure-response bar counts (`Figure 7`). All numbers in prose, tables, and PDF figures agree `100%`.

---

## Relevance to Praxis

- **Action-Boundary & Transactional Recovery Guardrail (`agent-sandbox-safety.md`)**: Grounds our runtime capability-lease (`CapProof`), non-cash entitlement (`UEC`), and pre-signing verification (`Intent2Tx`) rules in empirical deployment evidence across `24` real payment, commerce, and travel workflows—demonstrating why uncertain-outcome reconciliation (`0 / 24` disclosed), post-change re-approval (`2 / 24`), and proposed-action verification (`4 / 24`) must be engineered explicitly into transactional agent runtimes rather than assumed from human-in-the-loop capability checkboxes or merchant chargeback rails.

---

## Cross-References

- **Rules**:
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DON'T: Assume external API calls can be rolled back"`, `"DON'T: Treat HTTP 200 / success tool return codes as workflow success without state verification"`, `"DO: Encode domain compatibility, physical operating state, and value-tiered step-up mandates in commerce protocols"`, `"DO: Compose untrusted authority-transition proofs with deterministic eight-conjunct verifiers, transactional capability consumption, and sink-checked execution leases"`, and `"DO: Separate non-cash entitlement grants from fiat budgets and payment preferences, enforce containment at every spend leg, and score no-op refusal contracts"`
  - [`agent-human-interaction.md`](../rules/agent-human-interaction.md) — `"DO: Present structured, inspectable choices at approval gates"` and `"DON'T: Let a stored user approval outlive the context it was granted in"`
  - [`adk-security-and-evaluation.md`](../rules/adk-security-and-evaluation.md) — `"DO: Require cryptographic authorization tokens for agent commerce (AP2 & UCP)"`
- **Spec Templates**:
  - [`agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Approval-to-settlement parameter binding, external service caps, and post-timeout settlement reconciliation
  - [`adk-agentic-workflow.spec.md`](../specs/adk-agentic-workflow.spec.md) — Idempotent resume guards across human-approval interrupts and uncertain external outcomes
- **Related Skills**:
  - [`proof-carrying-capability-lease-authorization`](../skills/proof-carrying-capability-lease-authorization/SKILL.md) — Consumable one-shot `ExecutionLease` sink checks and `AMBIGUOUS` post-dispatch retry suppression (`CapProof`, `arXiv:2612.28569`)
  - [`deontic-receipt-discharged-tool-authorization`](../skills/deontic-receipt-discharged-tool-authorization/SKILL.md) — Digest-bound single-use approvals and receipt-discharged obligations (`AgenticRei`, `arXiv:2612.04095`)
  - [`dual-obligation-approval-auditing`](../skills/dual-obligation-approval-auditing/SKILL.md) — Auditing both denied-effect suppression and approval completion across model, harness, and workflow layers (`arXiv:2611.19237`)
  - [`out-of-band-hitl-verification`](../skills/out-of-band-hitl-verification/SKILL.md) — Hardware-attested trusted-display HITL approval binding (`I-HITL`, `arXiv:2610.35835`)
  - [`residual-auth-state-preservation`](../skills/residual-auth-state-preservation/SKILL.md) — Preventing stored approvals from replaying across altered task contexts (`arXiv:2609.33910`)
  - [`transactional-coding-sandbox`](../skills/transactional-coding-sandbox/SKILL.md) — Compensating transactions and non-rollbackable external side-effect gating (`arXiv:2512.12806`)
- **Research Briefs**:
  - [`unauthorized-entitlement-consumption-agentic-commerce.md`](unauthorized-entitlement-consumption-agentic-commerce.md) — Why ambient non-cash balances require deterministic per-leg entitlement grants (`UEC`, `arXiv:2612.27733`)
  - [`gcp-safety-aware-automotive-agent-commerce-protocol.md`](gcp-safety-aware-automotive-agent-commerce-protocol.md) — Pre-checkout compatibility/safety gates and `L0–L4` bounded delegation (`GCP 1.0`, `arXiv:2612.01127`)
  - [`minara-agent-finance-native-runtime-outcome-gated-rsi.md`](minara-agent-finance-native-runtime-outcome-gated-rsi.md) — Trigger-clamped permission ceilings and non-bypassable fund-confirm envelopes (`Minara Agent`, `arXiv:2612.19065`)
  - [`commit-boundary-authorization-entity-resolution.md`](commit-boundary-authorization-entity-resolution.md) — Separating entity resolution from side-effecting commit boundaries

## Sources

- Bose, A., Nandi, S., Bose, A., & Bakshi, S. (2026). *Who Holds the Wallet? A Multivocal Review of Authorization and Recovery Disclosures in Transactional AI Agents*. `arXiv:2612.30153` (`src:2612-30153`). Dataset & replication package (`v2.4`): `https://github.com/soovadeep/transactional-agents`.
