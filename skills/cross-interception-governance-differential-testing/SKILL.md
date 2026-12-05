---
name: cross-interception-governance-differential-testing
description: >
  Differentially test multi-point AI agent governance layers (SDK wrappers, MCP
  gateways, HTTP egress proxies, and coding-agent pre-tool hooks) against a single
  Policy Decision Point using wire-tapped request witnesses, reason-coded
  expressibility auditing, boundary value grids, and dual-engine + shared-helper
  mutation testing.
source: "arXiv:2611.40820"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Cross-Interception Differential and Mutation Testing for Agent Governance Layers

## When to Use

Use this procedure when building, auditing, or gating a runtime AI agent governance system where **one policy is enforced across multiple interception points**—such as an in-process `SDK` wrapper, an `MCP` gateway, an HTTP(S) `egress` proxy, and a coding-agent pre-tool `hook` bridge—backed by a shared Policy Decision Point (`PDP`) or multi-engine authorizer (`Python` + `OPA`/`Cedar`):
- Operators deploy multiple front ends for defense in depth or across heterogeneous third-party/coding agents and rely on **one policy having identical decisions, rule reasons, argument rewrites, and hash-chained audit evidence** regardless of where a tool call is intercepted.
- Front ends perform **protocol translation, size/type pre-checks, or field projection** that can silently drop arguments, omit network targets (turning destination allow-lists into `not_applicable` passes), or abort before consulting the `PDP`.
- Your `PDP` cross-checks two policy engines at runtime (`N`-version consensus) or ships a conformance test suite whose **actual fault-detection power (`oracle power`)** across front-end translators, argument rewrites, and shared normalization helpers has not been empirically verified.

**Do NOT use when:**
- You need to measure **which OS/kernel execution paths bypass interception altogether** (e.g., an agent spawning raw sockets or child binaries that never touch any registered front end): pair this procedure with kernel-level path-coverage measurement (`guardscope`) and syscall/cgroup enforcement (`"DON'T: Use application-layer tripwires or PID signals as the containment boundary for a rogue agent"` in [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md)).
- Agents switch dynamically mid-task between `GUI`, `CLI`, `API`, `script`, and `MCP` surfaces on deferred `prepare -> commit` actions requiring route-bound ticket fencing and cumulative trace-closure IFC: enforce [`cross-interface-route-bound-authorization`](../cross-interface-route-bound-authorization/SKILL.md) (`arXiv:2610.41397`) at runtime, then use this skill to differentially test the shipped front ends.
- You are auditing **human-in-the-loop (`HITL`) approval state machines** for parallel confirmation branch drops or checkpoint-resume obligation loss rather than front-end-to-PDP policy equivalence: use [`dual-obligation-approval-auditing`](../dual-obligation-approval-auditing/SKILL.md) (`arXiv:2611.19237`).

## Core Insight

Assuming that a single centralized `PDP` guarantees uniform policy enforcement across front ends hides three distinct failure classes—**front-end pre-checks/translation**, **silent non-expressibility**, and **consensus blind spots**. In Shaw's live four-mode differential and mutation study of `Oathpost 0.1.0-dev` (`arXiv:2611.40820`; `180` drivable packaged cases + `1,360` generated boundary cases = `1,540` drivable cases across `SDK`, `MCP`, `Egress`, and `Hook`), outcomes matched the `SDK` baseline (`Property P1` across `8` outcome fields and `Property P2` across `15,146` hash-chained PostgreSQL audit checks/run) on **`1,865 / 1,865` carried comparisons per extended run** (`345` `MCP` + `1,173` `Egress` + `347` `Hook`), **except for `5` generated cases** with integer arguments outside RFC 7493 I-JSON bounds (`|n| >= 2^53`: `2^53`, `2^53 + 1`, `2^63`, `-2^63 - 1`, `10^30`). Because the `Hook` bridge measured payload size using an RFC 8785 (`JCS`) canonical JSON serializer and misclassified the I-JSON range error as `argument_too_large` (`> 4 MiB`), it **never called the `PDP` (`0` PDP calls, `0` audit events)**—refusing with the wrong reason in `fail-closed` sessions and, in `fail-open` sessions (**including `enforce`-mode roles left on the default `open_with_alert` fail mode**), returning **no verdict** so an injected agent could push any tool call onto the fail-open path with `1` large integer.

