---
name: compute-disk-decoupled-sandbox-pooling
description: >
  Decouple hardware-isolated KVM sandbox compute slots (`tinyVMs`) from
  externalized agent rootfs directories (`SandFS`) by pooling resident diskless
  `PID 1 Warden` guests, hot-swapping workspaces via `virtio-fs` bind-mounts
  within sticky keep-alive windows, short-circuiting file I/O around shell
  spawns, and running zero-residue reclamation asynchronously off the critical
  path (`Sandswap`).
source: "arXiv:2612.29884"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Compute–Disk Decoupled `tinyVM` Sandbox Pooling and `virtio-fs` Rootfs Hot-Swapping

## When to Use

Use this procedure when building or operating **hardware-isolated (`KVM`) multi-tenant execution sandboxes** for tool-using agents (`Claude Code`, `SWE-agent`, MCP filesystem/shell tool servers, or RL rollout clusters) where:
- **Millisecond tool bursts alternate with multi-second LLM waits**: Tool execution occupies `< 1%` of turn wall-clock time (`0.30 s` [`0.5%`] exclusive tool execution vs. `54.31 s` [`99.5%`] LLM calls in a `54.61 s` bare-metal `Claude Code 2.1.335` + `GLM-5.4` trace, with individual Python file reads/writes taking `1.1–1.3 ms`), so stateful microVM snapshot-restore-resume cycles (`~570 ms` published reference on `E2B`; `< 500 ms` on `Agent Substrate`) spend `> 99%` of slot time swapping VM RAM rather than executing agent work.
- **Durable state lives in the filesystem rather than live cross-turn RAM processes** (*"Persist Everything; Snapshot Nothing"*, `§3.1`): The agent needs persistent workspace edits, home directories, Git state, and installed packages across turns (`SandFS`), while hardware guest-kernel isolation (`KVM`) is still required against hostile multi-tenant workloads.
- **High slot reuse density (`50–100` realistic / up to `183` ideal reuses/s per VM slot)** is required without paying per-agent idle VM memory residency or synchronous guest boot/snapshot deserialization on the request path.

**Do NOT use when:**
- **Live in-memory interpreter heaps, Interactive REPLs, or long-lived stateful daemons must persist across idle LLM/human waits** without re-initialization: retain guest/container memory via [`idle-aware-sandbox-memory-tiering`](../idle-aware-sandbox-memory-tiering/SKILL.md) (`Ambar`, `arXiv:2611.35212`) or pool import-keyed stateful verifiers via [`pooled-prover-verification-service`](../pooled-prover-verification-service/SKILL.md) (`Isabelle Pool Server`, `arXiv:2611.24788`) instead (note `Sandswap` supports explicit long-running background tasks alongside burst calls [`§3.5`, `§7`], which hold the `tinyVM` lease for their duration rather than rotating across tenants).
- **Raw block-device semantics (`loop` mounts, custom block filesystems, raw disk partitions) are required inside the guest (`§7`)**: `virtio-fs` constrains `SandFS` strictly to a host/shared directory tree, and `sandvmm` intentionally omits virtual block devices.
- **Cold-start latency is dominated by multi-second Python library imports (`PyTorch`, `pandas`) on unseen scripts** rather than sandbox wake-up: combine with [`budgeted-facility-sandbox-snapshots`](../budgeted-facility-sandbox-snapshots/SKILL.md) (`Readie`, `arXiv:2611.22171`).
- **Shared-kernel unprivileged Linux process confinement fits the threat model**: when hardware `KVM` guest-kernel isolation is unnecessary, [`copy-and-act-on-behalf-syscall-mediation`](../copy-and-act-on-behalf-syscall-mediation/SKILL.md) (`Sandlock`, `arXiv:2612.20339`) wraps individual subprocesses in `1.62 ms` median (`1.98 ms` p99) without hypervisor core pinning.

## Core Insight

