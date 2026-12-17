---
name: copy-and-act-on-behalf-syscall-mediation
description: >-
  Contain unprivileged tool-using and self-evolving agent subprocesses on Linux
  without check-then-continue pointer races or confused-deputy API uploads using
  Landlock + seccomp-bpf backstops, supervisor-owned pointer copies with
  on-behalf execution (pidfd_getfd / NOTIF_ADDFD), PTRACE_EVENT_EXEC peer holds
  for MAP_SHARED writers, replace-mode authority-parsed proxy credentials, and
  handle-revocation accounting. Derived from Sandlock / SBX (Zheng et al.,
  arXiv:2612.20339).
source: "arXiv:2612.20339"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---

<!-- License: CC BY 4.0 | Source: https://github.com/Marontis/agentic-engineering -->

# Copy-and-Act-on-Behalf Syscall Mediation for Agent Process Sandboxes

> **Source**: [Decide on a Copy, Act on Behalf: What a Process Sandbox Can and Cannot Guarantee for Self-Evolving Agents](https://arxiv.org/abs/2612.20339) (Zheng, Zhang, & Wang, 2026; `Sandlock v0.9.1`, abbreviated `SBX` in the paper abstract) | **Praxis Source ID**: `src:2612-20339v1`  
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

## When to Use

- Confining **untrusted tool scripts, generated skills, or self-evolving coding-agent subprocesses** on Linux (`6.12+` / `Landlock ABI 6+`) where container cold-start latency (`191 ms` median for `docker run`) is too slow for per-step execution (`1.62 ms` median / `1.98 ms` p99 startup in `Sandlock`).
- Enforcing **userspace syscall policies over pointer-bearing Linux syscalls** (`connect`, `sendto`, `sendmsg`, `bind`, `openat*`, `execve*`) via `seccomp_unotify`, where a sibling thread or `MAP_SHARED` peer process can mutate child user memory between a supervisor check and the kernel reread (`TOCTOU`).
- Injecting **API credentials through an outbound HTTP/HTTPS proxy** to shared SaaS/LLM hosts (`api.anthropic.com`, `api.openai.com`, GitHub) where an attacker-supplied API key inside the sandbox could otherwise ride an allowlisted host (`Cowork`-style confused-deputy exfiltration).
- Bounding the **reachable external effect envelope** $\mathit{Eff}(\pi_0 \sqcup \Gamma_0)$ of a self-modifying agent (`S_t = (\mathit{mem}_t, \mathit{tools}_t, \theta_t, \pi_t)`) across tool edits and memory updates, while explicitly accounting for what single-process OS confinement **cannot** guarantee on its own (already-open file descriptors/sockets after mid-run policy tightening, multi-component rollback consistency, and cross-process taint across controller-mediated channels).

## Core Principle: Decide on a Supervisor Copy, Act on Behalf — Never `Check-Then-Continue` Without a Kernel Backstop

In `seccomp_unotify`, returning `SECCOMP_USER_NOTIF_FLAG_CONTINUE` causes the kernel to **re-read pointer arguments from child user memory** (`sockaddr`, file path, `argv`). Even if the supervisor reads child memory via `process_vm_readv`, validates `SECCOMP_IOCTL_NOTIF_ID_VALID`, and re-reads to confirm stability (`check-then-continue`), a racing thread or shared-memory peer mutates the target buffer after the supervisor's final read (`25,108 / 100,000` forbidden `connect` calls — `49%` of `51,133` approved attempts — and `2,237 / 9,000` forbidden `execve` calls bypassed a `157`-line `check-then-continue` C baseline in `arXiv:2612.20339`, `Table 1`).

Conversely, unconditionally emulating every syscall in an unconfined supervisor (`Syd`-style full emulation) evaluates filesystem lookups and `exec` transitions under the **supervisor's own credentials and unconfined `Landlock` domain** unless carefully duplicated. `Sandlock` resolves this tension with a strict two-branch mediation invariant (`§3.1`, `Algorithm 1`):

1. **Copy-and-act-on-behalf**: Copy the pointer payload into supervisor-owned memory once, evaluate policy on that immutable copy, verify notification liveness (`NOTIF_ID_VALID`), and perform the operation **from the supervisor's copy** — duplicating socket descriptors via `pidfd_getfd` for `connect`/`sendto`/`sendmsg`/`bind` (`0 / 100,000` forbidden connections) and injecting staged/virtual file descriptors via `SECCOMP_IOCTL_NOTIF_ADDFD`.
2. **Continue-only-under-backstop**: Return `CONTINUE` **only** when either (a) an in-kernel `Landlock` rule installed in the child's own domain will independently decide the kernel's reread (filesystem path/exec rights; TCP port rules when no destination IP/CIDR policy is active; `sendto` on an already-connected socket with a null address register), or (b) all potential writers to the child's address space are frozen across the kernel reread (`execve`, including holding `MAP_SHARED` peer processes until **`PTRACE_EVENT_EXEC`** rather than releasing after `de_thread`).

---

## Step-by-Step Implementation Procedure

### Step 1: Verify Monotone Envelope & Static Rule-of-Two Partitioning Before Launch

Model every sandboxed worker's external effects as triples `(object, operation, principal)` in $\mathit{Eff}(\pi)$ — including the outbound credential principal so uploads under an attacker-controlled API key are distinct from authorized tenant writes (`§2.1–2.3`):

1. **Enforce monotone policy envelopes (`Proposition 1`)**: Fix an initial policy $\pi_0$ and an explicit dynamic grant ceiling $\Gamma_0$. Across every runtime update $t \to t+1$, require $\Gamma_{t+1} \sqsubseteq \Gamma_t$ and $\pi_{t+1} \sqsubseteq \pi_t \sqcup \gamma_t$, where $\gamma_t \sqsubseteq \Gamma_t$ is issued solely by an external gate (`\gamma_t = \bot` for self-issued updates). Under complete mediation, reachable effects remain bounded by $\mathit{Eff}(\pi_0 \sqcup \Gamma_0)$ regardless of prompt injection or self-edited tools/prompts (still route every kept self-modification through `"DO: Pass every self-modification through one acceptance gate"` in [`recursive-improvement.md`](../../rules/recursive-improvement.md)).
2. **Audit Meta's Rule of Two (`{U, S, X}`) statically on $\mathit{Eff}(\pi_0 \sqcup \Gamma_0)$**: Ensure no single worker process holds untrusted input (`U`), sensitive data/credentials (`S`), and external state mutation (`X`) simultaneously — e.g., give the planner network access to the LLM endpoint without raw untrusted content (`\neg U`), and confine the executor (`U \wedge S`) to read-only data views plus copy-on-write (`COW`) staged local writes (`\neg X`) promoted only after deterministic host validation.

### Step 2: Install Unprivileged Pre-`exec` Kernel Confinement

Inside the post-`fork` child hook **before** invoking `exec` (`§3`):

1. Enter a new process group (`setpgid`) so teardown signals the full descendant tree, and set `PR_SET_NO_NEW_PRIVS`.
2. Install child-domain **`Landlock`** rules restricting filesystem paths (least-privilege read/write/execute rights), TCP `bind`/`connect` port allowlists, and abstract UNIX/System V IPC scoping (`Linux 6.12+` / `Landlock ABI 6+`).
3. Install **`seccomp-bpf`** filters that:
   - Unconditionally deny kernel-escape and cross-process memory-tampering syscalls: `ptrace`, `process_vm_writev`, `bpf`, `mount`/`umount2`, namespace creation, and **`io_uring_setup` / `io_uring_enter` / `io_uring_register`** (never relax `io_uring` in any named syscall group because asynchronous ring submissions bypass `seccomp` syscall-entry inspection).
   - Return `ENOSYS` on `clone3` (whose struct argument cannot be inspected by classic `seccomp-bpf`) so `libc` falls back cleanly to register-checked `clone`.
   - Route pointer-mediated policy syscalls (`connect`, `sendto`, `sendmsg`, `bind`, `openat*`, `execve*`, `fork`/`clone`) to `SECCOMP_RET_USER_NOTIF`, pass the notification FD to the supervisor, close inherited FDs, and execute the target binary.

### Step 3: Mediate Pointer Syscalls via Supervisor Copy + On-Behalf Execution (Including `PTRACE_EVENT_EXEC` Peer Holds)

Implement the supervisor notification handler (`§3.1`, `§3.3`, `§4.1`) by syscall family without unguarded `CONTINUE`:

| Syscall Class | Safe Supervisor Mediation Path | Why Unguarded `CONTINUE` Fails |
| :--- | :--- | :--- |
| **Network sockets** (`connect`, `sendto`, `sendmsg`, `bind` when destination IP/CIDR policy is active) | Read `sockaddr` once via `process_vm_readv` into supervisor buffer `buf`; evaluate IP/port ACL on `buf`; check `NOTIF_ID_VALID`; duplicate child socket FD via `pidfd_getfd`; invoke `connect`/`sendto`/`sendmsg`/`bind` **from `buf` in the supervisor**; return result to `seccomp_unotify` (`CONTINUE` permitted *only* when `sendto` has null address register on an already-connected socket or when port-only `Landlock` rules decide the call). | Sibling thread flipping `sockaddr` between `127.0.0.1` and `127.0.0.2` bypassed `check-then-continue` on **`25,108 / 100,000`** calls (`49%` of approved) vs. **`0 / 100,000`** on `Sandlock`. |
| **Filesystem opens** (`openat`, `openat2`, COW staging, virtual path virtualization) | Copy path into supervisor memory; resolve staged COW upper copy or virtual target; verify `NOTIF_ID_VALID`; open backing FD and inject into child via **`SECCOMP_IOCTL_NOTIF_ADDFD`**. Where direct live paths are allowed, rely on the child's `Landlock` domain backstop on `CONTINUE`. | Prevents symlink/buffer swap races while keeping staged mutations isolated inside an unprivileged temp upper layer (`50/50` faulty runs rolled back cleanly in `16.9 ms` median wall time). |
| **Process execution** (`execve`, `execveat` with dynamic `argv`/process-event policy) | Attach and stop all sibling threads **and all `MAP_SHARED` peer processes** via `PTRACE_SEIZE` + `PTRACE_INTERRUPT`, re-read `filename`/`argv` into supervisor memory *after* every writer is stopped, evaluate policy, issue `CONTINUE`, and **hold seized `MAP_SHARED` peer processes until the caller's own `PTRACE_EVENT_EXEC` stop** (or failed syscall return) — **never** release peers merely upon sibling-thread reaping in `de_thread`. | Waiting on `de_thread` returns immediately when the `execve` caller is single-threaded (`0` siblings), letting a separate `MAP_SHARED` peer process win **`358 / 3,000`** (`23.5%` of `1,523` approved) races (`Table 1`); holding until `PTRACE_EVENT_EXEC` closes the window. |
| **Restricted `ptrace` hosts** (`YAMA ptrace_scope >= 2` without `CAP_SYS_PTRACE` or outer container `seccomp` blocking `ptrace`) | If a process-event callback requires thread/peer freezing and `PTRACE_SEIZE` returns `EPERM`, **fail closed with `EPERM`** on `fork` and multi-threaded `execve` (single-threaded `execve` with no `MAP_SHARED` peers needs no freeze). | Silent fallback to unfrozen `CONTINUE` re-opens the `47%–50%` `execve` argument race (`715–783 / 3,000` in baseline). |

### Step 4: Enforce Single-Authority Parsing and `replace`-Mode Proxy Credential Injection

Strip raw API secrets from the child's environment and filesystem, splice an ephemeral proxy CA into the child's trust bundle, and force outbound HTTP/HTTPS through a supervisor-managed transparent proxy (`§3.2`, `§4.2`, `Table 2`):

1. **Parse request authority once**: Extract `(method, host, port, path)` a single time and reuse that exact parsed tuple for (a) destination IP/host verification, (b) `(method, host, path)` ACL matching, (c) secret-vault credential lookup, and (d) upstream request URI construction — preventing `Host` header vs. request-target parser-differential smuggling.
2. **Default to `replace` credential injection strictly *after* ACL admission**:
   - First evaluate `(method, host, path)` against the route ACL (`403` immediate drop on denied methods/paths, `0` upstream forwards).
   - On admitted routes configured with a host-managed credential, **overwrite (`replace`)** any child-supplied `Authorization` / API-key header rather than using `add-only` header insertion (`add-only` leaves an attacker's injected token intact, letting the sandbox authenticate to `api.anthropic.com` as the attacker's workspace and exfiltrate sensitive payloads).
   - Deny or require explicit opt-in for unmatched paths on credentialed hosts so unconfigured endpoints do not silently forward child-supplied headers, and pair `GET`-only method ACLs with path/query length or content controls when sensitive data (`S`) is present (since `GET` limits block server mutations `X` but not URL-parameter exfiltration).

### Step 5: Close Prospective Handle-Revocation and Multi-Component Rollback Gaps

Because Linux `Landlock` and `seccomp` mediate **handle acquisition** (`connect`, `openat`) rather than revoking already-installed kernel file descriptions (`§2.3`, `§4.2`, `§5`):

1. **Actively tear down live sockets/FDs on mid-run policy narrowing**: Calling `restrict` + `deny_path` tightens future acquisitions in `89 µs` ($\rho = 0$ for new `connect`/`open`), **but** pre-existing TCP sockets still completed `1,000 / 1,000` round trips ($\rho(c) = \infty$). When revoking network or file privileges mid-session (e.g., before exposing a sensitive local file), either respawn a fresh `1.62 ms` sandboxed worker without the socket, close inherited descriptors across a checkpoint boundary, or force-close active proxy connections (`auth-revocation-quiescence`).
2. **Coordinate multi-component state cuts outside the process sandbox**: Process COW staging rolls back only the workdir tree (`mem`/`tools` on disk inside workdir), leaving external logs, vector stores, and SaaS calls untouched. Record **Chandy–Lamport consistent-cut manifests** $M(r) \in \prod_i H_i$ across `(mem, tools, \theta, \pi)` only for verified runs $r \in T$ (avoiding untested chimera rollbacks and uncached replay of external calls), classify tool effects monotonically (`local-reversible` $\sqsubset$ `compensable` [pre-registered saga inverse + idempotency key] $\sqsubset$ `irreversible` [human/gate approval prior to first invocation]), and derive `learn`-mode sandbox profiles strictly from verified manifests in $T$ with pinned tool content digests.

---

## Quantitative Reference Profile (`arXiv:2612.20339`, Linux `7.2.12` / `Landlock ABI 10`)

| Dimension | `Check-Then-Continue` / Container Baseline | `Sandlock` (`Copy + Act on Behalf`) | Operational Caveat |
| :--- | :--- | :--- | :--- |
| **Racing `connect` (`100,000` trials)** | `25,108 / 100,000` forbidden connects (`49%` of `51,133` approved) | **`0 / 100,000`** (`50,680` approved, all `127.0.0.1`) | Requires `pidfd_getfd` + supervisor `connect`/`sendto`/`sendmsg`/`bind`. |
| **Racing `execve` — thread / multi-thread peer (`6,000` trials)** | `715 / 3,000` (thread) + `783 / 3,000` (`MAP_SHARED` w/ idle sibling) | **`0 / 6,000`** (`761` mutations caught post-freeze) | Requires `PTRACE_SEIZE` + `PTRACE_INTERRUPT`; fails closed (`EPERM`) if `ptrace` blocked. |
| **Racing `execve` — single-thread `MAP_SHARED` peer (`3,000` trials)** | `739 / 3,000` forbidden executions | **`358 / 3,000` (`23.5%`)** if released on `de_thread` $\to$ **hold until `PTRACE_EVENT_EXEC`** | `de_thread` returns immediately with `0` sibling threads before kernel finishes copying `argv`. |
| **Sandbox cold startup (`/usr/bin/true`)** | `191 ms` median (`docker run --rm alpine true`, $n = 30$) | **`1.62 ms` median** (`1.98 ms` p99; `1.27 ms` without supervisor; `118x` faster) | Native baseline `0.13 ms`; per-syscall Python callback adds `27–59 µs`. |
| **Mid-run revocation (`restrict` + `deny_path`)** | N/A | **`89 µs`** (`0` new `connect`/`open`), **but `1,000/1,000` open-socket RTs succeed** | Prospective only on Linux FDs; must close sockets/proxy streams or respawn worker. |

---

## When NOT to Use

- **Hostile kernel-exploit or hardware side-channel multi-tenancy**: Like all process sandboxes sharing one host Linux kernel (`Landlock` + `seccomp`), `Sandlock` does not isolate against kernel `0`-day privilege escalation, `/proc` timing side channels, or GPU memory leakage — wrap inside a hardware VM / `Firecracker` / `Kata` microVM boundary when running adversarial untrusted tenants.
- **Composite multi-hop information-flow tracking across controller-wired IPC**: One-process confinement enforces per-worker authority envelopes $\mathit{Eff}(\pi_0 \sqcup \Gamma_0)$ without tracking multi-hop provenance taint across orchestrator message buses; pair with [`syscall-inferred-stateful-ifc-monitoring`](../syscall-inferred-stateful-ifc-monitoring/SKILL.md) (`Tether`) or call-scoped delegation labels when untrusted outputs flow between workers.
- **Fine-grained selective rollback of interleaved multi-turn file/context edits**: Workdir COW staging commits or aborts an entire subprocess run (`all-or-nothing` tree hash restoration); when valid unrelated tool calls interleave with faulty edits across a multi-turn coding session, pair with [`dependency-guided-filesystem-context-rollback`](../dependency-guided-filesystem-context-rollback/SKILL.md) (`Lancet`).

## Related Skills & Rules

- [`syscall-inferred-stateful-ifc-monitoring`](../syscall-inferred-stateful-ifc-monitoring/SKILL.md) — `Tether` (`arXiv:2611.25599`) speculative `OverlayFS` + `strace` post-hoc trace inference vs. `Sandlock` inline pre-effect `pidfd_getfd`/`NOTIF_ADDFD` containment.
- [`vault-mediated-credential-injection`](../vault-mediated-credential-injection/SKILL.md) — Origin-bound vault credential injection (`arXiv:2609.33371`), extended here with `replace`-mode proxy header overwriting against confused-deputy uploads.
- [`auth-revocation-quiescence`](../auth-revocation-quiescence/SKILL.md) — Mid-execution revocation quiescence (`arXiv:2609.21284`) complementing `Sandlock`'s prospective-FD revocation analysis.
- [`dependency-guided-filesystem-context-rollback`](../dependency-guided-filesystem-context-rollback/SKILL.md) — `Lancet` (`arXiv:2612.19986`) selective forward-closure rollback across interleaved multi-turn coding trajectories.
- Governing rules: [`agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) and [`recursive-improvement.md`](../../rules/recursive-improvement.md).
