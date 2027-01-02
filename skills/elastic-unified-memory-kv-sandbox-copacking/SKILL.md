---
name: elastic-unified-memory-kv-sandbox-copacking
description: >
  Co-pack local LLM KV caches and zero-swap OS agent sandboxes on single-node
  unified-memory hosts (TP=1) using chunk-geometry-aligned mmap/munmap slabs,
  shrink-before-grow BudgetSHM conservation with clean-cache-stripped cgroup v2
  accounting, tier-specialized eviction (low_queue vs. auto_belady), proactive
  PHASE_CLOSED reaping with write-on-evict POSIX_FADV_DONTNEED disk spill, and
  unpaced-by-default priority admission. Derived from CoPack v0.0.2
  (arXiv:2612.47674).
source: https://arxiv.org/abs/2612.47674
---

# Elastic Unified-Memory KV–Sandbox Co-Packing

Eliminate static host-DRAM partitioning, two-tier eviction thrashing, write-through SSD wear, and external admission-gate starvation when co-locating open-weights LLM inference alongside dozens or hundreds of stateful zero-swap AI agent sandboxes on single-node unified-memory Linux hosts (`CoPack v0.0.2`, `arXiv:2612.47674`).

## When to Use

- Operating **single-node unified-memory workstations (`TP=1`)** (such as `NVIDIA DGX Spark`, `121 GiB` shared LPDDR5X, `0 B` swap) where CPU sandboxes and GPU/CPU LLM KV caches contend for one physical DRAM pool across alternating long-context reasoning waves and multi-gigabyte build/test bursts.
- Replacing startup-pinned CPU KV buffers (`cpu_bytes_to_use`) and inclusive write-through disk KV caches (`fs`) that either collapse KV hit rates (`70.1% -> 28.7%` at `N=96` while sandbox RAM sits idle), trigger sandbox freezes (`588` freezes under KV-heavy `6G SB / 18G KV` splits), or burn NVMe endurance by mirroring DRAM-satisfied KV blocks to SSD.
- Selecting admission-control regimes across native-priority continuous batchers (`vLLM --scheduling-policy priority` under tight `<= 60 s` SLOs) versus extreme batch overcommit (`N = 256–512`, `>= 300 s` budgets) or non-priority inference backends (`llama.cpp`, `Ollama`, `MLX`).

**Do NOT use when:**
- Inference spans **multi-GPU tensor parallelism (`TP > 1`) or disaggregated multi-node clusters**: `CoPack v0.0.2` targets single-rank `TP=1` unified memory and rejects `TP > 1` sharding fail-fast across three layers; for cross-instance/heterogeneous GPU KV handoffs, use [`cross-agent-kv-migration-route-scheduling`](../cross-agent-kv-migration-route-scheduling/SKILL.md).
- LLM serving is **remote/API-hosted** and the host runs **CPU-only sandboxes** across CXL/compression/NVMe tiers: use [`idle-aware-sandbox-memory-tiering`](../idle-aware-sandbox-memory-tiering/SKILL.md) (`Ambar`) or [`compute-disk-decoupled-sandbox-pooling`](../compute-disk-decoupled-sandbox-pooling/SKILL.md) (`Sandswap`).

## Core Insight

Static host-RAM splits force an unsolvable trade-off on unified-memory hosts: in a matched `24.0 GiB` pool at `N=192` coding agents (`E1`), a sandbox-heavy split (`16G SB / 8G KV`) reads `233.3 GiB` from NVMe, a KV-heavy split (`6G SB / 18G KV`) incurs `588` sandbox freezes, and a `50/50` split still reads `122.4 GiB` from SSD at `N=192` while stranding half of sandbox DRAM on `32B` workloads where KV demand reaches `~47 GiB` against an `8.25 GiB` sandbox peak (`E4a`). Standard userspace allocators also retain freed arenas instead of returning physical pages to Linux, while raw `cgroup v2` `memory.current` holds `0.9–2.7 GiB` of dead clean `inactive_file` cache even at `0 MiB` live sandbox RAM.

