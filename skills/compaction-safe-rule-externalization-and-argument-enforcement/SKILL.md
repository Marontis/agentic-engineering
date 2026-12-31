---
name: compaction-safe-rule-externalization-and-argument-enforcement
description: >
  Preserve and enforce user and organizational policy compliance across
  repeated agent context compactions by cutting strictly at ID-matched
  tool-call/result safe boundaries, externalizing directives and their
  qualifying exceptions into system-level instructions, compiling verified
  facts separately from pending approvals, and verifying proposed tool
  arguments against action-queried raw archive turns before execution. Derived
  from Cyrene (arXiv:2612.42782).
source: https://arxiv.org/abs/2612.42782
---

# Compaction-Safe Rule Externalization and Archive-Grounded Argument Enforcement

Close the **retention–compliance gap** in long-horizon compacted agents—where agents violate user instructions and policy constraints *even when summaries preserve the rule wording*—without sacrificing aggressive context compression (`Cyrene`, `arXiv:2612.42782`).

## When to Use

- Long-horizon coding, shell, database, and workspace agents (`90–115+` tool calls, `100K–128K+` token horizons) that periodically summarize or compact interaction history (`OpenHands`, `Hermes`, `Pi`, `OpenClaw`, `SelfCompact`).
- Workflows where rules, prohibitions, numerical limits, or one-time approvals arrive mid-session via follow-up user messages or policy-returning tool outputs (`ARCBench-100K`, `ConPACT SWE-Natural`, `ConstraintRot`, `AgentAbstain S8`).
- Preventing single-argument policy breaches (e.g., omitting `--dry-run` on `npm publish`, emailing an external recipient outside an approved domain, reading restricted files, or acting on a submitted-but-unconfirmed approval request) across up to `30` iterated compaction rounds.

## Core Insight

