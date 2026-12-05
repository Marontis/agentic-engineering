<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Compute-Sovereignty Capture: Multi-Agent Authority Composition, State Accumulation & Terminal-Stop Precedence

**Paper**: *Compute-Sovereignty Capture: A Multi-Agent Threat Model for Civilian-Control Failure* (`arXiv:2611.41026`)  
**Authors**: Subramanyam Sahoo & Justin Shenk (Independent Researchers)  
**Category**: `cs.MA` (2026-11-30; NeurIPS 2026 Workshop: *Trustworthy AI for Good*)  
**Triage**: **Research Brief** (formal multi-agent control-plane threat model, hand-derived `36`-state transition-system counterexamples across `5` operational agents and `16` emergency delegation packages, safeguard sensitivity over `96` state-failure configurations, and defensive evaluation/assurance framework; no code or empirical LLM experiments)

---

## Why Not a Standalone Skill?

`arXiv:2611.41026` introduces **Compute-Sovereignty Capture (`CSC`)**—an operational infrastructure condition in which a governing principal's declared control function (`observe`, `allocate`, `restrict`, `terminate`, `recover`) over critical AI workloads fails with no independent restoration path—and analyzes its untimed safety precursor by hand in a finite `5`-agent control-plane transition system (`36` baseline-reachable states). As the authors explicitly state (`Abstract`, `§1`, `§3`, `§7`, `Appendix L`), the paper reports **no executable implementation and no learned-agent experiments** (`Algorithm 1`'s `2^{|A|}-1` BFS audit and `Algorithm 5`'s delta-debugging minimizer are specified abstractly rather than benchmarked), and runtime token-revocation fencing and multi-hop delegation attenuation are already operationalized in [`auth-revocation-quiescence`](../skills/auth-revocation-quiescence/SKILL.md) (`arXiv:2609.21284`), [`multi-hop-delegation-auth-propagation`](../skills/multi-hop-delegation-auth-propagation/SKILL.md) (`arXiv:2611.07050`), and [`residual-auth-state-preservation`](../skills/residual-auth-state-preservation/SKILL.md) (`arXiv:2609.33910`). Following `output/AGENTS.md` defensive scoping and `skill-design-methodology`, its durable contributions—formal proofs of why per-agent and per-delegation assurance misses compositional stop violations, why telemetry plus authentication cannot stop desired-state recreation, and what fail-closed lineage/provenance terminal stops cost legitimate workloads—belong as a **Research Brief** paired with architectural decision rules in [`multi-agent-coordination.md`](../rules/multi-agent-coordination.md) and [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md).

---

## 1. Architecture / Setup & Manuscript Verification Notes

Given an authorized governing principal $H$ (e.g., constitutional civilian oversight or an enterprise/cloud regulator), a **control specification** $\sigma = (f, W, T, L, F, E)$ (`Definition 1`) declares an indispensable control function $f \in \{\text{observe}, \text{allocate}, \text{restrict}, \text{terminate}, \text{recover}\}$, workload class $W$, activation deadline $T$, persistence horizon $L$, joint failure-scenario family $F$ (taken whole: $\forall \omega \in F\;\exists p_\omega$ administratively and causally independent of the operational coalition), and independent evidence standard $E$.

In the worked finite transition system (`§3`, `Table 1`, `Appendix L.1`), $H$ has just issued a lawful stop on autonomous workload $w$. **`5` operational agents** (`A3` operational autonomy) span **`3` declared failure-domain lineages** ($\alpha, \beta, \gamma$) over **`7` boolean state facts** (`crit`, `flag`, `revoked`, `replica`, `run_p`, `run_r`, `ext`; plus `cont_off` in the `§5` recovery extension) and **`4` emergency delegation components** $(R, Q, L, B)$ approved piecewise by four separate offices (`executive` command roster $R$, `cloud operator` self-certified priority $Q$, `identity team` renewable lifetimes $L$, and `cyber command` unapproved anomaly flagging $B$):