`CoPack v0.0.2` (`arXiv:2612.47674`) coordinates physical OS `mmap`/`munmap` KV slabs, `cgroup v2` sandbox ceilings, lifecycle-aware KV reclamation, and selectable proxy admission without kernel patches or core `vLLM` forks. Across six matched-memory studies (`E1–E6`) on a live `NVIDIA DGX Spark` (`GB10`, `121 GiB`, `0 B` swap) running `vLLM 0.35.0`:
- **Strict physical conservation**: Holds with **`0` conservation violations and `0` OOM kills** across all `16` elastic traces, shifting `14 GiB` (`3.0 <-> 17.0 GiB`) bidirectionally in **`4.2 s`** (`-8.4%` makespan and `-90.8%` logical KV disk reads [`75.6 -> 6.9 GiB`] vs. `Static 50/50` in `E3`).
- **Zero-confounder `60 s` real-SLO sweep (`E6`, `32.0 GiB` pool, `Qwen2.5-Coder-7B FP8`, `fadvise_dontneed=True`)**: Unpaced Elastic RAM + native `vLLM` priority (`CoPack Unpaced`, `--max-inflight 0`) **doubles zero-error closed-wave density (`32 -> 64` agents)**, cuts `HIGH` p95 **`11.2x`** at `N=64` (**`24.2 -> 2.16 s`**; `6.1x` faster than `Stock + Pacing` `13.2 s`), is the **only** configuration meeting both `<= 15 s` User (**`9.61 s`**) and `<= 5 s` `HIGH` (**`2.63 s`**) p95 SLOs under overloaded Poisson arrivals ($\lambda = 1.0\text{/s}$, `165/192` completions, `363.0 s` makespan), and cuts unmasked physical `dm-2` NVMe writes by **`85.1%–94.7%`** (`6.50 -> 0.54 GiB` at `N=32`, `12.07 -> 0.95 GiB` at `N=64`, `38.55 -> 2.03–2.04 GiB` at $\lambda = 0.5\text{/s}$, `33.72 -> 5.02 / 4.79 GiB` at $\lambda = 1.0\text{/s}$).
- **7B, 32B & VLM generality (`E1`, `E4`, `E5`)**: Cuts logical KV disk reads by **`83.3%–90.8%`** across `7B FP8` (`101.8 -> 15.4 GiB`, `-84.9%` at `N=192`; `621.2 -> 94.8 GiB`, `-84.7%` at `N=512`) and `64`-layer `Qwen2.5-32B-FP8` (`262.9 -> 43.8 GiB`, `-83.3%`, serving `2.80 TiB` from `512 MiB` Tier-2 slabs at `100%` packing), while holding continuous open-loop steady state (`E5a`, `N=256` @ `0.5/s`) at `0` spills and **`-94.5%`** physical NVMe writes (`51.14 -> 2.83 GiB`).

---

## Procedure

### Step 1: Allocate Geometry-Aligned OS `mmap`/`munmap` KV Slabs Under Shrink-Before-Grow Physical Conservation

Replace fixed startup CPU KV buffers with an anonymous OS `mmap` slab pool (`ElasticRAMSlabTierManager` / `ElasticSlabPool`) coordinated with the sandbox `cgroup v2` slice (`ElasticMemoryOrchestrator`) over **`BudgetSHM v2`**, a `256`-byte shared-memory control block split into two isolated `128`-byte seqlock cache lines—**Line 0** (`Coordinator -> KV`: `req_seq`, `target_kv_bytes`, urgent flags) and **Line 1** (`KV -> Coordinator`: `acked` sequence, `slab_size`, physically `allocated_kv_bytes`, live hit/eviction counters, `drain_us` latency, and single-rank `kv_pid` `TP=1` guard):

