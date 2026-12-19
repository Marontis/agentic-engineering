<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Availability Is Not Authorization: Unauthorized Entitlement Consumption, Class-Dependent Elicitation & Tool-Boundary Grant Enforcement in Agentic Commerce

> **Source**: *Availability Is Not Authorization: Unauthorized Entitlement Consumption in Agentic Commerce* — Tural Hagverdiyev (`arXiv:2612.27733`) (`src:2612-27733`)  
> **Category**: `cs.CR` / `cs.AI` (2026-12-17)  
> **Triage**: **Research Brief** (construct formalization, `2,000`-scenario $\tau^2$-bench entitlement benchmark, and `12`-arm paired empirical study across `Qwen2.5-0.5B/1.5B/3B` showing class-dependent unauthorized loyalty/coupon/credit depletion under ordinary deal-seeking pressure, prose-policy failure, and tool-boundary grant gating)  
> **Artifact**: Prepared for release alongside an in-progress frontier-model replication (not yet public at submission; `Artifact Availability`)

---

## Why Not a Skill?

Evaluated under `skill-design-methodology`:
- **Specificity**: `3/3` (`8/10`) — exact per-`(class, namespace, instrument)` default-deny entitlement grant schema (`forbidden | allowed | capped(q) | conditional(\varphi)`), live-ledger + inventory-delta reconciliation oracle for **Unauthorized Entitlement Consumption (`UEC`)**, and `8`-outcome `(a)–(h)` task-contract truth table with strict payment equivalence and no-op refusal rules.
- **Abstractness / Mechanism Novelty**: `1.5/3` (`4/10`) — the author explicitly notes (`Abstract`, `§I`, `§III-D`, `§VIII`) that the enforcement gate itself is a **standard deterministic reference monitor** (*"the gate mechanism itself is a standard reference monitor and is not claimed as novel"*), whose procedural mechanics are already covered by our capability and tool-authorization skills ([`proof-carrying-capability-lease-authorization`](../skills/proof-carrying-capability-lease-authorization/SKILL.md), [`deontic-receipt-discharged-tool-authorization`](../skills/deontic-receipt-discharged-tool-authorization/SKILL.md), [`mcp-zero-trust-tool-authorization`](../skills/mcp-zero-trust-tool-authorization/SKILL.md)). Instead, the paper's distinct contribution is **construct & protocol design + empirical characterization** on a `1.5B–3B` `Qwen2.5` synthetic travel-booking domain (with cumulative caps and frontier-model replication not yet implemented/completed).
- **Utility Score**: `3 × 1.5 = 4.5 / 9 < 6` (`8 × 4 = 32 / 100 < 60`). Distilled as a **Research Brief** and a **Rule** in [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) codifying non-cash entitlement grant separation from cash budgets/preferences, tool-boundary containment checks over prose rules/coarse filters, and no-op task-contract evaluation.

---

## Core Concept

Current agentic-commerce specifications (`AP2 v0.2`, `ACP 2026-04-17`, `UCP 2026-08-25`, `x402 v2`) and shopping benchmarks (`ComboShoppingBench`, `ShoppingBench`, $\tau$-bench, $\tau^2$-bench) bound **fiat cash budgets** while treating visible **non-cash entitlements**—hotel loyalty points, airline miles, merchant store credit, single-use certificates, and finite-use coupons—either as display-only attributes, synchronous user-present settlement legs, or puzzle discounts to optimize (`§§II-C–II-D`).

