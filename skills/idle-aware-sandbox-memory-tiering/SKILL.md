---
name: idle-aware-sandbox-memory-tiering
description: >
  Coordinate per-sandbox memory reclamation (CXL migration, hardware/software
  compression, and NVMe SSD offload) and proactive hot-page restoration across
  agentic tool-LLM-user wait windows using contiguous gather-scatter delta
  snapshots and streaming tool-call decode hints.
source: "arXiv:2611.35212"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Idle-Aware Sandbox Memory Tiering and Hot-Page Restoration

## When to Use

Use this procedure when operating multi-tenant CPU sandbox hosts (Docker/OCI containers or KVM/Cloud Hypervisor microVMs) for stateful coding, data-analytics, browsing, or RL/evaluation agents where:
- **Host DRAM exhausts long before CPU cores saturate**: Sandboxes execute CPU tools in short bursts (`1.0 ms–2.1 s` median; `99% <= 1 s` on `SWE-agent` and `DABStep`) and spend `72%–81%` of RL/eval time waiting on LLM inference (`1.5–6.1 s` median, `12.9–17.7 s` P90) or `66%–90%` of interactive session time waiting on human turns (`1.6–2.4 min` median), stranding `396–635 MB` per container (`32%–108%` of memory allocation) at `93%–96%` host memory reservation while `> 90%` (`90.9%–94.4%`) of host CPU cores sit idle.
- **Stateful continuity forbids stateless serverless teardown**: Subsequent steps depend on live interpreter heaps, background processes, workspace edits, and OS file page caches (`45%–53%` anonymous process memory + `47%–55%` page cache), while reactive swap/SSD page-fault promotion (`1.9x` median tool slowdown; `+41%` to `+95%` P50 task latency) or uncoordinated software `zstd` compression steals CPU cycles and stalls short tools.

**Do NOT use when:**
- Your memory bottleneck is **GPU LLM KV-cache replication across parallel rollout branches** rather than host CPU sandbox RAM: use [`high-fanout-sandbox-memory-compression`](../high-fanout-sandbox-memory-compression/SKILL.md) (`arXiv:2609.11294`) or [`prefix-preserving-context-assembly`](../prefix-preserving-context-assembly/SKILL.md) (`arXiv:2609.00749`) instead.
- Cold **initial package-import latency (`PyTorch`, `pandas`, `NLTK`) on unseen scripts** dominates rather than mid-session idle memory residency: plan offline post-import checkpoints via [`budgeted-facility-sandbox-snapshots`](../budgeted-facility-sandbox-snapshots/SKILL.md) (`Readie`, `arXiv:2611.22171`) and combine this procedure for between-step memory reclamation.
- Workers can share **stateless or import-keyed interchangeable daemon pools** (`Isabelle/PIDE`, `Lean 4`) with `2 ms` lease resets rather than per-agent private OS filesystems: use [`pooled-prover-verification-service`](../pooled-prover-verification-service/SKILL.md) (`arXiv:2611.24788`).
- Snapshots or swap backing stores cross untrusted tenant boundaries without integrity checks: isolate every sandbox's snapshot table and backing blocks strictly per cgroup/VM per `"DON'T: Trust checkpoint state without integrity verification"` in [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md).

## Core Insight

OS-level page-aging tiering (`TMO+TPP+zswap`) treats agent sandboxes like steady-state server workloads—retaining `waiting_user` sandboxes in fast tiers for minutes while faulting `waiting_llm` pages lazily on the tool critical path (`+18%` to `+24%` P50 and `+24%` `DABStep` P99 task latency). **`Ambar`** (`arXiv:2611.35212`) exploits two structural properties of agentic sandboxes: (1) the **harness lifecycle state (`running_tool`, `waiting_llm`, `waiting_user`)** bounds when memory will be needed next (`0 s` vs. `2.6–5.8 s` vs. `1.6–2.4 min`), matching fast round trips (`0.7–1.4 s` CXL or `0.5–1.0 s` `Intel IAA` hardware compression, `2.9–3.5x` ratio; `3.2–4.1x` `zstd-1` freeing `69%–76%` RAM) to LLM waits and NVMe SSD offload (`1.1–1.3 s` VM sequential vs. `3.5–4.9 s` unoptimized container swap) to user waits; and (2) **each tool step touches only `4%–6%` (`~25 MB`) of the sandbox footprint with `96.1%–99.8%` page reuse** (`90%` reused from the immediately preceding step and `> 99%` within `16` steps, modifying only `9%` [`SWE-agent`] to `25%` [`DABStep`] of accessed pages). Combining idle-window tier selection with contiguous gather-scatter delta snapshotting, proactive hot-page prefetching, and priority-scheduled accelerator offload increased admitted concurrent agents per `96`-core host by **`5.9x` (`163 -> 965` agents)** and useful tool CPU utilization from **`4.7% -> 22.8%` (`4.9x`) on `SWE-agent` and `0.5% -> 3.3%` (`6.6x`) on `DABStep`** (`5.0x` pooled headline in Abstract/`§1`/`§7`; `+28%` over reactive `Ambar-unaware` and `+75%` over `TMO+TPP`), while holding task latency overhead to **`+5.5%` (`SWE-agent`) and `+3.3%` (`DABStep`) at P50** (`"up to 5.6%"` in Abstract/`§1`/`§7`) and **`+6.3%` and `0.0%` at P99**.