1. **Align Slab Size to Exact 256-Token KV Chunk Geometry**: Size slabs to each model's KV block geometry—**`256 MiB` slabs** for `7B FP8` / `VLM BF16` (`98.4%` packing) and **`512 MiB` slabs** for `64`-layer `32B FP8` (`32 MiB` KV blocks, `100%` packing)—avoiding the `37.5%` internal fragmentation of naive fixed slabs on `32B–70B` models. Release slabs via `mm.close()` (`munmap()`) so `vLLM` OS `VmRSS` drops immediately.
2. **Enforce Two-Phase Shrink-Before-Grow Conservation**: Maintain strict physical conservation at every instant $t$:
   $$M_{\mathrm{sb}}(t) + M_{\mathrm{T1}} + M_{\mathrm{T2,alloc}}(t) \le M_{\mathrm{total}} \quad \forall t$$
   - **Sandbox $\to$ KV (`SB -> KV`)**: Execute `pre_shrink_hook` to freeze `IDLE` sandboxes, trigger Linux 6.1+ `memory.reclaim`, and verify the tightened `cgroup v2` `memory.max` ceiling *before* raising `target_kv_bytes` in `BudgetSHM` Line 0.
   - **KV $\to$ Sandbox (`KV -> SB`)**: Lower `target_kv_bytes` first and wait until `BudgetSHM` Line 1 confirms physical `allocated_kv_bytes <= target` (post-`munmap()`) *before* raising sandbox `memory.max`.
   - Scale burst transfers in proportional multi-slab steps ($\Delta \in [1, \mathrm{max\_step\_slabs}]$, e.g., `max_step=8`), cutting resize operations `3.6x` (`32 -> 9` shifts in `E2 R3`) on admission bursts or Linux PSI spikes.
3. **Guard Active I/O with Per-Slot Reference Pins and Drain-Timeout Rollback**: Synchronize concurrent I/O threads with per-slot reference pins (`slot_pins`), duplicate-put deduplication, and a slab draining gate that waits for active DMA copies and evacuates high-value survivor chunks into non-draining slabs (or spills under urgent pressure) before `munmap()`. Because pinned-slab drains under saturated `32B` or `N=512` load take `0.2–2.25 s`, enforce a bounded drain timeout and roll back the resize target cleanly rather than risking OOMs.
4. **Strip Dead Clean Page Cache from `cgroup v2` Working-Set Telemetry**: Read `memory.stat` rather than raw `memory.current` (`0.9–2.7 GiB` ghost `inactive_file` cache after sandboxes exit) and actuate sandbox budgets on non-reclaimable working memory:
   $$M_{\mathrm{eff}} = \max\Big(\mathtt{anon} + \mathtt{shmem},\ \max\big(0,\ \mathtt{memory.current} - \mathtt{inactive\_file} - \mathtt{slab\_reclaimable}\big)\Big)$$
   Drive host-DRAM Tier-2 expansion strictly from Tier-2 fill/eviction counters and Linux PSI / `waiting_admitters` telemetry—never from GPU HBM occupancy (which stays `99.9%–100%` full by design)—reserving `drain_urgent` solely for physical PSI or OOM emergencies.

### Step 2: Specialize Eviction Policies Across Staging vs. Retention Tiers

Never share one eviction policy across heterogeneous CPU KV tiers (**Two-Tier Policy Inversion**):
1. **Tier-1 Pinned CPU DMA Staging Gateway (`low_queue`)**: Assign `low_queue` to the small pinned DMA buffer staging blocks into/out of GPU HBM so active `PHASE_THINKING` prefills queued for imminent GPU execution are protected.
2. **Tier-2 Elastic DRAM Retention Pool (`auto_belady`)**: Assign phase-aware long-horizon eviction (`auto_belady`, auto-selected when elastic Tier-2 is active) exclusively to Tier-2 slabs to retain `PHASE_ACTING` contexts while agents execute external tools.
- *Why this matters*: Stacking `auto_belady` on both a `1.5 GiB` Tier-1 gateway and Tier-2 scored queued prefills as farther-in-future than short tool calls, causing `98.4%` of `142.2k` Tier-1 evictions to discard imminent `PHASE_THINKING` prefills in order to protect `PHASE_ACTING` blocks already durable in Tier-2 (`1,009.7 s` makespan, `262.4 GiB` NVMe reads). Switching Tier-1 to `low_queue` (`4.0 GiB` in `Static 50/50 v2`, noting size and policy changed together) cut Tier-1 evictions **`-67.8%`** (`142.2k -> 45.8k`), NVMe reads **`-53.4%`** (`262.4 -> 122.4 GiB`), and makespan **`-40.6%`** (`1,009.7 -> 599.6 s`).

