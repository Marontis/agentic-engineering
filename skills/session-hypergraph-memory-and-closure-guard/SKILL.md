---
name: session-hypergraph-memory-and-closure-guard
description: >
  Layer zero-LLM intra-session execution hyperedges and compaction ancestry
  plus closed-schema cross-session dependency closure above append-only agent
  session logs, enabling parallel-sibling isolation across compaction
  boundaries, upward invalidation read closure, and task-scoped write guards.
  Derived from SMASH (arXiv:2612.38062).
source: https://arxiv.org/abs/2612.38062
---

# Session Hypergraph Memory and Task-Scoped Closure Guard

Build compaction-resilient, zero-write-LLM agent memory and stale-premise write protection by separating append-only raw session logs from two derived graph layers: an intra-session execution hypergraph capturing exact prompt-visibility footprints across parallel tool calls and compaction checkpoints, and a cross-session dependency graph enforcing read-time upward invalidation closure alongside a task-scoped pre-execution write guard.

## When to Use

- Long-horizon coding, repository-maintenance, or enterprise tool-using agents whose trajectories span context-compaction checkpoints (`21.0%` of wild coding sessions in `SMASH`'s `1,469`-session / `296,953`-step audit) or emit parallel sibling tool batches (`11.5%` of tool calls).
- Persistent multi-session agents where user corrections, revoked policies, or superseded facts invalidate downstream plans and must block unsafe external writes (`create`, `send`, `patch`, `deploy`) during replanning.
- Agent memory architectures suffering recall loss from write-time LLM chat filtering or precision collapse from unconstrained pairwise LLM revision linking.

## Core Insight

Mutating or filtering raw session logs with write-time LLMs destroys recoverable evidence, while linear chat logs and pairwise dataflow edges conflate parallel sibling calls and sever lineage at compaction boundaries. Across `LoCoMo` (`n = 297`), write-time LLM chat filtering drops recall from `79.1%` to `50.5%` and QA accuracy from `81.5%` to `59.9%` (`-21.6 pp`, $p < 10^{-4}$), while unconstrained pairwise LLM revision linking costs `\$15.64` and recovers `0/168` exact `corrects` edges (`0.07` widened precision).

`SMASH` (`arXiv:2612.38062`) layers two strictly one-way, recomputable structures above an immutable append-only log $\mathcal{M}_0$:
1. **Model-free intra-session execution hypergraph** $\mathcal{E} = (V_{\mathcal{E}}, H_{\mathcal{E}}, F_{\mathcal{E}}, C_{\mathcal{E}})$ (`\$0` write-time LLM/embedding cost; `< 3 ms` SQLite FTS5 or `4.87 ms` PostgreSQL Levi incidence tables), lifting `Repo-Compacted-SWE` fault-localization F1 by **`+12.56 pp`** over checkpointed pairwise dataflow graphs (`47.39%` vs. `34.83%`, $p = 0.0025$) and `AppWorld` Test-Challenge task-goal completion to **`89.5% / 80.6%`** (`+5.8 / +11.5 pp`, $p = 0.00094$).
2. **Lean-4-mechanized two-set dependency closure** separating read-time upward invalidation $W_T^\uparrow$ (all-or-nothing $\mathsf{Cl}_T(S)$ withholding, lifting `MEME v1.1` across all `100` episodes from `50.73%` row-level filtering to **`88.45%`**, $p < 10^{-60}$) from a wider task-scoped write guard $W_T^* \supseteq W_T^\uparrow$ that cuts unsafe stale-premise writes during replanning from **`25/48`** (call-scoped gating) to **`0/48`** under gold dependencies (`88/96 = 91.67%` conformance and `0/24` unsafe writes on `Diary-Compacted-Guard`).

---

## Procedure

### Step 1: Persist Immutable Raw Session Logs with Byte-Span Anchors

Keep the primary log $\mathcal{M}_0$ strictly append-only (`JSONL` or write-once WAL rows) with zero write-time LLM summarization, chat filtering, or vector eviction. Assign every message, tool request, tool observation, and compaction summary record a stable node ID and a `source_anchor` containing the `SHA-256` digest and exact `(byte_offset, byte_length)` span in $\mathcal{M}_0$ so every derived hyperedge or slot record can be dereferenced and rebuilt deterministically.

### Step 2: Record Exact Intra-Session Execution Hyperedges and Compaction Ancestry

At runtime, instrument the harness loop (`\$0` model cost) to emit $\mathcal{E} = (V_{\mathcal{E}}, H_{\mathcal{E}}, F_{\mathcal{E}}, C_{\mathcal{E}})$:
- **Visibility-to-Output Hyperedge ($H_{\mathcal{E}}$)**: For each LLM invocation $m$, record hyperedge $h_m = (\mathsf{Vis}(m) \to \mathsf{Out}(m))$ connecting the exact ordered set of message/observation nodes $\mathsf{Vis}(m)$ actually present in $m$'s prompt window to the assistant thoughts and parallel tool calls $\mathsf{Out}(m) = \{c_1, \dots, c_k\}$ emitted by $m$.
- **Tool Return Edges ($F_{\mathcal{E}}$)**: Link each tool invocation $c_i \in \mathsf{Out}(m)$ to its concrete observation $o_i$ without cross-linking sibling calls $c_j \neq c_i$ emitted in the same batch.
- **Compaction Ancestry ($C_{\mathcal{E}}$)**: Whenever context compaction replaces visible nodes $F_{\mathrm{evict}}$ with checkpoint summary node $\mathsf{cp}$, emit directed ancestry edges $(f \to \mathsf{cp}) \in C_{\mathcal{E}}$ for every $f \in F_{\mathrm{evict}}$ while leaving $\mathcal{M}_0$ untouched.

Store hyperedges via Levi bipartite incidence tables (`hyperedge_inputs`, `hyperedge_outputs`) alongside SQLite FTS5 (local single-agent) or PostgreSQL GIN/tsvector (multi-worker service).

### Step 3: Isolate Parallel Siblings via Compaction-Bridging Backward Traversal and Risk-Triggered Recall Notes

When localizing faults, auditing provenance, or recovering dropped constraints after compaction:
1. Traverse backward from target output or failure node $u$ via $o_i \to c_i \in F_{\mathcal{E}}$ and $\mathsf{Out}(m) \to \mathsf{Vis}(m) \in H_{\mathcal{E}}$, expanding any encountered compaction checkpoint $\mathsf{cp}$ through $(f \to \mathsf{cp}) \in C_{\mathcal{E}}$ back to pre-compaction raw observations. Because sibling calls in a parallel batch share $\mathsf{Vis}(m)$ but own distinct $(c_i, o_i)$ branches, backward cones never bleed unrelated sibling outputs into causal attribution.
2. Gate optional recall-branch distillation behind a **`\$0` structural risk-trigger predicate** (firing only when the current tool target or file path intersects pre-compaction ancestry or a previously failed command slot, skipping auxiliary LLM calls on `67.5%–98.75%` of steps). When triggered, emit `< 400 B` typed notes (`INVARIANT`, `DO_NOT_COPY`, `POINTER` with `source_anchor`) into the working scratchpad.

### Step 4: Construct Cross-Session Mandatory Dependencies via Closed-Schema Slot Extraction and Deterministic Temporal Joins

Do **not** ask an LLM to compare pairs of historical memories for contradictions or updates. Instead:
1. Extract one closed-schema `slot-edge` record per state-bearing event `(entity, tool_or_domain, identity_args, slot, value, polarity, timestamp, source_anchor)` (costing `\$0.94–\$1.36` across the `SMASH` suite vs. `\$15.64` pairwise LLM linking).
2. Materialize typed cross-session dependency edges $\mathcal{D}$ via deterministic SQL temporal joins over matching `(tool_or_domain, identity_args, slot)` keys:
   - $L_{\mathsf{corr}}$ (`corrects` / supersedes prior slot value),
   - $L_{\mathsf{supp}}$ (`retracts` / revokes permission or constraint),
   - $L_{\mathsf{req}}$ (`requires` upstream premise or derived artifact),
   forming mandatory dependency set $L_{\mathsf{mand}} = L_{\mathsf{req}} \cup L_{\mathsf{corr}} \cup L_{\mathsf{supp}}$, kept disjoint from associative retrieval links $L_{\mathsf{weak}}$.

### Step 5: Enforce Two-Set Read Invalidation Closure ($W_T^\uparrow$) and Task-Scoped Write Guard ($W_T^*$)

At task time $T$, compute two distinct sets over $L_{\mathsf{mand}}$ (bounded BFS depth `< 16`):
1. **Read-Time Upward Invalidation Closure ($W_T^\uparrow$ and $\mathsf{Cl}_T(S)$)**: Seed $W_T^0$ with all records superseded or retracted by active $L_{\mathsf{corr}} \cup L_{\mathsf{supp}}$ edges at time $T$, propagate upward along $L_{\mathsf{req}}$ to form $W_T^\uparrow$, and enforce **all-or-nothing prerequisite closure** $\mathsf{Cl}_T(S)$ on every retrieved candidate set $S$: if any mandatory prerequisite in $\mathsf{Cl}_T(S)$ intersects $W_T^\uparrow$, withhold the dependent derived conclusion from the reader context rather than serving orphaned conclusions with missing premises.
2. **Pre-Execution Task-Scoped Write Guard ($W_T^* \supseteq W_T^\uparrow$)**: Maintain task-scoped active invalidation set $W_T^*$ across the entire replanning episode (accumulating every invalidated premise and entity slot touched during the task, not merely the single current tool call's immediate arguments). Before dispatching any side-effecting tool call $c$, extract its prescribed entity/slot footprint $\mathsf{Presc}(c)$:
   - **Block** $c$ if $\mathsf{Presc}(c) \cap W_T^* \neq \emptyset$ until the agent explicitly re-reads the current authoritative replacement record (`source_anchor` post-dating the invalidation) and acknowledges an **entity-scoped, wildcard-free notice fence** naming the exact `(entity, slot, new_value)` tuple.

---

## Failure Modes & Mitigations

| Failure Mode | Symptom | Mitigation |
|:---|:---|:---|
| Write-time LLM log filtering | `-21.6 pp` QA accuracy drop (`81.5% -> 59.9%`) as seemingly minor tool details become critical after later turns | Keep $\mathcal{M}_0$ append-only with `SHA-256` byte-span `source_anchor`s; apply filtering only on derived read views |
| Pairwise dataflow / checkpoint lineage loss | Parallel sibling tool calls cross-contaminate fault cones; compaction severs pre-checkpoint file/constraint provenance | Record exact prompt-visibility hyperedges $h_m = (\mathsf{Vis}(m) \to \mathsf{Out}(m))$ and $(f \to \mathsf{cp}) \in C_{\mathcal{E}}$ |
| Row-level memory filtering without upward closure | Superseded premise is hidden, but plans/summaries derived from it still surface (`50.73%` vs. `88.45%` on `MEME v1.1`) | Enforce upward prerequisite closure $W_T^\uparrow$ and all-or-nothing $\mathsf{Cl}_T(S)$ withholding over $L_{\mathsf{mand}}$ |
| Call-scoped write gating or wildcard acknowledgments | Agent replans around a blocked call using cached stale values (`25/48` unsafe writes) or satisfies guard via generic `"acknowledge all"` | Maintain task-scoped $W_T^* \supseteq W_T^\uparrow$ across replanning and require wildcard-free `(entity, slot)` replacement read receipts |
| Frozen slot-extractor schema misses | Unmapped domain arguments leave `11/48–14/48` residual stale writes vs. `0/48` under gold slot schemas | Register deterministic tool-schema `identity_args` projections per side-effecting MCP/function tool and fail closed on unbound write targets |

## Cross-References

- [`dependency-guided-filesystem-context-rollback`](../dependency-guided-filesystem-context-rollback/SKILL.md) — Synchronize selective filesystem and context rollback when faulty mutations have already executed on disk (`Lancet`).
- [`dependency-scoped-plan-validation`](../dependency-scoped-plan-validation/SKILL.md) — Pre-execution memory-dependency freshness checks in distributed multi-agent plans (`PlanFence`).
- [`witnessed-request-compaction-gate`](../witnessed-request-compaction-gate/SKILL.md) — Cryptographically witness user authorization across context compaction boundaries.
- Rules: [`agent-runtime-and-context-systems.md`](../../rules/agent-runtime-and-context-systems.md), [`skill-system-design.md`](../../rules/skill-system-design.md)
