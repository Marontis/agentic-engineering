---
name: process-bound-mcp-sql-privilege-ceiling
description: >
  Enforce deployment-defined SQL operation-class privilege ceilings (`READONLY`, `WRITE`, `ADMIN`)
  on unmodified database-backed MCP server processes at the host kernel socket-send boundary using
  `TGID`-keyed process attribution with synchronous exit tombstoning, staged `O(1)` socket/protocol
  mediation, and bounded `512`-byte wire-frame SQL prefix classification with fail-closed defaults.
source: "arXiv:2611.35948"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Process-Bound SQL Operation-Class Privilege Ceilings for Database MCP Servers

## When to Use

Use this procedure when deploying or confining **database-backed Model Context Protocol (MCP) servers** (or local SQL tool-execution daemons in Python, Node.js, Go, or compiled runtimes) where:
- One or more MCP server processes connect to relational databases (`PostgreSQL`, `Supabase`, `MySQL`) using **over-provisioned or shared long-lived credentials** (`service-role` keys, shared microservice connection strings, or inherited root/admin secrets), collapsing distinct server roles (`analytics` vs. `ingestion` vs. `migration`) into a single database principal.
- Third-party or legacy MCP servers expose generic `query` / `execute_sql` tools without source-code modification access, so indirect prompt injection, poisoned RAG context, model hallucination, or server compromise can emit out-of-role SQL (`DROP`, `TRUNCATE`, `DELETE`, `UPDATE`) over an already-authenticated database socket.
- You need an **out-of-process, microsecond-scale host containment boundary** (`+28 μs` mean query latency) whose effective authority intersects cleanly with existing database RBAC and row-level security (`Effective Authority = Process Ceiling ∩ Database Grants`).

