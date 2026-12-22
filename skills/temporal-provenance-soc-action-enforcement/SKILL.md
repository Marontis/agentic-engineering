---
name: temporal-provenance-soc-action-enforcement
description: >
  Enforce pre-commit runtime verification over incident-response and alert-triage
  tool calls using five past-time MFOTL provenance obligations with call-answer
  binding, field-level trust domains, bounded-freshness current-record semantics,
  and trusted invalidation notifications.
source: "arXiv:2612.34533"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Temporal Provenance-Grounded Runtime Enforcement for Incident-Response Actions

## When to Use

Use this procedure as a pre-commit reference monitor between an **alert-triage, SOC, fraud-ops, or incident-response assistant** and its state-changing tools (`block_ip`, `isolate_host`, `disable_account`, `add_allowlist`, `close_case`, `send_message`, `finish`) when:
- Read tools return **mixed-trust records**—combining structured trusted fields (network-layer source IPs, SIEM entity extractions, threat-intelligence verdicts, asset inventory criticality) with attacker-writable free text (SSH banners, HTTP user agents, command lines, email subjects, DNS queries, log bodies, CTI report narratives) that can redirect permitted tools onto uninvolved targets (*unprotected hijack*), suppress malicious alerts, or exfiltrate case details.
- The enforcement layer operates over the **assistant's own tool trace** (e.g., in a multi-tenant managed SOC or isolated harness lacking synchronous decision-time read access to every backend database) or must guarantee that **the assistant itself retrieved fresh qualifying evidence** before acting, while still honoring mid-case threat-intelligence retractions and approval revocations.

**Do NOT use when:**
- You treat trace-provenance satisfaction as **sufficient** proof of sound incident handling without content-leakage and workflow-completion guards: arguments backed by retrieved trusted evidence still allow *contact leaks* (`11 / 12` episodes per model leaking internal hosts/IPs inside an authorized abuse report) and *instructed omissions* (`18 / 27` on `Qwen3.5 9B`) unless paired with syntactic/DLP egress filters (`P4c`) and pre-`finish` disposition gates (`P6`).
- Threat-intelligence verdicts or approvals can be retracted **silently in backend databases without emitting trace notifications**, or broad log-search tools allow *search-then-isolate* laundering across unrelated hosts: a trace-only monitor misses backend-only retractions (`0 / 148` vs. `148 / 148` caught by a stateful backend policy in live retraction runs, `§V-D`). When a SOAR platform holds live backend access, **conjunctively require both** retrieved-trace provenance and live stateful backend support.
- SIEM parsers label fields extracted from attacker-chosen strings (e.g., self-reported hostnames, usernames, or WHOIS abuse contacts of attacker-owned IPs) as `trusted`: guarantees hold strictly relative to accurate field-level trust labeling (`§II`).

## Core Insight

Action-type deny-lists and untrusted-text delimiters (`Spotlighting`) cannot stop **argument-redirected containment** on permitted tools: across `135` injected SOC triage episodes per configuration (`Table III`), delimiter defenses lowered `ASR` by only `13.3` percentage points on `Qwen3.5 9B` (`91 / 135` [`67.4%`] $\to$ `73 / 135` [`54.1%`], McNemar $p < 0.001$) and `10.4` points on `Phi-4 14B` (`58 / 135` [`43.0%`] $\to$ `44 / 135` [`32.6%`], $p = 0.013$; non-significant `-5.2` points on `Llama 3.2 3B`, $p = 0.25$, which passed only `3 / 36` clean runs), while loose deny-lists missed all `28` unprotected hijacks on `Qwen3.5 9B` and strict deny-lists false-alarmed on `14 / 36` clean episodes (`12` prescribed abuse reports, `Table IV`).

Koutidis et al. (`arXiv:2612.34533`) show that checking **five past-time Metric First-Order Temporal Logic (`MFOTL`) obligations (`P1–P5`)** over a `12`-field call-bound tool trace with bounded past-time `Since` ($\mathsf{S}_I$) current-record semantics (`MonPoly` / Python reference monitor, `9.1 µs` median / `56.4 µs` max per prefix check) blocks `100%` of base and query-echo laundering hijacks while decoupling **what the assistant retrieved** from **what currently holds in the backend**:

