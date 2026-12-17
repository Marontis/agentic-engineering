---
name: dependency-guided-filesystem-context-rollback
description: >-
  Selectively roll back faulty file mutations and their transitive downstream
  dependents in multi-turn coding and CLI agents without discarding interleaved
  unrelated work or leaving contradictory history in LLM context, using
  inode/alias OverlayFS + strace dependency tracing, SQLite-offloaded graphs,
  reflink/mount-retained snapshots, and synchronized context + compaction
  filtering. Derived from Lancet (Bi et al., arXiv:2612.19986).
source: "arXiv:2612.19986"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---

<!-- License: CC BY 4.0 | Source: https://github.com/Marontis/agentic-engineering -->

# Dependency-Guided Filesystem and Context Rollback (`Lancet`)

> **Source**: [Fast Agent-native Filesystem Recovery via Dependency-Guided Rollback with Lancet](https://arxiv.org/abs/2612.19986) (Bi et al., 2026) | **Praxis Source ID**: `src:2612-19986v1`  
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

## When to Use

- Multi-turn **coding, repository-maintenance, and terminal/CLI agents** (`SWE-agent`, `Codex`, container dev workspaces) where faulty edits are discovered several tool calls or turns after they occur — across `946` complete real traces on `SWE-Bench Lite` and `Terminal-Bench`, **`821 / 946` (`86.8%`)** interleave valid unrelated tool calls ($i < j < k$) between a mutated resource and a later dependent call (`89.6%` / `100.0%` on `SWE-Bench Lite`; `65.0%` / `90.5%` on `Terminal-Bench`).
- Replacing coarse **linear suffix rollback** (`DeltaBox` pre-call checkpoint restore, `Crab` turn-boundary restore, `BranchFS` branch abort — which discard **`54.02%`–`100%`** of valid unrelated work) and **single-call undo** (`try` — which leaves **`84.22%`** of causally tainted downstream calls unremoved).
- Keeping **agent conversation history and compacted summaries synchronized with rolled-back workspace state**: filesystem-only rollback without pruning withdrawn calls from LLM context leaves contradictory observations that waste **`37.71%`–`64.8%` more tokens** and **`26.65%`–`52.32%` more wall-clock time** (`arXiv:2612.19986`, `§5.4.2`, `Fig. 11`).

## Core Principle: Forward Causal Closure Over Both Filesystem Aliases and Returned-String Context Reuse, Applied Atomically to Disk and Context

Rolling back a user-specified file or directory $F$ to reference checkpoint $c$ requires neither rewinding the entire timeline after $c$ nor reverting only the last write to $F$. Instead, `Lancet` maintains a directed dependency graph $G = (V, E)$ over tool-call nodes $i \in H$ across **both** filesystem mutations/reads (`WR`, `WW`, and failed-lookup `RW`) and **context value propagation** (`WR` edges when a non-trivial returned string from call $i$ reappears in the arguments of a later call $k$), computes the **minimal forward causal closure** $S$ of all post-$c$ writers to $F$, restores each affected path partition $P$ to the saved pre-call state $X_{t_P^-}$ immediately preceding its earliest withdrawn writer $t_P = \min(M(P) \cap S)$, clears live workspace subprocesses holding stale files, and removes $S$ from active LLM context + rebuilt compaction summaries (`Theorem 1`, `Corollary 1`).

---

## Step-by-Step Implementation Procedure

### Step 1: Provision Copy-on-Write Checkpoints on a Reflink-Capable Backing Filesystem

Mount the agent workspace over a writable `OverlayFS` upper layer backed by an **XFS (`reflink=1`)** or **Btrfs** filesystem rather than Ext4 whenever possible, and avoid per-call `OverlayFS` unmount/remount cycles (`§4.1`, `§5.5`, `Figs. 13–14`):

1. **Prefer reflink-backed snapshots**: On a `4 KiB` synced edit to a `1 MiB` file, Ext4 triggers full `OverlayFS` copy-up (**`1,102.44 KiB` written in `4.496 ms`**), whereas native **XFS reflinks** share unchanged extents and write only **`12.71 KiB` in `1.331 ms`** (**`86.7x` less write I/O, `3.38x` faster**).
2. **Retain frozen mount references across depth-`100+` sessions**: Instead of stacking nested `OverlayFS` mounts (`try` fails at checkpoint depth `52` from kernel stacking limits) or synchronously unmounting `OverlayFS` layers on every call (`2.598–3.013 ms`/checkpoint due to kernel superblock teardown), record per-call file versions directly from upper-layer diffs and retain lightweight mount references (`0.961 ms`/checkpoint on XFS, `1.024 ms` on Ext4; `+6.76–6.86 MiB` memory at depth `100`).

### Step 2: Trace Inode/Alias Filesystem Edges and Argument-Reuse Context Edges Per Tool Call

Wrap each tool execution $k$ in a **State Tracer** combining read-side `strace` observation with pre/post `OverlayFS` upper-layer metadata+content diffing (`§4.2`, `Table 2`, `Appendix A`):

1. **Track inode identity, symlink chains, directory trees, and meaningful metadata**:
   - Resolve hard links by underlying `(device, inode)` identity, record every intermediate symlink traversed during path resolution, and bind directory creates, deletes, and renames (`rename`/`renameat2`) to all affected descendants.
   - Compare permission bits and `uid`/`gid` on files and directories plus `mtime`/content digest on regular files (ignore `atime`, `ctime`, standalone `xattr`-only noise, and raw inode renumbering across restores).
2. **Insert minimal causal filesystem edges (`WR`, `WW`, conditional `RW`; never `RR`)**:
   - **`WR` (Write $\to$ Read)**: Call $i < k$ wrote/created/renamed/chmodded an object or traversed symlink that call $k$ later read or stat-checked.
   - **`WW` (Write $\to$ Write)**: Call $i < k$ mutated an object or parent path that call $k$ later overwrote, renamed, or deleted.
   - **Conditional `RW` (Failed Lookup $\to$ Write)**: Call $i < k$ observed `ENOENT` on a path that call $k$ subsequently created (capturing existence-checked branching without adding spurious `RR` read-read edges).
3. **Insert `WR` context edges for returned-value reuse**: Extract non-trivial, non-short returned strings (identifiers, paths, symbols, hashes, error tokens above trivial stopword/length thresholds) from call $i$'s tool output; if any extracted string appears in call $k$'s tool input arguments ($k > i$), add edge $i \to k$.
4. **Offload cold dependency-graph prefixes to SQLite + append journal**: Flush older call nodes, path-alias maps, and edge lists to a temporary on-disk SQLite index + append journal while keeping only the active tail hot in RAM — reducing `10,000`-call tracer RSS growth by **`82.5%`** (`2.65 MiB` vs. `15.16 MiB` growth; `29.74 MiB` vs. `39.72 MiB` total RSS, `§5.4.3`, `Fig. 12`).

### Step 3: Select the Minimal Forward Closure $S$ Across All Post-Checkpoint Writers

When the user, test gate, or supervisory monitor requests rolling back target file or directory $F$ to reference checkpoint $c$ (`§4.3`, `Theorem 1`):

1. **Seed $B$ with *every* post-$c$ modifier of $F$ (not just the latest write)**:
   $$B = \{ i \in H \mid i > c \land \mathrm{Modifies}(i, F \cup \mathrm{Descendants}(F)) \}$$
   Include intermediate writes that were later overwritten so earlier faulty outputs read before the overwrite cannot survive in downstream calls.
2. **Compute the forward transitive closure $S = \mathrm{Reach}_G(B)$**: Run BFS/DFS from $B$ along all traced filesystem and context edges (`B \subseteq S` and `\operatorname{succ}(S) \subseteq S`). Every call $j \notin S$ has zero causal dependence on any post-$c$ mutation of $F$ and is **100% preserved**.

### Step 4: Synchronize Partitioned Filesystem Restoration, Process Cleanup, and Context Filtering

Execute the **State Synchronizer** $T_S(X, H, C)$ atomically (`§4.4`, `§6`, `Corollary 1`):

1. **Partition-wise pre-first-withdrawn restoration**: Partition all paths, aliases, and directory descendants touched by calls in $S$ into disjoint equivalence groups $P$. For each partition $P$, find its earliest withdrawn modifier $t_P = \min(M(P) \cap S)$ and restore $P$ from the saved snapshot $X_{t_P^-}$ immediately before $t_P$ (via reflink/hardlink copy). Notice that any retained call $j < t_P$ that modified $P$ *before* $t_P$ keeps its valid edits intact, and by forward closure ($\operatorname{succ}(S) \subseteq S$) no surviving call $j > t_P$ outside $S$ ever wrote to or read from $P$ (`M(P) \setminus S = \{i \in M(P) : i < t_P\}`).
2. **Pre-commit branch validation**: Apply and verify the restoration plan inside an isolated scratch branch before swapping the live workspace view, asserting four invariants: (a) $X^+|_F = X_c|_F$, (b) untouched entries match $X$, (c) surviving per-partition writers strictly precede $t_P$, and (d) $\operatorname{succ}(S) \cap (H \setminus S) = \varnothing$.
3. **Terminate/reset lingering workspace background processes**: Clear live workspace child processes spawned during the rolled-back window so background daemons or test servers cannot hold open FDs or memory-mapped copies of withdrawn file versions (`§6`).
4. **Synchronize LLM context $C^+$ and rebuild compaction summaries**:
   - Filter every assistant tool-call / tool-result message pair with index $i \in S$ out of active conversation history: $C^+ = \operatorname{filter}_{H \setminus S}(C)$.
   - If any withdrawn call $i \in S$ fell inside an already-compacted history window, **regenerate the compaction summary strictly from the surviving raw spans $H \setminus S$** rather than leaving poisoned summary prose in place.
   - Append a concise, structured **Rollback Synchronization Notice** listing the target $F$, checkpoint $c$, count/IDs of withdrawn calls $|S|$, and surviving post-$c$ calls retained so the model immediately plans from $X^+$ without re-discovering reverted state (`T_S` is idempotent: $T_S(T_S(X, H, C)) = T_S(X, H, C)$).

---

## Quantitative Performance Summary (`arXiv:2612.19986`)

| Benchmark / Ablation | Comparison Baseline | `Lancet` Result | Key Takeaway |
| :--- | :--- | :--- | :--- |
| **Scripted rollback scope (`400` trajectories, `6,000` runs)** | `Crab` discards `54.02%` unrelated; `DeltaBox` discards `56.98%`; `BranchFS` discards `100%`; `try` clears only `15.78%` affected (`2.5%` runs) | **`100%` affected calls removed, `100%` unrelated calls retained** (`1,200/1,200` runs) | Neither linear checkpoint restore nor single-call undo handles interleaved traces (`86.8%` of real runs). |
| **End-to-end tasks solved (`GPT-6 Luna`, `/300` SWE, `/241` TB)** | `Crab`: `272 / 284 / 188 / 206`; `try`: `187 / 229 / 202 / 220`; `DeltaBox`: `288 / 290 / 206 / 224` | **`285 / 288` (`SWE-agent`/`Codex` on SWE) and `208 / 223` (TB)** | Matches `DeltaBox` accuracy (`±1–3` tasks) while winning **`16 / 16` matched token & time pairs**. |
| **Matched token & wall-time savings (`Fig. 9`)** | `DeltaBox`, `Crab`, `BranchFS`, `try` across `4` agent-benchmark pairs | **`17.55%–44.69%` fewer tokens & `10.05%–16.46%` faster vs. `DeltaBox`** (`12.54%–52.70%` fewer tokens overall) | Preserving valid interleaved edits avoids expensive multi-turn LLM re-exploration. |
| **Synchronized vs. `FS`-only / `Ctx`-only (`Fig. 11`)** | `Ctx`-only SR: `35.3% / 10.0% / 0.0% / 2.9%`; `FS`-only SR: `91.3% / 96.0% / 79.7% / 86.7%` | **Synchronized SR: `95.0% / 96.0% / 86.3% / 92.5%`**; **`37.71%–64.8%` fewer tokens & `26.65%–52.32%` less time vs. `FS`-only** | Stale tool outputs left in LLM context after disk rollback severely degrade token efficiency and completion rate. |

---

## When NOT to Use

- **External network APIs, SaaS webhooks, or remote database mutations**: `OverlayFS` + context pruning cannot unsend external HTTP requests or remote DB commits (`"DON'T: Assume external API calls can be rolled back"` in [`agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md)); withhold irreversible external calls or register idempotency keys + saga compensations before execution.
- **Covert or implicit prose-only reasoning dependencies without string reuse**: `Lancet`'s context `WR` heuristic matches non-trivial returned strings reappearing in later tool arguments; if an agent reads a file (`call i`), forms an abstract architectural conclusion in natural-language reasoning without quoting any identifier in `call k`'s arguments, and edits an unrelated file in `call k`, no `i \to k` edge is added (`§6`). When rolling back foundational spec/config files, allow the user or supervisor to include full post-$i$ reasoning turns or verify via test suite execution after `T_S`.
- **Single-shot isolated subprocess runs with zero multi-turn interleaving**: If an entire skill script runs as one atomic subprocess whose local edits are committed or discarded wholesale on exit code, lightweight workdir COW staging in [`copy-and-act-on-behalf-syscall-mediation`](../copy-and-act-on-behalf-syscall-mediation/SKILL.md) (`16.9 ms` median wall time) suffices without `strace` graph maintenance.

## Related Skills & Rules

- [`transactional-coding-sandbox`](../transactional-coding-sandbox/SKILL.md) — Single-command ACID snapshot/rollback (`arXiv:2512.12806`), generalized here to selective multi-turn dependency-closure rollback.
- [`copy-and-act-on-behalf-syscall-mediation`](../copy-and-act-on-behalf-syscall-mediation/SKILL.md) — `Sandlock` (`arXiv:2612.20339`) `1.62 ms` kernel/supervisor process confinement and Chandy–Lamport consistent-cut boundaries.
- [`irreversibility-gated-speculative-execution`](../irreversibility-gated-speculative-execution/SKILL.md) — `HybridSpec-CUA` (`arXiv:2612.00870`) forward-correcting speculation on live GUI–CLI environments where filesystem snapshots are unavailable.
- [`prefix-preserving-context-assembly`](../prefix-preserving-context-assembly/SKILL.md) — Context assembly and compaction hygiene (`ContextPipe`, `arXiv:2609.00749`) when rebuilding surviving history prefixes after rollback.
- Governing rules: [`agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md).