At the same time:
1. **Expressibility & silent `not_applicable` gaps**: Outside `SDK` (`1,540/1,540`), **`1,195/1,540` (`77.6%`) `MCP` cases**, **`367/1,540` (`23.8%`) `Egress` cases**, and **`1,188/1,540` (`77.1%`) `Hook` cases** were `not expressible` (`878` `MCP` and `857` `Hook` due to test-adapter limits vs. `317`, `367`, and `331` shipped front-end limits). Crucially, at runtime a targetless `MCP` call causes host/CIDR allow-lists to evaluate as `not_applicable` and return **`ALLOW`**.
2. **Decision-only testing misses translation drops**: Across `30` injected fault runs (`2,660/2,660` applicable `(case, fault)` pairs caught), **`97 / 217` (`44.7%`) dropped-argument cases** and **`85 / 131` (`64.9%`) dropped-destination cases** (`46/131` caught by `Cross-mode` vs. `131/131` by `Evidence`), plus **`8 / 149` front-end source mutants**, left the `ALLOW`/`DENY` decision unchanged and were caught **only by comparing the wire-tapped `PDP` request and audit evidence**.
3. **Dual-engine consensus (`Python` + `OPA`) has two structural blind spots**: Across `350` first-order engine/helper mutants (`343` loaded: `228/343` [`66%`, `66.5%` exact] triggered `HTTP 503` engine disagreement, `9` engine errors, `8` compiler failures, `86/343` [`25%`, `25.1%` exact] survived), runtime consensus missed **`7` mutants that altered only argument rewrites (`mutations`)** (not compared by the shipped `PDP`) and **`5` shared-helper common-mode mutants** (caught *only* by human-written expectations, with `38/108` shared-helper mutants surviving all cases).