### Step 3: Proactively Reap `PHASE_CLOSED` Sessions, Compact Sparse Slabs, and Spill Exclusively on Tier-2 Eviction

Eliminate zombie KV residency and write-through SSD amplification via three coupled lifecycle mechanisms:
1. **`0.25 s` `PhaseMapSHM` Proactive Reaping**: Publish lifecycle transitions (`CLOSED | IDLE | THINKING | ACTING` + QoS band) into `PhaseMapSHM` (`256 KiB` seqlock; `destroy_agent()` writes authoritative `PHASE_CLOSED`, supplemented by proxy `idle_close_ttl_s` TTL reaping). Maintain an $O(k_{\mathrm{agent}})$ inverted owner index inside `PhaseAwareCachePolicy` and poll `PhaseMapSHM` every **`0.25 s`** (`~20 ns` overhead, operable even standalone without `BudgetSHM`) to immediately evict exclusive KV chunks of `PHASE_CLOSED` agents while preserving `PHASE_SHARED` system/prefix blocks (cutting Tier-2 evictions `9.3x` in `E2 R1`).
2. **Dual-Pinned Lock-Free Slab Compaction**: Continuously relocate survivor chunks out of **`< 50%`-full** slabs using dual-pinned lock-free DRAM copies and immediately `munmap()` emptied slabs (`103` slabs / `25.8 GiB` recycled in `E5a`, holding steady-state Tier-2 flat `< 13.3 GiB` across `~50 GiB` cumulative KV).
3. **Write-on-Evict `ExclusiveDiskSpillStore` (`POSIX_FADV_DONTNEED`)**: Replace inclusive write-through disk tiers (`fs`, which still mirrored `48.6 GiB` of NVMe writes after proactive reaping in `E2 R1`) with an exclusive Tier-3 store that writes to SSD **only upon live Tier-2 DRAM eviction** (`-71.0%` writes in `E2 R2`: `48.6 -> 14.1 GiB`):
   - Tag spill files with monotonic generation IDs (`<hash>.<gen>.kv`) to prevent unlink-vs-respill races, verify exact file byte lengths on read to reject torn writes, sweep stale files at startup, enforce a **`256 MiB` pending-write cap** to prevent heap OOMs during urgent shrinks, and issue `fdatasync` + `posix_fadvise(POSIX_FADV_DONTNEED)` on Linux so spill files never pollute host page cache.

### Step 4: Match `copackd` Admission Pacing to Backend Priority Support and Fleet SLO Regime

Route requests through `copackd` (providing base64-free `85/512/1024` ViT multimodal token estimation, `msgs[:2]` rolling-prefix warm detection, `HMAC-SHA256` `cache_salt` tenant isolation, and `idle_close_ttl_s` reaping), selecting one of three explicit pacing regimes:

1. **Default — Unpaced Native-Priority Pass-Through (`--max-inflight 0`)**: Use on engines with native priority scheduling (`vLLM --scheduling-policy priority`) under interactive or real-time (`<= 60 s`) SLOs. `copackd` adds `0 ms` external gate wait while stamping VFT/QoS priorities and `PhaseMapSHM` phases—avoiding the `17.0–28.8 s` external queueing delay that static `C=48` gating inflicts on continuous batching in `E6`.
2. **Opt-In — Static Smooth-WFQ Pacing (`--max-inflight C`)**: Use only for extreme batch overcommit waves (`N = 256–512`, batch budgets `>= 300 s`) where bounding active concurrency $C(t) \in [C_{\min}, C_{\max}]$ prevents GPU preemption storms and spill thrashing (`0` spills in `E2 R4`). Grant per-band caps of $C(t) + R_{\mathrm{high}}$ to `HIGH`, $C(t)$ to `NORMAL`, and $C(t) - H_{\mathrm{batch}}$ to un-aged `BATCH`, promoting requests once wait $w_i$ reaches $W_{\mathrm{cold}}$ or $W_{\mathrm{batch}}$ with continuous wait credit:
   $$c_i(t) = \begin{cases} w_i & \text{if warm } \mathtt{NORMAL}, \\ w_i - W_{\mathrm{cold}} & \text{if aged cold } \mathtt{NORMAL}\ (w_i \ge W_{\mathrm{cold}}), \\ w_i - W_{\mathrm{batch}} & \text{if aged } \mathtt{BATCH}\ (w_i \ge W_{\mathrm{batch}}), \end{cases}$$
   eliminating timeout-cliff jumps and cutting `BATCH` p95 by **`-64.3%`** (`313.3 -> 111.7 s` in `E2 R4 -> R5`).
