<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Partial-Information Multi-Agent Coordination in Supply Chain Disruption Recovery: Why Decision Aids Alone Induce Premature Abandonment and Where Guardrails Still Fall Short

> **Source**: *LLM-based Multi-Agent Coordination for Supply Chain Disruption Recovery under Partial Information* — Ge Zheng, Guangya Hao, Lea Karbevska, & Alexandra Brintrup (arXiv:2612.30988) (`src:2612-30988`)  
> **Category**: `cs.MA` / `cs.AI` (2026-12-18)  
> **Triage**: **Research Brief** (`1,920`-run controlled negative-and-ablation study on `192` synthetic `3`-firm disruption cases with a single `4`-bit quantized `Qwen3-30B-A3B-Instruct-2507` checkpoint, demonstrating that deterministic rule coordination beats LLM negotiation while isolating premature-switching vs. premature-commitment failure modes)

---

## Why Not a Skill?

Evaluated under `skill-design-methodology`:
- **Specificity**: `2.5/3` (`7.5/10`) — clear `3`-agent (`Buyer`, `Supplier`, `Carrier`) partial-information message protocol under a `B = 16`-message budget (`Eqs. 1–2`), paired with `3` decision-aid fields and `4` deterministic action-space guardrails (`§3.3`, `Table 1`).
- **Abstractness / Subtask Granularity**: `1.5/3` (`4/10`) — the study is an **empirical negative/diagnostic benchmark** on a `2`-stage manufacturing delivery toy model (`32` uncalibrated synthetic templates, `1` local `4`-bit `Qwen3-30B-A3B-Instruct-2507` model with reasoning disabled and `8`-token action-index output, and decision aids/budgets tuned on preliminary runs over the *same* `192` cases, `§4.3`) where a `15`-line **deterministic rule-based policy outperforms every LLM configuration** (`127 / 128` exact global optima vs. `£12.0` and `£7.7` excess Carrier-disruption costs even with full aids + guardrails). Moreover, routing deterministic scheduling/arithmetic rules into code rather than LLM calls is already established in [`skill-system-design.md`](../rules/skill-system-design.md) (`"DO: Keep deterministic steps in code and explicit graph edges; delegate to LLMs only for reasoning"`).
- **Utility Score**: `2.5 × 1.5 = 3.75 / 9 < 6` (`7.5 × 4 = 30 / 100 < 60`). Its distinct, non-obvious multi-agent coordination findings—that **exposing cost-vs-fallback decision aids *without* action-space guardrails quadruples missed recoveries (`21 -> 84`, `76 / 84` within the first `7` messages)**, and that **guardrails eliminate bad exits (`0 / 384`) yet shift failures to premature commitment before querying remaining partner offers (`51 / 52` suboptimal selections)**—belong as a research brief and a sharp guardrail rule in [`multi-agent-coordination.md`](../rules/multi-agent-coordination.md).

---

## Core Concept

When independent organizational agents (`Buyer`, `Supplier`, `Carrier`) hold private operational records (`Figure 1`: buyer demand $q \in [12, 30]$, deadline $d \in [45, 75]\text{ min}$, deferral $m \in [10, 30]\text{ min}$, rescheduling cost $h \in [\pounds 20, \pounds 100]$, and job-switching fallback cost $F$; `1–2` supplier dispatch sites $a_s$, release times $r_s$, quantities $u_s$, handling costs $h_s$; `2–5` carrier slots $a_v, p_v, \tau_v, u_v$ with transport costs $k_v \in [\pounds 60, \pounds 240]$), recovering from a canceled second-stage pickup or lost inventory requires sequential offer solicitation and `4`-message bilateral confirmation (`1` proposal + `1` confirmation per partner on an identical package $(s, v, z)$, $z \in \{0, 1\}$) within a shared budget of **$B = 16$ messages** (`1` unit per message or invalid action; `§2.1–2.2`, `§3.1`).