A **`tinyVM`** (`arXiv:2612.29884`, `Definition 1`) is **not** a smaller stateful microVM: it is a **stateless, hardware-isolated execution slot** defined by *absence at rest*—consisting solely of a pre-booted, custom-hardened Linux guest kernel under `KVM` plus a `PID 1 Warden`, with **no persistent virtual block device, no baked-in agent rootfs, no snapshot/resume machinery, and zero residual tenant processes, file descriptors, pages, or kernel objects between leases**.

Instead of swapping `100s` of MiB of guest RAM snapshots into and out of a session-bound VM, **`Sandswap`** keeps a resident pool of `CLEAN` `tinyVMs` and swaps the **disk** (`SandFS`, the agent's external rootfs directory) into a resident compute slot via a `virtio-fs` allow-dir filter swap (`~0.2 ms`) plus bind-mount (`~1.1–1.3 ms` cold–warm delta), short-circuits `file_read`/`file_write` directly through the Warden file API (`0 ms` shell exec floor vs. `2.6 ms` `sh -c`), and moves unmount + zero-residue kernel scrubbing (`~3.1 ms`) **asynchronously off the response path**.

| Metric / Topology (`arXiv:2612.29884`) | Measured Value | Baseline / Component Breakdown |
|:---|:---:|:---|
| **Warm Gateway E2E P95 (`Table 2`, sticky-lease hit)** | **`0.88 ms` (HTTP single) / `0.89 ms` (HTTP dist.)**<br>**`0.95 ms` (MCP single) / `0.96 ms` (MCP dist.)** | Call interval within sticky window (`3 ms` default, configurable down to `1 ms`); `0` `etcd` steady-state writes |
| **Cold Gateway E2E P95 (`Table 2`, mount + exec)** | **`1.99 ms` (HTTP single) / `2.19 ms` (HTTP dist.)**<br>**`2.09 ms` (MCP single) / `2.09 ms` (MCP dist.)** | Cold–warm delta `~1.1–1.3 ms` = `~0.2 ms` `virtio-fs` filter swap + bind-mount (no guest boot or snapshot restore) |
| **Async Swap-Out & Zero-Residue Scrub (`§1, §3.3, §8`)** | **`~3.1 ms`** (`~3 ms` in `§8`) | Runs **off the response path**: kill process tree, unmount all mounts, drop caches, sweep kernel objects & dead sockets |
| **Single-`tinyVM` Slot Reuse Rate (`§1, §3.5, §8`)** | **`50–100` agent reuses/s** realistic (**up to `183` reuses/s** ideal paced) | Driven by `~1–2 ms` mount/swap cycle vs. `500–570 ms` stateful microVM snapshot resume |
| **Bare-Metal `Claude Code 2.1.335` (`GLM-5.4`) `7`-Turn Bug-Fix Run (`Tables 3–5`)** | **`8.2 ms` total `Sandswap`-layer overhead** across `6` sandbox calls (**`1.37 ms` mean/call**, **`< 0.1%`** of `54.61 s` turn) | Turn = `54.31 s` (`99.5%`) LLM + `0.30 s` (`0.5%`) tool wait (`29 ms` local `TASK.md` + `276.0 ms` across `6` sandbox calls: `217.5 ms` actual work, `8.2 ms` `Sandswap`, `~38.2 ms` fresh-TLS MCP hop [`Calls 2–6`] + `12.0 ms` unsplit `list_sandfs`). Published reference bounds (not re-benchmarked): `E2B ~570 ms` (`up to ~416x`), `Agent Substrate < 500 ms` (`up to ~365x`) |
| **Direct File API vs. Shell `execute` Overhead (`Table 5`)** | **`0.3–0.8 ms`** `Sandswap` overhead on `file_read` / `file_write` (`1.1–1.3 ms` disk I/O) | **`3.2 ms`** `Sandswap` overhead on shell+git+python `execute` calls (includes **`2.6 ms` `sh -c` median exec floor** over `n = 30` runs vs. `0 ms` floor for processless file tools) |

*(Manuscript verification note: `arXiv:2612.29884v1` has no LaTeXML HTML build on arXiv; `100%` of the `10`-page compiled PDF [`401` lines] was audited directly. Three reporting details in the `10`-page report warrant explicit note: [1] host CPU model, clock speed, DRAM size, exact Linux kernel version, and `Table 2` sample sizes are not printed in the arXiv PDF and are deferred to external `Sandswap` benchmark documents `[3, 5, 6]`; [2] Reference `[1]`'s bibliography annotation quotes an older `~2.3 ms` cold summary figure whereas `Abstract`, `§3.3`, and `Table 2` report `1.99–2.19 ms` cold P95; and [3] in `Table 5`, `~38.2 ms` sums `Claude Code <-> Sandswap` fresh-connection overhead across `Calls 2–6` [`7.4 + 6.9 + 5.5 + 8.0 + 10.4 = 38.2 ms`] while `Call 1` [`list_sandfs`, `12.0 ms`] is unsplit, yielding `12.0 + 38.2 + 8.2 + 217.5 = 275.9 ms ~ 276.0 ms`, and `mean 1.37 ms` divides `8.2 ms` across all `6` sandbox calls [`8.2 / 6 = 1.367 ms`; `8.2 / 5 = 1.64 ms` across the `5` data-plane calls].)*

## Step-by-Step Procedure

### Step 1: Externalize All Durable Agent State Into `SandFS` and Enforce Identity-Derived Capability Modes

1. **Apply *"Persist Everything; Snapshot Nothing"* (`§3.1`)**: Store each agent's entire persistent context—workspace files, home directory, Git repository, and installed packages—in an external directory tree (`SandFS`) on local or shared host storage, never inside a guest virtual block image or serialized guest RAM snapshot. Because workspace mutations persist directly to `SandFS` at millisecond granularity, pair directory snapshots/reflinks on `SandFS` (e.g., [`dependency-guided-filesystem-context-rollback`](../dependency-guided-filesystem-context-rollback/SKILL.md)) for deterministic task rollback, redo, and replay.
2. **Derive `SandFS` capability posture strictly from host identity records, never from agent-writable storage (`§6`)**:
   - **`overlay` mode (normal agent execution)**: Mount the base rootfs read-only with a kernel overlay and enforce an **empty capability set ($\emptyset$)**—overlay mounting is a kernel mount property handled by the Warden, so untrusted agent commands run with zero Linux capabilities inside their `seccomp` fence.
   - **`flat` mode (template construction / package bake)**: Grant only a minimal `10`-capability set during controlled rootfs/package preparation, and bind the mode in the control-plane identity record of the `SandFS` so a compromised tenant cannot flip its own directory into `flat` mode.

### Step 2: Pre-Boot a Resident `CLEAN` `tinyVM` Pool Over a Minimal `virtio-fs` + `vsock` Hypervisor Stack

Remove kernel boot and device emulation from the request path while hardening the shared swap trust root (`§2`, `§4.3`, `§6`, `Table 6`):
1. **Harden and pin the guest kernel (`Layer 1`)**: Because the guest kernel executes in-VM reclamation across tenant switches (unless one-shot destruction is enabled), compile out unneeded attack-surface subsystems (user namespaces, nested `KVM`, `BPF`, `io_uring`), enable `UMIP`, hardened `usercopy`, and `init_on_alloc`, disable legacy `vsyscall` and `vsock` loopback transport, enforce build-time symbol/config gates, set runtime `max_user_namespaces=0`, and pin `kernel + initramfs` as an immutable upstream artifact.
2. **Expose only `virtio-fs` and `vsock` in the VMM (`Layer 3`, `sandvmm`) and pin physical cores (`§4.3`)**: Omit virtual block devices, snapshot/suspend machinery, and legacy emulated devices so any unmounted sibling tenant `SandFS` is physically absent (`ENOENT`) from the guest rather than merely permission-blocked. Pin each `tinyVM` (its `vCPU`, `vhost`, and `virtiofs` threads) to **one whole physical CPU core plus its SMT sibling** to eliminate cross-core cache/scheduler jitter on the sub-millisecond swap path.
3. **Initialize `PID 1 Warden` at rest (`Layer 2`, `CLEAN` state)**: Boot each `tinyVM` into a `CLEAN` pool state running only the kernel and `PID 1 Warden` listening over `vsock`, with zero mounted `SandFS` and zero user processes. Mediate host egress and flow identity via host-side `vsockguard` / `eBPF` controls, fail-closed egress defaults, and `systemd`-hardened node managers (`sandlots`, `Layer 4`).

### Step 3: Hot-Swap `SandFS` on Demand and Short-Circuit Pure File Operations

When an agent tool call arrives at a node (`sandlot`) (`§3.2–3.3`, `§4.3`, `§5`):
1. **Enforce the `one SandFS per tinyVM` invariant across four independent gates (`§2`, `§3.4`, `§6`)**: Verify single-tenant exclusivity at (a) cluster placement, (b) `sandlot` node lease acquisition (`CLEAN -> IN_USE`), (c) the `PID 1 Warden` single-mount gate, and (d) `chroot` confinement inside the guest.
2. **Execute the `virtio-fs` hot-swap (`Cold` path: `1.99–2.19 ms` E2E P95)**: Swap the `virtio-fs` allow-dir filter (`~0.2 ms`) and instruct `PID 1 Warden` over `vsock` to bind-mount `SandFS` (`~1.1–1.3 ms` mount cost), applying masked `/proc`, minimal `/dev`, fresh `tmpfs`, `NO_NEW_PRIVS`, empty `overlay` capabilities ($\emptyset$), and a per-exec `seccomp` deny-list blocking mount APIs, `unshare`/`setns`, `ptrace`, `bpf`, `perf`, keyrings, kernel modules, and `NUMA` syscalls.
3. **Route `file_read` / `file_write` directly through the Warden file API (`§4.3`, `§5`, `Table 5`)**: Never spawn `sh -c` for structured file reads, writes, or directory queries—handling file-class tools directly inside the Warden avoids the **`2.6 ms` `sh -c` `fork/execve` + shell-startup floor**, cutting `Sandswap`-layer overhead from `3.2 ms` (shell commands) down to **`0.3–0.8 ms`** (`1.1–1.3 ms` direct disk I/O).

### Step 4: Separate Persistent Keep-Alive Links From Sticky Mount Windows and Steady-State Control Caches

Keep distributed routing off the per-call critical path (`§3.6`, `§4.1`, `§5`):
1. **Maintain persistent keep-alive connection trees**: Hold fixed keep-alive connections across `client/MCP <-> gateway <-> sandlot <-> tinyVM` (`1` gateway per `sandlot`, many `sandlots` per gateway, many `tinyVMs` per `sandlot`). Avoid per-call fresh TCP+TLS+MCP `initialize` handshakes, which add `5.5–10.4 ms` per call (`~38.2 ms` across `Calls 2–6` in `Table 5`) versus **`~0.5 ms`** over kept-alive links.
2. **Route via owner-aware DNS + local watch caches (`0` steady-state `etcd` writes)**: Use `etcd` strictly for coarse ownership and placement changes; serve steady-state authentication from local in-memory gateway state and lease lifecycle transitions from local watch caches (`0.89 ms` HTTP / `0.96 ms` MCP distributed warm P95, within `0.01 ms` of single-node `0.88 ms` / `0.95 ms`).
3. **Bound warm attachment with a millisecond sticky window**: Keep `SandFS` mounted on the same `tinyVM` (`0.88–0.96 ms` warm P95) only while inter-call gaps stay within the configured sticky window (**default `3 ms`, configurable down to `1 ms`** for back-to-back parallel/batched tool bursts such as Turn 4's parallel `file_read` calls); as soon as an idle LLM reasoning gap exceeds the sticky window, release the slot immediately so `50–100+` other agents can reuse the physical core during the multi-second LLM wait.

### Step 5: Reclaim `tinyVMs` Asynchronously With Zero Residue (or One-Shot Destruction for High-Assurance Tenants)

Take teardown off the caller's response path without leaking state across tenants (`§3.4`, `§6`, `§7`):
1. **Run the `~3.1 ms` reclamation chain asynchronously after returning the tool response**: Before transitioning a `tinyVM` back from `IN_USE` to `CLEAN`, `PID 1 Warden` and the `sandlot` must (a) kill the entire guest process tree, (b) unmount every `SandFS` and ephemeral `tmpfs` mount, (c) drop guest page/filesystem caches, and (d) sweep kernel objects and dead sockets so the slot is memory-indistinguishable from a fresh boot to the next tenant's visibility.
2. **Support optional asynchronous one-shot `tinyVM` destruction for maximum-assurance workloads (`§7`)**: When threat models treat any shared guest-kernel reuse across mutually hostile tenants as unacceptable (e.g., potential unknown guest-kernel `0`-day implants surviving in-VM clear), destroy the lightweight `tinyVM` off-path after a single lease and replenish the `CLEAN` pool asynchronously in the background so steady-state request latency stays at `1.99–2.19 ms` P95.

## Environment Caveats

- **Sticky-window hit rate under human/LLM turn cadences (`§3.6`, `§7`)**: With a `1–3 ms` default sticky window, calls separated by multi-second LLM reasoning (`2.03–23.08 s` in `Table 4`) intentionally miss the sticky window and take the **cold remount path (`1.99–2.19 ms` P95)**, while sub-`3 ms` parallel tool batches hit the **warm path (`0.88–0.96 ms` P95)**. Both paths remain `~250x–600x` below `500–570 ms` VM snapshot resume; widening the sticky window trades slot reuse density (`50–100` reuses/s) for warm hits.
- **Directory-tree storage backend**: `SandFS` relies on `virtio-fs` directory semantics; network/shared storage latency directly bounds cold bind-mount and `file_read`/`file_write` times (`1.1–1.3 ms` on bare-metal local storage), and raw block-device workloads are unsupported.
- **Core pinning capacity planning (`§4.3`)**: Pinning `1` physical core + SMT sibling per resident `tinyVM` trades CPU overcommit per idle VM for high time-multiplexed burst throughput (`50–100` realistic reuses/s per pinned core); size the resident `CLEAN` pool to peak *concurrently executing* tool bursts (`0.5%` duty cycle) plus async replenishment headroom, not total active sessions.

## Failure Modes

| Failure Mode | Symptom / Root Cause | Mitigation |
|:---|:---|:---|
| **Probing `overlay` vs. `flat` mode from inside `SandFS`** | Compromised agent writes metadata into its own persistent `SandFS` to trick the next mount into granting `flat`-mode (`10`-cap) privileges (`§6`) | Resolve execution mode strictly from host control-plane identity records outside agent-writable `SandFS` directories (Step 1) |
| **Spawning `sh -c` for `file_read` / `file_write` tools** | Every `1.1–1.3 ms` file read/write pays an extra `2.6 ms` shell `fork/execve` floor (`3.2 ms` vs. `0.3–0.8 ms` overhead, `Table 5`) | Implement direct Warden file-API handlers over `vsock` so file tools spawn zero guest shell processes (Step 3) |
| **Opening fresh MCP/TLS connections per tool call** | Client-to-gateway transport (`5.5–10.4 ms`/call, `~38.2 ms` across `5` calls) dwarfs the `1.37 ms` sandbox swap (`§5`, `Table 5`) | Reuse persistent keep-alive MCP/HTTP connections (`~0.5 ms`/hop) across the entire session (Step 4) |
| **Synchronous `etcd` writes or synchronous swap-out on every lease** | Consensus RTTs and `~3.1 ms` unmount/scrub inflate sub-`2 ms` tool P95 and bottleneck reuse throughput | Serve steady-state leases from local watch caches (`0` `etcd` writes/cycle) and run `~3.1 ms` swap-out asynchronously after response delivery (Steps 4–5) |
| **Returning a `tinyVM` to `CLEAN` before completing kernel/mount sweeps** | Leftover child processes, open FDs, `tmpfs` files, or cached pages leak across tenants (or kernel implant survives in-VM scrub) | Enforce the `4`-point `one SandFS per tinyVM` gate, block `CLEAN` return until full Warden process/mount/cache/socket scrub finishes, and use one-shot async VM destruction for untrusted high-risk code (Steps 2, 5) |

## Cross-References

- **Rules**:
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DON'T: Create sandboxes synchronously on the critical path"`, `"DO: Match idle sandbox memory tiering and compression to predicted wait windows and prefetch hot pages before tool resumption"`, `"DO: Plan compact portfolios of post-import sandbox snapshots via budgeted facility location and route unseen scripts by restore-plus-residual latency"`, `"DO: Mediate seccomp-unotify pointers via supervisor-owned copies and on-behalf execution, overwrite outbound credentials per parsed authority, and account for handle revocation gaps"`, and `"DO: Synchronize dependency-guided filesystem and context rollback across file and argument-reuse edges rather than restoring whole post-checkpoint suffixes"`
- **Spec Templates**:
  - [`../../specs/agent-sandbox.spec.md`](../../specs/agent-sandbox.spec.md) — Isolation boundary selection (`KVM` `tinyVM` vs. stateful microVM vs. shared-kernel process sandbox) and millisecond pool sizing
- **Related Skills**:
  - [`idle-aware-sandbox-memory-tiering`](../idle-aware-sandbox-memory-tiering/SKILL.md) — `Ambar` (`arXiv:2611.35212`) CXL/IAA/NVMe memory tiering when live in-RAM processes *must* persist across `waiting_llm` / `waiting_user` pauses
  - [`budgeted-facility-sandbox-snapshots`](../budgeted-facility-sandbox-snapshots/SKILL.md) — `Readie` (`arXiv:2611.22171`) post-import Python snapshot portfolios when heavy library initialization dominates cold start
  - [`copy-and-act-on-behalf-syscall-mediation`](../copy-and-act-on-behalf-syscall-mediation/SKILL.md) — `Sandlock` (`arXiv:2612.20339`) `1.62 ms` unprivileged Linux `Landlock` + `seccomp_unotify` process confinement without `KVM` hardware virtualization
  - [`pooled-prover-verification-service`](../pooled-prover-verification-service/SKILL.md) — `Isabelle Pool Server` (`arXiv:2611.24788`) `2 ms` warm session pooling for stateful theorem provers
  - [`speculative-sandbox-scheduler`](../speculative-sandbox-scheduler/SKILL.md) — `SpecBox` (`arXiv:2607.23933`) speculative branch preforking when sandbox spin-up cannot be decoupled
  - [`dependency-guided-filesystem-context-rollback`](../dependency-guided-filesystem-context-rollback/SKILL.md) — `Lancet` (`arXiv:2612.19986`) XFS-reflink selective rollback over persistent agent workspace directories
  - [`transactional-coding-sandbox`](../transactional-coding-sandbox/SKILL.md) — Per-command filesystem snapshot/rollback (`arXiv:2512.12806`)
- **Research Briefs**:
  - [`../../research-briefs/sandman-production-agentic-rl-sandboxes.md`](../../research-briefs/sandman-production-agentic-rl-sandboxes.md) — Production RL rollout evidence confirming `74.35%–91.38%` sandbox idle time during LLM generation (`arXiv:2610.39711`)
  - [`../../research-briefs/cua-sandbox-state-capsules.md`](../../research-briefs/cua-sandbox-state-capsules.md) — Shared runtimes with isolated private state capsules for computer-use rollouts

## Sources

- Huang, C., & Luo, G. (2026). *Sandswap: Compute-Disk Decoupled tinyVM Pooling for Millisecond AI Agent Sandboxes*. `arXiv:2612.29884` (`src:2612-29884`). Code & benchmarks: `https://github.com/ChaoyiHuang/sandswap`.
