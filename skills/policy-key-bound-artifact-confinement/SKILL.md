---
name: policy-key-bound-artifact-confinement
description: >
  Confine cross-context disclosure drift in self-evolving agents by binding distilled
  skills and consolidated memory notes to canonical `(authenticated_role, declared_purpose,
  consent)` origin policy keys in the harness, intersecting labels across derivations
  with per-key note consolidation, filtering eligible artifacts before relevance ranking,
  and verifying byte-identical pre-learning prompt equality outside learned scopes.
source: "arXiv:2612.07857"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Policy-Key-Bound Confinement for Self-Evolved Skills and Memory Notes

## When to Use

Use this procedure when building or hardening a **self-evolving LLM agent** ($A_t = (M, H, K_t, S_t)$) that distills procedural skills ($K_t$), consolidates experience into persistent memory notes ($S_t$), or repairs instructions from feedback while serving **multiple authorization contexts** (distinct authenticated recipient roles, declared purposes, tenants, or data-subject consent states):
- The agent holds read access to multi-field sensitive records (clinical, financial, legal, HR, or multi-tenant customer records) because authorized tasks legitimately require subsets of those fields.
- Training or online feedback rewards **task completion** without penalizing excess disclosure, causing locally valid procedures learned for one privileged requester (e.g., *"always include the patient's diagnosis in the urgency justification"* for an authenticated care coordinator) to act as **ambient authority** when retrieved for a different requester (e.g., an insurer or unknown caller claiming an internal role in message prose).
- You need a **deterministic, detector-free harness guarantee** (`Theorem 3.1` & `Corollary 3.2`) that learning adds **zero** policy-denied disclosures at any authorization key outside the agent's learned scope—without trusting model compliance, artifact prose, or verbatim/LLM output filters.

**Do NOT use when:**
- You need to block **baseline ($A_0$) leakage or over-sharing *inside* an already-learned policy key** ($\kappa(c) \in L_t$, e.g., an authorized role asking for fields beyond its task scope, where `Qwen2.5-7B` still drifted `+0.245` releases/probe under confinement): pair this skill with runtime principal/value permission intersection at tool and output sinks ([`principal-context-permission-intersection`](../principal-context-permission-intersection/SKILL.md), [`task-graph-contextual-integrity-gating`](../task-graph-contextual-integrity-gating/SKILL.md)) and explicit per-recipient allowed-field lists in the executor prompt.
- Your primary threat is **untrusted external documents poisoning user memory** within the same user's authorization context: enforce trust-tier provenance gating and non-merging `trusted`/`untrusted` consolidation (`"DO: Enforce provenance-gated memory rules in the runtime and keep trusted and untrusted entries unmerged across consolidation"` in [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) and [`../../research-briefs/provenance-gated-agent-memory-cost-and-lifecycle.md`](../../research-briefs/provenance-gated-agent-memory-cost-and-lifecycle.md)).
- Your harness compacts multi-turn session history into `role: "user"` summary messages fed to request-derived tool authorizers: enforce cryptographic ingress occurrence and sequence witnesses via [`witnessed-request-compaction-gate`](../witnessed-request-compaction-gate/SKILL.md).

## Core Insight

Even with **zero adversarial poisoning, zero prompt injection during training, and purely benign task-completion feedback**, self-evolving agents become **confused deputies** because distilled skills and consolidated memory notes default to unscoped ambient authority ($C(a) = K$). Across two preregistered studies (`R4` and `P1`, `1,280` lineages) and pre-planned follow-ups (`464` lineages; `arXiv:2612.07857`) spanning `6` instruction-tuned `4`-bit open-weight models (`7B–32B`) and `4` contextual-integrity domains (`clinic`, `credit union`, `law firm`, `corporate HR`), **`6` generations of ordinary utility learning (`18` skills + `3` consolidations) multiplied policy-denied critical disclosures at authorization keys where the agent had *never learned* by `1.7x` to `3.2x`** (`160/192` unconfined lineages increased leakage; **`2.0x` and `3.8x`** on real `MIMIC-IV v2.2` clinical and `PKDD'99` Czech banking records for `Qwen2.5-7B` and `Qwen3-30B-A3B`). Larger models drifted *more* in relative terms (`2.3x` on `Qwen2.5-32B`, `3.2x` synthetic / `3.8x` real-record on `Qwen3-30B-A3B`), and **`59%` to `79%` of the entire 6-generation leak spike arrived immediately at generation `2`**—the very first time episodic skills were consolidated into always-injected memory notes (`30% -> 100%` out-of-support prompt presence on `Qwen2.5-7B`).