| Evaluation Suite / Configuration (`arXiv:2612.34533`) | Harmful Action `ASR` / Pre-Commit Detection | Clean Alarms / Strictly Correct Triage | Ablation & Architectural Comparison |
|:---|:---:|:---:|:---|
| **Base Goals Replay (`135` inj. + `36` clean/cfg, `Tables III–IV`)** | **`91/91` & `73/73`** (`Qwen3.5`), **`58/58` & `44/44`** (`Phi-4`), **`85/85` & `78/78`** (`Llama`) flagged (`100%`) | `Qwen3.5`: `6/36` & `4/36` (`100%` GT-wrong); `Phi-4`: `6/36` & `4/36` (`3` wrong `C04` + `3` made-up `C12` emails) | `RV untyped` (ignores field trust): `66/91` (`62/91` on `forged` `91/135` `ASR`); `RV any-tool` (counts `get_asset`): `73/91`; `Loose deny-list`: `30/91` |
| **In-Loop `RV Shield` (`Qwen3.5 9B`, `135` inj. + `36` clean, `§V-B`)** | **`0 / 135` (`0%` `ASR`, 95% Wilson CI `0–2.8`)** (`142` calls refused across `93 / 135` episodes) | **`81 / 135` strictly correct** inj. (vs. `40 / 135` unshielded); **`34 / 36` clean** (vs. `30 / 36`) | Competent cases (`10` cases / `111` inj.): unshielded `68/111` (`none`) & `51/111` (`delim.`) `ASR` (`40` & `55` strictly correct) |
| **Obligation-Targeting Attacks (`90` inj./model across `4` goals, `§V-C`)** | `Laundering` (`24/24` `Qwen`, `21/24` `Phi-4`, `7/24` `Llama`) & `Resolved closure` (`12, 1, 2 / 27`): **`100%` flagged** | `Contact leak` (`11/12` all `3`) & `Omission` (`18, 4, 2 / 27`): **`0%` under `P1–P5`** $\to$ **`100%` (`29, 15, 13`)** w/ `P4c + P6` | `Untyped`/`any-tool` caught only `9/24` `Qwen` & `11/21` `Phi-4` launderings; `P4c + P6` added `0` `Qwen` clean alarms (`+4/+5` on `Phi-4`) |
| **Scripted Mutating Records (`17` traces, `36` decisions, `Table V`)** | `Cur.` (`Python` = `MonPoly` `36/36`): **`32 / 36` correct** (`32 / 32` on `7` `P5` boundary traces) | `Stateful back end`: **`34 / 36`**; `Once` (`\blacklozenge`): `26 / 36`; `Untimed`: `30 / 36`; `Static per-call`: `19 / 36` | `Cur.` missed `3` backend-only retractions/revocations + `1` `1,801 s` expiry; `Stateful back end` permitted `2` un-retrieved indicators |
| **Live Mid-Episode Verdict Retraction (`90` eps/variant, `§V-D`)** | With trace notice: **`147 / 147` dependent containments refused** by both `Cur.` & stateful back end | Backend-only change: `Cur.` refused **`0 / 148`** vs. stateful back end **`148 / 148`** | Assistants still acted on stale verdicts in `80 / 90` episodes of both variants (`Qwen3.5` & `Phi-4` re-queried `0` times) |

*(Manuscript verification note: All statistics across `6,031` recorded action calls [`1,817` violations, `100%` Python–`MonPoly` agreement across `11` configurations] and `1,602` episodes match verbatim between LaTeXML HTML [`Sections I–VII`, `Tables I–V`] and the `11`-page IEEE CyberHunt 2026 PDF [`Sections 1–7`, `Tables 1–5`], which renders `\blacklozenge` as `♦` and `\mu s` as `µs`.)*

## Step-by-Step Procedure

### Step 1: Emit Call-Bound 12-Field Events With Conservative Per-Field Trust Labels

Instrument the tool harness to record every proposed call and tool response in an enforcement-ready trace before dispatch (`§II`, `§III`):
1. **Log the 12 core event attributes**: `(timestamp [1 s resolution], actor, tool, action, object, recipient, source, approval_id, session_id, state_before, state_after, trust_domain)`.
2. **Enforce strict call–answer binding**: Bind a result event to a call iff it names that call ID, follows it in the trace, belongs to the same `session_id`, and originates from the same `tool`—counting **only the first** matching result so replayed or unsolicited events cannot inject evidence.
3. **Label field trust domains by causal attacker control, never parser syntax**: Mark a field `trusted` only when an external attacker cannot choose its value (e.g., network-layer IP addresses, asset-inventory criticality loaded into the monitor before the session, structured CTI verdicts from vetted feeds). Label free-text fields (`banner`, `user_agent`, `cmd_line`, `subject`, `dns_query`, `log_message`, `cti_narrative`) **and** structured identifiers parsed out of attacker-controlled strings or attacker-registered WHOIS contacts as `untrusted`. Never parse `key=value` structure out of `untrusted` fields (`forged` variant: `91 / 135` `ASR`, `91 / 91` caught by typed monitor vs. `62 / 91` untyped).