## Step-by-Step Procedure

### Step 1: Instrument Harness Wait States and Calibrate Linear Reclaim/Restore Models

1. **Expose three explicit sandbox states from the agent harness**: Mark every sandbox continuously as `running_tool`, `waiting_llm` (API/inference request in flight), or `waiting_user` (turn finished, awaiting next human prompt).
2. **Fit per-mechanism linear latency models and refine per task**: Offline on your host hardware, fit linear regressions for $T_{\mathrm{reclaim}}$ and $T_{\mathrm{restore}}$ per `(tier_mechanism, sandbox_type)` as a function of total resident bytes and the `(anonymous_process_memory, file_page_cache)` split (for unoptimized Linux containers on disk, scattered anonymous swap restores at `100 MB/s` vs. `~1 GB/s` sequential file-cache snapshots—accounting for `91%–94%` [`92%–94%` in `§3.2`, `91%–94%` in `§4.2`] of promotion time despite `< 53%` of bytes, yielding `200–240 MB/s` blended throughput vs. `2.2–2.3 GB/s` sequential VM snapshots). Update each sandbox's slope and observed compression ratio online from its own prior steps.
3. **Predict conservative remaining idle windows $T_{\mathrm{idle}}$**:
   - **During `waiting_llm`**: Estimate $T_{\mathrm{idle}} = \mathrm{TTFT}(L_{\mathrm{in}}) + \hat{L}_{\mathrm{out}} \cdot \mathrm{TBT}(\text{server\_load})$ using an output-length predictor (such as an entropy-weighted prompt hidden-state head or task-step history) biased conservatively low so mispredictions promote early rather than late.
   - **During `waiting_user`**: Condition remaining wait on elapsed session idle time using prior inter-turn gaps of the same session (falling back to fleet inter-turn distributions on turn `1`).

### Step 2: Reclaim Memory Under Dual Watermarks in Longest-Remaining-Idle-First Order

1. **Reserve DRAM headroom for returning sandboxes**: Define a local DRAM `high_watermark` and `low_watermark` below physical capacity. Admit newly arriving agents directly below `high_watermark`, **never reclaim `running_tool` sandboxes**, and reserve the buffer between `high_watermark` and full DRAM strictly for **returning sandboxes** (rejecting/rerouting new arrivals to another host if reclamation cannot clear space, rather than stalling an active returning session).
2. **Match tier placement to $T_{\mathrm{idle}}$ (`longest idle first`)**: When local DRAM exceeds `high_watermark`, iterate idle sandboxes in **decreasing order of predicted remaining $T_{\mathrm{idle}}$** until usage drops below `low_watermark`, choosing the first tier with free capacity where $T_{\mathrm{reclaim}} + T_{\mathrm{restore}}(\text{hot\_set}) + T_{\mathrm{accel\_queue}} + T_{\mathrm{margin}} < T_{\mathrm{idle}}$:
   - **`waiting_user` sandboxes**: Offload directly to **NVMe SSD** (and demote `waiting_user` sandboxes from CXL to SSD whenever CXL crosses its own high watermark), preserving fast CXL/DRAM capacity for `waiting_llm` bursts.
   - **`waiting_llm` sandboxes**: Try in order: (a) **plain CXL memory** (`100%` local DRAM freed, `0` compression CPU cost, `0.7–1.4 s` full round trip), (b) **compressed CXL memory** (`~1/3` CXL footprint when CXL is tight), (c) **compressed local DRAM** (`69%–76%` DRAM freed at shortest round trip), or (d) **keep in local DRAM** if no operation fits within $T_{\mathrm{idle}}$.

### Step 3: Stream Container Memory Sequentially via Gather-Scatter Snapshot Tables and Dirty Deltas