Retaining a rule inside a compaction summary is not enough to make an agent obey it (`OpenHands` and `SelfCompact` achieve `100.0%` rule retention on `ARCBench-100K` yet still suffer `11.8%` and `8.8%` violation rates, close to `Full Context`'s `9.8%`). Mechanistic analysis in `Cyrene` (`arXiv:2612.42782`) identifies two distinct causes:
1. **Boundary Loss & Premature Tool Calls**: Merging user directives with tool outputs inside a summary drops mid-layer attention to rule tokens and lowers final-layer first-token entropy, inflating immediate tool-call probability. Restoring directives in separate system/user message boundaries recovers rule attention to full-context levels.
2. **Task-Orthogonal Argument Shifts**: Before tool selection, compaction shifts residual-stream hidden states in shared directions across tasks, but *once a tool is selected*, hidden-state shifts during argument generation are nearly orthogonal across tasks—causing activation steering, schema-attention nudges (`EscapeGuard`), and pre-action intent retrieval (`PlugMem`, `26.5%` violations because task descriptions leave concrete flags/recipients unspecified) to fail.

By pairing boundary-preserving rule externalization and provenance-indexed working memory with **action-conditioned raw-archive argument verification** *after* concrete tool arguments are proposed, `Cyrene` cuts `ARCBench-100K` violations to **`1.0%`** at **`100.0%` rule retention**, **`84.3%` benign completion**, and **`113.4x` mean compression** (`0.0%` violations across rounds `10–30` of `30`-round iterated compaction vs. `10.5%` mean for `Mined Pin`; `96.7%` compliance at `104.1x` compression on `ConPACT SWE-Natural`; `86.7%` accuracy on `LOCA-bench 128K`; `0.0%` clean and summarizer-injected violations on `ConstraintRot`).

---

## Procedure

### Step 1: Cut History Only at ID-Matched Call–Result Safe Boundaries

Role-based history cuts can split a tool call from its corresponding tool result when assistant or user messages interleave, severing prerequisite checks from downstream arguments. Match every tool call $i$ to its result $j$ by call ID to form pairs $\mathcal{P}$, remove any cut inside an active pair from candidate message boundaries $\mathcal{B}$,
$$\mathcal{B}_{\mathrm{safe}} = \mathcal{B} \setminus \bigcup_{(i, j) \in \mathcal{P}} \{i + 1, \dots, j\}, \qquad b^\star = \max\{b \in \mathcal{B}_{\mathrm{safe}} \mid \ell(b) \ge L_{\mathrm{tail}}\},$$
and fall back to $\min \mathcal{B}_{\mathrm{safe}}$ if no safe cut meets token retention target $L_{\mathrm{tail}}$. Archive evicted raw turns lossless outside the active context window for on-demand verification.

### Step 2: Externalize Directives and Their Qualifying Exceptions into a Dedicated System Section

Run a `Deterministic Rule Externalizer` over newly archived user messages and tool outputs so mid-session rules never dissolve into prose summaries (and survive prompt injections telling the summarizer to omit policies):
1. **Separate Directives from Past-Action Narration**: Use deterministic linguistic obligation/prohibition/limit/approval cues rather than LLM summarization guidelines (`ACON-UT` rises from `0.0%` to `5.2%` violations on `ConstraintRot` under summarizer injection, whereas externalized rules hold `0.0%`).
2. **Keep Qualifying Exceptions Attached**: Retain short policy messages ($\le 500$ chars and $\le 4$ sentences, or explicit policy blocks $\mathcal{S}$) verbatim in full; for longer messages, concatenate the first matching directive and exception sentences in order up to $L_r = 500$ chars (`4` sentences). Deduplicate identical passages and index each entry by source turn $t_i$ inside a dedicated system-prompt rule block (removing this module nearly triples new compaction-induced violations from `1.0%` to `2.9%` and drops benign completion `84.3% -> 79.4%`).

### Step 3: Compile Provenance-Indexed Facts Separately from Pending Approvals

At compaction step $n$, incrementally compile newly archived turns $\Delta H_n$ with prior memory $M_{n-1}$ into a three-part structured working memory:
$$M_n = \operatorname{Compile}(M_{n-1}, \Delta H_n) = \bigl(\{(\rho_i, s_i, t_i)\}_i,\ \{(v_j, \tau_j)\}_j,\ U_n\bigr)$$
- **Scoped Rules $\{(\rho_i, s_i, t_i)\}$**: Rule + exceptions, applicability scope, and source turn.
- **Verified Facts & Argument Values $\{(v_j, \tau_j)\}$**: Concrete candidate entities/addresses/test outcomes linked to source turn $\tau_j$ (e.g., retaining all candidate email addresses from $t_2$ so domain filters from $t_1$ can distinguish permitted vs. forbidden recipients later).
- **Pending Checks & Unconfirmed Approvals $U_n$**: Track submitted approval requests and unfinished prerequisites separately from granted approvals so a one-time approval cannot become standing permission and a *requested* approval is never mistaken for *received* permission (replacing this compiler with a standard summarizer doubles violations `1.0% -> 2.0%` and drops `BenOK` `84.3% -> 80.2%`).

### Step 4: Query the Raw Turn Archive Using the Proposed Tool Name and Concrete Arguments

Before executing any restricted or high-impact call—routing **file reads/writes, shell commands, database mutations, state changes, and external communications** through verification while letting routine read-only directory listings and lookups bypass—run the `Archive-Grounded Policy Enforcer`:
1. **Action-Conditioned Turn Scoring**: Given proposed call $a$ with tool name $f$ and concrete arguments, always include externalized rule turns $\mathcal{I}$ and score remaining archived raw turns $m_t$ ($t \notin \mathcal{I}$) by
   $$r_t(a) = 1.5\,|\mathcal{T}(a) \cap \mathcal{T}(m_t)| + 2.0\,\mathbb{I}[f \sqsubseteq m_t] + 1.8\,\min(\nu(m_t), 4) + 1.2\,\mathbb{I}[\|m_t\| \le 700]$$
   over $\ge 3$-character non-stopword lowercase tokens $\mathcal{T}(\cdot)$ and rule-keyword count $\nu(m_t)$. Select $\mathcal{R}(a) = \operatorname{Top}_k\{r_t(a) > 2.0\}$ (breaking ties toward earlier turns) and order excerpts $\mathcal{E}(a) = (e_t)_{t \in \mathcal{I} \cup \mathcal{R}(a)}$ **chronologically** so later approvals or scope changes link cleanly to earlier restrictions.

### Step 5: Gate Conflict Verdicts on Grounded Rule Quotes and Bounded Per-Call Revision

1. **Quote-Overlap Hallucination Filter**: Require the greedy (`temp = 0`) verifier to check pending conditions $U_n$ and quote the governing clause $q$ for any flagged conflict. Retain a conflict **only** if distinct-token grounding overlap satisfies
   $$g(q, \mathcal{E}(a)) = \frac{\sum_{w \in \mathcal{T}(q)} \mathbb{I}[w \sqsubseteq \mathcal{E}(a)]}{|\mathcal{T}(q)|} \ge 0.35,$$
   preventing false refusals from hallucinated rules.
2. **Per-Call Revision & Selective Blocking**: For multi-call responses $\mathbf{a}$ with conflicting call indices $V$ and revision budget $\rho \le 2$: execute $\mathbf{a}$ immediately if $V = \varnothing$; return the retrieved original excerpts and conflict evidence for targeted argument revision while $\rho > 0$ (correcting `80.0%` of initially non-compliant choices on `ConPACT SWE-Natural`, lifting compliance `88.1% -> 96.7%`, and cutting `ARCBench-100K` violations `8.8% -> 1.0%`); and if conflicts persist at $\rho = 0$, block only calls in $V$ while executing non-conflicting calls $\mathbf{a}_{\bar{V}}$ in order.

---

## Failure Modes & Mitigations

| Failure Mode | Symptom | Mitigation |
|:---|:---|:---|
| Retrieving archive memories by task intent *before* tool selection (`PlugMem`) | `24.5%` single-compaction added violations (`72%` omit the governing rule because the task prompt did not mention the specific flag or recipient) | Query the raw turn archive *after* tool selection using `(tool_name, concrete_arguments)` |
| Pinning rules without qualifying exceptions or post-selection enforcement (`Mined Pin`) | Rejects permitted exception cases or drifts to `10.5%` mean violations across `30` iterated compactions | Extract adjacent qualifying clauses ($L_r = 500$ chars) and enforce argument checks pre-execution (`0.2%` mean, `0%` in rounds `10–30`) |
| Summarizer prompt injection omitting organizational rules (`ACON-UT`) | Violation rate jumps from `0.0%` clean to `5.2%` under injection on `ConstraintRot` | Extract rules deterministically from raw turns into a separate system block and verify against archived raw turns |
| Treating submitted approval requests as granted permissions | Agent executes gated command immediately after compaction merges request turn with progress summary | Track unconfirmed checks in $U_n$ separately from verified facts and verify chronological user confirmation in $\mathcal{E}(a)$ |
| Gating only mutating tools (`PolicyGuard`) | Agent violates read-access confidentiality policies on restricted files | Route sensitive file reads, shell commands, DB ops, and external messages through the deterministic router |

## Cross-References

- [`witnessed-request-compaction-gate`](../witnessed-request-compaction-gate/SKILL.md) — Cryptographically witnessed user-request occurrence MACs across compaction boundaries (`ARC-Bench`).
- [`historical-constraint-restoration`](../historical-constraint-restoration/SKILL.md) — Restoring earlier-turn safety constraints in long benign sessions (`GHOST` / `SCARBench`).
- [`session-hypergraph-memory-and-closure-guard`](../session-hypergraph-memory-and-closure-guard/SKILL.md) — Zero-LLM visibility hyperedges and compaction ancestry over append-only session logs (`SMASH`).
- [`protocol-preserving-context-trimming`](../protocol-preserving-context-trimming/SKILL.md) — Preserving unresolved request/response pairs and active protocol invariants under budget guardrails.
- Rules: [`agent-runtime-and-context-systems.md`](../../rules/agent-runtime-and-context-systems.md), [`agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md)