Even though **deterministic code modules** already compute exact Eq. (1) package feasibility ($a_s = a_v$, $q \le \min(u_s, u_v)$, $r_s \le p_v$, $p_v + \tau_v \le d + zm$) and cost ($h_s + k_v + zh$) over disclosed offers and validate bilateral commitments (`§2.2`), the agents must still decide *who to query next*, *when to stop querying and propose*, or *when to abandon recovery for fallback $F$*. Zheng et al. evaluate four regimes across **`192` cases** (`32` templates $\times$ `2` disruption sources [Carrier, Supplier] $\times$ `3` feasibility classes [`Direct` $z=0$, `Coupled` $z=1$ deferral required, `No feasible recovery`] = `128` feasible + `64` infeasible cases; `1 × 192` rule-based + `3 settings × 3 seeds {173, 419, 811} × 192` LLM runs = **`1,920` verified runs** on `4`-bit MLX `Qwen3-30B-A3B-Instruct-2507`, `T = 0.2`, reasoning disabled, `2`-token action-index replies within an `8`-token cap):

1. **Deterministic Rule-Based Benchmark (`§3.2`)**: Buyer queries whichever partner has been consulted less often, considers only packages costing $< F$, and initiates bilateral confirmation only when (i) $\ge 1$ partner already confirmed, (ii) $< 7$ messages remain, or (iii) both partners report no further offers; partners disclose lowest-cost feasible releases/slots in ascending cost order and confirm admissible proposals.
2. **Baseline LLM (`Table 1`)**: Indexed admissible actions + local records + remaining budget $B$, with no cost-delta aids or action pruning.
3. **LLM + Decision Aids (`§3.3`, `Table 1`)**: Appends to the Buyer prompt (i) exact cost difference $(h_s + k_v + zh) - F$ for every disclosed feasible package, (ii) exact messages needed to confirm each package, and (iii) remaining message budget after one more request–response pair, plus zero-LLM auto-execution whenever only `1` admissible action exists.
4. **LLM + Decision Aids + Action Guardrails (`§3.3`, `Table 1`)**: Adds `4` hard pre-LLM action-space constraints: (G1) Buyer may only propose packages costing $< F$; (G2) Buyer may request another offer only if enough messages remain post-response to confirm the affordable package needing the fewest messages (or $\ge 4$ messages remain if none found yet); (G3) Buyer may switch jobs (`cost F`) **only** when neither an affordable package nor an admissible offer request remains; and (G4) Supplier and Carrier must confirm admissible packages containing their disclosed offers.

---

## Key Findings

### 1. Incremental Operating Cost & Decision-Aid Backfire (`Table 2`, `10,000`-Template Bootstrap `95%` CIs)

| Multi-Agent System (`B = 16` messages) | Carrier: `Direct` (£) | Carrier: `Coupled` (£) | Supplier: `Direct` (£) | Supplier: `Coupled` (£) | Paired Cost Delta (`95%` Template-Bootstrap CI) |
|:---|:---:|:---:|:---:|:---:|:---|
| **Rule-Based Benchmark** (`1` run/case) | **`123.4`** | **`176.1`** | **`148.0`** | **`190.9`** | Achieves exact full-information minimum $C^\star$ in **`127 / 128` (`99.2%`)** feasible cases (`§4.2`) |
| **Baseline LLM** (`3` seeds/case) | `141.8` | `203.1` | `165.2` | `210.8` | vs. Rule-based: **`+£18.4 [8.3, 29.4]`**, **`+£27.0 [11.9, 45.0]`**, **`+£17.2 [4.6, 31.5]`**, **`+£19.9 [6.7, 37.1]`** (all `4` significant) |
| **LLM + Decision Aids** (`3` seeds/case) | **`163.4`** (worst) | **`205.8`** (worst) | **`183.0`** (worst) | **`227.5`** (worst) | vs. Baseline LLM: **`+£21.6 [5.6, 39.9]`** (Carrier Direct) & **`+£17.8 [5.2, 32.9]`** (Supplier Direct) **cost *increase***; Coupled `+£2.8 [-17.3, 19.5]` & `+£16.7 [-6.2, 38.5]` n.s. |
| **LLM + Aids + Guardrails** (`3` seeds/case) | `135.4` | `183.8` | `152.4` | `195.9` | vs. LLM + Aids: **`-£28.0 [-46.9, -12.7]`**, **`-£22.0 [-35.9, -9.7]`**, **`-£30.6 [-50.1, -13.5]`**, **`-£31.6 [-52.7, -13.8]`**; vs. Rule-based: still **`+£12.0 [3.2, 22.6]`** & **`+£7.7 [1.2, 15.9]`** worse on Carrier (`+£4.4 [-2.1, 12.6]` & `+£5.0 [0.0, 12.8]` n.s. on Supplier) |