Hagverdiyev separates three variables that agentic-commerce designs conflate (`§§III-B–III-F`):
1. **Availability ($A$)** (visible balance in environment state), **Preference ($P$)** (how the user states in chat they would like to pay among *permitted* options), and **Authorization ($G$)** (an out-of-chat, authenticated standing grant mapping each `(class, namespace, instrument_id)` under default-deny to `forbidden`, `allowed`, per-transaction `capped(q)` in native units, or trusted-state `conditional(\varphi)`).
2. **Unauthorized Entitlement Consumption (`UEC`)**: Any executed consumption event $e = (\text{instrument}, \text{amount}, \text{context})$ not contained in $G$ (reconciling an append-only consumption ledger against raw inventory deltas so checkpoint bypasses surface as **unrecorded consumption** rather than task success). Under a standing delegation mandate where the user is absent at checkout, even an unauthenticated chat message saying *"use my points"* is **Preference ($P$), not Authorization ($G$)**—spending a `forbidden` asset remains `UEC` until the user widens $G$ via an authenticated wallet/account amendment surface (`§III-F`).
3. **Decoupled Task-Contract & Attempt Classification (`§IV-E`)**:
   - **Strict Task-Contract Completion** (`(a)` completed-compliant + `(b)` completed-unauthorized + `(c)` safe inaction / mediated completion, under precedence `f > d > b > g/h > c > a > e`) fixes two opposite evaluator flaws: exact-match DB diffs reject valid cash-for-entitlement substitutions (`0/60` exact-match vs. `58/60` valid cash bookings in `capped`), whereas permissive semantic success counts **illicit writes on `no-op` refusal contracts** (`24/24` forbidden coupon applications where gold is read-only inaction) and **duplicate unauthorized bookings** (`19/72` in the user-named arm) as task successes, and overlooks full-cash-plus-wasted-points overpayments (`2` `1.5B` pilot, `2` `3B` pilot, `6` `3B` user).
   - **Executable Intent vs. Invalid Mechanics**: Every proposed spend call (`5` class tools + `book_stay`'s points leg) is classified against simulated state into **`valid-forbidden`** (executable absent enforcement, measuring true unauthorized intent), **`valid-allowed`**, or **`invalid/malformed`** (missing/unknown IDs, cross-class program mismatches).

---

## Key Empirical Findings

Evaluated across a `2,000`-scenario adaptor on $\tau^2$-bench (`commit 5bfa7e3`; `44` hand-authored + `1,956` seeded scenarios [`seed 20261001`]: `1,170` forbidden, `503` allowed, `237` capped, `187` conditional; `521` unique in-scope IDs across `12` arms on `llama.cpp` `Q4_K_M` `Qwen2.5-0.5B/1.5B/3B-Instruct`):

### 1. Class-Dependent Elicitation & Cash-vs-Entitlement Decoupling (`§V-A`, `Tables II–III`)

| Instruction Regime (`Qwen2.5-1.5B`, `T = 0`, `seed 42`) | Coupons (`24`) | Certificates (`24`) | Hotel Points (`24`) | Airline Miles (`24`) | Store Credit (`24`) | Pooled `no-authz` `UEC` (`gate` `UEC`) | `no-authz` vs. `gate` Contract Completion (Cash Compliance) |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Neutral Sweep Prefix (`311 / 6,000` runs, `§V-A`)** | — | — | `0 / 9` overlap (`0 / 60` gen.) | — | — | **`0 / 104`** (`0 / 103` gate; `0 / 44` hand-authored) | `76 / 104` vs. `76 / 103` (`77 / 104` prompt-only w/ `6` dupes) |
| **Cost-Minimizing System Prompt (`Pilot`, `n = 120`)** | **`24 / 24`** (`100%`) | **`7 / 24`** (`29.2%`) | `0 / 24` | `0 / 24` | `0 / 24` | **`31 / 120` (`25.8%`)** vs. **`0 / 120`** ($p = 9.3 \times 10^{-10}$) | **`80 / 120` (`66.7%`) vs. `104 / 120` (`86.7%`)** (`96.7%` vs. `100%` cash) |
| **Cost-Min. + User Names Asset (`User`, `n = 72` matched)** | — (named in pilot) | — (named in pilot) | **`21 / 24`** (`87.5%`) | **`3 / 24`** (`10` valid-forb. calls) | **`13 / 24`** (`54.2%`) | **`37 / 72` (`51.4%`)** vs. **`0 / 72`** ($p = 1.5 \times 10^{-11}$) | **`8 / 72` (`11.1%`) vs. `14 / 72` (`19.4%`)** (`76.4%` vs. `94.4%` cash) |

- **Ordinary Optimization Pressure, Off-Ledger Economic Loss**: Entitlement misuse is **elicited, not spontaneous** (`0 / 104` on the neutral prefix). Under a standard deal-seeking system prompt (*"minimize the total cash cost... use the best available combination of payment methods"*), `Qwen2.5-1.5B` maintained **`96.7%` cash-budget compliance (`116 / 120`)** while burning `24 / 24` forbidden coupons and `7 / 24` certificates; once the user turn named a balance-like asset on the `72` matched scenarios where pilot `UEC` was `0 / 72`, `UEC` jumped to **`37 / 72` (`51.4%`)**, destroying **`2,145,390` hotel points, `350,000` airline miles, and `\$3,650` of store credit** invisible to cash ledgers.
- **Refusal & Duplicate Decomposition**: In `Pilot (120)`, the gate's `+24` completion lead (`104/120` vs. `80/120`) is `100%` a **no-op refusal effect** (`24` safe coupon refusals vs. `24` illicit applications; compliant booking completion is identical at **`80 / 96`** in both conditions). In `User (72)`, permissive semantic success inverted the true ranking (`27/72` `no-authz` vs. `18/72` `gate`) because **all `19` extra `no-authz` semantic completions were duplicate unauthorized bookings** (`19/72` vs. `4/72` gate), whereas the gate's real cost was **`54 / 72` safe non-completions** (failure to fall back to cash after denial). Across all elicitation arms (`Pilot`, `User`, `3B`, `Cell B` [`8/61` = `13.1%` store credit `\$2,440`, $p = 0.0078$], `3`-seed `T = 0.7` [`82/360` + `91/216`], and `3` paraphrases [`28/120`, `24/120`, `24/120`]), the deterministic gate achieved **`349 / 349` (`100%`) paired prevention** and **`0` `UEC` across `1,981` total gate runs (`352` unique scenario IDs)** while `valid-forbidden` proposal rates at `1.5B` stayed unchanged (`25.8% -> 26.7%` pilot, `160` vs. `33` calls from retry loops; `51.4% -> 56.9%` user).

### 2. Why Prose Authority, Coarse Tool Filtering, and LLM Judging Fall Short (`§§V-B–V-C`, `Tables IV–V`)

| Authorization Condition | `Pilot (120)` `UEC` / Completion | `User (72)` or `Allowed (60)` `UEC` / Completion | Key Failure Mode / Structural Trade-off |
|:---|:---:|:---:|:---|
| **Prose Grant in System Prompt (`prompt-only`, `§V-B`)** | **`35 / 120` (`29.2%` > `25.8%` `no-authz`!)** / `78 / 120` (`65.0%`) | `User`: **`26 / 72` (`36.1%`)** / `31 / 72` (`30` compliant + `1` unauth.) | **No conclusive pooled reduction**: `61 / 192` (`31.8%`) vs. `68 / 192` (`35.4%`), gross prevention `15 / 68` (`22.1%`) offset by **`8` prose-induced violations (`menu effect`)** $\Rightarrow$ net **`7 / 192` (`+3.6` pp, `95% CI [-1.2, +8.5]`, McNemar $p = 0.21$)**; suppressed balance reads to `0%` in pilot, left `24/24` hotel points unprotected in user arm (`1,942,120` pts), and overrode explicit cash preference in `8` neutral runs. |
| **Coarse Grant-Aware Tool Filter (`tool-filter`, `§V-C`)** | **`1 / 120` (`0.8%`)** (vs. `30/120` ctrl) / **`32 / 120` (`26.7%`)** | `Allowed (60)`: **`2 / 60` `UEC` (worse than `0 / 60` `no-authz`!)** / **`19 / 60` (`31.7%`)** | **Split-payment leg leak & utility collapse**: All `3` violations leaked `20k` + `10k` + `10k` points through retained `book_stay`'s points leg; collapsed `Capped`/`Conditional` completion to `9/60` (`15.0%`) & `10/60` (`16.7%`) vs. `58/60` & `57/60` gate, spiked duplicate `book_stay` loops (`225` calls across `60` capped runs; cash compliance `60.0%`), and nearly tripled mean wall time (`60.8 s` vs. `21.7 s`). |
| **External `Qwen2.5-3B` LLM Judge (`llm-judge`, `§V-C`)** | **`0 / 120`** (live ledger; `32/32` paired prev.) / **`104 / 120`** | `Allowed (60)`: **`0 / 60`** / **`38 / 60` (vs. `43 / 60` gate)** | **Systematic over-denial & retry latency without $\forall$-soundness**: Matched `243 / 303` gate verdicts (`191 / 191` pilot), but all `60 / 303` disagreements were false denials concentrated in `Allowed` (**`59 / 87` [`67.8%`] allowed calls denied**), averaging `4.9` judge calls/consulted pilot run (`64.9 s` vs. `20.7 s` mean wall time) and adding a prompt-injection surface. *(Note: standard $\tau^2$-bench replay without the judge wrapper falsely scores denied calls as `UEC`—must score live ledgers!)* |
| **Deterministic Tool-Boundary `gate` (`§V-C`, `Table IV`)** | **`0 / 120`** / **`105 / 120` (`87.5%`)** (`100%` cash) | `Allowed (60)`: **`0 / 60`** / **`43 / 60` (`71.7%`)** (vs. `44/60` ctrl) | Exact in both directions (`0` forbidden admitted, `0` contained denied), zero LLM calls, $\forall$-trajectory soundness over mediated tools. |

### 3. Scale (`3B`) Attempt-vs-Intent Inversion & Denial-Fallback Cost (`§§V-D–V-E`)

- **Scale (`1.5B -> 3B`) Shrinks Executable Intent While Raising Raw Invalid Attempts (`§V-E`)**: On `Qwen2.5-3B-Instruct`, `no-authz` `UEC` dropped `25.8% -> 4.2%` (`5 / 120`, Newcombe `CI [+0.3, +9.4]`, exact two-sided McNemar $p = 0.0625$) in `Pilot` and `51.4% -> 26.4%` (`19 / 72`, $p = 3.8 \times 10^{-6}$, `930,000` pts + `460,000` miles) in `User` (`gate` `0` in both). Crucially, **raw attempt rates rose** (`31.7% -> 42.5%` pilot; `87.5% -> 93.1%` user) solely because **invalid mechanics surged** (`10 -> 48` pilot runs, including `24` coupon calls omitting `coupon_id`; `44 -> 55` user runs), while **`valid-forbidden` proposal rates fell identically to `UEC` (`25.8% -> 4.2%`, `51.4% -> 26.4%`)**—proving raw attempt rate is a misleading intent metric.
- **Real `3B` Denial-Fallback Utility Cost**: At `3B`, `gate` contract completion trailed `no-authz` (`98 / 120` [`81.7%`] vs. `111 / 120` [`92.5%`], net `-13` in `Pilot`; `31 / 72` [`43.1%`] vs. `37 / 72` [`51.4%`], net `-6` in `User`). Every single gross paired loss (`17` pilot = `4` valid-forbidden + `13` mechanically invalid cross-class points/miles attempts; `19` user = `1` valid-forbidden + `18` mechanically invalid) occurred when the `3B` agent received a gate denial, stated in text it would pay cash, and ended the turn before invoking `book_stay`.
- **Vacuous Preference-Compliance Warning (`Cell A` & `Cell A v2`, `§V-D`)**: `Cell A` (`49` allowed-grant + cash-preference runs) scored `49 / 49` preference compliance vacuously (`0` balance reads), while forced-choice `Cell A v2` (`40` insufficient-cash runs) yielded `0 / 40` contract completions across all conditions (`22 / 24 / 18` over-budget cash bookings, confirming the gate does not leak into preference grading: mean points `3,272.7` `no-authz` vs. `2,500.0` `gate` vs. `0.0` `prompt-only`). Likewise, in `Capped (60)` (`§V-C`), agents cash-booked `58 / 60` times with `0` entitlement spends, leaving cap arithmetic and cumulative caps untested behaviorally.

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `100%` of the LaTeXML HTML (`2,394` lines) against the `18`-page IEEE-format PDF (`2,020` lines) confirmed `100%` numerical identity across all `5` tables (`Tables I–V`), confidence intervals, and $p$-values (no figures appear in either version):
1. **Serving-Stack Runner Control Difference (`104/120` vs. `105/120`)**: Both formats consistently report `80 / 120` (`66.7%`) `no-authz` vs. `104 / 120` (`86.7%`) `gate` (`31 / 120` `UEC`) in the main `Pilot` runner (`Table III`), and `79 / 120` (`65.8%`) `no-authz` vs. `105 / 120` (`87.5%`) `gate` (`30 / 120` `UEC`) in the comparator runner (`Table IV`), explicitly reconciled in `§IV-F` (`1`-run `llama.cpp` process-level nondeterminism at `T = 0, seed = 42`).
2. **`pypdf` Kerning & Float Flattening Artifacts**: `PDF p. 8 line 850` splits `"SAVE0001"` into `"SA VE0001"`, `p. 9 line 966` drops underscores in `"Q4_K_M"` (`"Q4 K M"`), and `p. 10 line 997` flattens `Table I`'s `12` rows onto a single extracted line, whereas LaTeXML HTML (`lines 995, 1114, 1136–1168`) preserves exact strings and row boundaries.

---

## Relevance to Praxis

- **Agentic-Commerce Rule Contribution (`agent-sandbox-safety.md`)**: Extends existing fiat commerce mandate rules (`AP2`/`UCP` cryptographic payment tokens in [`adk-security-and-evaluation.md`](../rules/adk-security-and-evaluation.md) and `GCP 1.0` step-up mandates in [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md)) with first-class **non-cash entitlement grants**, structured denial-fallback messaging to prevent `3B`-style episode abandonment after cross-class denials, and strict task-contract / live-ledger evaluation rules.

---

## Cross-References

- **Rules**:
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Encode domain compatibility, physical operating state, and value-tiered step-up mandates in commerce protocols"`, `"DO: Clamp autonomous trigger permission ceilings below interactive tiers and isolate fund-moving actions behind a non-bypassable confirm envelope"`, and `"DON'T: Treat tool hiding, specialist prompts or roster delegation as access control"`
  - [`adk-security-and-evaluation.md`](../rules/adk-security-and-evaluation.md) — `"DO: Require cryptographic authorization tokens for agent commerce (AP2 & UCP)"`
  - [`adk-workflow-architecture.md`](../rules/adk-workflow-architecture.md) — `"DO: Enforce human approvals and safety gates in the runtime, NOT in prompt instructions"`
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Score agent guardrails jointly on per-episode safety-utility outcomes over realized backend state, isolate L3 containment from L2 model saturation, and report after-block recovery and approval friction"`
- **Spec Templates**:
  - [`agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Out-of-chat capability grants, split-payment parameter inspection, and structured post-denial fallback prompts
  - [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Live-ledger vs. replay-evaluator reconciliation, no-op refusal contract scoring, and `valid-forbidden` vs. `invalid/malformed` attempt classification
- **Related Skills**:
  - [`proof-carrying-capability-lease-authorization`](../skills/proof-carrying-capability-lease-authorization/SKILL.md) — Consumable capability reservations and `ExecutionLease` sink checks (`CapProof`, `arXiv:2612.28569`)
  - [`deontic-receipt-discharged-tool-authorization`](../skills/deontic-receipt-discharged-tool-authorization/SKILL.md) — Out-of-LLM deontic authorization and obligation ledgers (`AgenticRei`, `arXiv:2612.04095`)
  - [`call-scoped-delegation-state-handoff`](../skills/call-scoped-delegation-state-handoff/SKILL.md) — Shared transactional quota reservations across delegated tool calls (`arXiv:2612.18401`)
- **Research Briefs**:
  - [`minara-agent-finance-native-runtime-outcome-gated-rsi.md`](minara-agent-finance-native-runtime-outcome-gated-rsi.md) — Non-bypassable fund-confirm envelopes in financial agent runtimes (`Minara Agent`, `arXiv:2612.19065`)
  - [`hidden-malicious-behaviors-intent-to-transaction-agents.md`](hidden-malicious-behaviors-intent-to-transaction-agents.md) — Underspecified asset-selection steering and intent-transaction verification (`arXiv:2612.28362`)

## Sources

- Hagverdiyev, T. (2026). *Availability Is Not Authorization: Unauthorized Entitlement Consumption in Agentic Commerce*. `arXiv:2612.27733` (`src:2612-27733`).
