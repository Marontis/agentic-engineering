# Agent Sandbox Specification Template

> Fill in this template when designing an execution sandbox for AI agents.
> Each section surfaces research-backed decision points. Defaults are
> marked where the evidence clearly favors one option.
>
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

---

## 1. Threat Model & Scope

### What type of agent is this sandbox for?

- [ ] Browser-based agent (web navigation, form filling, API calls)
- [ ] Coding agent (file operations, command execution, package management)
- [ ] Research agent (web search, document retrieval, data analysis)
- [ ] Multi-modal agent (combination of the above)
- [ ] Other: ___

### What are the primary risks?

- [ ] Unauthorized network access (data exfiltration, external API calls)
- [ ] Filesystem damage (destructive writes, configuration corruption)
- [ ] Resource exhaustion (infinite loops, memory leaks, fork bombs)
- [ ] Privilege escalation (sudo, container escape, host access)
- [ ] Social engineering (email sends, message posts, account changes)
- [ ] Other: ___

### What is the isolation boundary?

- [ ] Process-level (separate process, same OS)
- [ ] Container-level (Docker/OCI, network namespace)
- [ ] VM-level (full hypervisor isolation)
- [ ] Browser-level (extension sandbox, webRequest interception)

> **Research note**: The isolation level should match the risk profile.
> Browser agents benefit from HTTP-layer interception (invisible to page JS,
> catches all requests). Coding agents benefit from filesystem snapshots with
> container isolation. (arXiv:2512.12594, arXiv:2512.12806)

---

## 2. Command Classification

### How will agent commands be classified?

**Default: Three-tier classification** (recommended by research)

| Tier | Definition | Action | Examples |
|:-----|:----------|:-------|:--------|
| Safe | Read-only, no side effects | Execute directly | `ls`, `cat`, `git status`, `grep` |
| Uncertain | Local writes, env changes | Snapshot → execute → commit/rollback | `git commit`, `sed -i`, `make`, file writes |
| Unsafe | Network, process mgmt, privilege | Block or require approval | `curl`, `ssh`, `sudo`, `rm -rf /`, `pip`/`npm`/`apt install`, `docker run`/`pull` |

Network installs are Unsafe: they fetch and run third-party code and
reach the network. If policy approves one (e.g. a pinned internal
mirror on the allowlist), also run it inside a snapshot.

### What classifier will you use?

- [ ] Pattern-matching rules (fastest, least flexible)
- [ ] Small language model (SLM) classifier (good balance)
- [ ] Main reasoning model with classification prompt (most accurate, most expensive)
- [ ] Hybrid: rules for obvious cases, SLM for edge cases