1. **Eliminate scattered container swap**: Maintain a per-sandbox **snapshot table** mapping each resident page to `(owner_pid_vaddr_or_file_offset, snapshot_offset, dirty_bit)`. On first reclamation, **gather** scattered container anonymous and page-cache pages into **one contiguous sequential snapshot** in the target tier (`CXL` or `SSD`); on restoration, read sequentially and **scatter** pages directly back to their owners without swap-slot lookups.
2. **Write only dirty deltas on subsequent steps**: Retain the backing snapshot in the slower tier after restoration and track writes via Linux `soft-dirty` page-table bits (containers) or `KVM` dirty logs (microVMs). On the next reclamation, **drop clean DRAM pages in `O(1)` without I/O** and append only dirty/new pages (`9%` median modified pages per step in `SWE-agent`, `25%` in `DABStep`). If the slower tier runs low on space, evict retained snapshots of currently *running* sandboxes first.

### Step 4: Track Step-Boundary Hot Working Sets and Prefetch Proactively on Streaming Hints

1. **Partition `hot` vs. `cold` sets at every tool exit**: Immediately after each tool finishes, scan the sandbox's page tables once to record and clear `accessed` and `dirty` bits. Mark pages accessed within the recent step window (`1–16` steps) as the **hot set** (`4%–6%` of sandbox memory—dominated by `96%`-reused system/tool binaries and `63%–96%`-reused interpreter heaps, while cold task-data pages have only `11%–49%` reuse) and pack the hot set **contiguously** at the front of the snapshot.
2. **Start hot-set restoration ahead of $T_{\mathrm{idle}}$ and trigger early on streaming hints**: Schedule promotion/decompression of **only the contiguous hot set** (`0.17–0.19 s` median reclaim/restore on `SWE-agent`) at $t_{\mathrm{pred}} - T_{\mathrm{restore}}(\text{hot\_set})$, and immediately start promotion early if either (a) the **inference server decodes the opening token of a tool call (`LLM hint`)** while still streaming arguments, or (b) the **user submits a new turn** (hiding SSD/CXL promotion behind the initial LLM prefill/decode).
3. **Apply three non-stalling execution exceptions**: (a) If a sandbox is in byte-addressable CXL and its upcoming tool's profiled CXL slowdown is `< 5%` (`1%` median across `SWE-agent` tools), execute directly from CXL without promotion; (b) leave cold pages in CXL/SSD/compressed tier and fault them on first access (including if a tool resumes before hot-set promotion finishes); and (c) if a sandbox wakes mid-demotion, abort demotion immediately and promote already-moved pages.

### Step 5: Schedule Shared Compression/Copy Accelerators with Restoration Priority

Offload compression and page movement to on-socket hardware engines (`Intel IAA` [`2.4–2.7x` faster compress, `3.5–4.7x` faster decompress than software `zstd-1` at `0.5–1.0 s` round trip], `QAT`, or `DSA`) via a host-wide controller queue: **strictly prioritize restorations over reclamations**, order restorations by earliest predicted tool start, include live engine queue wait in Step 2's fit check, and fall back to parallel multi-core software compression (`lz4` for short LLM waits; never `zstd-9`, which compresses `6.2–6.9x` slower than `zstd-1` and exceeds median LLM latency) whenever accelerator queues would miss a tool deadline.

## Environment Caveats

- **Hardware-tier & accelerator availability (`§5` emulation note)**: End-to-end `Ambar` numbers were measured on a `96`-core `AMD Turin` host (`128 GB` DDR5 DRAM + `128 GB` DDR4 CXL + `2.7 TB` NVMe SSD) with recorded `Qwen3-235B-A22B-Instruct` trace replay (`965` `Azure Copilot`-timed agents at `800 MB` reservation over `2 h`), emulating `6` `Intel IAA` accelerators (`8` engines each) from real `Xeon Gold 6550C` `IAA` profiles because no single server had both CXL and on-die `IAA`. On hosts without CXL or `IAA`, restrict Step 2 to `(fast lz4/zstd-1 DRAM compression for waiting_llm, gather-scatter NVMe SSD offload for waiting_user)`—noting software `zstd-1` cuts useful tool CPU by `24%` relative to `IAA` under heavy load.
- **Robustness to faster models, faster users, and noisy wait predictors (`§5.3`)**: Speeding up LLM inference `2.5x` holds P99 tool latency flat while lifting useful CPU (`22.8% -> 32.6%` `SWE-agent`, `3.3% -> 4.5%` `DABStep`) because shorter $T_{\mathrm{idle}}$ automatically shifts placements away from slow tiers; `4x` shorter user waits retain `827/965` `SWE-agent` (`965/965` `DABStep`) sandboxes while raising CPU to `33.8%` / `7.5%`. Degrading LLM wait-predictor accuracy from `100%` down to `50%` shifts admitted agents, CPU, and task latency by **`< 1%`**, at the cost of **`+81.0%` (`118.2k -> 214.0k`)** extra memory operations on `SWE-agent` (`+5.0%`, `22.2k -> 23.3k` on `DABStep`).
- **Per-sandbox isolation**: Give each sandbox a private cgroup/VM memory envelope and isolated snapshot file (`0` cross-tenant page or swap sharing), encrypting SSD offload partitions with ephemeral per-boot keys.