*(Manuscript verification note: LaTeXML's HTML conversion omits the boxed definitions of `Property P1` [Eq. 1], `Property P2`, `Failure A/B`, and per-RQ summary callouts present on PDF pp. 10–12 and 19–30; all figures and tables match identically across `_html.txt` and `_pdf.txt`.)*

## Step-by-Step Procedure

### Step 1: Wire Independent Witnesses Around Every Shipped Front End Against One Baseline

Do not trust a front end's self-reported outcome or test policy engines only in-process:
1. **Designate the richest direct translator (`SDK`) as the baseline** and drive every shipped native front end (`MCP` gateway, HTTP `egress` proxy, coding-agent `hook` bridge) against a live `PDP`, dual-engine evaluator, and append-only hash-chained audit store. Include **label-only control adapters** (identical `SDK` payload with only `context.interception_mode` varied) to verify `0` mode-label branching inside the `PDP` (`1,540/1,540` agreement in `Oathpost`).
2. **Place two external witnesses on every native mode**:
   - A **wire tap** on the front-end-to-PDP leg capturing the exact serialized `decision input` and raw `PDP` response.
   - A **stub protected upstream/target** behind the front end recording whether the tool or HTTP request actually executed and with what post-rewrite arguments.
3. **Enforce `fail_mode = closed` on every `enforce` role before testing or deployment**: Never leave `enforce` roles on a global `open_with_alert` fail-open default; verify with paired `observe` (`__observe`) and `enforce` (`__enforce`) role twins that `observe` and `enforce` produce identical `PDP` decisions and differ strictly in whether `DENY` blocks upstream execution.

### Step 2: Classify Non-Expressible Cases Explicitly and Audit `not_applicable` Policy Rules

Before sending a test case through mode $m$, check whether mode $m$ can carry every policy-relevant attribute without semantic distortion:
1. **Emit stable `not expressible` reason codes—never count skipped cases as `CONFORMANT` or equal**: Separate **shipped front-end limits** (e.g., `auth_method_fixed`, `no_credential_expiry`, HTTP `no_delegation_chain`, proxy IP-pinning `target_address_claim` / `host_not_canonical`) from **test-adapter configuration limits** (e.g., `no_network_target` when the `MCP` adapter omits per-tool target mappings or the `hook` adapter wraps calls as generic `MCP` tools rather than native file/fetch tools, or `no_delegation_chain` when the `MCP` adapter omits `_meta` claims). Require `INCOMPLETE` run verdicts whenever any unwaived mode goes unmeasured.
2. **Run a deployment-time rule-to-mode reachability check**: Map every active policy rule (`identity`, `authorization`, `arguments`, `target`, `quota`, `authority`) to the deployed interception modes that supply its required input fields. Block or flag deployments where a role relies on a destination host/CIDR allow-list or delegation-depth cap behind an interception point that sends `target: {}` or omits delegation metadata (which otherwise evaluates the allow-list rule as `not_applicable` and silently returns `ALLOW`).

### Step 3: Replay a Cross-Product Boundary Value Grid Targeting Pre-Translation Guards

Pair human-authored policy fixtures (covering at least `1` failing case per rule) with a generated **consistency-only boundary grid** crossing every rule group with parser and serializer edge cases:
1. **Probe numeric, string, and network canonicalization boundaries**:
   - **Integers across and beyond IEEE-754 / RFC 7493 I-JSON limits**: `±(2^53 - 1)`, `2^53`, `2^53 + 1`, `±2^63`, `-2^63 - 1`, `10^30`, floats (`1e300`, `-0.0`), and cross-type confusions (`0` vs. `0.0` vs. `false` vs. `"0"`).
   - **Unicode & regex edge cases**: non-ASCII digits, line/paragraph separators, combining marks, full-width characters, homoglyphs, anchored regexes with embedded newlines, and deep/wide JSON nesting.
   - **Target & path canonicalization**: IPv4-mapped/NAT64/6to4/compatible IPv6 literals (avoiding DNS-resolver nondeterminism in deterministic CI runs, plus a separate live-DNS rebinding suite) and URL/file path traversal encodings.
2. **Audit front-end pre-checks before translation**: Inspect every size check, canonical JSON serializer (such as RFC 8785 `JCS`), schema validator, or timeout wrapper sitting *ahead* of `PDP` translation in each front end. Verify that pre-checks accept the exact integer/UTF-8 domain accepted by the `PDP` (or measure raw byte length before parsing) and that any pre-PDP rejection writes a sealed refusal record rather than silently incrementing an `evidence_gap` counter.

### Step 4: Compare Six Orthogonal Conformance Axes—Especially Wire-Tapped Request Evidence

For every carried case $c \in E_m$, assert conformance across all six axes rather than checking `ALLOW`/`DENY` alone:
1. **`Cross-mode` (`Property P1`)**: Assert exact equality $\mathit{out}_m(c) = \mathit{out}_{\text{SDK}}(c)$ across all **8 outcome fields**: `(decision, effective_decision, ordered rule verdicts, argument rewrites/mutations, obligations, risk_level, satisfied controls, policy_version)`.
2. **`Evidence` (`Property P2`)**: Reconcile all three witnesses—verify that (a) the wire-tapped `decision input` sent by the front end to the `PDP` preserves all caller-supplied arguments, authority fields, and targets (`catching the 97/217 dropped-argument and 85/131 dropped-target cases where the decision did not change`), (b) the front end applied required **argument rewrites (`mutations`)** before forwarding to the protected upstream and forwarded iff `effective_decision == ALLOW`, and (c) the append-only audit hash chain holds **exact count `1`** matching decision event per call (`0` `evidence_gap`s).
3. **`Observe/enforce`, `Engine consensus`, `Expectation`, and `Visibility`**: Verify twin-role parity, dual-engine agreement (including `mutations`), human-written expected rule failures, and MCP `tools/list` filtering parity against `tools/call` authorization.

### Step 5: Measure Suite Oracle Power via Front-End and Engine/Shared-Helper Mutation Testing

Before certifying a governance release or modifying translators/engines:
1. **Inject wire and outcome faults per mode** (`forward_denied`, `refuse_allowed`, `drop_arguments`, `drop_target`, plus verdict/reason/rewrite/risk flips), computing detection rates strictly over **semantically applicable** cases (excluding equivalent faults such as `drop_target` on targetless modes or `forward_denied` on default-`observe` unknown roles) and requiring `100%` applicable detection.
2. **Mutate front-end request builders, dual policy engines, AND shared helpers** (`==`/`!=` relational swaps, negation removal, `and`/`or` swaps, boolean-return flips, rule-condition deletions, and translator dictionary-field deletions):
   - Extend runtime dual-engine consensus in the `PDP` so **`Python` and `OPA`/`Cedar` compare argument rewrites (`mutations`) in addition to failing-rule sets**, returning fail-closed `HTTP 503` on rewrite divergence (`closing the 7-mutant rewrite blind spot`).
   - Add **human-authored `Expectation` fixtures** pinning every shared pre-compiler/normalizer helper (JSON value equality, argument-path walking, CIDR/IP parsing, path canonicalization) and decoupled non-delegated `authority_source` / `_meta` delegation paths, because consistency-only generated cases and `N`-version consensus are **blind by construction to common-mode shared-helper faults** (`5` expectation-only kills and `38/108` survivors in `Oathpost`).
   - Gate any automated or self-evolving policy/translator update behind `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) (requiring zero regressions beyond baseline noise margin $\delta$ on benign workflows and strict zero tolerance on conformance, `evidence_gap`, and mutation/security suites).

## Environment Caveats

- **Per-mode latency vs. expressibility trade-off (`Table 18`)**: On loopback with synchronous PostgreSQL hash-chain appends and `OPA 1.22.2` (`77` stateless cases $\times$ `10` rounds $\times$ `4` modes $\times$ `5` runs), median client-side decision latency is **`39.5 ms` (`SDK`, p99 `68.1 ms`)**, **`43.9 ms` (`Hook`, `+4.4 ms`, p99 `72.5 ms`)**, **`54.7 ms` (`Egress`, `+15.2 ms`, p99 `90.8 ms`)**, and **`91.8 ms` (`MCP` gateway, `+52.3 ms` / `2.32x` `SDK`, p99 `139.9 ms`)**; denied `MCP` (`89.3 ms`) and `Egress` (`52.7 ms`) calls cost nearly as much as allowed calls (`95.3 ms`, `56.7 ms`), showing that protocol framing—not upstream tool execution—dominates gateway overhead.
- **Dictionary-level fixtures vs. raw wire-parser differentials (`Appendix C.1`)**: Replaying pre-parsed JSON dictionaries cannot exercise strict byte-level JSON parser hardening (such as duplicate-key rejection or `NaN`/`Infinity` rejection in an egress proxy's body projector). Pair dictionary-level conformance suites with raw byte-stream HTTP/JSON-RPC fuzzing frames (`13` malformed wire requests in `Oathpost`).
- **Endpoint parity (`/v1/decide` vs. `/v1/decide/consume`)**: When native front ends call an approval-consuming endpoint (`/v1/decide/consume`) while the `SDK` baseline calls `/v1/decide`, include stateful single-use approval and quota spending fixtures so side-effect differences between `PDP` endpoints are exercised directly.

## Failure Modes

- **Leaving `enforce` roles on a `fail-open` (`open_with_alert`) default**: Turns any front-end pre-check crash, serializer range error (`>= 2^53`), or `PDP` `HTTP 503` consensus split into a silent agent-triggerable policy bypass (`0` `PDP` calls, `0` decision events, `1` `evidence_gap`).
- **Pre-translation serializer domain mismatch (`RFC 8785 JCS` / `I-JSON` trap)**: Rejecting `|n| >= 2^53` integers in a front-end size guard while the `PDP` accepts arbitrary-precision Python/JSON integers causes cross-mode divergence on `100%` of out-of-range integer calls (`5/5` generated cases).
- **Counting `not expressible` cases as passing or deploying targetless gateways under allow-list policies**: Treating skipped adapter cases as `CONFORMANT` masks `77%` unexercised policy surface, while omitting per-tool `target` mappings in an `MCP` gateway causes destination allow-lists to evaluate as `not_applicable` (`ALLOW`).
- **Comparing decisions without comparing wire-tapped `PDP` inputs**: Misses **`44.7%` (`97/217`)** of dropped-argument faults and **`64.9%` (`85/131`)** of dropped-destination faults whenever the dropped field happens not to flip the current test policy's `ALLOW`/`DENY` bit.
- **Equating two-engine runtime consensus with formal specification completeness**: `Python` + `OPA` consensus catches single-engine logic bugs (`66%` disagreement -> `HTTP 503`) but is `100%` blind to bugs in shared regex/path/IP preprocessors (`common-mode faults`) and to unchecked `mutations` fields unless backed by human-written expectations and rewrite comparison.

## Cross-References

- **Rules**:
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DO: Route all agent invocations through a single auditable pipeline"`, `"DO: Cryptographically pin and sandbox all lifecycle hook configurations"`, `"DO: Normalize multi-surface computer-use actions into interface-erased canonical effects and fence route-bound prepare tickets on interface switches"`, and `"DO: Verify both denied-effect suppression and bounded approval completion across decision, call, dispatch, and native-state witnesses"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DON'T: Gate post-migration code repairs on typical inputs, repairer self-tests, or LLM-filtered legacy-binding assertions"` and `"DON'T: Report formal verifier acceptance (Surface A) without syntactic specification binding (Surface B) and semantic specification fidelity (Surface C) checks"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`
- **Spec Templates**:
  - [`../../specs/agent-sandbox.spec.md`](../../specs/agent-sandbox.spec.md) — Multi-point interception policy enforcement, `fail-closed` role configuration, and hash-chained audit logging
  - [`../../specs/adk-eval-quality-gate.spec.md`](../../specs/adk-eval-quality-gate.spec.md) — Differential conformance gates, mutation-testing kill rates, and non-expressibility reporting in CI/CD
  - [`../../specs/nextjs-public-agent-app.spec.md`](../../specs/nextjs-public-agent-app.spec.md) — MCP gateway target binding and sealed audit flight-recorder checks
- **Related Skills**:
  - [`cross-interface-route-bound-authorization`](../cross-interface-route-bound-authorization/SKILL.md) — Runtime `10`-field canonical effect normalization and route-bound prepare-commit fencing across `GUI`/`CLI`/`API`/`script`/`MCP` (`arXiv:2610.41397`)
  - [`dual-obligation-approval-auditing`](../dual-obligation-approval-auditing/SKILL.md) — Four-witness `Approve`/`Reject` auditing for human approval gates (`arXiv:2611.19237`)
  - [`compositional-coding-harness-reference-monitor`](../compositional-coding-harness-reference-monitor/SKILL.md) — Pre-tool coding-agent reference monitoring, IP pinning, and hash-chained audit logs (`ActiveSecHarness`, `arXiv:2611.13960`)
  - [`sealed-replayable-agent-audit-log`](../sealed-replayable-agent-audit-log/SKILL.md) — Tamper-evident hash-chained agent decision and replay logs (`NovaFabric`, `arXiv:2610.34594`)
  - [`post-migration-behavioral-differential-testing`](../post-migration-behavioral-differential-testing/SKILL.md) — Boundary/adversarial input generation and mutation-guided differential testing (`arXiv:2611.08269`)
- **Research Briefs**:
  - [`../../research-briefs/hookpry-lifecycle-hook-vulnerabilities.md`](../../research-briefs/hookpry-lifecycle-hook-vulnerabilities.md) — Security boundary pitfalls in coding-agent pre-tool lifecycle hooks
  - [`../../research-briefs/weakest-link-tool-manifest-catalog-vulnerability.md`](../../research-briefs/weakest-link-tool-manifest-catalog-vulnerability.md) — Why dual-engine manifest checks fail when both engines share upstream blind spots (`arXiv:2611.31338`)
  - [`../../research-briefs/sudobench-contextual-authorization-benchmark.md`](../../research-briefs/sudobench-contextual-authorization-benchmark.md) — Runtime caller-scope propagation across channel adapters (`arXiv:2611.35886`)

## Sources

- Shaw, A. (2026). *One Policy, Four Interception Points: Differential Testing of Agent Governance*. `arXiv:2611.40820` (`src:2611-40820v1`). Ancillary artifact: `anc/p6-artifact.tar.gz`.