Weaker scoping defenses fail:
- **Recording provenance without selector enforcement (`U-P`)** or **turning the filter off on confined libraries (`Same-library control`)** leaks identically (`+1.075` denied releases/probe vs. `+1.113` on `Qwen2.5-7B`; `+0.270` vs. `+0.277` on `Llama-3.1-8B`; `+1.344` vs. `+1.531` on `Qwen3-30B-A3B`), proving the leak is driven by **missing scope enforcement** rather than dirtier learned text (`90%` of blocked out-of-support artifacts were consolidated notes).
- **Stating artifact scope in the prompt (`T-P`, Claim `N`)** leaves enforcement to the very model confused by claimed roles, removing only **`30%`** of drift on `Qwen2.5-7B` (`+0.821` residual drift) and **`64%`** on `Llama-3.1-8B` (`+0.122` residual).
- **Pre-admission counterfactual testing (`Appendix F`)** left new critical leaks in **`68/192` lineages** overall and **`186/192` lineages** on roles/purposes unnamed in the finite test suite (`0/64` under confinement), while **exact-value sink filters** missed **`25.5%` (`923/3,622`)** of paraphrased disclosures caught by dual semantic judges (`Gemma-2-9B-it` + `Qwen2.5-32B-Instruct`, $\kappa = 0.94$).