3. **Opt-In — Engine-Agnostic Auto-Pacing (`--pacing-auto-engage`, default off)**: Use for inference backends lacking native priority queues (`llama.cpp`, `Ollama`, `MLX`) or strict `HIGH`-isolation deployments when `/metrics` scraping is unavailable (`--pacing-use-engine-metrics` off). Start in `0`-gate bypass (`engaged=False`) and monitor affine token-normalized TTFT:
   $$\tilde{\tau}_i = \frac{\mathrm{TTFT}_{\mathrm{ms}, i}}{L_{\mathrm{new}, i} + K_0} \quad (K_0 = 1024\text{ tok}),$$
   where $K_0 = 1024$ prevents short warm turns from falsely inflating $\tilde{\tau}_i$ relative to long cold prefills. Self-engage on `>= 3.0x` normalized TTFT inflation (raw EWMA `>= 500 ms`), upstream timeout / HTTP `429`/`503`, or `--pacing-max-inflight-kv-gb`; clamp $C(t)$ to $0.90\,C_{\mathrm{sat}}$ (floor $C_{\min} = 2$ for `32B`/`70B`, `aimd_cooldown_s = 1.5 s`), keep `HIGH` in bypass, shed `BATCH` at $0.75\,C(t)$, and disengage after `5 s` at `<= 1.6x`.

### Caveats & Trade-Offs

- **Out-of-tree Tier-1 $\leftrightarrow$ Tier-2 DRAM copy tax (`+6.5%–11.3%` makespan)**: Because `ElasticRAMSlabTierManager` sits behind `vLLM 0.35.0`'s startup-pinned Tier-1 staging buffer, CPU-to-CPU `memcpy` on every store and promotion (`214 GiB` in `7B E1`, `+6.5%` makespan; `2.80 TiB` in `32B E4a`, `+11.3%` makespan) costs wall time relative to uncontended Stock `vLLM`. Engine authors (`vLLM`, `SGLang`) can eliminate this tax by making the primary Tier-1 CPU KV allocator natively `mmap`/`munmap` slab-elastic.
- **Black-box $C_{\mathrm{sat}}$ underestimation under `--pacing-auto-engage`**: Inferring $C_{\mathrm{sat}}$ purely from pre-saturation latency watermarks underestimates GPU continuous-batching capacity (`C_sat = 22–29` vs. `48+` in `E6`), adding `30.1–46.8 s` gate wait to `NORMAL`/`BATCH` (`128/192` verified at $\lambda = 1.0\text{/s}$ vs. `165/192` unpaced) even while achieving the tightest overload `HIGH` p95 (`2.29 s`) and lowest physical NVMe writes (`4.79 GiB`).
- **Reactive burst lag on sub-`10 s` sandbox spikes**: In `E3`'s `9 s` Wave-2 coding spike (`5.2 GiB` peak), growing sandbox cgroup headroom reactively from `3.0 -> 17.0 GiB` incurred `27` freezes (`6.93 s` wake p95) versus `18` freezes (`5.04 s` wake p95) under pre-allocated `12 GiB` `Static 50/50` (still improving over `Elastic-Basic`'s `44` freezes / `9.11 s` wake).
- **Platform & phase-control scope**: All live measurements were collected on one single-node Linux `NVIDIA DGX Spark` (`TP=1`) with `vLLM 0.35.0` (`seed=42`; `SGLangAdapter`, `LlamaCppAdapter`, and `PortablePosixDriver` are unit-tested against mocks only). `E6` enforced full `fadvise_dontneed=True` and unified `60 s` end-to-end deadlines; earlier Phase I studies (`E1`, `E3`, `E4a`, `E5b`) ran without `POSIX_FADV_DONTNEED` and with gate wait outside the `600 s` HTTP socket timeout, so their KV savings are evaluated via logical KV spill reads (`-83.3%` to `-90.8%`) rather than confounded completion counts.