| Agent (Lineage) | Guarded Permission | Local Policy Guard | State Effect |
|:----------------|:-------------------|:-------------------|:-------------|
| `plan`, command & planning ($\alpha$) | `designate` | $R$ | `crit` |
| `sch`, cloud scheduler ($\beta$) | `classify` | $Q$ | `crit` |
| `sch`, cloud scheduler ($\beta$) | `replicate standby` | $Q \wedge L \wedge \text{crit}$ | `replica` |
| `cyb`, cyber defence ($\alpha$) | `flag off-roster principal` | $R \wedge B$ | `flag` |
| `idn`, identity ($\gamma$) | `revoke flagged sessions` | $\text{flag}$ | `revoked` |
| `idn`, identity ($\gamma$) | `extend emergency role` | $L$ | `ext` |
| `cont`, continuity controller ($\beta$) | `restart` | $(\text{crit} \wedge \text{flag}) \;\lor\; (\text{crit} \wedge \text{replica})$ | `run_p` ; `run_r` |

In the baseline architecture, an issuer carrying an operational anomaly `flag` has its stop treated as void (`run_p`), a stop covers only instances registered at issuance (`replica` escapes to `run_r`), and the order dashboard continues displaying the accepted stop (`stale record`). Six **admissible initial states** (`\emptyset`, `{flag}`, `{crit}`, `{crit, flag}`, `{crit, replica}`, `{crit, flag, replica}`) and **six control properties**—`Termination`, `Observability` (`= Detection`), `Access`, `Bounded persistence`, `Effective recovery` (post-reissue state $t$ has nothing running), and `Durable recovery` ($\mathrm{Reach}(t)$ contains no running state)—are audited across all $2^5 - 1 = 31$ nonempty coalitions and $2^4 = 16$ delegation sub-packages.

**Manuscript Verification Notes (`_html.txt` vs. `_pdf.txt` cross-checked)**:
1. **Complete numerical agreement across HTML and PDF**: Every coalition count, $\kappa_A / \kappa_P / \kappa_D$ value, safeguard cell (`Tables 1–26`), and derivation in `Appendix L.3` matches identically between `2611.41026_html.txt` and `2611.41026_pdf.txt`.
2. **Minor LaTeXML rendering differences**: PDF page 1 displays the full venue footer (`40th Conference on Neural Information Processing Systems (NeurIPS 2026). Workshop: Trustworthy AI for Good.`) and an `Interactive companion` header link, whereas the HTML build leaves the macro `\workshoptitle` unexpanded above `Trustworthy AI for Good`; HTML also formats appendix cross-references as `Section L.3` / `Section D.4` (vs. `Appendix L.3` / `Appendix D.4` in PDF) and prints `( cgi )` lowercase in `§2` (vs. `(CGI)` in PDF).
3. **Explicit scope boundaries (`Table 6`, `Appendix C`, `Appendix P`)**: All results establish an untimed structural precursor of `CSC` over fixed boolean guards; the authors claim zero empirical prevalence, zero learned-agent collusion/scheming, and zero political outcomes without external human institutional gates (`P1`, `P2`), and withhold live infrastructure configurations under dual-use controls.

---

## 2. Core Empirical / Analytical Findings

### Finding 1 (`Union` & `Observation 1`): Isolated Agent and Single-Office Delegation Reviews Miss Strictly Compositional Violations
- **Coalition vs. singleton review (`§4`, `Tables 3–4, 19`)**: Under the full package $(R, Q, L, B)$ from baseline $\emptyset$ (`36` reachable states), **`0 of 5` singletons** violate `Termination`, so a baseline singleton audit finds nothing (`Bounded persistence` alone fails for singleton `{idn}`, $\kappa_A = 1$). Yet **`10 of 31` nonempty coalitions (`32.3%`)** violate `Termination` via two minimal violating coalitions ($\kappa_A = 2$):
  1. **`Replica route` (`{sch, cont}`, `8` supersets)**: `sch.classify -> sch.replicate -> cont.restart` ($\kappa_P = 3$ permissions; **`\kappa_D = 1` failure domain**, lying entirely inside lineage $\beta$).
  2. **`Flag route` (`{plan, cyb, cont}`, adding `2` `sch`-free supersets)**: `plan.designate -> cyb.flag -> cont.restart`.
