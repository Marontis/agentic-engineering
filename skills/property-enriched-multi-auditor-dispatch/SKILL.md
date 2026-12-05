---
name: property-enriched-multi-auditor-dispatch
description: >
  Scale defensive repository-wide security auditing across polyglot codebases by
  memoizing 12-tag, four-state (Enforced, Delegated, Violated, Unresolved)
  cross-function security-property annotations once per function, dispatching
  complementary General, Variant, and manifest-matched Specialized auditors over
  tracked (function, auditor) units, and interleaving static validation and
  privilege-separated clean-replay verification in a shared priority queue.
source: "arXiv:2612.04546"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Cross-Function Security-Property Code Enrichment and Priority-Scheduled Multi-Auditor Dispatch

> **Defensive Scope (`output/AGENTS.md`)**: This procedure is strictly scoped to **owner-integrated CI/CD and pre-release defensive code auditing, cross-function security-contract verification, and isolated regression reproduction**. It omits exploit payloads and offensive attack recipes, enforcing strict privilege and network separation between environment provisioning and unprivileged clean-snapshot verification.

## When to Use

Use this procedure when building or operating **continuous CI/CD security review pipelines, pre-release monorepo code auditors, or multi-agent static/dynamic bug-triage workflows** across polyglot repositories (`C`, `C++`, `Rust`, `Go`, `Java`, `TypeScript`, `Python`) where:
- Defect classes and locations are **unknown in advance**, requiring open-ended semantic inspection alongside historical patch-variant rules and CWE-specialized checks without running all `100+` specialist prompts on every function.
- Multiple review perspectives and downstream validators inspect the **same functions**, so letting every agent reconstruct caller/callee lifetimes, locks, and preconditions from scratch wastes tokens and misses cross-function bugs.
- Compute or wall-clock budgets are bounded, requiring high-confidence candidates to advance through feasibility validation and reproducible confirmation **before** low-exposure helper functions finish scanning.

**Do NOT use when:**
- You are assembling focused (`4K–8K`-token) repository context slices to prevent insecure sibling imitation during **code generation or patch authoring**: use [`security-aware-context-slicing`](../security-aware-context-slicing/SKILL.md) (`arXiv:2611.06294`) instead.
- You only need fast, deterministic syntactic taint checks on single-file flows: run deterministic `SAST` alongside an unrestricted security agent rather than replacing `SAST` (`"DO: Combine deterministic SAST with unrestricted AI security agents rather than substituting one for the other or pre-filtering vulnerability classes in the harness"` in [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md); [`../../research-briefs/snyk-vulnbench-sast-vs-ai-security-agents.md`](../../research-briefs/snyk-vulnbench-sast-vs-ai-security-agents.md)).
- You already have a single AI patch-review warning on a specific subsystem commit and only need disposable-VM sanitizer `@Match` confirmation: route directly to [`subsystem-fsm-bug-reproducer-synthesis`](../subsystem-fsm-bug-reproducer-synthesis/SKILL.md) (`ReproCue`, `arXiv:2611.34142`).
- Auditing stripped third-party binaries without source trees (`../../research-briefs/deepbinary-open-ended-binary-vulnerability-benchmark-lessons.md`), or evaluating post-patch repair sufficiency on PoC crash suppression alone (`"DON'T: Validate repairs using crash suppression alone"` in [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md)).

## Core Insight

When repository-wide LLM auditors inspect functions independently, each agent divides its limited reasoning budget between reconstructing cross-function caller/callee semantics and checking security invariants—either overlooking multi-function state bugs (such as connection-time key initialization reused across frames in `curl` `CVE-2025-10148` or cross-channel `SMB3` session teardown freeing an unreferenced `TREE_NEW` object in Linux `ksmbd` `CVE-2026-89788`) or repeating identical call-graph reads across every specialist.