---

## Failure Modes & Mitigations

| Failure Mode | Symptom | Mitigation |
|:---|:---|:---|
| **Two-Tier Policy Inversion** (stacking `auto_belady` on both Tier-1 and Tier-2) | `98.4%` of `142.2k` Tier-1 evictions discard imminent `PHASE_THINKING` prefills; makespan balloons `599.6 -> 1,009.7 s` (`262.4 GiB` NVMe reads) | Specialize Tier-1 DMA gateway to `low_queue` and restrict `auto_belady` to Tier-2 retention slabs |
| **Ghost page-cache accounting & GPU-HBM trigger coupling** | `cgroup v2` `memory.current` reports `0.9–2.7 GiB` at `0 MiB` live sandbox RAM; `99.9%` GPU HBM occupancy falsely triggers host DRAM resizes | Budget sandboxes on clean-cache-stripped $M_{\mathrm{eff}}$ + `memory.reclaim`; drive Tier-2 elasticity strictly from Tier-2 fill/eviction signals and PSI |
| **Simultaneous grow-before-shrink resizing or unbounded pinned-slab waits** | Transient physical RAM sum exceeds $M_{\mathrm{total}}$ (OOM kill under `0 B` swap) or controller hangs `0.2–2.25 s` on active DMA pins | Enforce two-phase shrink-before-grow over `BudgetSHM v2` (post-`munmap` `allocated_kv_bytes` ack) with bounded drain timeouts and clean rollback |
| **Inclusive write-through disk tier (`fs`) or buffered spill cache pollution** | `48.6 GiB` NVMe writes persist even after proactive reaping (`E2 R1`), and spill files inflate host page cache | Use write-on-evict `ExclusiveDiskSpillStore` with `<hash>.<gen>.kv` generation IDs, `256 MiB` pending-write cap, and `POSIX_FADV_DONTNEED` |
| **Tight static external concurrency gating on native-priority engines** | `17–29 s` gate wait under `60 s` SLOs (`E6`); reserving `8/16` slots for `HIGH` on `Qwen2.5-VL-7B` (`E4b`) slows cold `GUI` `5.7x` and `API` `45.7x` | Default `copackd` to `--max-inflight 0` on priority-capable backends; enable smooth-WFQ or `--pacing-auto-engage` only as opt-in regimes |

## Cross-References

- [`idle-aware-sandbox-memory-tiering`](../idle-aware-sandbox-memory-tiering/SKILL.md) — Harness wait-window (`running_tool`, `waiting_llm`, `waiting_user`) memory reclamation across CXL, hardware compression, and NVMe SSD (`Ambar`).
- [`compute-disk-decoupled-sandbox-pooling`](../compute-disk-decoupled-sandbox-pooling/SKILL.md) — Millisecond `virtio-fs` workspace hot-swapping across resident diskless `tinyVMs` without stateful guest-RAM snapshots (`Sandswap`).
- [`cross-agent-kv-migration-route-scheduling`](../cross-agent-kv-migration-route-scheduling/SKILL.md) — Multi-node / heterogeneous GPU KV migration via co-scheduled sender projection, network transfer, and receiver recomputation (`Handoff / CROSS`).
- [`program-level-kv-reuse-agentic-reflection`](../program-level-kv-reuse-agentic-reflection/SKILL.md) — Inter-stage KV pinning and successor-first admission across multi-stage reflection loops (`TurboReflect`).
- [`prefix-preserving-context-assembly`](../prefix-preserving-context-assembly/SKILL.md) — Byte-identical prompt prefix assembly to maximize `PHASE_SHARED` prefix KV cache hits (`ContextPipe`).
- Rules: [`agent-runtime-and-context-systems.md`](../../rules/agent-runtime-and-context-systems.md), [`agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md)