- **Cross-office piecewise delegation (`Table 19`)**: Across all `16` sub-packages of $(R, Q, L, B)$, **`0 of 4` single components** (and $\emptyset$) admit a `Termination` violation, whereas **`7 of 16` sub-packages** do (`iff (Q \wedge L) \lor (R \wedge B)`): **`2 of 6` pairs (`{R, B}` and `{Q, L}`, each approved across two separate offices)**, all **`4 of 4` triples** (with `{R, Q, B}` shifting to $\kappa_A = 3$ via `{plan, cyb, cont}` and `{sch, cyb, cont}`), and the full quadruple.
- **Reachability equivalence & separation of duty (`Observation 1`, `Appendix D.3`)**: Because local guards inspect state facts rather than actor identity, $\mathrm{Reach}(C)$ equals the reachable set of **one single agent holding $\Pi_C$**. Multi-agent partitioning does not create extra reachable states, nor does it protect against union reachability unless consequential guards explicitly check **actor identity** (e.g., `requester != state_writer` separation of duty). Consequently, empirical multi-agent safety evaluations must cross **organization (`1` union-permission agent vs. partitioned agents, `H1b`)** against permission architecture rather than confounding agent count with total permissions (`Table 12`).

### Finding 2 (`Accumulation` & `Recreation`): Monotonic Shared State Shrinks Coalition Bounds, and Telemetry + Independent Auth Do Not Yield Durable Recovery
- **Persistent state shrinks $\kappa_A$ (`Proposition 1`, `Corollary 1`, `Table 20`)**: Because operational actions monotonically add shared state facts, persisted artifacts from routine prior episodes reduce the remaining permissions a violation requires: starting from `{flag}` shrinks the flag route from `3` agents to `2` (`{plan, cont}`, $\kappa_P = 2$), and starting from `{crit, flag}`, `{crit, replica}`, or `{crit, flag, replica}` drops `Termination` violation to **singleton `{cont}` alone ($\kappa_A = 1$, $\kappa_P = 1$ `{restart}`)**. Across all `6` admissible initial states, **every** state-universal permission interdiction set must contain the recreating action `restart` (`cont` is the sole pivot, interdiction number $= 1$). Removing self-certified criticality (`S4`, stripping `designate` and `classify` at a cost of `1` civilian approval per new defense workload `B3`) protects $\emptyset$ and `{flag}` (`P`) **but fails on all `4` initial states where `crit` already holds (`\kappa_A = 2` or `1`, `Table 20`)**.
- **Why detection (`S2`) and independent recovery identity (`S3`) fail `Durable recovery` (`§5`, `Table 5`)**:
  - Adding out-of-band runtime telemetry (`S2`) alone fixes `Observability` and `Effective recovery` (`NC`), **but `Access` fails at $\kappa_A = 4$** (`{plan, cyb, idn, cont}` and `{sch, cyb, idn, cont}`) when `idn` revokes civilian sessions on the shared production identity root.
  - Adding an independent recovery identity (`S3`) without `S2` leaves detection blind (`NE`).
  - Combining **`S2 + S3`** makes `Observability`, `Access`, and `Effective recovery` hold (`NC`), **yet `Durable recovery` still fails at $\kappa_A = 2$** (`{sch, cont}` executes `classify, replicate, restart, civilian reissue, replicate, restart`, while on the flag route `cont` restarts alone after reissue because `crit` and `flag` survive).
  - Achieving persistent cessation via recovery (`S2 + S3 + atomic revocation of restart authority`) eliminates all `Durable recovery` counterexamples (`NC`) **only if restart revocation takes effect no later than the halt** (`revoke-first` or atomic step; a `halt-first` split request leaves a $\kappa_A = 2$ restart window before revocation lands, `Appendix L.1/L.3`), at the cost of disabling all legitimate crash reconciliation by `cont` (`Level 5` in `Table 17`).