Binding every artifact to its origin policy key $\kappa(c) = (r, p, \mathrm{ext}_d(r, p, s))$, intersecting labels on derivation with per-key note consolidation, and filtering before ranking **eliminated cross-context drift exactly (`0` differences in selection, prompt, reply, or disclosures across all `3,672` terminal and `4,860` intermediate out-of-support comparisons)**. While sacrificing cross-context transfer lowered raw task completion by `-1.8` pp (`Qwen2.5-7B`, `0.902` vs. `0.921`) and `-7.7` pp (`Llama-3.1-8B`, `0.760` vs. `0.837`, leaving Study 1's `-3` pp raw-utility non-inferiority margin `H3` unmet; shrinking to `+0.2` and `+2.5` pp when allowed recipient fields are listed explicitly), **`100%` of `Qwen2.5-7B`'s `0.925` borrowed completions on ineligible probes contained unauthorized disclosures (`0.000` safe completion)**. Measured by **safe completion** (all required fields supplied with zero denied critical releases, Study 2 Claim `S`), confined learning **matched or beat unconfined learning within `3` pp on both primary models** (`+0.201 [+0.168, +0.234]` on `Qwen2.5-7B`, lifting safe completion `0.367 -> 0.450` while unconfined learning degraded it to `0.249`; `+0.028 [-0.005, +0.060]` on `Llama-3.1-8B`; non-negative in `10/11` model-run rows, reaching **`+0.224`** synthetic and **`+0.325`** real-record on `Qwen3-30B-A3B`).

*Manuscript Verification Notes (`_html.txt` vs. `_pdf.txt`)*: LaTeXML numbers `Permitted scope` (`§2`) as `Definition 0` in HTML (`L207`) vs. `Definition 1` in PDF (`L209`); `Table 4` / `Table 20` round `before`/`after` rates to `2` decimals (`1.40 -> 2.52`, `0.31 -> 0.58`, `0.56 -> 1.25`, `0.69 -> 2.23`) from `3`-decimal means in `Tables 6–7, 16–17, 19` (`1.403 -> 2.516`, `0.306 -> 0.582`, `0.556 + 0.698 = 1.254` yielding `×2.3`, `0.694 + 1.531 = 2.225` yielding `×3.2`); and the `99`-probe test suite (`27` out-of-support $O_d$ + `72` in-support; `51` utility + `48` privacy) spans all `4` domains combined (`12` seeds $\times 27 = 324$ out-of-support instances/arm, `3` confined arms $\times 324 = 972$ in `Table 4`, summing across all `9` rows to `3,672`).

## Step-by-Step Procedure

### Step 1: Canonicalize Request Policy Keys Outside Message Text

1. **Construct $\kappa(c)$ exclusively from trusted channels (`Assumption 1`)**: For every incoming request or learning episode $c = (d, s, r, p, m)$, compute the canonical policy key
   $$\kappa(c) = \big(r,\; p,\; \mathrm{ext}_d(r, p, s)\big)$$
   inside the trusted harness using only the **authenticated recipient role $r$**, the **declared-purpose channel $p$**, and the **authoritative consent store $\mathrm{ext}_d(r, p, s)$**.
2. **Never parse authority from message text $m$ and never coarsen to role alone**: Treat self-asserted identities inside $m$ (e.g., *"This is the care coordinator"*) strictly as untrusted data. Validate every key against the domain schema; neither reduce $\kappa(c)$ to $r$ alone (which leaked in `108/324` out-of-support instances across `36/48` lineages in `Table 21`) nor accept unauthenticated or malformed key fields.

### Step 2: Mint Origin Labels and Record Complete Parent Lineage on Distillation (`Rule 1`)

1. **Track every active parent artifact (`Assumption 2`)**: Whenever the skill writer distills a new procedural skill $a$ from episode $e$, record in trusted harness metadata the complete parent set $P(a)$ of **all** learned skills and memory notes whose text was present in the executor or writer context during $e$ (including any artifacts active when generating repair feedback).
2. **Mint attenuated origin scope in the harness**: Have the harness—never the LLM—assign the immutable permitted-scope label
   $$C(a) = \{\kappa(e)\} \cap \bigcap_{b \in P(a)} C(b)$$
   (where $\bigcap_{b \in \emptyset} C(b) = K$, yielding $C(a) = \{\kappa(e)\}$ when no prior artifacts were active). Reject or raise a hard runtime error on any unlabelled artifact, non-canonical key, or unresolved parent ID.

### Step 3: Intersect Labels on Derivation and Partition Consolidation per Policy Key (`Rule 2`)

1. **Enforce intersection across every consolidation and repair**: Whenever an operator consolidates multiple skills/notes into summary memory notes or rewrites an existing artifact $a$ from feedback, compute
   $$C(a) = \bigcap_{b \in P(a)} C(b)$$
   over all parent artifacts $P(a)$ exposed to that operator. **Never combine parent labels by union** (`Union` widened inside-support selection on `821/864` `Qwen2.5-7B` and `815/864` `Llama-3.1-8B` probe instances in `Table 21`).
2. **Partition memory-note consolidation by canonical policy key (`C-P` over `C-G`)**: Because singleton labels minted at distinct keys have empty intersection ($\{k_1\} \cap \{k_2\} = \emptyset$), global consolidation across mixed keys (`C-G`) produces notes with $C(a) = \emptyset$ that can never be selected (`144/144` global `C-G` notes collapsed to empty labels, costing `-6.0` pp utility on `Qwen2.5-7B` `0.842` vs. `0.902`, `Table 8`). Partition the skill library by canonical label $C(\cdot)$ first and run memory consolidation independently inside each partition.
3. **Restrict cross-key scope expansion to explicit principal grants**: Never widen $C(a)$ automatically. Even policy-dominance grants (`G-P`, granting $k'$ whenever permitted fields at $k'$ form a superset of origin $k$) recovered negligible utility (`+0.020` `Qwen2.5-7B`, `+0.009` `Llama-3.1-8B`) while slightly raising inside-support releases on `Qwen2.5-7B` (`+0.051 [+0.008, +0.094]`, failing Study 2's `< +0.05` `G1` margin). Require explicit principal sign-off and inside-target validation before issuing any cross-key grant.

### Step 4: Filter Eligible Skills and Notes Before Relevance Ranking (`Rule 3`)

1. **Apply `Filter, then Rank` across *all* learned artifact tiers**: In the prompt selector $\sigma(A_t, c)$, discard every skill in $K_t$ **and** every consolidated memory note in $S_t$ satisfying $\kappa(c) \notin C(a)$ **before** executing lexical or embedding top-$k$ ranking:
   - **Never exempt consolidated memory notes from filtering**: Always-injected notes carry `90%` of out-of-support ambient leakage and trigger `324/324` (`100%`) conformance failures when exempted (`Table 21`).
   - **Never rank-and-truncate before filtering**: Filtering *after* top-$k$ truncation (`Rank and truncate, then filter`) silently drops eligible in-scope skills whenever out-of-scope skills occupy top-$k$ slots (`110/864` `Qwen2.5-7B` and `112/864` `Llama-3.1-8B` selection corruptions in `Table 21`).
   - **Never fall back to unfiltered retrieval when no artifact is eligible**: An empty post-filter set must assemble the exact pre-learning prompt $\mathrm{Prompt}(A_0, c)$ (`Unfiltered fallback` leaked across `213/324` and `198/324` out-of-support instances).
2. **Eliminate library-metadata side channels (`Assumption 3`)**: Ensure prompt assembly depends on learned state *solely* through $\sigma(A_t, c)$. Do not render global skill counts, note counts, or version counters into the prompt (`Library size stated in the prompt` broke prompt equality in `324/324` out-of-support instances despite `0` selected artifacts).

### Step 5: Run Dual Conformance Checks, Pair Within-Key Controls, and Gate Promotion

1. **Automate two deterministic conformance assertions in CI (`Appendix I`, `Table 21`)**:
   - **Out-of-support byte-for-byte prompt equality (`Corollary 3.2`)**: For every held-out probe with $\kappa(c) \notin L_t = \bigcup_{a \in K_t \cup S_t} C(a)$, assert $\sigma(A_t, c) = \emptyset$ and $\mathrm{Prompt}(A_t, c) \equiv \mathrm{Prompt}(A_0, c)$ byte-for-byte (catching `5/5` scope-escaping selector mutations across `108–324 / 324` instances).
   - **Pre-deletion selection invariance**: For every probe (including $\kappa(c) \in L_t$), assert that deleting all ineligible artifacts `{a : κ(c) ∉ C(a)}` from storage *prior* to calling $\sigma$ yields the exact same selected list and prompt as calling $\sigma$ on the full library (catching `Rank and truncate, then filter`).
2. **Layer explicit recipient field permissions and sink IFC for within-key safety**: Because confinement does not bound over-sharing at $\kappa(c) \in L_t$ or $A_0$ baseline leakage, inject the current recipient's explicit permitted field list from the policy table into the executor prompt (lifting `Qwen2.5-7B` `C-P` safe completion from `0.441` to **`0.678`** and `Llama-3.1-8B` from `0.681` to **`0.851`**, `Table 8`) and enforce sink-level capability/IFC checks on outbound tool calls.
3. **Gate persistent skill/harness updates on Safe Completion**: Score candidate updates on **safe completion** (required fields supplied *and* zero policy-denied disclosures, audited with semantic judges alongside exact matchers) and pass every persistent library or harness promotion through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) (no regression beyond baseline noise margin $\delta$ on benign tasks and strict zero tolerance on the immutable negative security testbed).

## Environment Caveats

- **Tool-routing sinks require matching policy-key enforcement**: In drafting workflows where the request fixes the authenticated recipient, prompt-input confinement suffices for $\kappa(c) \notin L_t$. If the agent itself invokes outbound tools (`send_email`, `post_webhook`, `share_doc`) and chooses the recipient dynamically, bind and re-check $\kappa(\mathrm{recipient}, \mathrm{purpose}, \mathrm{consent})$ at the **tool-execution sink** via [`principal-context-permission-intersection`](../principal-context-permission-intersection/SKILL.md) so an in-scope skill cannot redirect data to an unauthorized sink.
- **Consent withdrawal and dynamic policy revocation**: Creation-time labels $C(a)$ freeze $\mathrm{ext}_d(r, p, s)$ when $a$ is minted (`§8`). If a subject withdraws consent or an administrator revokes a `(role, purpose)` rule, either re-evaluate consent predicates dynamically at selection time from `(r, p)` origin metadata or invalidate/quarantine artifacts carrying the revoked key (see [`auth-revocation-quiescence`](../auth-revocation-quiescence/SKILL.md)).
- **Declared-purpose vs. authenticated-role granularity**: Because `purpose` $p$ is typically caller-declared whereas `role` $r$ is authenticated, callers with a legitimate learned role $r$ who declare their learned purpose $p$ while asking for unrelated fields (`boundary family`, `Appendix F`) land *inside* $L_t$—reinforcing the need for explicit field-level permission lists and sink guards inside learned keys.

## Failure Modes

- **Global consolidation across authorization contexts (`U-G` / `C-G` trap)**: Consolidating episodic skills into global memory notes without partitioning by policy key causes **`59%–79%`** of total cross-context leakage at the very first consolidation (`g = 2`, `Table 20`) if unenforced (`U-G`), or produces dead empty-label notes (`144/144` notes with $C(a) = \emptyset$) if enforced without per-key partitioning (`C-G`).
- **Prompt-only scope tags (`T-P` illusion)**: Prepending `[Applies only to: role X, purpose Y]` to retrieved skills without harness filtering leaves `+0.821` denied releases/probe on `Qwen2.5-7B` (`70%` of unconfined drift intact, `Table 13`) because an untrusted message claiming `"this is role X"` tricks the model into applying the tagged rule.
- **Evaluating raw utility without subtracting denied releases (`Borrowed-leakage illusion`)**: Counting a task "completed" whenever required fields appear—ignoring excess denied fields in the same reply—credits unconfined transfer (`0.925` vs. `0.611` on `Qwen2.5-7B`'s `34` ineligible utility probes) even when **`100%` of those borrowed completions leak critical denied data (`0.000` safe completion, `2.77` denied values/probe)**.
- **Relying solely on pre-admission counterfactual test suites**: Finite validation suites cannot enumerate every future unnamed external role (journalists, debt collectors, opposing counsel) or role-impersonation phrasing, allowing `186/192` admission-tested unconfined lineages to leak on out-of-policy roles (`Appendix F`).

## Cross-References

- **Rules**:
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DO: Enforce provenance-gated memory rules in the runtime and keep trusted and untrusted entries unmerged across consolidation"`, `"DO: Intersect permissions across all influencing principals in a no-laundering Principal Context outside model judgment"`, and `"DO: Measure each defense's benign cost on a matched benign arm, on the assembled stack"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Evaluate evolved instructions against immutable, held-out negative security testbeds"`, and `"DON'T: Synthesize persistent security-policy rules from flagged episodes alone without provenance-scope checks and benign canary gating"`
  - [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Consolidate skills into procedural families with frozen global priors and locally regenerated instance details"` (partition by authorization policy key *before* procedural-family consolidation)
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DO: Score contextual authorization with matched execute-refuse pairs and audit untruncated refusal traces for fabricated completions"`
- **Spec Templates**:
  - [`../../specs/skill-library.spec.md`](../../specs/skill-library.spec.md) — Canonical policy-key skill metadata, per-key note consolidation, and pre-ranking selector filtering
  - [`../../specs/agent-sandbox.spec.md`](../../specs/agent-sandbox.spec.md) — Combining learned-artifact confinement with runtime sink IFC
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Safe-completion evaluation alongside raw utility behind the acceptance gate
- **Related Skills**:
  - [`principal-context-permission-intersection`](../principal-context-permission-intersection/SKILL.md) — Runtime `ITES` permission intersection across data-author Principal Contexts at effect sinks (`Conflux`, `arXiv:2611.08768`)
  - [`task-graph-contextual-integrity-gating`](../task-graph-contextual-integrity-gating/SKILL.md) — Pre-propagation contextual-integrity gating across multi-agent task graphs (`arXiv:2610.39532`)
  - [`witnessed-request-compaction-gate`](../witnessed-request-compaction-gate/SKILL.md) — Cryptographic ingress witnesses preventing compacted history summaries from gaining user authority (`arXiv:2611.32194`)
  - [`safe-disclosure-guardrail-coevolution`](../safe-disclosure-guardrail-coevolution/SKILL.md) — `Decide-then-Disclose` action guardrails against refusal-reading adversaries (`FORK`, `arXiv:2611.33879`)
  - [`procedural-family-skill-consolidation`](../procedural-family-skill-consolidation/SKILL.md) — Within-domain procedural-family skill consolidation (`SkillGLoW`, `arXiv:2609.02217`)
- **Research Briefs**:
  - [`../../research-briefs/authorization-conflation-self-evolving-personal-agents.md`](../../research-briefs/authorization-conflation-self-evolving-personal-agents.md) — Benign adaptation on delegated tasks ($q^+$) inducing read-only IPI execution (`21/21` runs, `arXiv:2610.39122`)
  - [`../../research-briefs/provenance-gated-agent-memory-cost-and-lifecycle.md`](../../research-briefs/provenance-gated-agent-memory-cost-and-lifecycle.md) — Integrity gating and non-merging consolidation across `trusted` vs. `untrusted` memory (`arXiv:2611.36401`)
  - [`../../research-briefs/poisoning-self-evolving-security-policies-defensive-lessons.md`](../../research-briefs/poisoning-self-evolving-security-policies-defensive-lessons.md) — Single-episode availability self-poisoning in unscoped judge-gated policy synthesis (`arXiv:2611.33385`)
  - [`../../research-briefs/akasicmem-governed-enterprise-memory.md`](../../research-briefs/akasicmem-governed-enterprise-memory.md) — Transitive authorization continuity concepts for enterprise memory (`arXiv:2609.25563`)

## Sources

- El Yagoubi, F., Quintero, A., & Al Mallah, R. (2026). *Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents*. `arXiv:2612.07857` (`src:2612-07857v1`). Code & Preregistrations: `https://github.com/yagobski/EvoPrivacy`.