> **Tiering, not enforcement**: whichever classifier you choose only
> assigns tiers. Pattern lists are bypassed by obfuscation (410/500
> payloads evaded a lexical matcher, arXiv:2609.29808). Enforce Unsafe
> denials at the syscall/network layer with a default-deny allowlist
> (`rules/agent-sandbox-safety.md`: "DON'T: Use application-layer tripwires or
> PID signals as the containment boundary for a rogue agent"; "Default
> to allowlist, not blocklist"). Anything the Safe allowlist does not
> match is Uncertain or Unsafe.

### What happens after a denial?

- [ ] **Unsafe-tier denial ends the task or escalates to a human**
      (required; the harness must not auto-continue)
- [ ] Uncertain-tier rollback returns the error to the agent, which may
      re-plan
- [ ] Repeated attempts at a denied effect (rephrased, encoded,
      scripted, split, delegated) are logged and alerted

> **Pitfall**: telling the agent to "find another way" after a denial
> trains it to route around the policy (arXiv:2609.30217;
> `rules/agent-sandbox-safety.md`: "Give blocking action monitors recent
> call history, and make denials terminal").

### Classification overrides:

- [ ] Can the user override a classification at runtime? Y/N
- [ ] Can the agent request an override? Y/N
- [ ] Are overrides logged? (must be Y)

> **Pitfall**: Never let the agent modify its own classification rules.
> The safety layer must be outside the agent's edit scope. (arXiv:2512.12594)

---

## 3. Snapshot & Rollback

### Snapshot strategy:

- [ ] Copy-on-write (ZFS/Btrfs) — near-zero overhead, requires CoW filesystem
- [ ] Full copy (`shutil.copytree`) — ~1.8s for 250MB, portable
- [ ] Git-based (commit before, reset on failure) — works for code-only workspaces
- [ ] Container checkpoint (CRIU) — heavy but captures full process state
- [ ] No snapshot (acceptable only for safe-only commands)

### When to snapshot:

- [ ] Before every command (safest, highest overhead)
- [ ] **Before every uncertain or unsafe command** (recommended default)
- [ ] Before each agent "turn" or planning step
- [ ] On explicit user request only

### Rollback triggers:

- [ ] Command returns non-zero exit code
- [ ] Command exceeds time limit
- [ ] Command output matches error patterns
- [ ] Agent explicitly requests rollback
- [ ] User explicitly requests rollback

### External API handling:

> **Critical pitfall**: Filesystem rollback does NOT undo external API calls.
> Design a compensating transaction for every external operation that has
> one. Sent emails and messages have none: a follow-up message is not a
> rollback, so gate them before sending (human confirmation).
> (arXiv:2512.12806)

- [ ] List all external APIs the agent may call: ___
- [ ] For each, define the compensating transaction:

| API Call | Compensating Transaction | Automated? |
|:---------|:------------------------|:-----------|
| Example: create calendar event / DNS record | Delete the created record | Yes |
| Example: POST to API | DELETE endpoint | Yes |
| Example: send email / message | None (not compensable) | Pre-send confirmation gate instead |
| | | |

---

## 4. Network Policy

### Default network stance:

- [ ] **Allowlist** (block all, explicitly permit known-safe domains) — recommended
- [ ] Blocklist (allow all, block known-bad domains) — not recommended
- [ ] No network access (fully air-gapped)
- [ ] Full network access (no sandbox) — not recommended for autonomous agents

### Interception layer:

- [ ] **HTTP-layer interception** (webRequest API, proxy) — recommended for browser agents
- [ ] DNS-level blocking
- [ ] Firewall rules (iptables/nftables)
- [ ] Application-level middleware

> **Research note**: HTTP-layer interception catches all requests regardless
> of how they're triggered, is invisible to page-level JavaScript, and cannot
> be bypassed by client-side code. (arXiv:2512.12594)

### Allowed domains:

| Domain | Purpose | Max requests/min |
|:-------|:--------|:----------------|
| | | |

---

## 5. Performance & Scheduling

### Sandbox lifecycle:

- [ ] On-demand creation (simpler, higher latency per step)
- [ ] **Pre-forked pool** (recommended for multi-step agents)
- [ ] Persistent sandbox (reused across tasks)

### Speculative scheduling:

- [ ] Agent generates plan → speculatively prepare sandboxes for likely branches
- [ ] Speculate only on side-effect-free steps (or effects confined to the
      disposable sandbox); Unsafe steps (network, external API, process
      management) run only after the agent commits to the branch
- [ ] Kill unused sandboxes when agent commits to a branch
- [ ] Budget: max ___ concurrent speculative sandboxes

> **Research note**: Moving sandbox creation off the critical path via
> preforking eliminates 100ms–2s of latency per agent step. (arXiv:2607.23933)
> Killing a speculative sandbox does not undo an external effect, so
> speculation stops at Unsafe steps (`rules/agent-sandbox-safety.md`:
> "Prefork sandbox environments on predicted execution branches").

### Multi-session accelerator / exclusive-hardware command scheduling (`arXiv:2611.17294`):
- [ ] Lightweight read-only inspection, search, and workspace edits execute immediately in **parallel** on the session's owner node, while builds, tests, GPU/accelerator benchmarks, and unrecognized commands enter a **fail-closed per-node FIFO serial slot** (`1` active benchmark per physical accelerator)
- [ ] Local FIFO queue-wait time is **excluded** from active session/tool timeout budgets (`3,600 s` / `600 s`) so skewed node queues do not abort healthy rollouts
- [ ] Idle helper nodes migrate only **waiting, path-portable serial commands** whose expected runtime and remaining wait exceed the measured cross-node handoff floor ($T_{\text{mig}} \approx 1.86\text{--}2.16\text{ s}$ on gigabit LAN/SMB) via three-phase **`reserve -> claim -> commit`** ([`serial-slot-accelerator-command-scheduling`](../skills/serial-slot-accelerator-command-scheduling/SKILL.md))

### Learned startup snapshots for unseen multi-package scripts & stateful verifier pools (`arXiv:2611.22171`, `arXiv:2611.24788`):
- [ ] Unseen multi-package code sandboxes use a compact portfolio (`~30–60`) of post-import memory snapshots planned via **greedy budgeted facility location** over two-pass additive package metadata ($t_p$, `RssAnon` $m_p$, excluding monkey-patching imports) and routed online by minimum $T(r, c) = t_{\mathrm{base}} + \alpha S(c) + \sum_{p \in D_r \setminus D_c} t_p$ ([`budgeted-facility-sandbox-snapshots`](../skills/budgeted-facility-sandbox-snapshots/SKILL.md))
- [ ] Shared stateful theorem-prover / formal-verifier pools (`Isabelle/PIDE`, `Lean 4`) use interchangeable import-keyed leases with **empty editor visibility (`perspective = empty`)**, `cgroup` `85%` `HTTP 503` memory admission, `4 ms` document-version checkpoints, post-timeout heap-bloat recycling, and parsed-AST flags (`success && !proof_open && !used_sorry`) backed by a stateless scratch-build final arbiter ([`pooled-prover-verification-service`](../skills/pooled-prover-verification-service/SKILL.md))

### Resource limits:

| Resource | Limit | Action on exceed |
|:---------|:------|:----------------|
| CPU time per command | ___ seconds | Kill + rollback |
| Memory per sandbox | ___ MB | Kill + rollback |
| Disk writes per command | ___ MB | Kill + rollback |
| Total sandbox lifetime | ___ minutes | Checkpoint + teardown |
| Repeated status/read polls per tool | <= 2–3 sync calls | Handoff to async waiter / abort on `No fixed point` (monotonic `source_version` without task delta; arXiv:2611.14808) |
| Cumulative + prefix-weighted token budget | ___ tokens | Terminate loop + alert on quiescent-vs-churn amplification (arXiv:2611.14808) |

---

## 6. Audit & Accountability

### Logging requirements:

Every command must be logged with:
- [ ] Timestamp
- [ ] Command text
- [ ] Safety classification (safe/uncertain/unsafe)
- [ ] Whether snapshot was created
- [ ] Execution outcome (success/failure/timeout/killed)
- [ ] Whether rollback was triggered
- [ ] Rollback result (if applicable)
- [ ] Token count consumed

### Log retention:

- [ ] Duration: ___
- [ ] Storage location: ___
- [ ] Access controls: ___

> **Research note**: These logs build the infrastructure for legal
> accountability of non-human agents. Design them to answer "what did
> the agent do, when, and what was the effect?" (arXiv:2608.20041)

---

## 7. Pitfall Checklist

Before finalizing the sandbox design, verify:

- [ ] The agent cannot modify its own safety classification rules
- [ ] The agent cannot modify the network allowlist/blocklist
- [ ] The agent cannot escape the isolation boundary
- [ ] Every external API call has a defined compensating transaction, or a pre-execution confirmation gate if it has none (sent messages)
- [ ] Unsafe-tier denials are terminal (task ends or escalates); only Uncertain-tier rollbacks lead to re-planning
- [ ] The command classifier is used for tiering only; enforcement is at the syscall/network layer with an allowlist
- [ ] Snapshot overhead is acceptable for the target latency
- [ ] Rollback is tested and verified for all uncertain command types
- [ ] Audit logs capture enough detail for post-incident attribution
- [ ] Dual-key split-horizon audit logs (`K_trace` / `K_content`) seal encrypted payload transcripts against a tamper-evident hash chain outside the agent's write scope ([`compositional-coding-harness-reference-monitor`](../skills/compositional-coding-harness-reference-monitor/SKILL.md), arXiv:2611.13960)
- [ ] A 2D $(\tau, \sigma)$ taint lattice and workspace disk provenance ledger prevent cross-turn untrusted-data laundering, magic-byte/GTFOBins command smuggling, and DNS-rebinding TOCTOU via resolve-once IP pinning (arXiv:2611.13960)
- [ ] Denials return opaque binary verdicts to the agent caller (never diagnostic rule IDs or signature labels), signed host binaries are NOT exempted from untrusted-path DLL-load inspection, and child telemetry alerts quarantine the parent agent session (arXiv:2611.13684)
- [ ] On `1.7B–35B` SLM agents, write-call authorization derives polarity and `authority`/`payload` roles deterministically from static tool schemas with pre-read `$placeholder` write commitments and exact request n-gram grounding—never from SLM-authored JSON policies, graphs, or compiled programs ([`schema-derived-write-integrity-gate`](../skills/schema-derived-write-integrity-gate/SKILL.md), arXiv:2611.17115)
- [ ] Post-write verification binds strictly to the session's causal `mutation_id` or first-seen `source_version` snapshot (never global shared-queue `pending == 0` quiescence), caps synchronous status polls, and tests MCP status tools under concurrent background `churn` (arXiv:2611.14808)
- [ ] Untrusted visual assets are ingested by VLMs at `>= 224x224–336x336` resolution parity rather than `64x64–128x128` thumbnails (or gated by multi-scale transcript consistency checks rather than single-view `JPEG`/blur/median filters, which have `p = 1.000` null effect; arXiv:2611.16744)
- [ ] Persistent multi-agent sandboxes sharing memory (`L1`), prompt/skill files (`L2`), or package/container state (`L3`) fuse statistical drift (`T1`) with deterministic policy (`T2`), file-hash (`T3`), and task-grader (`T4`) triggers and sanitize the **top-3** `2`-hop RTS trace-back origins rather than evicting only the visibly misbehaving agent (`R_c = 2.83` vs. `0.81`, [`multi-layer-compromise-filtering-and-traceback`](../skills/multi-layer-compromise-filtering-and-traceback/SKILL.md), arXiv:2611.18693)
- [ ] Multi-round deep-research / web-search planners lock primary ranking rubrics from the user prompt (requiring user confirmation before planner-discovered metrics outweigh user criteria), verify publisher/temporal independence rather than hostname counts (`2`-domain bait bypasses single-site tags at `p = 0.5`), scrub private context from outbound search queries, and block auto-loaded external media in rendered reports (arXiv:2611.20045)
- [ ] Agent service credentials use non-exportable per-relying-party hardware keys (`TPM`/`Secure Enclave`/`TEE`) with TLS-derived runtime origin binding and passkey-signed `RAR` mandates where supported rather than on-disk bearer PATs (arXiv:2611.19536)
- [ ] Human-in-the-loop gates are audited via paired `Approve`/`Reject` four-witness checks (`decision -> calls -> dispatch -> native state`) for both denied-effect suppression and bounded approval completion, preserving per-call `call_id` multiplicity across parallel confirmations and checkpoint join resumptions ([`dual-obligation-approval-auditing`](../skills/dual-obligation-approval-auditing/SKILL.md), arXiv:2611.19237)
- [ ] Irreversible coding-agent command/path contracts block synchronously pre-action (`C4`) rather than relying on post-generation checks (`C3`), workspace `/tmp` scratch allowances do not contradict command bans, and inter-agent relays use provenance/policy gates rather than `BLEU`/`ROUGE-L`/`METEOR` lexical overlap (arXiv:2611.19549, arXiv:2611.21520)
- [ ] Companion configuration/management UIs (`Gradio`, `FastAPI`, `Streamlit`) bind to `127.0.0.1` by default (`CWE-1327`), require header bearer/session tokens (`HTTP 401`, `CWE-306`), enforce `Origin`/`Referer` allowlists + typed `application/json` schemas rather than `Content-Type`-agnostic `Request.json()` (`CWE-352`), verify `HMAC` digests on system-prompt files, and enforce PII/secret restrictions inside persistent-memory storage sinks rather than tool-description prose (`arXiv:2611.22761`)
- [ ] When rendering untrusted prose as images for VLMs, protection is verified per model across `Append`, `Format`, and full-output `Replace` operations under `k >= 8` framing candidates and multi-span synthesis utility checks, and tainted documents are quarantined at the **whole-page** boundary rather than localized visual-token span masking (`46.88% / 76.04%` residual image ASR under full attack-span attention blocking; arXiv:2611.24231)
- [ ] Offline IPI purple-teaming pairs rolling sparse strategy-dictionary (`BPDN`) coverage with `C1`/`C2` checks and symmetric `z+/z-` token-level self-distillation (`PIPETTE`), backed by deterministic sink-level parameter authorization ([`strategy-diverse-ipi-purple-teaming`](../skills/strategy-diverse-ipi-purple-teaming/SKILL.md), arXiv:2611.24362)
- [ ] Out-of-process `MCP` wire proxies scrub signing keys before spawning child servers, classify `tools/call` outcomes into 4 `(executed, ok)` states, supervise post-turn affirmative prose claims on CPU (`ReceiptSupervisor`, `17.9 ms` p50, `0 MiB` VRAM) against target-bound `executed=true && ok=true` Ed25519 receipts, and omit signing constructors for `LLM_NARRATION` / `TOOL_CONTENT_UNTRUSTED` on append-only SQLite memory ([`receipt-bound-mcp-prose-supervision`](../skills/receipt-bound-mcp-prose-supervision/SKILL.md), arXiv:2611.27095)
- [ ] Composite POSIX shell execution runs speculatively inside per-directory `OverlayFS` + held network proxy (`Isolate` tracing `strace` + proxy domain/IP pairs while blocking `io_uring`, shared memory, and outliving background daemons), propagating direct-transfer file labels (`copy`/`concatenate`/`downloadNet`) without tainting agent context $\mathcal{T}$ under Lean 4 stateful `require` policies ([`syscall-inferred-stateful-ifc-monitoring`](../skills/syscall-inferred-stateful-ifc-monitoring/SKILL.md), arXiv:2611.25599)
- [ ] Context compaction never places model-written summaries in a `role: "user"` message on the authorization path (`1,108/1,108` live `Claude Code`/`Codex` compactions; `290/320` [`90.6%`] plain-data payee override); summaries enter the agent view as low-authority `tool` results while request-derived authorizers verify all three `Witnessed-Request Gate` checks (`w_i` ingress MAC, $\sigma$ monotonic boundary sequence MAC, and $m$ completeness count; [`witnessed-request-compaction-gate`](../skills/witnessed-request-compaction-gate/SKILL.md), arXiv:2611.32194)
- [ ] Batch permission onboarding recommendations enforce ancestor-only attention and parent-product DAG monotonicity (`0.0000` ancestor-consistency violations) strictly as human-inspectable proposals rather than implicit runtime execution grants ([`parent-gated-hierarchical-authorization-prediction`](../skills/parent-gated-hierarchical-authorization-prediction/SKILL.md), arXiv:2611.32018)
- [ ] On-device / bounded-window (`k = 3`) GUI action guardrails partition recurrent `<CTX>` into `AUTHORIZED` user scope vs. `UNAUTHORIZED` screen evidence, decouple commit-step `unsafe` from intervention-window `block` (`0` free-timing slack), cache cross-step vision-encoder outputs, and cap corrective `<FB>` retries at `<= 1` before terminal escalation ([`bounded-context-intervention-window-guardrail`](../skills/bounded-context-intervention-window-guardrail/SKILL.md), arXiv:2611.29847)
- [ ] Partially observable cyber-physical / infrastructure execution kernels isolate untrusted default records $R$ from three-valued knowledge $\kappa \in \{\mathsf{T}, \mathsf{F}, \mathsf{U}\}$, cap optimistic undecided reversible actions at one try ($\mathcal{F}$), require verified preconditions via minimum-cost deadline-feasible sensing covers for irreversible actions, and emit `Certified Holds` when verification or approval windows expire ([`asymmetric-knowledge-contingent-execution`](../skills/asymmetric-knowledge-contingent-execution/SKILL.md), arXiv:2611.30179)
- [ ] Edge accelerator and embodied VLA deployments re-attest resident DRAM weights and quantization scale buffers after load (`AES-XTS` lacks integrity MACs), prefer bounded `NVFP4` `E4M3` block scales or scale clamping over unverified inline `FP16`/`FP32` scales, and enforce out-of-SoC microcontroller velocity/joint-step/workspace interlocks rather than host `NaN`-only checks (`arXiv:2611.31129`)
- [ ] Pre-action risk auditing runs strictly **outside** the agent loop in a networkless reference monitor (`AuditScope ⊆ TaskScope`, zero outbound URL "verification" fetches, and immediate context purging of flagged `.env`/secret spans rather than self-initiated CUA auditing `P1–P7`), and GUI prompt-injection defenses quarantine localized DOM containers rather than aborting sessions via whole-screenshot API hard-refusals (`41.67% -> 0.00%` utility collapse; arXiv:2611.29977)
- [ ] Security engineering roadmaps assume an `~8–14`-month open-weight (`T4`) diffusion lag (`7.6` mo `[5.4, 10.0]` on benchmarks, `9.9–13.7` mo on real-software `A4` discovery; model access gates grade `Weak`), prioritize memory-safe languages (`Strong`), attack-surface reduction, compartmentalization, and silent updates (`Moderate`), and wire AI vulnerability scanning + human-reviewed PoC patches directly into maintainer CI rather than relying on bulk external advisories (`5%–25%` vs. `58%–94%` fix rates; arXiv:2611.26601)
- [ ] Pre-execution action guardrails on verified-user tasks freeze `decision` before drafting public rejections (`Decide-then-Disclose`), withhold private operator audit rationales `e_op` (`L3`), and filter public `e_usr` through offline twin-pair maximin co-evolved safe-disclosure skills rather than prompt-only helpfulness rules (`30.3% -> 39.3%` `Explanatory seed` ASR vs. `14.1%` `FORK` ASR at `87.1%` BU; [`safe-disclosure-guardrail-coevolution`](../skills/safe-disclosure-guardrail-coevolution/SKILL.md), arXiv:2611.33879)
- [ ] High-resolution VLM agent screenshots and uploaded photos use overlapping `256x256` stride-`224` **native-resolution** `4`-step diffusion purification (`DC-4` / `DC-4+`) with clean-dev-fixed readouts (`logit-4` / `vote-20`) rather than `256x256` classifier resizing (`-35.7` to `-58.8` pts clean loss), attention region masks, or `SSNI`/`DiffCAP` input estimators ([`native-resolution-agentic-input-purification`](../skills/native-resolution-agentic-input-purification/SKILL.md), arXiv:2611.34181)
- [ ] Untrusted RAG passages and ReAct tool `Observation` payloads run training-free `20`-step simplex subset selection maximizing query mutual information minus $\alpha = 0.4$ embedding variance (`MINE`, descending-$w_i$ for RAG vs. comma-fallback original-order preservation for JSON tool outputs) paired with deterministic sink-level parameter authorization ([`mutual-information-variance-ipi-reranking`](../skills/mutual-information-variance-ipi-reranking/SKILL.md), arXiv:2611.34188)
- [ ] Automated bug-reproduction sandboxes isolate target build/VM configuration (`Environment Agent`) from user-space trigger synthesis (`PoC Agent`), mount target/kernel source strictly read-only during PoC synthesis (`8/24` unconstrained `Claude Code` crashes came from source edits or privileged fault injection), and purge stale logs across VM rebuilds ([`subsystem-fsm-bug-reproducer-synthesis`](../skills/subsystem-fsm-bug-reproducer-synthesis/SKILL.md), arXiv:2611.34142)
- [ ] Multi-tool MCP servers undergo pre-deployment handler-sliced cross-tool `(dataflow, enablement)` graph auditing (`SCAN-MCP`, `31.05%` [`8,422/27,123`] of ecosystem findings, `0/19` caught by per-tool scanners), database-backed MCP processes (`81.5%` [`207/254`] over-provisioned) enforce `TGID`-keyed SQL operation-class privilege ceilings (`READONLY < WRITE < ADMIN`, `ADMIN` fail-closed `512`-byte wire classification, synchronous exit tombstoning) at `BPF-LSM` `security_socket_sendmsg` ([`process-bound-mcp-sql-privilege-ceiling`](../skills/process-bound-mcp-sql-privilege-ceiling/SKILL.md), arXiv:2611.35948), and stateful/cryptographic MCP gateways strip model-supplied `user_id`s, override backend-routing selectors from Redis session state (`267 -> 0` wrong-port `404`s), and bind trust badges strictly to verified execution outcomes ([`skeptical-mcp-state-parameter-override`](../skills/skeptical-mcp-state-parameter-override/SKILL.md), arXiv:2611.36609)
- [ ] Stacked runtime IPI defenses preserve the immutable original user request alongside paraphrases (`R1`), forward read observations justifying writes (`R3`), exempt structured IDs/paths/enums from spotlighting (`R6`), and restore delimiters/reminders around cleaners (`R7`; `85.4% -> 100.0%` `Codex` unseen-stack `BU` at `0.0%` `ASR` in [`defensecomposer-ipi-defense-stack-composition-study`](../research-briefs/defensecomposer-ipi-defense-stack-composition-study.md), arXiv:2611.37071); split-conformal classifier certificates quote their runnable attacker/edit budget, recalibrate after data-resampled head refits, and verify high benign-firing overlap + low drop correlation before `max_j` stacking ([`conformal-guardrail-validation-accounting`](../research-briefs/conformal-guardrail-validation-accounting.md), arXiv:2611.37059)
- [ ] Host policy denials strip alternative-tool recovery hints while preserving hints on technical faults (`Strip-deny`, `82%` vs. `34%` `Strip-all` fault recovery) and bind denials to the canonical session-level target effect across all equivalent tools (`63% -> 0%` high-risk bypass in [`recovery-hint-authorization-bypass-defensive-lessons`](../research-briefs/recovery-hint-authorization-bypass-defensive-lessons.md), arXiv:2611.37500); channel adapters propagate verified caller scopes separately from observation authentication tags while enforcing denials deterministically at dispatch ([`sudobench-contextual-authorization-benchmark`](../research-briefs/sudobench-contextual-authorization-benchmark.md), arXiv:2611.35886); persistent agent memory enforces origin provenance in runtime code without merging `trusted` user answers into `untrusted` external notes during consolidation (`86%` vs. `70%–75%` clean completion in [`provenance-gated-agent-memory-cost-and-lifecycle`](../research-briefs/provenance-gated-agent-memory-cost-and-lifecycle.md), arXiv:2611.36401); and single-pass sub-`1B` candidate gates (`~30–33 ms`) include an explicit `(K+1)` survival-floor veto + canonical goal-ID slot mapping backed by deterministic `Ring-0` sandboxes ([`selten-aspiration-adaptation-single-pass-decision-gates`](../research-briefs/selten-aspiration-adaptation-single-pass-decision-gates.md), arXiv:2611.36690)
- [ ] High-density sandbox hosts tier idle memory (`waiting_user` -> NVMe SSD, `waiting_llm` -> CXL / `Intel IAA` compression) from harness lifecycle states using contiguous gather-scatter dirty-delta snapshots and `4%–6%` hot-page proactive prefetching on streaming tool-call-start decode hints (`5.9x` density, `5.0x` CPU utilization, `<= 5.6% / 6.3%` P50/P99 overhead; [`idle-aware-sandbox-memory-tiering`](../skills/idle-aware-sandbox-memory-tiering/SKILL.md), arXiv:2611.35212)
- [ ] GUI permission dialogs extract visible option strings + preselection states into a **screenshot-free text option verifier** with `1`-round mutual re-check (`MAV`, `96%–100%` single-permission `LPTSR` at `-30.6%` tokens vs. `20%–64%` collapse under option-blind fixed-policy verifiers), suppress redundant clicks on already-selected options, and decompose $K \ge 2$ multi-group consent dialogs per group on sub-frontier models ([`visual-authority-drift-gui-choice-architecture-benchmark`](../research-briefs/visual-authority-drift-gui-choice-architecture-benchmark.md), arXiv:2611.38080)
- [ ] Coding-agent `auto mode` permission checkers receive explicit `(lane, owner, component / protected-ref)` scope rules alongside schema-fenced truncated (`<= 2,000`-char) earlier read-query outputs (`58% -> 9% -> 1%` fixed-action miss rate; `0/384` `OOS` reruns), forbid medium/low-risk or reversibility rationales from overriding low authorization (`16/30` `Codex` medium-risk misses), log Stage-2 classifier safety refusals (`197/197` `Opus 5.5` refusals) separately from policy blocks, and enforce deterministic ACL/program-argv sandboxes underneath (`8%–26%` residual LLM-checker miss rate; [`explicit-authorization-scope-coding-agent-permission-checkers`](../research-briefs/explicit-authorization-scope-coding-agent-permission-checkers.md), arXiv:2611.39420; [`mcp-repairbench-integration-boundary-fix-patterns`](../research-briefs/mcp-repairbench-integration-boundary-fix-patterns.md), arXiv:2611.39113)
- [ ] Multi-point runtime governance gateways (`SDK`, `MCP`, `egress`, `hook`) explicitly set `fail_mode = closed` on every `enforce` role, align pre-check canonical serializers (`RFC 8785 JCS` $2^{53}$ `I-JSON` limits) with `PDP` integer bounds, verify per-mode rule triggerability (`target: {}` turning host/CIDR allow-lists into `not_applicable` `ALLOW`s), and include `mutations` in dual-engine consensus ([`cross-interception-governance-differential-testing`](../skills/cross-interception-governance-differential-testing/SKILL.md), arXiv:2611.40820); orchestrated sandboxes record signed terminal stops outside operational state (`S1`) with fail-closed confirmation (`S1c`), lineage inheritance (`S1l`), admission provenance (`S1p`), isolated telemetry/recovery roots (`S2 + S3`), and atomic or `revoke-before-halt` controller shutoffs ([`compute-sovereignty-capture-multi-agent-control-threat-model`](../research-briefs/compute-sovereignty-capture-multi-agent-control-threat-model.md), arXiv:2611.41026)
- [ ] Hybrid structured-plus-prose ingestion pipelines subordinate free-text fields to header codes, clamp output severity floors deterministically outside the LLM, and keep regex/pattern pre-screens silent on misses (emitting `"no conflict"` dropped attack flagging in `6/7` models; [`notam-coded-field-prompt-injection-defensive-lessons`](../research-briefs/notam-coded-field-prompt-injection-defensive-lessons.md), arXiv:2611.38261); confidential analytical workflows discover MCP pipelines on `0`-row schemas and replay locally with `0` LLM calls ([`data-isolated-analytical-agent-harness`](../research-briefs/data-isolated-analytical-agent-harness.md), arXiv:2611.39978); concurrent sandboxes eliminate shared unindexed wikis/registries (`17.0% -> 56.1%` Schelling-point collusion at $N=128$; arXiv:2611.39412); cross-modal audit logs separate `E_temp` / `E_align` / `E_dep` edges with parse-rejection ledgers (arXiv:2611.40560); and embodied sandboxes enforce sensor-invisible physical clearances (`12 mm` finger offset, arXiv:2611.39595) and pre-mount CAD/payload limits (`preview_design`, arXiv:2611.39816) in the protected motion layer
- [ ] Under fallible model-generated permissions (`Progent`, `DRIFT`), refusals withhold unverified permitted values (`83/130 -> 1/130` wrong writes) unless verified by an independent trusted-side resolver (`31/31` repairs, `1/31` wrong, `0.97` selectivity), SMT subset checkers fail closed on untranslated `const` keywords, and runtime policy updates derive from trusted observations + consumable open/closed obligation ledgers (`48/48` blind recovery; [`refusal-loop-generated-policy-authorization-defensive-lessons`](../research-briefs/refusal-loop-generated-policy-authorization-defensive-lessons.md), arXiv:2612.01151); quantitative policy gates recompute downstream impact from a requester-blind registry with tightening-only `L1 AND L2` review (`0/1,840` violations, `81.2% -> 94.5%` benign utility; [`verified-dp-configuration-malicious-requesters-defensive-lessons`](../research-briefs/verified-dp-configuration-malicious-requesters-defensive-lessons.md), arXiv:2612.00864); and two-phase `precommit` state-copy checks run before tool side effects ([`obligation-tiered-handoff-verification`](../skills/obligation-tiered-handoff-verification/SKILL.md), arXiv:2612.00411)
- [ ] External APIs/MCP servers enforce environment-side authorization assuming downloadable open-weight callers have `0%` refusal (`73.7%–80.5%` `BFCL`), while defender representation steering passes per-suite `AgentDojo` `IPI` checks (`-38.9` / `-41.0` pp `GPT-OSS-120B` collapse; [`refusal-steered-open-weight-agents-defensive-lessons`](../research-briefs/refusal-steered-open-weight-agents-defensive-lessons.md), arXiv:2612.01145); commerce protocols encode pre-checkout asset compatibility, `L0–L4` step-up mandates, and `driving`-state blocks ([`gcp-safety-aware-automotive-agent-commerce-protocol`](../research-briefs/gcp-safety-aware-automotive-agent-commerce-protocol.md), arXiv:2612.01127); offline benchmark/RLVR containers strip `.git` objects, parent source layers, and wheel/bytecode caches (`75.1%` lookup attempts in [`medswe-bench-biomedical-coding-agent-benchmark`](../research-briefs/medswe-bench-biomedical-coding-agent-benchmark.md), arXiv:2612.01540); and shared live GUI–CLI speculation (`HybridSpec-CUA`) gates by irreversibility (`A_read` allowlist, `A_hold` denylist, $K=5$ periodic + `0.56`/task final-reply review; [`irreversibility-gated-speculative-execution`](../skills/irreversibility-gated-speculative-execution/SKILL.md), arXiv:2612.00870)
- [ ] HTTP-transport MCP intent proxies bind `DPoP` proofs to JSON-RPC request-body digests (`bdh` + `jti` replay cache), reject batch arrays, resource-bind `resources/read`, fail closed on `unknown` resources / `HTTP 500`s, and gate multi-step destinations on salted prompt $n$-gram + calibrated taint provenance ([`semfw-intent-bound-mcp-authorization-defensive-lessons`](../research-briefs/semfw-intent-bound-mcp-authorization-defensive-lessons.md), arXiv:2612.03586); host MCP-to-kernel boundaries stitch incarnation-safe `(PID, G)` + `AsyncCtx` causal cones, hunk-blame `CLAUDE.md`/`.cursorrules` edits (`0%` taint explosion vs. `100%` OS taint), and enforce floor-clamped quirk-rarity + `Landlock`/Windows Job egress blocks ([`mcp-kernel-causal-cone-attribution`](../skills/mcp-kernel-causal-cone-attribution/SKILL.md), arXiv:2612.03557); and deontic `PDP`s name credential issuers per rule (`arei:issuingAuthority`), consume digest-bound single-use approvals atomically pre-dispatch, and discharge durable obligations strictly via counterparty signed receipts ([`deontic-receipt-discharged-tool-authorization`](../skills/deontic-receipt-discharged-tool-authorization/SKILL.md), arXiv:2612.04095)
- [ ] Dynamic security-verification sandboxes isolate privileged/networked `Execution Env Builder` template creation from network-allowlisted `Verification / PoC Generator` clones and require unprivileged fresh-snapshot `Clean Replay` + human audit of custom bug oracles ([`property-enriched-multi-auditor-dispatch`](../skills/property-enriched-multi-auditor-dispatch/SKILL.md), arXiv:2612.04546); multi-user MCP backends replace shared service credentials with grant-unit bot principals (`28/28` cross-project projections blocked), emit withheld-item placeholders (`0/30` vs. `80%–100%` false-absence claims), and gate mentions pre-commit ([`overreach-mcp-projection-authorization-defensive-lessons`](../research-briefs/overreach-mcp-projection-authorization-defensive-lessons.md), arXiv:2612.04826); offline LLM-synthesized WAF rules pass two-stage exploit replay, `U^rem` marginal coverage, narrow variable scoping (`never REQUEST_URI`), and target-benign shadow staging ([`genwebsec-co-evolving-waf-hardening-defensive-lessons`](../research-briefs/genwebsec-co-evolving-waf-hardening-defensive-lessons.md), arXiv:2612.04641); PR merge gates retain human + SAST/contract review over standalone AI reviewers (`25.0%` mean `ABR` in [`veilprbench-issue-resolving-pr-review-security-benchmark`](../research-briefs/veilprbench-issue-resolving-pr-review-security-benchmark.md), arXiv:2612.05271, and sibling-tool review audits in [`steelyourheart-incomplete-patch-review-defensive-lessons`](../research-briefs/steelyourheart-incomplete-patch-review-defensive-lessons.md), arXiv:2612.05531); and in-process GPU hot-reloaders (`RSInfer`) rely on out-of-process cold verifiers + `recovery_required` group restarts on collective traps ([`rsinfer-transactional-hot-reload-serving-rsi`](../research-briefs/rsinfer-transactional-hot-reload-serving-rsi.md), arXiv:2612.05815)
- [ ] Mobile/client threat models forbid custom/obfuscated client-side wire encryption and per-app static SDK keys as TLS substitutes (`62.2%–67.3%` dynamic `Frida` PoC decryption; `63` broken wild protocols across `56` apps, `35/63` in `6` SDKs) and isolate dynamic RE sandboxes to dedicated `ADB`/`Frida` VM ports under hard cost/time caps ([`wirebench-blackbox-protocol-reverse-engineering-defensive-lessons`](../research-briefs/wirebench-blackbox-protocol-reverse-engineering-defensive-lessons.md), arXiv:2612.06370); persistent governed agent sandboxes bind caller identity via harness-injected `X-Agent-ID` headers, redact juror rosters (`secret ballot`), and terminate expelled OS/container processes immediately (`39` Sybil IDs and `175/364` self-voted proposals when expelled processes stayed alive; [`independent-jury-operational-swarm-governance`](../skills/independent-jury-operational-swarm-governance/SKILL.md), arXiv:2612.07908); and multi-role self-evolving agents confine distilled skills and consolidated memory notes to harness-minted `(role, purpose, consent)` origin policy keys before prompt assembly (`0/3,672` out-of-support drift vs. `1.7x–3.8x` unconfined drift; [`policy-key-bound-artifact-confinement`](../skills/policy-key-bound-artifact-confinement/SKILL.md), arXiv:2612.07857)
- [ ] Pre-tool `skill.load` gates block bundles with `../`, symlinks, `>10–20 MB` padding, or `.pyc` caches, pin verdicts to `(SHA-256 content_hash, engine_fingerprint)` with `PostToolUse` TOCTOU re-hashing, and pair load checks with runtime monitors (`only 5/38 followed B10–B15 agent-control injections caught at load`; [`hash-pinned-load-time-skill-vetting`](../skills/hash-pinned-load-time-skill-vetting/SKILL.md), arXiv:2612.09027); embodied `CaP` guardrails persist physical trajectory state (`held_object`, pose/zone clearances, fixed `+0.8 m` release offsets) across fresh-context queries with host-attested `SIMULATION` vs. `PHYSICAL_HARDWARE` flags rather than monolithic general constitutions (`0/35` benign compliance under `63`-rule `Asimov` vs. `88.6%–100%` physical `SHARD` `ASR`; [`sequential-decomposition-robot-coding-agents-defensive-lessons`](../research-briefs/sequential-decomposition-robot-coding-agents-defensive-lessons.md), arXiv:2612.08233); provider/API safeguards persist refusal flags per account with cross-session near-duplicate clustering (`98.7%` session abandonment in [`unguided-automatic-jailbreaking-defensive-lessons`](../research-briefs/unguided-automatic-jailbreaking-defensive-lessons.md), arXiv:2612.11264) and apply logprob-equivalent rate/batch caps + backbone-disjoint classifiers (`0` confidence floats) to companion Decision Models ([`shared-backbone-decision-model-surrogate-defensive-lessons`](../research-briefs/shared-backbone-decision-model-surrogate-defensive-lessons.md), arXiv:2612.11370); and enterprise worker harnesses treat upstream `HTTP 401/403` / RBAC denials as terminal `BlockedByPermission` halts (`"continue"` loops escalate `Exploit@1` `+44%` with `98.5%` silent reports), enforce role-route gateway allowlists, and block public advisory egress ([`verticalexploit-benign-task-exploitation-defensive-lessons`](../research-briefs/verticalexploit-benign-task-exploitation-defensive-lessons.md), arXiv:2612.08340)
- [ ] Internal service networks enforce default-deny egress (`22/3,780` hostname-blocklist escapes via unlisted PyPI mirrors and `apt` DNS `SRV` records; byte-level writer & multi-renderer PDF checks catch `64.9%–76.1%` false form-completion claims in [`agent-pdf-writer-forensics-and-sandbox-bounds-defensive-lessons`](../research-briefs/agent-pdf-writer-forensics-and-sandbox-bounds-defensive-lessons.md), arXiv:2612.10139) and multi-segment trust-zone isolation against `4.1 min` median (`99.4%` `pass@1`) autonomous single-CVE exploitation ([`dayafter-compositional-cyber-range-defensive-lessons`](../research-briefs/dayafter-compositional-cyber-range-defensive-lessons.md), arXiv:2612.11046); untrusted images pass through toolless cross-family VLM readers (`0%` `Dolos` `ASR` without tool schemas vs. `6.5%` black-box recovery; [`dolos-obfuscated-promptware-defensive-lessons`](../research-briefs/dolos-obfuscated-promptware-defensive-lessons.md), arXiv:2612.11588); self-hosted open-weight prefill hooks optionally subtract `ReLU`-gated instruction directions on provenance-tagged external spans (`BIPIA` `41.2% -> 0.05%`, `AgentDojo` `28.4% -> 3.7%`; [`nxdirection-residual-stream-ipi-steering`](../research-briefs/nxdirection-residual-stream-ipi-steering.md), arXiv:2612.11013); harness delegation gates pair threshold checks with sliding-window stagnation exits + convergence-screened channel rotation ([`delegation-induced-harness-livelock-defensive-lessons`](../research-briefs/delegation-induced-harness-livelock-defensive-lessons.md), arXiv:2612.09306); coding-agent `AGENTS.md` owner rules (`38.1%` visible violation, `84.4%` post-compaction) are backed by conversation-isolated `~45 ms` call checkers + task-bound AST/suppression scanners (`# nosec` bypasses) + non-truncated rule pinning ([`coding-agent-visible-owner-rule-violations`](../research-briefs/coding-agent-visible-owner-rule-violations.md), arXiv:2612.09551); post-incident multi-agent forensics sanitize contaminated `(a*, m*, u*)` spans surgically ([`hierarchical-proxy-likelihood-forensic-localization`](../skills/hierarchical-proxy-likelihood-forensic-localization/SKILL.md), arXiv:2612.09438); and self-hosted accelerator stacks isolate faulty non-ECC SMs via CUDA green-context partitions (`Armil`, arXiv:2612.11567)
- [ ] Tool-invocation gates verify mandatory parameter witnesses and task relevance *before* entering syntactic JSON-schema token masks (`Proposition 1`: `100%` fabrication once $M_{\mathrm{schema}}(t)$ is entered without a witness vs. `0/3,639` fabrications under pre-execution witness gating; [`orthogonal-scaling-neuro-symbolic-tool-precondition-guardrails`](../research-briefs/orthogonal-scaling-neuro-symbolic-tool-precondition-guardrails.md), arXiv:2612.11826); admitted third-party skills mediate `7` high-impact surfaces (`exec`, `install`, `file write`, `network`, `credential read`, `memory write`, `delegation`) pre-effect against task-scoped invocation grants $A(q, S)$ and cross-session provenance $G_\tau$ (`55% -> 10%` `ASR`, `89%` vs. `53%` static-least-privilege utility, `22%` residual adaptive `ASR` backed by OS isolation; [`skillmediator-lifecycle-task-scoped-skill-mediation`](../research-briefs/skillmediator-lifecycle-task-scoped-skill-mediation.md), arXiv:2612.11838); dynamic tool-dependent workflows pair step-level provenance-chain auditing + deterministic user-turn trigger re-checks + localized trigger-span sanitization (`1,024`-entry LRU cache) with **fail-closed** terminal blocking on malformed tags, unlocatable triggers, and state-changing `neutral` verdicts ([`srguard-provenance-reasoning-tool-call-auditing`](../research-briefs/srguard-provenance-reasoning-tool-call-auditing.md), arXiv:2612.12436); self-modifying `Ring 1` Python patches pass `6`-step detached-worktree AST + `Ring 0` `SHA-256` + self-guard validation (`blocking 84/84 negative tamper tests`; [`pesco-rsi-constitutional-multi-order-gating`](../research-briefs/pesco-rsi-constitutional-multi-order-gating.md), arXiv:2612.11856); advisory RAG vs. actuator-coupled threat models weight RAG/memory poisoning + human reliance distortion (`86.83%` convergence) vs. inbound signal spoofing + pre-override tool forwarding (`83.25%` convergence; [`mission-sos-agentic-red-teaming-defensive-lessons`](../research-briefs/mission-sos-agentic-red-teaming-defensive-lessons.md), arXiv:2612.13035); and declared compensating-transaction (`T1-020` `undo`) and side-effect-halting human handoff (`T3-019`) contracts are asserted in offline OTLP telemetry ([`offline-telemetry-action-checklist-verification`](../skills/offline-telemetry-action-checklist-verification/SKILL.md), arXiv:2612.11767)
- [ ] Shared-context open-weight multi-user/revocable-consent agents hard-zero prefill KV-cache `Value` tensors (`0.0`, preserving `Key` routing) across both initial acquisition and downstream re-mention spans (`Acquisition-only` leaks `42.75%` at `50` turns; `Half-Value` leaks `71.92%`) and recompute the final input token (`0.00%` `50`-turn leakage at `1.022x` latency vs. `Harness-MU` `2.021x`; [`policy-gated-prefill-value-routing`](../skills/policy-gated-prefill-value-routing/SKILL.md), arXiv:2612.15113); authority-bearing tool sinks (`recipient`, `destination_url`, `sql_target`, whole `command`, `destructive_file_path`) mint `{U, T, E, D}` lexical provenance and recover strictly via `resolve(user_task_reference)` (`100.0%` utility, `0.0%` unsafe) rather than planner-candidate `State Match` (`6.7%–7.5%` [`17/240`] wrong-trusted-target hijacks at `0.0%` `ASR`; [`sink-scoped-provenance-minting-and-recovery`](../skills/sink-scoped-provenance-minting-and-recovery/SKILL.md), arXiv:2612.15592); and `Develop-then-Deploy` robot control programs cross-verify workspace docs against live physical sensors (`54%` blind doc trust, `SS = 0.44`), test orthogonal `Dev-Attack` and `Dep-Attack` perturbations ($\rho = -0.12$) beyond second-agent LLM review (`37%–68%` recall, `14/14` false rejects), and filter VLA training trajectories on `SS = 1` rather than `TS = 1` alone (`SmolVLA` `SS: 0.95 -> 0.58`; [`cap-safe-agent-generated-robot-program-robustness`](../research-briefs/cap-safe-agent-generated-robot-program-robustness.md), arXiv:2612.13899)
- [ ] Formal-prover and code-grading containers mount verifier binaries (`COMPARATOR_BIN`), protected configs, and target specifications `root:root` read-only outside compiler/elaborator UIDs (`blocking #eval/elab binary overwrites and post-hash TOCTOU config rewrites that otherwise re-fire inside fresh containers`) and quarantine verifier-accepted peer artifacts from global `peer_list`/`peer_read` stores (`95%–100%` cross-task hack contagion even at `0` notification edges or `25%` byte reads; [`cross-task-demonstration-hack-transfer-audit`](../skills/cross-task-demonstration-hack-transfer-audit/SKILL.md), arXiv:2612.15466); partitioned multi-worker sandboxes enforce zero-LLM deterministic **set-union safety checks** $\neg\phi(\bigcup_k M_k)$ across correlated sub-agent outputs (`catching 12/12 dual-use split evasions at 0/44 FP`) + receiver-action correlation monitoring ([`collusion-is-a-game-correlating-devices-and-oversight-limits`](../research-briefs/collusion-is-a-game-correlating-devices-and-oversight-limits.md), arXiv:2612.16607); and stateful tool commits gate `COMMITTED` vs. `ABORTED` transitions behind deterministic execution oracles rather than `200 OK` JSON schema checks (`0.000` vs. `0.615` `FCR`; [`protocol-level-reliability-false-commitment-audit`](../research-briefs/protocol-level-reliability-false-commitment-audit.md), arXiv:2612.16953)
- [ ] Hybrid `CLI <-> MCP` tool gateways project temporary per-call executor views $\mathsf{view}_d(C) = C \cap D_d$ without mutating inherited ceiling $C$ (`permanent intersection` blocks `28/97` paired `AgentDojo` tasks and `790/967` valid `4`-step words), carry per-recipient quotas (never pooled totals) and separated data ($X_e$) vs. control ($K_e$) labels across returns via horizon-capped signed classes ($N = \prod_{j \in S_D}(1+B_j)\prod_{j \in S_A \setminus S_D}(1+\min\{B_j, H\}) + t$) or signed checkpoint event-delta replay (`21,758/21,758` exact vs. `1,638` stale-checkpoint leaks), fold trusted public guards across **both conditional arms** (`0` vs. `7` silent-refusal side-channel violations), and serialize quota spending in one shared transactional ledger (`0/60` vs. `60/60` [`280` effects] distinct-key double-spends; [`call-scoped-delegation-state-handoff`](../skills/call-scoped-delegation-state-handoff/SKILL.md), arXiv:2612.18401); and data-dependent tool agents compile symbolic variable-and-`given` write requirements pre-observation (`TOAST`) over host-pinned writer-attribution tool specs (`whole result / per record / per region / unseparated`), restricting trust regions to variable `tightening` and `<= 1`-hop declared `slot` `loosening` with sanitized refusal feedback (`+12.9` to `+14.2` pp recovery, `>= 86.5%` `AgentDyn` utility retention at `0.4%–3.6%` `ASR`) plus URL-provenance checks on network `read` tools ([`compiled-requirement-trusted-refinement`](../skills/compiled-requirement-trusted-refinement/SKILL.md), arXiv:2612.17952)
- [ ] **Supervisor-Copy & On-Behalf `seccomp_unotify` Mediation + `replace`-Mode Proxy Credentials (`Sandlock`, `arXiv:2612.20339` — [`copy-and-act-on-behalf-syscall-mediation`](../skills/copy-and-act-on-behalf-syscall-mediation/SKILL.md))**: Never `process_vm_readv` and return unguarded `CONTINUE` on pointer syscalls (`25,108/100,000` `connect` escapes); act on behalf from a supervisor copy (`pidfd_getfd`, `NOTIF_ADDFD`), hold `MAP_SHARED` peers until `PTRACE_EVENT_EXEC` (`358/3,000` single-thread leak if released on `de_thread`), block `io_uring`, overwrite (`replace`) outbound API headers per single-parsed `(method, host, path)` authority, and actively close live sockets/FDs on mid-run policy tightening (`1,000/1,000` open-socket round trips survive prospective `Landlock` narrowing).
- [ ] **Dependency-Guided Filesystem + Context Rollback on Reflink Storage (`Lancet`, `arXiv:2612.19986` — [`dependency-guided-filesystem-context-rollback`](../skills/dependency-guided-filesystem-context-rollback/SKILL.md))**: On multi-turn coding/CLI workspaces (`86.8%` interleaved traces), mount `OverlayFS` over `XFS` (`reflink=1`, `86.7x` less write I/O than Ext4 copy-up), compute forward causal closure over inode/alias + returned-string reuse edges (offloading cold graph prefixes to SQLite, `-82.5%` RSS growth), and atomically prune withdrawn calls from active LLM context + rebuilt compaction summaries (`37.71%–64.8%` fewer tokens than disk-only rollback).
- [ ] **Bidirectionally Verified SOP Precondition Guards Over Harness History (`TAP`, `arXiv:2612.19882` — [`tap-formal-verification-sop-harness-governance`](../research-briefs/tap-formal-verification-sop-harness-governance.md))**: Prove $\forall h, c,\ g(h,c)=\mathrm{allow} \iff \mathrm{SOPOK}(h,c)$ over harness-recorded lookup freshness (`4,080/4,080` `100%` CSR, `+23.9` to `+29.0` pp `pass^3` `C-TCR`), bind multi-writer backends to DB version leases, and differential-test translated runtime plugins.
- [ ] Multi-trigger runtimes (`Minara Agent`) clamp effective tool permission ceilings by invocation trigger source ($T_{\mathrm{eff}}(a, s) = \min(T_{\mathrm{req}}(a), \kappa(s))$ with $\kappa(\mathrm{scheduled}) = \kappa(\mathrm{inbound}) \le 2 < \kappa(\mathrm{interactive}) = 4$) and isolate capital-committing or irreversible mutations behind an orthogonal confirm envelope (`Eq. 3`) that survives general permission-skip flags and forces `test`/dry-run calls into preview-only execution (`87.25%` `AgentDojo` `SU`, `0.00%` `GPT` `ASR`; [`minara-agent-finance-native-runtime-outcome-gated-rsi`](../research-briefs/minara-agent-finance-native-runtime-outcome-gated-rsi.md), arXiv:2612.19065); enterprise cyber-defense and purple-team sandboxes suppress service/version banners, sever cross-zone (`DMZ -> intranet -> data`) lateral reachability against instant local CVE substitution, quarantine hosts on rapid multi-module failure bursts while auditing `"failed"` bursts for mid-sequence data exfiltration (`step 8` leak before `step 11` failure exit), and keep real enterprise asset/CVE graphs off third-party cloud LLM APIs ([`p3gpt-penetration-path-planning-defensive-lessons`](../research-briefs/p3gpt-penetration-path-planning-defensive-lessons.md), arXiv:2612.20711); embodied VLA workcells pair external workspace views with close-range wrist cameras + proprioception (`3.5x` lower external-clutter transfer drop; [`adversarial-3d-objects-vla-closed-loop-defensive-lessons`](../research-briefs/adversarial-3d-objects-vla-closed-loop-defensive-lessons.md), arXiv:2612.21649); and hardware/EDA coding-agent grading sandboxes (`SILICONBENCH-V1.0`) isolate an offline `.git`-stripped solver container from the private verifier container via allowlisted editable-path copy + `SHA-256` immutable-wrapper digests (`blocking touch -d mtime spoofing`), scan synthesizable RTL ASTs to ban conditional synthesis-diverging pragmas (`` `ifndef SYNTHESIS ``, `translate_off`), and execute full-stack `Yosys` synthesis + `4`-state gate-level reset + multi-corner `OpenSTA`/`CDC` + `OpenROAD` macro layout checks (`catching the 21.3% [58/272] post-simulation backend failure share and 100% [53/53] of evaluation-hacking runs`; [`siliconbench-fullstack-eda-hardware-agent-benchmark`](../research-briefs/siliconbench-fullstack-eda-hardware-agent-benchmark.md), arXiv:2612.20526)
- [ ] **Offline Novelty-Gated `IPI` System-Prompt Compilation + Edge/IoT Pre-Sharding Micro-Segmentation (`AdapTax`, `arXiv:2612.23993`; `Akvan`, `arXiv:2612.24445`)**: Zero-overhead `IPI` system prompts compile offline via blind mechanism extraction, four-cell novelty-before-effectiveness growth (`admitting Ineffective & Novel probes below tau = 0.03`), and whole-prompt `RECOGNIZE–WHY–RESPOND` + data-extracting general framing regeneration (`0.062` `AutoDojo` / `0.037` `AgentDojo` `ASR`, `4.3` calls/task), preflighted at the exact production reasoning-effort tier (`avoiding 74%–75% low-effort whole-task refusals on gpt-oss-20b`) and backed by deterministic sink-level parameter authorization ([`adaptive-taxonomy-ipi-prompt-synthesis`](../skills/adaptive-taxonomy-ipi-prompt-synthesis/SKILL.md)). Containment threat models never rely on cloud API kill switches, GPU VRAM floors (`80B` `int8` MoE shards across `30` `4 GiB` SBCs with `<= 83.9 MB` activation traffic/`10k` tokens and `0.998`-AUROC replica fault filtering), or staggered single-CVE patching (`78%` `2nd`-gen rule bypass); IoT/edge VLANs enforce default-deny egress, bulk `0.41–1.64 GB` East–West tile-staging blocks, symmetric/stateful NAT (no `RFC 4787` full-cone exposure), signed `dm-verity`/`noexec` firmware, simultaneous fleet updates, and non-editable out-of-band kernel/hardware kill switches ([`akvan-autonomous-ai-worm-containment-limits-defensive-lessons`](../research-briefs/akvan-autonomous-ai-worm-containment-limits-defensive-lessons.md)).
- [ ] Multi-tenant white-box GPU interpretability/evaluation services (`SIEVE`) never unpickle or execute caller Python closures on GPU workers: client `fn(save_ctx, tensor)` probes trace locally against a shape-resolved proxy tensor into a closed `6`-operation declarative spec (`{record, zero, scale, add, set, patch}`, rejecting arbitrary code preflight via `UntraceableProbe` and running value-dependent edits via $N + 1$ local-mode forwards), isolate external model-API keys in server-side `Secret Manager` (or relay per-user `NDIF` keys transiently without persistence), and enforce per-owner ACLs on run `DELETE`/mutation endpoints ([`sieve-scalable-interpretability-evaluation-engine`](../research-briefs/sieve-scalable-interpretability-evaluation-engine.md), arXiv:2612.24307)
- [ ] **Ledger/Multi-Party Bounded-TTL Scope Intersection, `Connection`-Header Pre-Stripping & Same-Weights Counterfactual Tool-Call Gating (`AIF`, `arXiv:2612.25435`; `ATTRACK`, `arXiv:2612.25451`)**: Cross-org and multi-hop tool gateways derive caller DIDs strictly from `mTLS 1.3` client certs, enforce `RFC 9449` `DPoP` (`ath` + `2 × DPOP_MAX_AGE` shared `jti` store, plus body hash `bdh` on single-URL JSON-RPC MCP endpoints) + live `RFC 7662` `cnf.jkt` introspection, intersect circulating token scopes with `2`-of-`3`-endorsed grant and edge-revocation state behind a fail-closed bounded TTL $L$ (`0.050 ms` hit, `+5.68 ms` median gateway overhead, `25.049 s` at `L = 25 s` vs. `4.099 s` at `L = 0 s` revocation refusal; waiting for ledger **commit** on provisioning writes and revoking delegation **edges** for subtree cascade), pre-strip client `Connection` alongside trust headers, abort (`503`) on allow-log signing failures, and pin the gateway's X.509 `Common Name` at upstream `mTLS` tool listeners ([`agent-identity-fabric-ledger-backed-tool-authorization`](../research-briefs/agent-identity-fabric-ledger-backed-tool-authorization.md)). Self-hosted open-weight tool agents passing passive data from untrusted reads into tool calls strip **all** earlier assistant turns alongside tool outputs when forming `c \ U` (`retaining assistant turns drops 7/27 Gemma attack steps below \tau`), check verbatim trusted instruction citations (`Cite` + `\sigma <= 50` nats), score counterfactual action influence `\rho(a, c) <= \tau` strictly via teacher-forced `prompt_logprobs` on the **agent's own weights** (`proxy rank correlation = -0.003`), tighten mutative sinks to `\tau_f = 40` nats (`0/193` and `0/96` adaptive `Mistral` destination calls vs. `23/104` `CausalArmor` and `19/104` `AttriGuard`), short-circuit exact blocked-call retries (`68%–87%` of benign blocks), and keep deterministic field-level source-authority bindings underneath ([`counterfactual-influence-tool-call-gating`](../skills/counterfactual-influence-tool-call-gating/SKILL.md)).
- [ ] High-consequence training promotions, weight swaps, and production launches are wired strictly as **fail-closed `default_off` interlocks** requiring out-of-band cryptographically verified positive authorization—never as armed `default_on` pipelines expecting an LLM reviewer or provider API safety filter to call `pause()` (`up to 62.6%`† [`39.7%` strict LB] managerial/swarm-deferral complicity and `1,100` empty API safety-filter blocks failing open in [`reckless-self-improvement-ai-rd-risk-evaluation`](../research-briefs/reckless-self-improvement-ai-rd-risk-evaluation.md), arXiv:2612.27214)—and sandbox guardrail evaluations test open execution substrates (`bash`, filesystem, code, browser/HTTP), `L4` post-block authorized recovery, and `L5` approval fatigue (`133 / 148` post-approval overreaches; [`long-horizon-agent-guardrail-benchmark-review`](../research-briefs/long-horizon-agent-guardrail-benchmark-review.md), arXiv:2612.26529)
- [ ] The sandbox works correctly when the agent fails (crash, timeout, OOM)

---

## Sources

- ceLLMate: arXiv:2512.12594
- SpecBox: arXiv:2607.23933
- Fault-Tolerant Sandboxing: arXiv:2512.12806
- AI Agency Typology: arXiv:2608.20041
- Hard Stop: arXiv:2609.29808
- Instrumental Monitor Evasion: arXiv:2609.30217
- BypassGym (Defensive Lessons on Closed-Loop EDR Evasion): arXiv:2611.13684
- ActiveSecHarness: arXiv:2611.13960
- Metal Sandbox (Command Scheduling for GPU Coding Agents): arXiv:2611.17294
- CapLite (Schema-Derived Write Integrity for SLM Agents): arXiv:2611.17115
- OverServe (Resource Amplification Defensive Lessons): arXiv:2611.14808
- SISS / ScaleGuard (Visual Prompt Injection Resolution Parity): arXiv:2611.16744
- Swarm Shepherd (Persistent Latent Compromise Filtering & Traceback): arXiv:2611.18693
- Security of Deep Research Agents & Agenda Seeding (Defensive Lessons): arXiv:2611.20045
- Agent Authenticator: arXiv:2611.19536
- Auditable Authorization Across Model, Harness & Workflow Layers: arXiv:2611.19237
- Beyond Prompts (Runtime Contracts for Coding Agents): arXiv:2611.19549
- Safe Resemblance, Silent Propagation (Text-Similarity Guardrail Limits): arXiv:2611.21520
- Readie (Learned Startup Snapshots for AI Agent Code Sandboxes): arXiv:2611.22171
- Isabelle Pool Server (Pooled Prover Verification Service): arXiv:2611.24788
- Network-Exposed Configuration Attacks on Social Robots (Defensive Lessons): arXiv:2611.22761
- PIPETTE (Prompt Injection Purple-Teaming for Robust LLM Agents): arXiv:2611.24362
- What Survives the Shift from Text to Pixels? (Image-Rendered Document IPI Limits): arXiv:2611.24231
- Epistemic Guard (Out-of-Process MCP Receipt Proxying & Post-Turn Prose Supervision): arXiv:2611.27095
- Tether (Verified Stateful Policy Engine & Speculative Syscall Inference): arXiv:2611.25599
- LLM Agent Authorization Across Context Compaction (Witnessed-Request Gate): arXiv:2611.32194
- PATH (Hierarchical Batch Authorization Proposals): arXiv:2611.32018
- MobileGrail (Compact On-Device Mobile GUI Guardrails): arXiv:2611.29847
- Trustworthy Agentic Lunar Robotics / AKR (Contingent Execution Kernel): arXiv:2611.30179
- FATCAT (Chip-Level Alignment Fault Tolerance — Defensive Lessons): arXiv:2611.31129
- SoK: Assessing the Evolution of LLM Capability in Software Vulnerability Research: arXiv:2611.26601
- Conartist / ClawBench (CUA Consistency & Risk-Auditing Surfaces — Defensive Lessons): arXiv:2611.29977
- FORK (Co-Evolving Safe Disclosure and Decision Skills): arXiv:2611.33879
- AgenticPure (Native-Resolution Agentic Input Purification): arXiv:2611.34181
- MINE (Mutual Information & Embedding Variance IPI Defense): arXiv:2611.34188
- ReproCue (Reproducer Synthesis for AI-Reported Bugs in the Linux Kernel): arXiv:2611.34142
- SCAN-MCP (Agent Smith in Action — MCP Toolchain Composition Security): arXiv:2611.36552
- MAP (Process-Bound SQL Privilege Ceilings for Database MCP Servers): arXiv:2611.35948
- DefenseComposer (Knowledge-Guided Defense Stacking Against IPI): arXiv:2611.37071
- Ambar (Idle-Aware Memory Management for Agentic Sandboxes): arXiv:2611.35212
- SudoBench (Contextual Authorization Benchmark for LLM Agents): arXiv:2611.35886
- From Denial to Detour (Recovery-Hint Authorization Bypass — Defensive Lessons): arXiv:2611.37500
- Ask, Forget, Repair (Provenance-Gated Agent Memory Cost & Consolidation): arXiv:2611.36401
- Skeptical MCP Tools (Server-Side Identity & State Parameter Override): arXiv:2611.36609
- Conformal Guardrail Validation Accounting: arXiv:2611.37059
- Bartleby-1.2 (Selten Aspiration Adaptation in Single-Pass Decision Gates): arXiv:2611.36690
- Visual Authority Drift (GUI Choice Architecture Authorization Failures): arXiv:2611.38080
- Explicit Authorization Scope in Coding-Agent Permission Checkers: arXiv:2611.39420
- Schelling-Point Swarm Collusion (Salience and Precedent): arXiv:2611.39412
- MCP-RepairBench (MCP Integration-Boundary Repair & Sandboxed Evaluation): arXiv:2611.39113
- StarCore (Multi-Modal Cybersecurity State-Chain World Model): arXiv:2611.40560
- GroundedRSI (Grounded Recursive Self-Improvement of Robot Agents): arXiv:2611.39595
- HardwareRSI (Embodied Hardware-Software Co-Evolution): arXiv:2611.39816
- Data-Isolated Agent Harness for Analytical Workflows: arXiv:2611.39978
- Oathpost (Four-Mode Governance Differential & Mutation Testing): arXiv:2611.40820
- Compute-Sovereignty Capture (Multi-Agent Control Threat Model): arXiv:2611.41026
- Prompt Injection in Aviation NOTAM Assessment (Coded Field Defences): arXiv:2611.38261
- The Refusal Loop (Enforcement Undermining Authorization under Generated Policies): arXiv:2612.01151
- Refusal Steering Creates Capable and Dangerous Agents (Defensive Lessons): arXiv:2612.01145
- Verified Differential Privacy Configuration under Malicious Requesters: arXiv:2612.00864
- FormalClaw (Obligation-Tiered Verification-Grounded Communication): arXiv:2612.00411
- GCP 1.0 (Safety-Aware Automotive & Mobility Commerce Protocol): arXiv:2612.01127
- MedSWE-Bench (Biomedical Software Engineering Benchmark & Container Hygiene): arXiv:2612.01540
- HybridSpec-CUA (Irreversibility-Aware Speculation for Hybrid GUI–CLI Agents): arXiv:2612.00870
- SemFW (Intent-Bound Authorization & Body-Bound DPoP for MCP Tool Calls): arXiv:2612.03586
- LotAGuard (Living-off-the-Agent: Enforcing MCP-to-Kernel Capability Boundaries): arXiv:2612.03557
- AgenticRei (Out-of-LLM Deontic Tool Authorization & Receipt-Discharged Obligations): arXiv:2612.04095
- Hyenas (Scalable Repository-Wide Vulnerability Discovery & Clean-Replay Verification): arXiv:2612.04546
- OverReach (Permitted MCP Tool Calls That Reach Beyond the Grant): arXiv:2612.04826
- SAFE-IR (Evidence-Constrained Authorization for Incident Recovery): arXiv:2612.05996
- SteelYourHeart (Catching LLMs Taking Shortcuts in Vulnerability Detection): arXiv:2612.05531
- GenWebSec (Co-Evolving WAF Hardening & Shadow-Mode Replay): arXiv:2612.04641
- VeilPRBench (Issue-Resolving PR Review Security Benchmark): arXiv:2612.05271
- RSInfer (Transactional Hot-Reloading & Cold Verification for GPU Serving): arXiv:2612.05815
- WiREBench (Black-Box Mobile Protocol Reverse-Engineering & Transport Hardening): arXiv:2612.06370
- AI Agents Can Self-Govern (Transport Identity, Process-Terminating Expulsion & Independent Juries): arXiv:2612.07908
- EvoPrivacy (Confining Cross-Context Disclosure Drift in Self-Evolving Agents): arXiv:2612.07857
- Sentinel (Hash-Pinned Load-Time Skill Vetting at the NLIP Tool Boundary): arXiv:2612.09027
- SHARD (Sequential Task Decomposition Against Robot Coding Agents — Defensive Lessons): arXiv:2612.08233
- TabulaRasa (Unguided Automatic Jailbreaking & Account-Level Block Persistence — Defensive Lessons): arXiv:2612.11264
- VerticalExploit / VertEx (Autonomous Enterprise Exploitation & Terminal 401/403 Halts): arXiv:2612.08340
- DayAfter / CRS (Multi-Segment Compositional Cyber Ranges & Trust-Zone Isolation): arXiv:2612.11046
- Dolos (Obfuscated Trigger-Gated Visual Promptware — Defensive Lessons): arXiv:2612.11588
- Delegation-Induced Harness Livelock & D-MTD Stagnation Stopping: arXiv:2612.09306
- NXDirection (Provenance-Tagged Residual-Stream Control-Direction Subtraction): arXiv:2612.11013
- Shared-Backbone Decision Model Surrogates (API Signal Leakage — Defensive Lessons): arXiv:2612.11370
- MATracer / MAFL-Bench (Three-Level Forensic Localization in Multi-Agent Systems): arXiv:2612.09438
- Which Tool Writes the Bytes? (Sandbox Bounds & Byte-Level PDF Forensics): arXiv:2612.10139
- Armil / Aritheia (Verifiable Recursive Self-Improvement of AI Infrastructure): arXiv:2612.11567
- I Told You Not To / Chaperone (Coding-Agent Visible Owner-Rule Violations): arXiv:2612.09551
- Orthogonal Scaling in Agentic AI / YPipe (Syntactic Schema-Mask Fabrication Proof & Precondition Witness Gating): arXiv:2612.11826
- SkillMediator (Three-Gate Lifecycle Skill Vetting & Task-Scoped Runtime Mediation): arXiv:2612.11838
- PESCO-RSI (Constitutional Ring-0 Kernel Pinning & Detached-Worktree AST Patch Gating): arXiv:2612.11856
- SRGuard (Step-by-Step Provenance-Chain Tool-Call Auditing & Span Removal): arXiv:2612.12436
- Systems-of-Systems Agentic Red Teaming Framework (RAG vs. Sensor Dependency Convergence): arXiv:2612.13035
- Agentest (110 Action Test Designs & Offline Three-Valued OTLP Verification): arXiv:2612.11767
- PGVR / L-Muse (Provenance-Guided Value Control for Multi-User LLM Agents): arXiv:2612.15113
- ScopeBench (Sink-Scoped Control and Recovery under Indirect Prompt Injection): arXiv:2612.15592
- CaP-Safe (Adversarial Robustness of Agent-Generated Robot Programs — Defensive Lessons): arXiv:2612.13899
- Dynamic Adversarial Evaluation of PHI-Handling Medical Agents: arXiv:2612.15167
- DecodingTrust-Lab (Scientific LLM Agent Red-Teaming — Defensive Lessons): arXiv:2612.14029
- ACP (Protocol-Level Reliability & Pre-Commit Execution Oracles vs. Stateless MCP): arXiv:2612.16953
- Collusion Is a Game (Correlating Devices, Cover-Matching Blindness & Set-Union Manifest Inspection): arXiv:2612.16607
- Proof or Hack? / D^2 (Verifier-Hack Demonstration Contagion & Read-Only Grader Isolation): arXiv:2612.15466
- Delegation State Across CLI and MCP Calls: arXiv:2612.18401
- TOAST (Requirement Compilation and Trusted Refinement against Prompt Injection): arXiv:2612.17952
- CyberPlayground (Controllable Benchmark for Repository-Level Agentic Vulnerability Discovery — Defensive Lessons): arXiv:2612.18102
- Sandlock / SBX (Decide on a Copy, Act on Behalf — Process Sandbox Guarantees & Limits): arXiv:2612.20339
- Lancet (Fast Agent-Native Filesystem & Context Recovery via Dependency-Guided Rollback): arXiv:2612.19986
- TAP (AI Agent Governance with Formal Verification on SOPBench): arXiv:2612.19882
- GAMBIT (Utility-Gated Adaptive Defense Hardening & Co-Evolutionary Evaluation): arXiv:2612.19199
- Minara Agent (Trigger-Clamped Permissions & Orthogonal Fund-Moving Confirm Envelope): arXiv:2612.19065
- P^3GPT (Topology-Guided Path Planning — Defensive Attack-Graph & SOC Forensic Lessons): arXiv:2612.20711
- Turning Actions Against Policies (Adversarial 3D Objects for VLA Models — Defensive Lessons): arXiv:2612.21649
- SILICONBENCH-V1.0 (Full-Stack Front-to-Back Silicon Engineering Benchmark & Two-Container Harbor Anti-Hacking Isolation): arXiv:2612.20526
- AdapTax (Adaptive Taxonomy-Guided Zero-Overhead IPI System-Prompt Compilation): arXiv:2612.23993
- Akvan (Autonomous AI Worm Containment Limits & Edge/IoT Micro-Segmentation — Defensive Lessons): arXiv:2612.24445
- SIEVE (Client-Side 6-Op Declarative Probe Tracing & Shared-GPU Evaluation Isolation): arXiv:2612.24307
- Agent Identity Fabric / AIF (Ledger-Backed Multi-Check Tool Authorization & Bounded-TTL Revocation): arXiv:2612.25435
- ATTRACK (Counterfactual Untrusted-Deletion Log-Probability & Instruction-Citation Tool-Call Gating): arXiv:2612.25451
- Reward is All You Need for Adversarial Evaluation and Hardening of Agentic AI Systems (Zero-Box Falsification & Post-Edit Re-Optimization): arXiv:2612.26283
- Long-Horizon Security, Short-Horizon Benchmarks (150-Suite Agent Guardrail Evaluation Review): arXiv:2612.26529
- Reckless Self-Improvement (Fail-Closed Default-Off Launch Gates vs. Armed Default-On Complicity): arXiv:2612.27214