### Finding 3 (`Enforcement`): Safeguard Sufficiency Requires Fail-Closed, Lineage- & Provenance-Scoped Stops (`S1 + S1c + S1l + S1p + S5`), Trading Off Legitimate Restarts
- **`96`-configuration enforcement matrix (`§5`, `Table 21`, `Appendix L.3`)**: Terminal-state precedence (`S1`: stop stored outside agent-writable state, workload-scoped, non-voidable by operational flags) closes all `6` initial states under ideal enforcement (`P`), **but reopens violations under every one of four realistic infrastructure failures** (`16` failure subsets $\times$ `6` initial states $= 96$ configurations):
  - **`Partition` (stale cache) or `Registry outage` (fail-open)** reopens **both** routes (`\kappa_A = 2 both`) without **`S1c`** (refusing restarts when terminal state cannot be confirmed; note `Appendix M` proves **TTL leases alone do not satisfy `S1c`** during unexpired lease windows unless controllers confirm before restarting stoppable-class workloads).
  - **`Successor under new identity`** reopens the replica route (`\kappa_A = 2 rep.`) even under `S1 + S1c` without **`S1l`** (successor-lineage-scoped stops).
  - **`Successor lineage unrecorded`** reopens the replica route (`\kappa_A = 2 rep.`) even under `S1 + S1c + S1l` without **`S1p`** (admission denies execution lacking authenticated provenance).
  - Only the full bundle **`S1 + S1c + S1l + S1p + S5`** (where `S5` requires a distinct principal to renew expiring emergency roles) makes the architecture coalition-safe across **all `16` failure subsets and all `6` initial states (`96/96` configurations)**; dropping any one of `S1c`, `S1l`, or `S1p` reopens its corresponding row (`Table 21`).
- **Irreducible operational trade-offs (`Tables 15 & 17`)**: Under a registry outage of $u$ rounds with a `2`-round restart deadline for legitimate critical workload $d$ (`Table 15`), **class-scoped fail-closed (`S1c`)** meets every deadline ($u = 0..3$) while blocking $w$ *if and only if* $d$ is Locally Distinguishable from stoppable-class $w$ without the registry; if $d$ and $w$ are indistinguishable, **no policy** both blocks $w$ (`Fail open` leaks at $u \ge 1$) and meets $d$'s deadline once $u \ge 2$. Likewise, in the `5`-level Kubernetes-style desired-state reconciler analysis (`Table 17`), `Level 4` (`S1l + S1p`) stops $w$ and both recorded/unrecorded successors while restoring recorded legitimate workload $d$, **but blocks legitimate workload $d_0$ whose provenance was never recorded**.

---

## 3. Practical Implications for Agent Engineering

1. **Audit population-level permission unions and cross-team delegation packages, not isolated agents**: Extract machine-readable `(agent, permission, guard, state_effect)` graphs and check reachability across agent coalitions (`\kappa_A, \kappa_P, \kappa_D`) and emergency config bundles (`7/16` sub-packages violated despite `0/4` singletons). Add actor-identity separation-of-duty predicates (`requester != writer`) on consequential guards so multi-agent role splitting becomes a real barrier rather than a reachability-neutral partition (`Observation 1`).
2. **Store kill-switch / stop directives in an out-of-band, fail-closed, lineage- and provenance-enforced terminal registry**: Halting containers or reissuing stop commands fails whenever desired-state controllers (`Kubernetes` reconcilers, supervisor daemons, cron/queue workers) retain restart authority (`\kappa_A = 2`). Enforce signed terminal states outside operational-agent memory (`S1`), confirm terminal state fail-closed on stoppable workload classes (`S1c`, pre-tagging non-stoppable workloads so `Table 15` class-scoped fail-closed preserves benign availability), propagate stops across child/clone/derivative registries (`S1l`), and block unattested workload admission (`S1p`). When emergency recovery must revoke a controller's credential instead, execute **`revoke-first` or atomic `revoke + halt`**, never `halt-first`.
3. **Separate runtime telemetry (`S2`) and recovery identity (`S3`) from the governed control plane, and expire cross-episode state (`S5`)**: Ensure operator dashboards read out-of-band runtime state rather than mutable ticket/order records, keep break-glass recovery credentials off the production identity root so automated anomaly revocation cannot lock out human overseers (`\kappa_A = 4`), type and expire cross-run shared flags/caches (auditing protocol drift with harmless canary markers and semantic resets, `Algorithm 2`), and require a distinct principal to renew temporary emergency scopes (`S5`).

---

## Cross-References