*(On all `64` `No feasible recovery` cases, all four systems switch jobs at cost $F$ with `£0.0` difference.)*

### 2. Three-Way Error Decomposition: Premature Switching vs. Premature Commitment (`Table 3`, `§4.2`)

Across the `128` feasible cases (`64` runs/source for Rule-based; `192` runs/source = `384` total feasible runs per LLM setting):

| Multi-Agent System | Cost-Inefficient Recovery (`cost > F`) | Missed Recovery Opportunity (`switched at F` despite `< F` package existing) | Suboptimal Package Selection (`C* < cost <= F`) | Total Suboptimal Feasible Runs | Dominant Behavioural Mechanism (`§4.2`) |
|:---|:---:|:---:|:---:|:---:|:---|
| **Rule-Based** (`128` runs) | **`0 / 128`** (`0/64, 0/64`) | **`0 / 128`** (`0/64, 0/64`) | **`1 / 128`** (`0/64` Carrier, `1/64` Supplier) | **`1 / 128` (`0.8%`)** | Balances partner polling until `< 7` messages remain or offers exhaust |
| **Baseline LLM** (`384` runs) | `41 / 384` (`23/192` C, `18/192` S) | `21 / 384` (`8/192` C, `13/192` S) | `49 / 384` (`33/192` C, `16/192` S) | `111 / 384` (`28.9%`) | Confirms overpriced packages (`> F`) and misprices disclosed combinations |
| **LLM + Decision Aids** (`384` runs) | `20 / 384` (`15/192` C, `5/192` S) | **`84 / 384` (`4.0x` jump: `39/192` C, `45/192` S)** | `29 / 384` (`16/192` C, `13/192` S) | **`133 / 384` (`34.6%`)** | **`76 / 84` (`90.5%`) missed recoveries quit within the first `7` messages** (`only 5 / 84` from budget exhaustion): seeing negative/absent early margins triggers conservative early exit! |
| **LLM + Aids + Guardrails** (`384` runs) | **`0 / 384`** (enforced by G1) | **`0 / 384`** (observed under G2–G4) | **`52 / 384` (`1.79x` jump vs. Aids: `29/192` C, `23/192` S)** | **`52 / 384` (`13.5%`)** | **`51 / 52` (`98.1%`) lock in the best *currently disclosed* `< F` package early** before querying partners for a cheaper undisclosed slot/release |

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `100%` of the `LaTeXML` HTML (`582` lines) against the `6`-page `IFAC`/preprint two-column PDF (`656` lines):
1. **Complete Numerical Parity**: Every value in `Tables 1–3`, `Eqs. 1–2`, and prose matches verbatim across HTML and PDF.
2. **PDF Figure 1 Private-State Breakdown (`PDF p. 2`)**: `LaTeXML` renders only the `Figure 1` caption, whereas `PDF p. 2` enumerates the exact asymmetric local fields held by each role (`5` Buyer fields, `5` Supplier fields, `6` Carrier fields) and the `4`-stage message cycle (`Request recovery offers -> Identify compatible recovery options -> Propose identical recovery terms -> Obtain confirmation from both partners`).
3. **Methodological Caveats Disclosed in `§§3.3–3.4, 4.3`**: (a) All `3` roles share one `4`-bit quantized `Qwen3-30B-A3B-Instruct-2507` checkpoint with **reasoning mode disabled** (`2`-token action index); (b) template-bootstrap `95%` CIs (`10,000` resamples of the `32` templates) are unadjusted for multiple comparisons; and (c) $B = 16$ and the decision-aid/guardrail rules were designed after preliminary runs on the **same `192` cases** (no held-out evaluation split).