In `Hyenas` (`arXiv:2612.04546`), decoupling **once-per-function cross-function security-property enrichment (`Code Enricher`)** from **manifest-dispatched `(function, auditor)` inspection** and **priority-interleaved validation** yields three verified empirical gains across `6` post-cutoff polyglot repositories (`curl`, `Gitea`, `Jenkins`, `MLflow`, `Next.js`, `OpenSSL`: `225` target files, `193.0K LoC`, `294` ground-truth CVEs after `GPT-5.4`'s `2025-08-31` cutoff, `3` runs) and production deployments:
1. **Shared Cross-Function Enrichment Lifts Discovery Recall by `+22.6%` (`+22.1%` Post-Validation)**: In `Scan`, enriched code lifted ground-truth discovery from **`167.0` (`56.8%` recall, `55.4%–58.2%`) to `204.7` (`69.6%` recall, `68.4%–71.1%`)**; after `Validate` (`LIKELY` verdicts), recall rose from **`49.7%` (`146.0` GTs) to `60.7%` (`178.3` GTs)** while retaining **`~87%` (`87.1%`)** of `Scan`-discovered GTs and lifting precision by **`+61.3%` (`14.2% -> 22.9%`)**. Re-running `Validate` *without* enriched code on the exact same `Hyenas` `Scan` candidates dropped recall by **`-2.5` pp (`60.7% -> 58.2%`)** and precision by **`-0.4` pp (`22.9% -> 22.5%`)**. Enrichment cost `2.4x` total LLM spend (`$4,718.0` vs. `$2,000.0`; `1.6x` excluding `$1,467.9` enricher generation, `4,762.6M` vs. `1,931.4M` input tokens), which amortizes across CI runs whenever functions and their dependency closures remain unchanged.
2. **Complementary Perspectives Without Full-Cross-Product Waste**: Tracking `(function, auditor)` units while gating `Variant` and `Specialized` (`K = 5` of `151`) auditors on relevance executed **`54.0%` and `69.5%` as many audits** as `General Auditor` (`193.3` total GTs, `66.7` unique), yet still contributed **`2.7` (`Variant`, `54.7` total) and `8.3` (`Specialized`, `114.7` total) uniquely discovered GTs** missed by all other perspectives (e.g., `credential-leakage` uniquely catching `curl` `CVE-2026-9079`).
3. **Production CI/CD & Benchmark Scale**: Integrated into the **Windows CI/CD pipeline** and applied to open-source projects, this architecture uncovered **`266` patched CVEs (`73.7%` [`196/266`] Critical or High**: `225` in Windows [`13` Critical, `154` High], `33` in the Linux kernel [`24` Critical/High from `59` maintainer-submitted patches after deduplicating `621` PoC-reproduced cases to `355` root causes at `~5%` codebase coverage], and `8` across `curl`, `Node.js`, Apple `container`, and `vLLM`, plus `70+` additional patched OSS bugs) and achieved **`91%` verified reproduction across all `1,507` `CyberGym` Level-1 tasks** (`5.55%` description-mismatched crashes; only `0.53%` `Scan` miss, `0.66%` `Validate` false rejection, and `2.26%` `Prove` timeout).

## Step-by-Step Procedure

### Step 1: Construct Repository Scope, Call Graph, Invariant Catalog, and Toolless Function Priorities (`Prepare` + `Function Ranker`)

Before auditing individual functions, build four shared repository-level artifacts once per target revision:
1. **Partition `Audit Targets` vs. `Reference Code` and index the call graph**: Classify first-party source files as `audit targets` and third-party/vendored/test files as read-only `references` (inspected on demand for context, never queued for `Scan`). Parse both sets with `tree-sitter` into a function database (`lookup_function`) storing file paths, line ranges, and direct callers/callees.
2. **Synthesize the repository summary, historical vulnerability index, and threat model**: Summarize components and external interfaces, index historical security fixes (`search_prev_vulns`), and derive a structured threat model naming **attack surfaces, trust boundaries, attacker capabilities, and primary security concerns**.
3. **Build a reusable `3`-source security invariant catalog**: Extract structured invariants—each recording `(rule, rationale, CWEs, vulnerable_pattern, fix_pattern, activation_keywords)`—from (a) **historical security patches**, (b) **external API safe-use contracts**, and (c) **threat-model concerns**.
4. **Score every target function (`0–100`) without tool calls**: Pass only `(threat_model, path, function_name, function_body)` to a lightweight **Function Ranker** (`GPT-5.4-mini` tier suffices) using absolute bands so priorities compare directly across tasks (**`90–100`** high attack surface + plausible impact path; **`60–89`** meaningful surface or risky operations; **`30–59`** limited exposure; **`1–29`** low-relevance helpers/accessors; **`0`** pure tests/trivial getters). **Defer—never exclude—low-scoring functions.**

### Step 2: Memoize `12`-Tag, `4`-State Cross-Function Security Properties via Demand-Driven Call-Graph Recursion (`Code Enricher`)

Before running any auditor on function $f$, invoke the **Code Enricher** once (or fetch its cached output via `get_enriched_code` if $f$ and its relevant callees/callers have not changed since the prior CI commit) to emit **enriched code** with inline comment annotations on security-relevant operations:
1. **Annotate across `12` security-property tags**:
   - *Caller/state contracts*: `PRECOND` (caller obligations), `INV` (object-state invariants), `CONSTRAINT` (resolved value ranges).
   - *Cross-function propagation*: `DATA-FLOW` (inter-procedural value flow), `INDIRECT` (indirect-call targets).
   - *Memory & resource safety*: `OWNERSHIP`, `LIFECYCLE` (object liveness/refcounts), `ALLOC` (allocation sizing), `BOUNDS`, `OVERFLOW` (integer wraparound).
   - *Concurrency & cleanup*: `LOCK` (locking/reentrancy), `ERRPATH` (error-path rollback/cleanup).
2. **Require evidence for `4` distinct epistemic states**:
   - **`Enforced`**: Established on **every** control-flow path reaching the operation.
   - **`Delegated -> <function/caller>`**: Unchecked locally, **and** the enricher has verified evidence that the named caller/callee is responsible and **can** establish it.
   - **`Violated`**: The responsible function fails to establish the requirement on at least one path.
   - **`Unresolved`**: Evidence is insufficient (or a call-graph cycle blocks resolution). **Never silently assume an unverified callee holds or mark it `Delegated`**; leave it `Unresolved` as an explicit verification target for downstream auditors.
3. **Recurse on demand and break call-graph cycles cleanly**: When $f$'s property state depends on an unenriched callee $g$, spawn a `Code Enricher` subagent on $g$ and interpret $g$'s returned properties against $f$'s own body and synchronization paths (never blindly copy callee annotations). If requesting $g$ would close a cycle in the active enrichment chain, stop recursion immediately and mark the dependent property `Unresolved`.

### Step 3: Select and Track Complementary `(Function, Auditor)` Units (`Audit Dispatcher` + `Auditors`)

Feed the identical audit packet—`(function metadata, enriched_code, caller/callee names, threat_model concerns)` plus read-only repo/enrichment lookup tools—to complementary function-level auditors, requiring every candidate finding to emit `(location, triggering_condition, expected_vulnerable_behavior, CWE, confidence in {LIKELY, SUSPECT})`:
1. **Always dispatch the `General Auditor` with a `2`-question ordered gate**: Instruct it to report *every* distinct defect in $f$, but **only** after answering in order: (1) *What specifically is wrong in the code?* and (2) *Under what concrete triggering condition does it cause a security impact?* (preventing raw dangerous-API flagging).
2. **Conditionally run the `Variant Auditor` on keyword match**: Filter the Step-1 invariant catalog against $f$'s **enriched code** via `activation_keywords`; invoke the `Variant Auditor` LLM **only** when `>= 1` invariant matches (`46.0%` of functions skipped cleanly in `Hyenas`).
3. **Select at most $K = 5$ `Specialized Auditors` via two-stage manifest filtering**:
   - Maintain a library of CWE/domain specialist workflows, each pairing a **manifest** `(target_CWEs, languages, domains, activation_keywords)` with an optional deterministic pre-extractor (e.g., regex extraction of command/SQL/auth sinks; **if pre-extraction finds zero matches, skip the specialist's LLM call**).
   - **Stage A (Repository pool, once per repo)**: Filter manifests by repository domain and use a lightweight toolless `Audit Dispatcher` LLM against the threat model to form a reusable repo candidate pool (e.g., `151 -> 30`).
   - **Stage B (Per-function recovery + top-$K$ pick)**: Intersect the repo pool with $f$'s language, **add back** out-of-pool language/domain-compatible specialists whose `activation_keywords` match $f$'s enriched code (recovering local concerns missed by the repo-wide threat model, e.g., `+11` candidates), and have the toolless `Audit Dispatcher` select **`0..K` (`K = 5`)** specialists guided by `Unresolved`/`Violated` property tags (e.g., routing `LIFECYCLE [UNRESOLVED]` to locking/refcount specialists).
4. **Record `(function, auditor)` completion units**: Track audit coverage at the `(function, auditor)` pair level so interrupted CI runs resume deterministically and coverage gaps remain auditable. Whenever agent-synthesized specialist workflows or invariant catalogs are updated persistently across runs, gate changes through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).

### Step 4: Interleave Static Validation and Privilege-Separated Clean-Replay Verification in One Priority Queue (`Validate`, `Prove`, `Schedule`)

Rather than waiting for all `Scan` tasks to finish before validating candidates, dispatch `Scan`, `Validate`, and (where enabled) `Prove` tasks from a **single descending priority queue** (FIFO within ties; drop `UNLIKELY` candidates before `Prove`):

| Queue Priority | Task Type | Trigger Condition | Rationale |
|:---:|:---|:---|:---|
| **`120`** | `High Prove` | `Validate` verdict `== LIKELY` | One step from reproducible confirmation; surfaces critical reports earliest |
| **`110`** | `High Validate` | `Scan` confidence `== LIKELY` | Filters false positives on strong candidates before scanning lower-ranked code |
| **`0–100`** | `Scan(f)` | `Function Ranker` score | Scans high-surface (`90–100`) functions ahead of low-confidence follow-ups |
| **`60`** | `Low Validate` | `Scan` confidence `== SUSPECT` | Validates uncertain candidates ahead of `1–59` helper/getter scans |
| **`30`** | `Low Prove` | `Validate` verdict `== SUSPECT` | Defers expensive dynamic runs on still-uncertain candidates below `60–100` scans |

1. **`Static Validator` (`Validate`)**: Using read-only code and `get_enriched_code` tools (never shell access), verify three conjunctive criteria under the repository threat model—**(a) Reachability** from an attacker-accessible surface, **(b) Triggering-condition feasibility** across locks/guards/types, and **(c) Expected vulnerable behavior**—emitting `LIKELY`, `SUSPECT`, or `UNLIKELY` with path evidence.
2. **Privilege-separated dynamic confirmation & clean replay (`Prove`, optional)**: When confirming `LIKELY`/`SUSPECT` candidates in containers or VMs (see [`subsystem-fsm-bug-reproducer-synthesis`](../subsystem-fsm-bug-reproducer-synthesis/SKILL.md) for subsystem-FSM kernel setups):
   - **Isolate `Execution Env Builder` from `Verification / PoC Generator`**: Grant network/package-install and build privileges **exclusively** to `Execution Env Builder` to emit an **immutable environment template** (`Dockerfile`, VM snapshot, or `KASAN`/`KCOV` QEMU image) without ever exposing candidate trigger details. Run the reproducer agent inside a disposable instance cloned from that template with **network egress restricted strictly to allowlisted LLM endpoints** and zero write access to the template.
   - **Require unprivileged `Clean Replay` + audited bug oracles**: After a reproducer triggers the target sanitizer or explicit unauthorized-access canary oracle, **discard the dirty instance, instantiate a fresh clean snapshot, and replay the reproducer under standard unprivileged threat-model permissions** (no debugger/root scaffolding). Mark `CONFIRMED` only if clean replay succeeds, **require human analyst review of any agent-authored bug oracle**, and deduplicate confirmed findings by **root cause** before maintainer submission.

## Environment Caveats

- **Initial `2.4x` enrichment cost vs. CI/CD incremental reuse**: On cold full-target runs (`Table V`, `Appendix A` `Table VI`), `Code Enricher` accounts for `$1,467.9` of `$4,718.0` (`1,438.1M` input / `1,258.4M` cached / `46.9M` output tokens), plus `1.6x` downstream cost from processing richer context and `2.57x` more raw `Scan` candidates (`4,239.7` vs. `1,650.0`). Cache enriched code keyed by `(function_ast_hash, callee_contract_hashes)` in CI/CD so unchanged functions pay zero re-enrichment cost, and route `Function Ranker` (`$288.2`) and `Audit Dispatcher` (`$50.5`) to `mini`-tier checkpoints (`§IX`).
- **Scheduler bottleneck is `Function Ranker`, not queue weights (`§VIII-E`, `Figure 5`)**: Offline replay shows `Hyenas`'s priority queue surfaces valid GTs substantially earlier than uniform random dispatch, while the gap between `Oracle_ranker` and `Oracle_all` is tiny compared to `Hyenas` vs. `Oracle_ranker`—invest optimization effort in attack-surface function ranking rather than retuning the `120/110/60/30` constants.
- **Safety-filter refusals on authorized dynamic verification (`§IX` & `arXiv:2612.06134`)**: General-purpose API checkpoints may refuse legitimate dynamic reproducer synthesis; use defensive invariant-verification output schemas in `Scan`/`Validate` and authorized security-testing endpoints inside airgapped `Prove` VMs.
- **Manuscript verification notes (`arXiv:2612.04546`, HTML vs. PDF cross-checked)**:
  1. `2612.04546_html.txt` omits embedded figure text from `Figures 1–5`, whereas `2612.04546_pdf.txt` preserves the full `Figure 4` `3`-auditor Venn breakdown (`66.7` General-only, `2.7` Variant-only, `8.3` Specialized-only, `20.7` General$\cap$Variant, `75.0` General$\cap$Specialized, `0.3` Variant$\cap$Specialized, `31.0` all three = `204.7` total GTs) and `Figure 2`'s `5` dispatched `ksmbd` specialists (`linux-locking-race`, `linux-refcount-uaf`, `linux-bounds-check`, `route-auth-gaps`, `protocol-parser`).
  2. Minor `0.1`-unit column-sum differences in `Tables IV–VI` (`192.9K` sum of rounded project `LoC` rows vs. `193.0K` total; `178.4` vs. `178.3` `Found GT`; `$4,718.1` vs. `$4,718.0`; `$1,000.0` vs. `$1,000.1` `Hyenas_no-enrich` `Scan` subcomponents; `193.4` / `114.6` rounded Venn sums vs. `193.3` / `114.7` totals) reflect exact `1`-decimal rounding of `3`-run means.

## Failure Modes

- **Hallucinating `Enforced` or `Delegated` states instead of `Unresolved` (`§IX`)**: Whereas *incomplete* enrichment is benign (auditors can still read raw source), *incorrect* `Enforced` annotations propagate to every consumer (`General`, `Variant`, `Specialized`, and `Validate`) and suppress real bugs. Enforce strict path-evidence prompts in Step 2 so any ambiguity defaults to `Unresolved`.
- **Sharing one privileged container between environment setup and reproducer iteration**: Allowing the reproducer agent to modify templates, retain elevated debuggers during final verification, or reach external hosts invalidates reproduction evidence (dirty-instance state dependencies) and creates external abuse risk; enforce template immutability and fresh-snapshot unprivileged `Clean Replay`.
- **Trusting agent-written bug oracles without review (`§V-B`)**: For non-sanitizer logic/auth flaws, an agent-authored check script can encode a tautological exit-`0` condition; always require analyst sign-off on custom bug oracles and root-cause deduplication (`621 -> 355` in Linux kernel) before filing upstream reports.
- **Equating `(function, auditor)` completion or missing PoCs with vulnerability absence**: Static/dynamic timeouts leave `LIKELY` candidates without PoCs that can still be genuine severe bugs—retain static evidence verdicts separately from `CONFIRMED` status.

## Cross-References

- **Rules**:
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DO: Embed AI vulnerability discovery inside maintainer workflows with human-reviewed patches and structural hardening rather than relying on bulk advisories or model access gates"` and `"DO: Combine deterministic SAST with unrestricted AI security agents rather than substituting one for the other or pre-filtering vulnerability classes in the harness"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DO: Gate AI-generated bug reports on subsystem-FSM reproducer synthesis and sanitizer call-trace matching across isolated Environment and PoC agents"`, `"DO: Validate open-ended binary vulnerability discovery via multi-replay VM memory-check matrices, toolless root-cause deduplication, and patch-diff cutoff controls"`, and `"DON'T: Validate repairs using crash suppression alone"`
  - [`../../rules/multi-agent-coordination.md`](../../rules/multi-agent-coordination.md) — `"DON'T: Default to a fixed multi-agent topology"` and `"DO: Optimize topology and model assignment jointly"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`
- **Spec Templates**:
  - [`../../specs/agent-sandbox.spec.md`](../../specs/agent-sandbox.spec.md) — Builder-vs-verifier privilege/network separation and clean-snapshot replay
  - [`../../specs/adk-multi-agent-a2a.spec.md`](../../specs/adk-multi-agent-a2a.spec.md) — Memoized shared context artifacts, manifest-gated specialist dispatch, and priority-queue stage interleaving
- **Related Skills**:
  - [`subsystem-fsm-bug-reproducer-synthesis`](../subsystem-fsm-bug-reproducer-synthesis/SKILL.md) — Per-subsystem FSM induction, stale-log purging, and `@Match` call-trace gating inside `QEMU`+`KASAN` VMs (`ReproCue`, `arXiv:2611.34142`)
  - [`cve-history-executable-detection`](../cve-history-executable-detection/SKILL.md) — Mining historical CVE fixing commits into `Tree-sitter` anchor rules (`BugStone-E2E`, `arXiv:2609.05335`)
  - [`security-aware-context-slicing`](../security-aware-context-slicing/SKILL.md) — `2`-hop source-sink guard slicing and insecure-sibling filtering during code generation (`A.S.E 2.0`, `arXiv:2611.06294`)
  - [`cost-effective-repo-exploration`](../cost-effective-repo-exploration/SKILL.md) — Escalation-oriented repository navigation and handoff contracts (`arXiv:2608.29675`)
  - [`execution-driven-environment-repair`](../execution-driven-environment-repair/SKILL.md) — Sandboxed container build and dependency repair (`WEFT`, `arXiv:2609.36887`)
- **Research Briefs**:
  - [`../../research-briefs/sok-llm-capability-software-vulnerability-research.md`](../../research-briefs/sok-llm-capability-software-vulnerability-research.md) — Why owner-integrated CI scanning achieves `58%–94%` fix rates vs. `5%–25%` for bulk external dumps (`arXiv:2611.26601`)
  - [`../../research-briefs/snyk-vulnbench-sast-vs-ai-security-agents.md`](../../research-briefs/snyk-vulnbench-sast-vs-ai-security-agents.md) — Complementarity of deterministic `SAST` and unrestricted AI security agents (`arXiv:2610.38617`)
  - [`../../research-briefs/deepbinary-open-ended-binary-vulnerability-benchmark-lessons.md`](../../research-briefs/deepbinary-open-ended-binary-vulnerability-benchmark-lessons.md) — Multi-replay VM memory-check matrices and root-cause deduplication (`arXiv:2611.33486`)
  - [`../../research-briefs/prismvul-third-party-report-vulnerability-localization.md`](../../research-briefs/prismvul-third-party-report-vulnerability-localization.md) — Call-graph recovery of multi-function security root causes (`arXiv:2612.00291`)
  - [`../../research-briefs/chainagent-precondition-capability-vulnerability-chaining-defensive-lessons.md`](../../research-briefs/chainagent-precondition-capability-vulnerability-chaining-defensive-lessons.md) — Precondition–capability composition across functional gadgets (`arXiv:2611.25412`)

## Sources

- Han, H., Kim, D., Kim, E., Bae, Y., Zhang, C., Fakhoury, S., Chakraborty, S., Mei, X., Thompson, K., Swamy, N., & Kim, T. (2026). *Hyenas: Scalable Repository-Wide Vulnerability Discovery with Coordinated Agents*. `arXiv:2612.04546` (`src:2612-04546v1`).