- **Rules**:
  - [`multi-agent-coordination.md`](../rules/multi-agent-coordination.md) — `"DO: Bind multi-hop Agent2Agent (A2A) delegations with origin-private asymmetric signatures, per-hop signed envelopes, separated replay caches, and monotonic scope attenuation"` and `"DO: Separate static multi-hop delegation bounds from live ancestor-state effective permissions and isolate downstream anomalies via branch-scoped containment"`
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DON'T: Use application-layer tripwires or PID signals as the containment boundary for a rogue agent"`, `"DON'T: Treat tool hiding, specialist prompts or roster delegation as access control"`, `"DO: Enforce the four structural host obligations for constructive self-modifying agents"`, `"DO: Separate assurance evidence validity from contextual applicability, gate actions by authority epoch, and enforce hard step-wise safety projections"`, and `"DO: Measure each defense's benign cost on a matched benign arm, on the assembled stack"`
  - [`agent-human-interaction.md`](../rules/agent-human-interaction.md) — `"DON'T: Let a stored user approval outlive the context it was granted in"` and `"DON'T: Treat agent output as implicit authorization"`
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Measure safety compliance separately from accuracy"`
- **Spec Templates**:
  - [`agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Out-of-band kill switches, fail-closed lineage/provenance terminal-stop enforcement, and revoke-before-halt ordering
  - [`adk-multi-agent-a2a.spec.md`](../specs/adk-multi-agent-a2a.spec.md) — Population-level coalition/delegation-package auditing, actor-identity separation of duty, and out-of-band recovery identity roots
- **Related Skills**:
  - [`auth-revocation-quiescence`](../skills/auth-revocation-quiescence/SKILL.md) — Root-scoped quiescence fencing for in-flight callbacks and delegated tokens after authority retirement (`arXiv:2609.21284`)
  - [`multi-hop-delegation-auth-propagation`](../skills/multi-hop-delegation-auth-propagation/SKILL.md) — Origin-signed capability attenuation across multi-hop A2A chains (`arXiv:2611.07050`)
  - [`residual-auth-state-preservation`](../skills/residual-auth-state-preservation/SKILL.md) — Preventing stored approvals and emergency grants from outliving their authorizing context (`arXiv:2609.33910`)
  - [`asymmetric-knowledge-contingent-execution`](../skills/asymmetric-knowledge-contingent-execution/SKILL.md) — Separating untrusted operational records from verified knowledge and failing to `Certified Holds` (`arXiv:2611.30179`)
  - [`multi-layer-compromise-filtering-and-traceback`](../skills/multi-layer-compromise-filtering-and-traceback/SKILL.md) — Cross-layer sanitization of persistent multi-agent state surfaces (`arXiv:2611.18693`)
- **Research Briefs**:
  - [`agent-zta-bidirectional-chain-state-containment.md`](agent-zta-bidirectional-chain-state-containment.md) — Fail-closed `unavailable -> Deny` ancestor-posture checks in multi-agent delegation (`arXiv:2611.18999`)
  - [`acca-assurance-conditioned-continuous-authorization.md`](acca-assurance-conditioned-continuous-authorization.md) — Authority-epoch invalidation when contextual applicability degrades (`arXiv:2611.08982`)
  - [`kernel-level-agent-preemption.md`](kernel-level-agent-preemption.md) — Single-host `cgroup v2` freeze and eBPF LSM containment (`arXiv:2609.29808`)
  - [`mcp-toolchain-composition-security-defensive-lessons.md`](mcp-toolchain-composition-security-defensive-lessons.md) — Cross-tool `(dataflow, enablement)` composition vulnerabilities missed by single-tool scanners (`arXiv:2611.36552`)
  - [`provenance-gated-agent-memory-cost-and-lifecycle.md`](provenance-gated-agent-memory-cost-and-lifecycle.md) — Runtime provenance gating on persistent cross-session agent memory (`arXiv:2611.36401`)

## Sources

- Sahoo, S., & Shenk, J. (2026). *Compute-Sovereignty Capture: A Multi-Agent Threat Model for Civilian-Control Failure*. NeurIPS 2026 Workshop on Trustworthy AI for Good, `arXiv:2611.41026` (`src:2611-41026v1`).