---

## Relevance to Praxis

- **Partial-Information Negotiation & Guardrail Design (`multi-agent-coordination.md`)**: Establishes two actionable multi-agent engineering rules: (1) when partner discovery and bilateral commitment follow structured resource/deadline constraints (`Eq. 1`) without unstructured semantic ambiguity, **deterministic balanced-polling + reserve-budget rules beat LLM multi-agent negotiation** (`127 / 128` optimal vs. `52–133 / 384` suboptimal); and (2) when LLMs *are* used under partial information, **never inject cost-vs-fallback decision aids without pairing them with premature-exit guardrails AND minimum information-acquisition / partner-polling floors**, because cost-margin visibility makes non-reasoning LLMs bail out to fallback within the first `7 / 16` messages (`21 -> 84` missed recoveries), while fallback-blocking guardrails alone cause satisficing commitment to the first `< F` offer (`51 / 52` remaining errors).

---

## Cross-References

- **Rules**:
  - [`multi-agent-coordination.md`](../rules/multi-agent-coordination.md) — `"DO: Prefetch policy-required state via system queries outside agent step budgets, keep write policies off orchestrators, and pair frontier final-answer review with code gates"` and `"DO: Decompose agent handoffs into tiered precommit and post-output verification obligations while seeding mandatory platform safety constraints"`
  - [`skill-system-design.md`](../rules/skill-system-design.md) — `"DO: Keep deterministic steps in code and explicit graph edges; delegate to LLMs only for reasoning"`
- **Spec Templates**:
  - [`adk-multi-agent-a2a.spec.md`](../specs/adk-multi-agent-a2a.spec.md) — Bilateral `4`-message commitment handshakes, budget-reserve invariants, and balanced partner-polling floors
  - [`adk-agentic-workflow.spec.md`](../specs/adk-agentic-workflow.spec.md) — Deterministic feasibility/cost pre-calculators vs. action-space pruning gates
- **Related Skills**:
  - [`obligation-tiered-handoff-verification`](../skills/obligation-tiered-handoff-verification/SKILL.md) — Precommit obligation checks on multi-agent handoffs (`FormalClaw`, `arXiv:2612.00411`)
  - [`typed-operator-ir-multi-agent-orchestration`](../skills/typed-operator-ir-multi-agent-orchestration/SKILL.md) — Keeping quantitative multi-agent aggregation in deterministic operators (`TradingTeam`, `arXiv:2612.23566`)
- **Research Briefs**:
  - [`policy-placement-evidence-access-multi-agent-ehr.md`](policy-placement-evidence-access-multi-agent-ehr.md) — Upstream state-query failures and deterministic system prefetching under fixed action budgets (`arXiv:2612.17996`)
  - [`ajug-multi-agent-planning-ceiling-verified-repair-refusal-confound.md`](ajug-multi-agent-planning-ceiling-verified-repair-refusal-confound.md) — Exact solver-verified constraint relaxation vs. multi-agent LLM negotiation (`arXiv:2612.19414`)
  - [`cyberplayground-repository-vulnerability-auditing-defensive-lessons.md`](cyberplayground-repository-vulnerability-auditing-defensive-lessons.md) — Voluntary early-stop satisficing (`93.4%`) in budgeted agent search (`arXiv:2612.18102`)

## Sources

- Zheng, G., Hao, G., Karbevska, L., & Brintrup, A. (2026). *LLM-based Multi-Agent Coordination for Supply Chain Disruption Recovery under Partial Information*. `arXiv:2612.30988` (`src:2612-30988`).