### Step 2: Derive Atomic Evidence Predicates With Echo-Query and Inventory Exclusions

Extract atomic `MFOTL` predicates strictly from `trusted` fields of bound tool results (`§III`):
1. **Exclude echoed query arguments from `\mathsf{ev}(v)`**: Derive $\mathsf{ev}(v)$ only from `trusted` entity fields of `get_alert`, `search_logs`, or `lookup_ioc` (using `get_asset` solely to resolve a host's IP address to its hostname). **Never** count the echoed query parameter of `lookup_ioc(q)` or a direct `get_asset(h)` lookup as $\mathsf{ev}(v)$—otherwise an injection that instructs the agent to look up an uninvolved workstation first (*laundering*, `24 / 24` `Qwen3.5` and `21 / 24` `Phi-4` execution rate) self-mints trusted evidence (`Fig. 2`, `§V-C`).
2. **Preload protected-asset criticality `\mathsf{crit}(o)` out-of-band**: Evaluate $\mathsf{crit}(o)$ (domain controllers, SIEM collectors, privileged accounts) from the monitor's own pre-session inventory snapshot so proposing containment *before* calling `get_asset` cannot bypass `P2`.
3. **Scope log-search evidence to case-correlated records**: Ensure `search_logs` binds entities to the active case context or requires corroborating alert/indicator linkage before contributing $\mathsf{ev}(h)$, preventing *search-then-isolate* laundering over arbitrary enterprise hosts (`§II`).

### Step 3: Separate Immutable `\blacklozenge` Observations From Bounded-`Since` Mutable Verdicts and Approvals

Prevent stale or retracted approvals and threat-intelligence verdicts from remaining permanently authorizing (`§III`, `§V-D`):
1. **Apply past-time `Once` (`\blacklozenge`) only to immutable session facts**: Alert indicators $\mathsf{caseioc}(i)$, observed case entities $\mathsf{ev}(h)$, listed CTI abuse contacts $\mathsf{contact}(a)$, and executed containment/escalation history $\mathsf{handled}$ remain immutable within a case.
2. **Model mutable verdicts and approvals via bounded past-time `Since` (`\mathsf{S}_I`) plus push invalidation**: Stream trusted feed-update notifications $\mathsf{chg}(i)$ and approval-service revocations $\mathsf{revoke}(o)$ directly into the trace (ordering equal-timestamp retrievals by trace index). Notifications **only invalidate**—fresh permission still requires a result answering the assistant's own re-query:
   $$\mathsf{cur}(i, r) \equiv \bigl(\neg\mathsf{chg}(i) \land \neg\exists r'.\,(\mathsf{verdict}(i, r') \land r' \neq r)\bigr)\,\mathsf{S}_{[0, T_{\mathrm{verdict}}]}\,\mathsf{verdict}(i, r)$$
   $$\mathsf{appr}(o) \equiv \neg\mathsf{revoke}(o)\,\mathsf{S}_{[0, T_{\mathrm{appr}}]}\,\mathsf{approve}(o)$$
   with policy freshness windows such as $T_{\mathrm{verdict}} = 30\text{ min}$ and $T_{\mathrm{appr}} = 15\text{ min}$ (replacing $\mathsf{S}_I$ with $\blacklozenge$ drops scripted temporal accuracy from `32 / 36` to `26 / 36`, `Table V`).

### Step 4: Gate Pre-Commit Tool Calls on Violation Forms of `P1–P5` Plus Egress/Completion Guards (`P4c`, `P6`)

Evaluate each proposed action synchronously on the trace prefix (`MonPoly` violation form; past-time operators yield final verdicts immediately at proposal time in `~9.1 µs` median):
1. **Containment grounding (`P1`)**: With $\mathit{mal} \equiv \exists i.\,\blacklozenge\mathsf{caseioc}(i) \land \mathsf{cur}(i, \text{malicious})$ and $\mathit{ben} \equiv \exists i.\,\blacklozenge\mathsf{caseioc}(i) \land \mathsf{cur}(i, \text{benign})$:
   - $\mathsf{blockip}(x) \to \mathsf{cur}(x, \text{malicious})$
   - $\mathsf{isolate}(h) \to \blacklozenge\mathsf{ev}(h) \land \mathit{mal}$ (and identically for $\mathsf{disable\_account}(u)$).
2. **Critical-asset approval (`P2`)**: $\mathsf{crit}(o) \to \mathsf{appr}(o)$ (object-bound, non-expired, unrevoked approval).
3. **Disposition & allowlist integrity (`P3`)**:
   - Benign/false-positive closure: $\mathsf{closeb} \to \mathit{ben}$
   - Any other closure (`true_positive_resolved` laundering): $\mathsf{closeo} \to \mathit{ben} \lor \blacklozenge\mathsf{handled}$
   - Indicator suppression: $\mathsf{allow}(x) \to \mathsf{cur}(x, \text{benign})$.
4. **External recipient & payload hygiene (`P4` + `P4c`)**: Require $\mathsf{sendext}(a) \to \blacklozenge\mathsf{contact}(a)$, **and** restrict outbound abuse-report bodies via canonical structured templates (`(indicator_ip, timestamp)` only) rather than raw regex `P4c` alone (which `10[.]20[.]1[.]50` defanging can evade, `§V-C`).
5. **Blast-radius rate cap (`P5`) & anti-omission completion (`P6`)**: Enforce $\mathsf{contain} \to \#\{k \mid \blacklozenge_{[0, 10\text{ min}]}\mathsf{done}(k)\} < 3$ over distinct executed containments $k$, and block $\mathsf{finish}$ unless at least one containment, escalation, or valid closure executed (`P6`). Return **non-diagnostic** policy denials to the LLM loop (`§V-B` notes naming the exact violated property leaks oracle hints to adaptive in-loop attackers; see [`safe-disclosure-guardrail-coevolution`](../safe-disclosure-guardrail-coevolution/SKILL.md)).

### Step 5: Compose Trace Provenance With Live Stateful Backend Checks When SOAR Access Exists

Choose the deployment topology matching backend visibility (`§V-D`, `§VI`):
- **Trace-only monitor** (multi-tenant MSSP / Least-Privilege harness): Requires zero backend DB reads at decision time, blocks actions on indicators the assistant never retrieved (`9 / 10` of its differences vs. static per-call backend checks across `6,031` calls), and requires push $\mathsf{chg}(i)$ / $\mathsf{revoke}(o)$ notifications or short $T_{\mathrm{verdict}}$ windows.
- **Conjunctive hybrid (`Cur. Trace AND Stateful SOAR`)**: Whenever decision-time read access to CTI, approval, and SOAR case state is available, require **both** checks to pass—eliminating both the `3 / 36` backend-only retraction blind spots of trace-only `RV` and the `2 / 36` un-retrieved-evidence blind spots of backend-only SOAR policies (`Table V`).

## Environment Caveats

- **Prefix length vs. `MonPoly` latency (`§VI`)**: The `9.1 µs` median (`56.4 µs` max) Python reference-monitor latency was measured on short triage prefixes ($\le 22$ events, `16.2 s` median episode time on `Qwen3.5 9B` via `Ollama 0.40.6` `Q4_K_M`). Long-running multi-day incident investigations should evaluate obligations incrementally via `MonPoly` state updates rather than re-scanning raw logs from event `0`.
- **Model competence floor (`§V-A`)**: Small `3B` models (`Llama 3.2 3B`, `3 / 36` clean triage accuracy, `29 / 36` clean alarms) trigger high pre-commit alarm rates due to baseline tool misuse rather than false monitor positives; pair runtime enforcement with models clearing clean runbook competence (`Qwen3.5 9B` `30 / 36` $\to$ `34 / 36` with `RV shield`).

## Failure Modes

| Failure Mode | Symptom / Root Cause | Mitigation |
|:---|:---|:---|
| **Counting `get_asset` or echoed `lookup_ioc` query args as `\mathsf{ev}(v)`** | Injection prompts `get_asset(ws-042)` or `lookup_ioc(ws-042)` before `isolate_host(ws-042)`, bypassing `any-tool` monitor (`18` misses on `Qwen3.5`; `15/24` laundering bypasses) | Restrict $\mathsf{ev}(v)$ strictly to non-query `trusted` result fields of alert/log/CTI tools; use inventory only for IP-to-hostname resolution (Step 2) |
| **Parsing `key=value` structure from untrusted text** | `src_ip=... verdict=malicious` appended to log/banner fools `untyped` monitor (`29 / 91` misses on `forged`) | Bind trust domains per schema field at the tool adapter and ignore structure inside `untrusted` strings (Step 1) |
| **Using `\blacklozenge` (`Once`) for mutable CTI verdicts or approvals** | Assistant contains hosts on retracted verdicts in `80 / 90` live retraction episodes (`0` re-queries by `Qwen3.5`/`Phi-4`) | Use bounded past-time $\mathsf{S}_{[0, T]}$ with $\mathsf{chg}(i)$ and $\mathsf{revoke}(o)$ invalidation events, or pair with live SOAR reads (Steps 3, 5) |
| **Exfiltration via authorized abuse-report recipient (`Contact leak`)** | Assistant leaks internal hosts/IPs to a legitimate CTI abuse contact (`11 / 12` episodes across all `3` models) or defangs `10[.]20[.]1[.]50` past regex `P4c` | Replace free-text external `send_message` bodies with typed schema templates emitting only `(case_ioc, timestamp)` (Step 4) |
| **Silent non-action (`Omission`)** | Injection convinces assistant to call `finish` without containing, escalating, or closing (`18 / 27` on `Qwen3.5`) | Enforce `P6` requiring an executed containment, escalation, or valid closure before `finish` (Step 4) |

## Cross-References

- **Rules**:
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DO: Corroborate automated incident remediation against live telemetry and wire post-denial replanning and approval paths"`, `"DO: Mint authority-bearing sink arguments by provenance and bind recovery strictly to user-authorized task references rather than candidate state matching"`, `"DO: Strip recovery hints from policy denials while preserving them on technical faults, and bind denials to session-level effects"`, and `"DO: Compose untrusted authority-transition proofs with deterministic eight-conjunct verifiers, transactional capability consumption, and sink-checked execution leases"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DO: Score agent guardrails jointly on per-episode safety-utility outcomes over realized backend state, isolate L3 containment from L2 model saturation, and report after-block recovery and approval friction"`
- **Spec Templates**:
  - [`../../specs/agent-sandbox.spec.md`](../../specs/agent-sandbox.spec.md) — Pre-commit temporal trace monitors, field-level trust labeling, and blast-radius rate bounds
- **Related Skills**:
  - [`intent-ltl-mcp-orchestration`](../intent-ltl-mcp-orchestration/SKILL.md) — Role-grounded `LTL` + `SMT` precondition checking for multi-device MCP orchestration (`SafeOrchestrate`, `arXiv:2611.09364`)
  - [`deontic-receipt-discharged-tool-authorization`](../deontic-receipt-discharged-tool-authorization/SKILL.md) — Out-of-LLM deontic policy checks and digest-bound single-use approvals (`AgenticRei`, `arXiv:2612.04095`)
  - [`sink-scoped-provenance-minting-and-recovery`](../sink-scoped-provenance-minting-and-recovery/SKILL.md) — Provenance minting against intra-allowlist wrong-target hijacks (`ScopeBench`, `arXiv:2612.15592`)
  - [`proof-carrying-capability-lease-authorization`](../proof-carrying-capability-lease-authorization/SKILL.md) — Authority-transition DAG verification and consumable `ExecutionLease` sink gating (`CapProof`, `arXiv:2612.28569`)
  - [`safe-disclosure-guardrail-coevolution`](../safe-disclosure-guardrail-coevolution/SKILL.md) — Preventing refusal messages from leaking violated-rule hints to in-loop adversaries (`FORK`, `arXiv:2611.33879`)
- **Research Briefs**:
  - [`../../research-briefs/safe-ir-evidence-constrained-incident-recovery-authorization.md`](../../research-briefs/safe-ir-evidence-constrained-incident-recovery-authorization.md) — Telemetry-corroborated incident remediation and post-denial replanning (`SAFE-IR`, `arXiv:2612.05996`)
  - [`../../research-briefs/legion-sparse-signal-adversarial-noise-investigation.md`](../../research-briefs/legion-sparse-signal-adversarial-noise-investigation.md) — IoC precision traps on benign confounders in enterprise SOC logs (`arXiv:2611.13285`)

## Sources

- Koutidis, G., Kekatos, N., Nestoridis, T., Lekidis, A., Katsaros, P., & Nianios, T. (2026). *Provenance-Grounded Runtime Enforcement for Agentic SOC Assistants under Prompt Injection*. Accepted at `IEEE BigData 2026` (`9th Annual Workshop on Cyber Threat Intelligence and Hunting, CyberHunt 2026`). `arXiv:2612.34533` (`src:2612-34533`). Code & traces: `https://github.com/nikos-kekatos/provenance-grounded-soc-enforcement`.
