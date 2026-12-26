---
name: falsifiable-probe-ontology-self-improvement
description: >
  Evolve a self-verifying executable ontology over read-only operational APIs
  that fail silently by separating deterministic verified-item query execution
  from stratified falsifiable live probing, sliced absence certification, and
  justification-indexed selective revalidation. Derived from RIO
  (arXiv:2612.39831).
source: https://arxiv.org/abs/2612.39831
---

# Falsifiable-Probe Executable Ontology Self-Improvement

Eliminate silent wrong answers (`0`-row broken joins, misnamed telemetry indexes, unstable pagination drops, and silent API row caps) in enterprise data, observability, and cloud-operations agents by evolving an **executable ontology** verified against live data sources through stratified falsifiable probes and justification-DAG selective revalidation (`RIO`, `arXiv:2612.39831`).

## When to Use

- Operations, SRE, observability, analytics, or enterprise data agents querying multiple independently built read-only services (`CMDB`, alarm/incident APIs, Elasticsearch/Prometheus metrics, ticketing stores) where entity identifiers diverge and manuals drift (`81` documented metric index names with `0` live matches; `52/527` missing documented foreign keys in `RIO`'s production audit).
- Domains where APIs **fail quietly**—returning syntactically valid `0`-row payloads on wrong wildcards/join keys, dropping `~1/3` of records under unsorted pagination, or silently capping hits (`20,000` max)—causing trajectory-memory or skill-distillation agents to cache broken queries as confirmed empty facts (`35` zero-row runs cached as empty when `18` had live records).
- Online self-improving data agents operating without runtime ground-truth task labels.

## Core Insight

Standard ReAct agents bridge missing cross-source schema mappings with plausible guesses (`41.6%` correct, **`38.3%` well-formed yet wrong**, `28.0 s` median latency across `298` production Huawei Cloud investigations), while unverified memory/ontology learners (`Text memory` `54.0%`, `Skill library` `66.4%`, `EvoOntology` `69.8%` with `17.4%` wrong) plateau because error-free API execution cannot distinguish an invalid query from empty data.

`RIO` (`arXiv:2612.39831`) separates a **hybrid-execution solver** (which executes deterministically over `verified` ontology items and abstains with a typed knowledge-gap log whenever coverage is missing) from a **background improver** that uses **already-verified lower-stratum items as calibrated instruments to run falsifiable probes on higher-stratum candidates**. Across `6` production rounds on `298` held-out investigations, `RIO` lifts accuracy from **`58.1%` (`R0`) to `83.9%` (`R6`)** (approaching a `96`-hour hand-built expert ontology at `86.2%`), cuts silent wrong answers **`7x` (`38.3% -> 5.4%`)**, and reduces median latency to **`7.4 s` (`2.6` model calls vs. `10.8` in ReAct)**.

---

## Procedure

### Step 1: Represent Domain Semantics as a Five-Kind Executable Ontology with Scope and Justification Lineage

Store domain knowledge as typed executable tuples $o = \langle \mathit{kind}, \mathit{claim}, \mathit{op}, \mathit{scope}, \mathit{evidence}, \mathit{just}, \mathit{status} \rangle$ with $\mathit{status} \in \{\text{proposed}, \text{verified}, \text{unresolved}, \text{refuted}\}$ across five kinds:
1. **`completeness`** (Stratum 1, $\mathit{just} = \emptyset$): Certifies exhaustive single-source retrieval of an entity population (deterministic unique sort key, final-page termination, and server hit-count parity) or exact catalog index existence.
2. **`relationships`** (Stratum 2): Intra-store foreign-key / link-table traversals verified against Stratum-1 complete target populations.
3. **`identities`** (Stratum 2): Cross-source entity-key mappings (for example, prefix or packed-identifier rules) verified for collision-free uniqueness across Stratum-1 complete entity lists.
4. **`bindings`** (Stratum 3): Maps telemetry/metric series to index names, field paths, and windowed aggregations verified over Stratum-2 matched entities.
5. **`absences`** (Stratum 3): Local closed-world certifications that a specific entity/population emitted zero records over window $W$.

Maintain an inverted justification index $\mathcal{J}$ mapping every verified item $v$ to all downstream items whose probe-time $\mathit{just}$ cites $v$.

### Step 2: Enforce Hybrid Verified-Only Solver Execution and Typed Abstention

Keep the live query-answering solver strictly read-only over ontology $\mathcal{O}$ (never allowing solver guesses to mutate $\mathcal{O}$):
1. Bound LLM usage to at most three structured stages—`Parse` (mapping the user question onto a typed query frame over $\mathcal{O}$'s vocabulary), `Select` (picking among `<= 3` deterministically synthesized graph plans after compiler verification that every `fetch`/`hop`/`aggregate` step is `verified` and covers the target $\mathit{scope}$ without dropping qualifiers), and `Repair` (swapping an alternative `verified` item on typed runtime anomalies).
2. **Abstain rather than guess**: If no `verified` item covers the target population (for example, `ARM` hosts outside a `verified` `x86` scope), return `unresolved` naming the exact missing `(kind, endpoint_types, scope)` gap; report `"none"` on an empty result **only** when a `verified` `absence` item covers that population and time window.

### Step 3: Bootstrap Falsifiable Live Probes Across Three Strata Using Fixed Probe Templates

In the background improver, rank `proposed` items mined from solver execution gaps (by unresolved request frequency), log conflicts (generating rival hypotheses), and deferred manual claims:
1. **Lock Probe Templates Outside the LLM**: Let the LLM propose only $(\mathit{kind}, \mathit{claim}, \mathit{scope})$ while binding $\mathit{op}$ and its refutation predicate from a fixed per-kind probe template so the model cannot author weak, self-confirming checks.
2. **Enforce Three Probe Admission Rules**:
   - *Rule 1 (Falsifiability)*: Execute a candidate's probe **only** after all upstream instrument items $I$ required by its template are `verified` in $\mathcal{O}$ (Stratum 1 `completeness` $\to$ Stratum 2 `identities`/`relationships` $\to$ Stratum 3 `bindings`/`absences`), and admit as `verified` only if live records had the opportunity to trigger the refutation condition (duplicate claimed labels, unresolved foreign keys, VM-vs-host metadata mismatch) and did not.
   - *Rule 2 (Recursive Window-Sliced Absence Certification)*: Certify a negative `absence` over window $W$ and row-cap $K$ **only** when (a) source $S$ resolves under an exact verified identifier (no wildcards), (b) filter $\phi$ uses a verified `identity`, and (c) half-open time slices $W_1, \dots, W_m$ recursively bisect any cap-hitting slice until $|Q_K(S, \phi, W_i)| < K$ for every $i$ (marking `unresolved` if bisection hits $\Delta t_{\min}$ at count $K$).
   - *Rule 3 (Probed-Scope Confinement & Residual Splitting)*: Restrict $\mathit{scope}(o)$ strictly to the verified subset $s \subseteq \mathit{scope}(c)$ (widening only via an explicit source-schema invariant recorded in $\mathit{just}$) and spawn an `unresolved` residual item for $\mathit{scope}(c) \setminus s$.

### Step 4: Run Justification-Indexed Selective Revalidation on Drift or Scope Collisions

Whenever live execution or a broader-scope probe refutes or narrows a previously verified item $r \to r'$ (for example, narrowing a cluster-local host-prefix rule to `host_` after regional `host-108` / `host-1080` collisions):
1. Traverse the inverted probe-time justification index $\mathcal{J}$ (**not** query-plan call graphs, which miss materialized derived sets that no longer invoke $r$ at query time) and immediately suspend all reachable dependents to `proposed` so concurrent queries abstain safely instead of serving corrupted sets.
2. Re-probe only the suspended dependents in topological $\mathcal{J}$ order with $r'$ substituted for $r$ within round budget $B$, and publish $r'$ plus all updated dependent statuses atomically (when deploying persistent ontology updates into broader self-modifying agent pipelines, gate releases per "DO: Pass every self-modification through one acceptance gate" in [`recursive-improvement.md`](../../rules/recursive-improvement.md)).

---

## Failure Modes & Mitigations

| Failure Mode | Symptom | Mitigation |
|:---|:---|:---|
| Treating error-free `0`-row API responses as ground-truth emptiness | Agent caches misnamed wildcard indexes or broken joins as confirmed empty facts (`18/35` false empty caches) | Require Rule-2 certified `absences` backed by exact store IDs, verified identities, and `< K` recursive time-window bisection |
| Probing cross-source joins before certifying single-source pagination completeness | Unsorted pagination drops `~1/3` of rows, hiding key collisions so false identity rules pass | Enforce Stratum-1 `completeness` (stable unique sort key + last-page + count parity) as a mandatory prerequisite instrument $I$ |
| Allowing the LLM to author its own verification queries | Model writes non-refuting sanity checks (e.g., `LIMIT 1` non-empty check) that confirm wrong mappings | Fix refutation templates per ontology `kind`; restrict LLM output to $(\mathit{kind}, \mathit{claim}, \mathit{scope})$ proposals |
| Call-graph-only invalidation after upstream rule revision | Materialized population items verified under old rule $r$ never call $r$ at query time and keep serving polluted entities (`host-1190` leaked into `host-119`) | Track probe-time justification $\mathit{just}$ in inverted index $\mathcal{J}$ and suspend/re-probe all $\mathcal{J}$-descendants atomically |
| Extrapolating cluster-verified rules across heterogeneous fleets | Rule verified on `x86` cluster silently misanswers `ARM` or regional queries | Enforce Rule-3 probed-scope confinement, split $\mathit{scope} \setminus s$ into `unresolved` residuals, and abstain out of scope |

## Cross-References

- [`falsification-gated-memory-evolution`](../falsification-gated-memory-evolution/SKILL.md) — Post-episode hypothesis compilation and four-part falsification gating for behavioral agent rules.
- [`agentic-data-cracking`](../agentic-data-cracking/SKILL.md) — Adaptive structuring of unstructured documents into reusable database tables.
- [`session-hypergraph-memory-and-closure-guard`](../session-hypergraph-memory-and-closure-guard/SKILL.md) — Upward prerequisite invalidation closure ($W_T^\uparrow$) across multi-session memory dependencies (`SMASH`).
- [`failure-driven-mcp-tool-evolution`](../failure-driven-mcp-tool-evolution/SKILL.md) — Post-deployment observability MCP server hardening and schema-discovery tools.
- Rules: [`recursive-improvement.md`](../../rules/recursive-improvement.md), [`agent-runtime-and-context-systems.md`](../../rules/agent-runtime-and-context-systems.md)