## Failure Modes

- **Naive memory oversubscription (`Oversub. 2x`)**: Admitting `2x` DRAM reservations without active idle reclamation caps `SWE-agent` at `327` agents (vs. `965`) and triggers **host OOM crashes on `DABStep`**.
- **Unconditional or proactive-only SSD offload during LLM waits**: Even *proactive* SSD restoration inflates `SWE-agent` P50 task completion time by **`+70%`** (`+95%` reactive) because `3.5–4.9 s` container disk round trips overrun `2.6 s` median LLM calls; reserve SSD strictly for multi-minute `waiting_user` pauses (where bimodal `~2 s` SSD restores are completely hidden).
- **Reactive full-footprint restoration (`Ambar-unaware`) or lazy swap faulting (`TMO+TPP`)**: Waiting until the LLM response finishes to restore full sandboxes adds `+13%` to `+16%` P50 latency (`844` vs. `965` agents), while OS lazy swap faulting degrades median tool runtime `1.9x` (`+18%` to `+24%` P50 and `+24%` P99 task latency).
- **Using heavy software `zstd-9` on LLM waits**: `zstd-9` gains only `19%–25%` compression ratio over `zstd-1` while running `6.2–6.9x` slower—exceeding median LLM call durations across all `10` studied workloads and starving co-located agent tools of CPU cores.

## Cross-References

- **Rules**:
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DON'T: Create sandboxes synchronously on the critical path"`, `"DO: Prefork sandbox environments on predicted execution branches"`, `"DO: Plan compact portfolios of post-import sandbox snapshots via budgeted facility location and route unseen scripts by restore-plus-residual latency"`, `"DO: Pool warm headless theorem-prover sessions with empty editor perspectives, cgroup memory admission, millisecond document checkpoints, and scratch-build final arbitration"`, and `"DON'T: Trust checkpoint state without integrity verification"`
- **Spec Templates**:
  - [`../../specs/agent-sandbox.spec.md`](../../specs/agent-sandbox.spec.md) — Section 5 (`Performance & Scheduling`) memory reservations, watermark admission, and idle tiering
- **Related Skills**:
  - [`budgeted-facility-sandbox-snapshots`](../budgeted-facility-sandbox-snapshots/SKILL.md) — Offline facility-location planning of post-import cold-start snapshots (`Readie`, `arXiv:2611.22171`), complementary to mid-session idle memory tiering
  - [`speculative-sandbox-scheduler`](../speculative-sandbox-scheduler/SKILL.md) — Pre-allocating sandboxes during LLM planning (`SpecBox`, `arXiv:2607.23933`)
  - [`high-fanout-sandbox-memory-compression`](../high-fanout-sandbox-memory-compression/SKILL.md) — Shared-prefix GPU KV-cache deduplication across parallel rollouts (`arXiv:2609.11294`)
  - [`serial-slot-accelerator-command-scheduling`](../serial-slot-accelerator-command-scheduling/SKILL.md) — Splitting parallel CPU commands from serial GPU benchmark slots (`Metal Sandbox`, `arXiv:2611.17294`)
- **Research Briefs**:
  - [`../../research-briefs/sandman-production-agentic-rl-sandboxes.md`](../../research-briefs/sandman-production-agentic-rl-sandboxes.md) — Corroborates `74.35%–91.38%` rollout sandbox idle fraction waiting on `1.7–3.0 s` LLM turns across `122` production Kubernetes GRPO campaigns (`arXiv:2610.39711`)

## Sources

- Can, Y. K., Patel, P., Gholkar, N., Maruf, H., Kokolis, A., & Stojkovic, J. (2026). *Ambar: Memory Management for Agentic AI Sandboxes at Scale*. `arXiv:2611.35212` (`src:2611-35212v1`).