**Do NOT use when:**
- Every MCP server runs on managed cloud infrastructure where **dedicated, per-service least-privilege IAM roles** can be provisioned directly on the database without shared credentials (`"DO: Enforce Workload Identity Federation for tool database and API access"` in [`../../rules/adk-security-and-evaluation.md`](../../rules/adk-security-and-evaluation.md))—though host-bound process ceilings still add defense in depth against IAM misconfiguration.
- You need **row-level, column-level, or cross-tenant `BOLA`/`IDOR` ownership checks within an allowed `SELECT` or `WRITE` class** (for example, stopping a `READONLY` server from reading another user's rows): process ceilings govern coarse operation classes (`READONLY ≺ WRITE ≺ ADMIN`), so enforce fine-grained tuple ownership via database Row-Level Security (`RLS`) or deterministic read-only join proxies ([`fact-grounded-access-control-proxy`](../fact-grounded-access-control-proxy/SKILL.md)).
- Database connections between the MCP server and remote managed databases are **TLS-encrypted inside user space without local TLS termination or `uprobe` (`SSL_write`) hooks**: socket-level `security_socket_sendmsg` inspection sees ciphertext rather than plaintext SQL wire frames and will fall through uninspected (`See Environment Caveats & Failure Modes`).

## Core Insight

Across **`254` public SQL-backed MCP server repositories** (`93.4%` of the `272` SQL servers identified among `10,862` MCP ecosystem records in `MAP`, `arXiv:2611.35948`), **`81.5%` (`207 / 254`) request database privileges in their setup documentation exceeding the SQL operation classes present in their code**—including **`47` (`18.5%`)** that explicitly request `root`, `superuser`, or `ALL PRIVILEGES` even though **`31` of those `47` contain only `SELECT` and `INSERT` statements** (one recommends superuser access solely to read `3` metadata tables)—while **`18.1%` (`46 / 254`) expose hardcoded credentials** (`252` embedded passwords and `83` full connection strings).

Conventional boundaries each miss one of three required properties under shared or over-scoped credentials (`Table I`): the **MCP protocol layer** lacks authoritative local process attribution, concrete emitted SQL visibility, and post-server blocking; **in-process wrappers** share the untrusted server's memory space; **database proxies and engines** see SQL and block externally, but cannot tell *which local MCP server process* emitted a query on a shared database account; and **classic host MAC (`SELinux`, `AppArmor`)** attributes processes and blocks sockets, but cannot distinguish `SELECT` from `DROP TABLE` on an allowed database socket.

**`MAP`** closes this gap at the Linux kernel `security_socket_sendmsg` LSM boundary by joining deployment-bound `TGID` privilege ceilings with staged `O(1)` socket filtering and bounded `512`-byte wire-frame SQL prefix classification (`Allow(p, m) ⇔ C(m) ⪯ P(p)`). Evaluated across **`2,000` controlled queries** (`1,000` MySQL `COM_QUERY` + `1,000` PostgreSQL simple-query across all `3 × 8` ceiling-by-operation combinations) and **`123` unmodified operational MCP servers** (Python, Node.js, Go—including `33` operational `root`/`superuser`-requesting servers [`22` capped to `WRITE`, `11` `ADMIN`] and `31` operational hardcoded-credential servers), `MAP` preserved **`100%` of legitimate in-role queries**, blocked **`100%` of out-of-role `WRITE`/`ADMIN` escalations before database receipt** (`0` database audit-log entries on denied sends, even under active `root` credentials), consumed **`10.46 MiB` total RAM** (`2.36 MiB` kernel maps + `8.1 MiB` userspace daemon), added **`+28 μs` (`+4.4%`, `632 → 660 μs`) mean query latency** (`+51 μs` / `+5.0%` at `P90` [`1,031 → 1,082 μs`], `+179 μs` / `+14.7%` at `P95` [`1,218 → 1,397 μs`], `+725 μs` / `+39.6%` at `P99` [`1,833 → 2,558 μs`]; *manuscript verification note: `§VI-D` prose states median latency rises `+1.5%`, whereas `Fig. 5` in the PDF prints `P50 = 515 μs` on `Baseline` vs. `507 μs` on `With MAP`—an `8 μs` / `1.55%` inverted label pair*), and reduced median throughput by **`13.6%` (`1,418 → 1,225` QPS; mean `1,404 → 1,212` QPS, `-13.7%`)**.

## Step-by-Step Procedure

### Step 1: Derive Minimal Covering Operation-Class Ceilings per MCP Service

1. **Map each MCP server's legitimate functionality onto the three-level privilege lattice** $\mathcal{L} = \{\texttt{READONLY} \prec \texttt{WRITE} \prec \texttt{ADMIN}\}$:
   - **`READONLY` (Level 0)**: `SELECT` only (analytics, reporting, schema/metadata lookup, RAG SQL readers).
   - **`WRITE` (Level 1)**: Adds `INSERT`, `UPDATE`, `DELETE` (CRUD workflow tools, ticket/state ingestion, memory writers—`22 / 33` operational `superuser`-requesting MCP servers in `MAP` needed at most `WRITE`).
   - **`ADMIN` (Level 2)**: Adds `CREATE`, `DROP`, `ALTER`, `TRUNCATE` (dedicated migration or provisioning tools only).
2. **Define deployment process selectors outside the server's write scope**: Pair each service definition with a deterministic selector tuple `(executable_path, argv_pattern, uid, parent_process_relation)` -> `ceiling`, managed exclusively by a privileged host policy daemon (`"DON'T: Let the agent modify its own interception rules"` in [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md)). If automated tooling proposes selector or ceiling updates, gate every policy change through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).
3. **Eliminate embedded secrets in parallel**: Scan server configs and source repositories for hardcoded connection strings (`18.1%` prevalence) and route credentials through host secret injection ([`vault-mediated-credential-injection`](../vault-mediated-credential-injection/SKILL.md)), while treating the process ceiling as an independent second lock if a credential is shared or leaked.

### Step 2: Anchor Lifecycle-Safe Process Attribution by `TGID` with Exit Tombstoning

Maintain a kernel-resident `Process Map` synchronized by the userspace policy daemon across service startups, worker spawns, and exits:
1. **Key records by Thread Group ID (`TGID`), not per-thread `PID`**: Store `(tgid, ceiling, valid_bit, policy_version)` keyed by `TGID` so database queries emitted from `Node.js` libuv workers, `Python` thread pools, or `Go` runtime threads inherit the server's ceiling automatically in `O(1)` without per-thread enrollment.
2. **Isolate `fork` / `execve` children**: Do *not* copy parent `Process Map` entries blindly across `fork` (which creates a new `TGID`); evaluate configured selectors on `execve` (and scan already-running processes at daemon startup) so helper subprocesses receive only their matched policy.
3. **Tombstone immediately on process exit to defeat PID recycling (`Valid = False`)**: Because OS kernels recycle exited PIDs/TGIDs before asynchronous userspace map cleanup completes, hook process exit in kernel space to **synchronously flip `Valid = False` in place** before deferred deletion. Treat `Valid == False` entries as untracked on send lookups (and invalidate any cached socket entries consulting that `TGID`), overwriting the tombstone with a bumped monotonic `policy_version` only when a newly enrolled MCP service legitimately claims that `TGID`.

### Step 3: Filter Unrelated Host I/O via Staged `O(1)` Predicates (`Mediation Accelerator`)

Attach enforcement to the synchronous kernel socket-send hook (e.g., Linux `LSM` `security_socket_sendmsg`) so denials abort transmission **before bytes enter the kernel socket send buffer**, and short-circuit non-database traffic through four ordered fast gates before touching payload bytes:
1. **Process Predicate**: Lookup `TGID` in `Process Map`; if absent or `Valid == False`, return `Allow` immediately (`O(1)` hash lookup).
2. **Database-Socket Cache Predicate**: At `connect` time, record `(tgid, fd) -> db_protocol` in a kernel socket hash map whenever a tracked process connects to a configured database IP/port endpoint (and evict on `close`). On `sendmsg`, if `(tgid, fd)` is absent or references an invalidated `TGID`, return `Allow`—keeping `stdio` JSON-RPC streams, logs, files, pipes, and HTTP API calls completely off the SQL parser path.
3. **Bounded-Size Predicate**: Reject buffers smaller than the minimum wire-protocol header from SQL decoding and cap inspection length.
4. **Wire-Protocol Query-Frame Decoder**: Validate protocol header lengths and frame tags (`MySQL` `COM_QUERY` command byte `0x03`; `PostgreSQL` simple-query `'Q'` frontend message) to locate the exact start offset of the SQL payload before invoking the classifier.

### Step 4: Classify Bounded SQL Prefixes with a Fail-Closed `ADMIN` Default

1. **Copy a bounded prefix into per-CPU scratch memory**: Use safe bounded user-memory reads (`bpf_probe_read_user` capped at **`512` bytes** into a per-CPU array map) so variable-length queries satisfy kernel eBPF verifier bounds without blowing the eBPF stack or contending across cores.
2. **Normalize and classify leading SQL keywords in fixed-iteration loops**:
   - Strip leading ASCII whitespace (and any leading SQL comments if enabled in your dialect) and fold ASCII case insensitively.
   - Map `SELECT` $\to$ `READONLY`; `INSERT`, `UPDATE`, `DELETE` $\to$ `WRITE`; `CREATE`, `DROP`, `ALTER`, `TRUNCATE` $\to$ `ADMIN`.
   - **Fail closed to `ADMIN` on unrecognized keywords**: Assign **`ADMIN`** to **any** decoded query frame whose leading keyword is outside `{SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, ALTER, TRUNCATE}` (such as `WITH`, `COPY`, `GRANT`, `CALL`, `DO`, `SET`, `VACUUM`, or dialect extensions) so a `READONLY` or `WRITE` process can never bypass enforcement via unlisted SQL verbs.
3. **Verify in `Audit Mode`, then enforce synchronously**:
   - Launch new or updated MCP servers in **`audit-only` mode** first, streaming `(tgid, db_endpoint, protocol, derived_class, would_deny, policy_version)` events via a kernel ring buffer (`73.4%` of eBPF cycles go to filtering + ring-buffer logging) to confirm legitimate workflows never exceed the assigned ceiling.
   - Switch to **synchronous enforcement**: whenever `C(m) ⋠ ceiling`, return a synchronous send error from `security_socket_sendmsg` so **zero disallowed packets reach the database wire or database audit log**, while permitted queries proceed under native database RBAC/RLS.

## Environment Caveats

- **Linux Kernel `eBPF` + `BPF-LSM` Requirement**: Zero-round-trip `security_socket_sendmsg` mediation requires Linux (`>= 5.7` / tested on `Ubuntu 24.04`, kernel `6.8.0` with `BPF-LSM` enabled). On macOS/Windows hosts, run MCP servers inside a Linux container/VM with `BPF-LSM` enabled on the guest kernel, or enforce equivalent process-attributed proxy listeners via per-container Unix domain sockets.
- **Plaintext Wire Visibility vs. Client-Side TLS**: Socket-layer `sendmsg` inspection requires plaintext `MySQL` / `PostgreSQL` wire frames at the socket boundary (standard for co-hosted local TCP/Unix-socket databases or VPC sidecar proxies). If the MCP server negotiates TLS directly inside user space (`libpq` `sslmode=require`, `mysql2` SSL), attach `uprobe` enforcement at the TLS library cleartext boundary (`SSL_write` / Go `crypto/tls`) or terminate TLS at a local host socket proxy per `TGID`.
- **Throughput Headroom Sizing**: While mean latency rises by only `+28 μs` (`+4.4%`), per-send map lookups and ring-buffer audit logging reduce sustained median QPS by **`13.6%`** (`1,418 → 1,225` QPS) and add `+725 μs` (`+39.6%`) at `P99`; size high-QPS analytics pools accordingly and sample/coalesce benign `Allow` audit events if ring-buffer contention dominates tail latency.

## Failure Modes

- **Extended-Query / Prepared-Statement Fallthrough (`¬DecodeSupportedMessage → Allow`)**: In `MAP`'s `Algorithm 1`, wire frames outside decoded message types pass through to native database controls. If an ORM or driver uses **PostgreSQL Extended Query protocol (`Parse` `'P'` / `Bind` `'B'` / `Execute` `'E'`)** or **MySQL prepared statements (`COM_STMT_PREPARE` `0x16`)** while the decoder only inspects simple-query frames, out-of-role prepared statements will bypass the ceiling! Either implement `Parse` / `COM_STMT_PREPARE` frame decoders or fail closed (`Deny`) on unrecognized query-capable command tags to database sockets.
- **Multi-Statement Semicolon Batching (`SELECT 1; DROP TABLE users;`)**: A classifier that inspects only the *first* leading SQL keyword within the `512`-byte prefix will classify `SELECT 1; DROP TABLE users;` as `READONLY` if multi-statement queries are enabled (`CLIENT_MULTI_STATEMENTS` in MySQL or stacked simple queries in PostgreSQL `'Q'` frames). Scan the full query buffer for unquoted `;` statement separators (rejecting multi-statement sends from non-`ADMIN` processes) and ensure queries exceeding `512` bytes cannot hide secondary statements past the prefix window.
- **Side-Effecting `SELECT` Functions (`SELECT pg_terminate_backend(...)` / Stored Procedures)**: Calling administrative or mutative functions inside a `SELECT` wrapper satisfies a syntactic `READONLY` keyword check; revoke `EXECUTE` on administrative/write stored functions at the database role layer (`Effective Authority = Ceiling ∩ DB Grants`).
- **Leading SQL Comments Pushing Keywords Past `512` Bytes**: Padding `/* ... >512 bytes ... */ SELECT ...` pushes the keyword past the `512`-byte `bpf_probe_read_user` window—which **safely fails closed to `ADMIN`** (causing benign `READONLY`/`WRITE` false blocks if ORM comment headers like `Sqlalchemy` / `Prisma` trace tags exceed `512` bytes; keep trace comments trailing or compact).

## Cross-References

- **Rules**:
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DON'T: Use application-layer tripwires or PID signals as the containment boundary for a rogue agent"`, `"DON'T: Let API credentials enter model context or agent-visible state"`, `"DO: Enforce external access control via read-only database-join fact reconstruction and reserve LLM inspection for response-path leakage"`, and `"DO: Harden MCP servers, clients, and SDKs against shell interpolation, post-normalization path traversal, and local HTTP DNS rebinding"`
  - [`../../rules/adk-security-and-evaluation.md`](../../rules/adk-security-and-evaluation.md) — `"DO: Enforce Workload Identity Federation for tool database and API access"` and `"DO: Redact PII in tool inputs and outputs with Sensitive Data Protection (SDP)"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`
- **Spec Templates**:
  - [`../../specs/agent-sandbox.spec.md`](../../specs/agent-sandbox.spec.md) — Kernel/syscall enforcement boundaries and pre-transmission blocking
  - [`../../specs/nextjs-public-agent-app.spec.md`](../../specs/nextjs-public-agent-app.spec.md) — Multi-hop MCP credential scoping and backend database containment
- **Related Skills**:
  - [`mcp-zero-trust-tool-authorization`](../mcp-zero-trust-tool-authorization/SKILL.md) — Upstream HTTP MCP `list_tools` + `call_tool` caller RBAC (`arXiv:2609.22573`)
  - [`vault-mediated-credential-injection`](../vault-mediated-credential-injection/SKILL.md) — Keeping API/DB secrets out of agent context via boundary injection (`arXiv:2609.33371`)
  - [`fact-grounded-access-control-proxy`](../fact-grounded-access-control-proxy/SKILL.md) — Fine-grained `BOLA`/`IDOR` tuple ownership verification via read-only DB joins (`BACGuard`, `arXiv:2611.10157`)
  - [`syscall-inferred-stateful-ifc-monitoring`](../syscall-inferred-stateful-ifc-monitoring/SKILL.md) — Speculative `OverlayFS` + `strace` stateful IFC for general shell commands (`Tether`, `arXiv:2611.25599`)
  - [`germline-isolated-tool-execution`](../germline-isolated-tool-execution/SKILL.md) — Pre-fork germline isolation and destination splitting across MCP calls (`arXiv:2611.06585`)
  - [`receipt-bound-mcp-prose-supervision`](../receipt-bound-mcp-prose-supervision/SKILL.md) — Out-of-process MCP wire receipt proxying and SQLite write provenance gating (`arXiv:2611.27095`)
  - [`schema-derived-write-integrity-gate`](../schema-derived-write-integrity-gate/SKILL.md) — Deterministic tool-schema polarity and write-argument commitment (`CapLite`, `arXiv:2611.17115`)
- **Research Briefs**:
  - [`../../research-briefs/tracing-mcp-security-vulnerabilities-dataset.md`](../../research-briefs/tracing-mcp-security-vulnerabilities-dataset.md) — MCP server, client, and SDK CVE root-cause breakdown (`arXiv:2611.11104`)
  - [`../../research-briefs/agent-mediated-web-vulnerability-surface.md`](../../research-briefs/agent-mediated-web-vulnerability-surface.md) — Why `91%` of backend flaws remain exploitable behind workflow MCP tools (`Vela`, `arXiv:2610.35541`)
  - [`../../research-briefs/role-scoped-progressive-skill-discovery.md`](../../research-briefs/role-scoped-progressive-skill-discovery.md) — Why upstream tool hiding and role prompts cannot substitute for downstream enforcement
  - [`../../research-briefs/sdc-mcp-dry-run-gateway.md`](../../research-briefs/sdc-mcp-dry-run-gateway.md) — Read-only MCP resource projection and dry-run mutation gating (`arXiv:2609.31358`)

## Sources

- Ma, B., Dai, X., Xu, M., Li, J., & Zhang, Y. (2026). *MAP: Remapping Runtime Intent in Database-Backed Model Context Protocol (MCP) Servers*. `arXiv:2611.35948` (`src:2611-35948v1`).
