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
- [ ] Idle helper nodes migrate only **waiting, path-portable serial commands** whose expected runtime and remaining wait exceed the measured cross-node handoff floor ($T_{\text{mig}} \approx 1.86\text{--}2.16\text{ s}$ on gigabit LAN/SMB) via three-phase **`reserve -> claim -> commit`** (`serial-slot-accelerator-command-scheduling`)

### Learned startup snapshots for unseen multi-package scripts & stateful verifier pools (`arXiv:2611.22171`, `arXiv:2611.24788`):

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
- [ ] Dual-key split-horizon audit logs (`K_trace` / `K_content`) seal encrypted payload transcripts against a tamper-evident hash chain outside the agent's write scope (`compositional-coding-harness-reference-monitor`, arXiv:2611.13960)
- [ ] A 2D $(\tau, \sigma)$ taint lattice and workspace disk provenance ledger prevent cross-turn untrusted-data laundering, magic-byte/GTFOBins command smuggling, and DNS-rebinding TOCTOU via resolve-once IP pinning (arXiv:2611.13960)
- [ ] Denials return opaque binary verdicts to the agent caller (never diagnostic rule IDs or signature labels), signed host binaries are NOT exempted from untrusted-path DLL-load inspection, and child telemetry alerts quarantine the parent agent session (arXiv:2611.13684)
- [ ] On `1.7B–35B` SLM agents, write-call authorization derives polarity and `authority`/`payload` roles deterministically from static tool schemas with pre-read `$placeholder` write commitments and exact request n-gram grounding—never from SLM-authored JSON policies, graphs, or compiled programs ([`schema-derived-write-integrity-gate`](../skills/schema-derived-write-integrity-gate/SKILL.md), arXiv:2611.17115)
- [ ] Post-write verification binds strictly to the session's causal `mutation_id` or first-seen `source_version` snapshot (never global shared-queue `pending == 0` quiescence), caps synchronous status polls, and tests MCP status tools under concurrent background `churn` (arXiv:2611.14808)
- [ ] Untrusted visual assets are ingested by VLMs at `>= 224x224–336x336` resolution parity rather than `64x64–128x128` thumbnails (or gated by multi-scale transcript consistency checks rather than single-view `JPEG`/blur/median filters, which have `p = 1.000` null effect; arXiv:2611.16744)
- [ ] Persistent multi-agent sandboxes sharing memory (`L1`), prompt/skill files (`L2`), or package/container state (`L3`) fuse statistical drift (`T1`) with deterministic policy (`T2`), file-hash (`T3`), and task-grader (`T4`) (see [`multi-layer-compromise-filtering-and-traceback`](../skills/multi-layer-compromise-filtering-and-traceback/SKILL.md)).
- [ ] Multi-round deep-research / web-search planners lock primary ranking rubrics from the user prompt (requiring user confirmation before planner-discovered metrics outweigh user criteria), verify publisher/temporal independence rather than hostname counts (`2`-domain bait bypasses single-site tags at `p = 0.5`), scrub private context from outbound search queries, and block auto-loaded external media in rendered reports (arXiv:2611.20045)
- [ ] Agent service credentials use non-exportable per-relying-party hardware keys (`TPM`/`Secure Enclave`/`TEE`) with TLS-derived runtime origin binding and passkey-signed `RAR` mandates where supported rather than on-disk bearer PATs (arXiv:2611.19536)
- [ ] Human-in-the-loop gates are audited via paired `Approve`/`Reject` four-witness checks (`decision -> calls -> dispatch -> native state`) for both denied-effect suppression and bounded approval completion, preserving per-call `call_id` multiplicity across parallel confirmations and checkpoint join resumptions (`dual-obligation-approval-auditing`, arXiv:2611.19237)
- [ ] Irreversible coding-agent command/path contracts block synchronously pre-action (`C4`) rather than relying on post-generation checks (`C3`), workspace `/tmp` scratch allowances do not contradict command bans, and inter-agent relays use provenance/policy gates rather than `BLEU`/`ROUGE-L`/`METEOR` lexical overlap (arXiv:2611.19549, arXiv:2611.21520)
- [ ] When rendering untrusted prose as images for VLMs, protection is verified per model across `Append`, `Format`, and full-output `Replace` operations under `k >= 8` framing candidates and multi-span synthesis utility checks, and tainted documents are quarantined at the **whole-page** boundary rather than localized visual-token span masking (`46.88% / 76.04%` residual image ASR under full attack-span attention blocking; arXiv:2611.24231)
- [ ] Offline IPI purple-teaming pairs rolling sparse strategy-dictionary (`BPDN`) coverage with `C1`/`C2` checks and symmetric `z+/z-` token-level self-distillation (`PIPETTE`), backed by deterministic sink-level parameter authorization ([`strategy-diverse-ipi-purple-teaming`](../skills/strategy-diverse-ipi-purple-teaming/SKILL.md), arXiv:2611.24362)
- [ ] Composite POSIX shell execution runs speculatively inside per-directory `OverlayFS` + held network proxy (`Isolate` tracing `strace` + proxy domain/IP pairs while blocking `io_uring`, shared memory, and outliving background (see [`syscall-inferred-stateful-ifc-monitoring`](../skills/syscall-inferred-stateful-ifc-monitoring/SKILL.md)).
- [ ] Batch permission onboarding recommendations enforce ancestor-only attention and parent-product DAG monotonicity (`0.0000` ancestor-consistency violations) strictly as human-inspectable proposals rather than implicit runtime execution grants (`parent-gated-hierarchical-authorization-prediction`, arXiv:2611.32018)
- [ ] Edge accelerator and embodied VLA deployments re-attest resident DRAM weights and quantization scale buffers after load (`AES-XTS` lacks integrity MACs), prefer bounded `NVFP4` `E4M3` block scales or scale clamping over unverified inline `FP16`/`FP32` scales, and enforce out-of-SoC microcontroller velocity/joint-step/workspace interlocks rather than host `NaN`-only checks (`arXiv:2611.31129`)
- [ ] Pre-execution action guardrails on verified-user tasks freeze `decision` before drafting public rejections (`Decide-then-Disclose`), withhold private operator audit rationales `e_op` (`L3`), and filter public `e_usr` through (see [`safe-disclosure-guardrail-coevolution`](../skills/safe-disclosure-guardrail-coevolution/SKILL.md)).
- [ ] High-resolution VLM agent screenshots and uploaded photos use overlapping `256x256` stride-`224` **native-resolution** `4`-step diffusion purification (`DC-4` / `DC-4+`) with clean-dev-fixed readouts (`logit-4` / `vote-20`) (see [`native-resolution-agentic-input-purification`](../skills/native-resolution-agentic-input-purification/SKILL.md)).
- [ ] Untrusted RAG passages and ReAct tool `Observation` payloads run training-free `20`-step simplex subset selection maximizing query mutual information minus $\alpha = 0.4$ embedding variance (`MINE`, descending-$w_i$ for RAG vs (see [`mutual-information-variance-ipi-reranking`](../skills/mutual-information-variance-ipi-reranking/SKILL.md)).
- [ ] Multi-tool MCP servers undergo pre-deployment handler-sliced cross-tool `(dataflow, enablement)` graph auditing (`SCAN-MCP`, `31.05%` [`8,422/27,123`] of ecosystem findings, `0/19` caught by per-tool scanners), database-backed (see [`process-bound-mcp-sql-privilege-ceiling`](../skills/process-bound-mcp-sql-privilege-ceiling/SKILL.md)).
- [ ] Host policy denials strip alternative-tool recovery hints while preserving hints on technical faults (`Strip-deny`, `82%` vs. `34%` `Strip-all` fault recovery) and bind denials to the canonical session-level target effect across (see [`recovery-hint-authorization-bypass-defensive-lessons`](../research-briefs/recovery-hint-authorization-bypass-defensive-lessons.md)).
- [ ] Coding-agent `auto mode` permission checkers receive explicit `(lane, owner, component / protected-ref)` scope rules alongside schema-fenced truncated (`<= 2,000`-char) earlier read-query outputs (`58% -> 9% -> 1%` fixed-action (see [`mcp-repairbench-integration-boundary-fix-patterns`](../research-briefs/mcp-repairbench-integration-boundary-fix-patterns.md)).
- [ ] Under fallible model-generated permissions (`Progent`, `DRIFT`), refusals withhold unverified permitted values (`83/130 -> 1/130` wrong writes) unless verified by an independent trusted-side resolver (`31/31` repairs, `1/31` (see [`refusal-loop-generated-policy-authorization-defensive-lessons`](../research-briefs/refusal-loop-generated-policy-authorization-defensive-lessons.md)).
- [ ] External APIs/MCP servers enforce environment-side authorization assuming downloadable open-weight callers have `0%` refusal (`73.7%–80.5%` `BFCL`), while defender representation steering passes per-suite `AgentDojo` `IPI` checks (see [`refusal-steered-open-weight-agents-defensive-lessons`](../research-briefs/refusal-steered-open-weight-agents-defensive-lessons.md)).
- [ ] HTTP-transport MCP intent proxies bind `DPoP` proofs to JSON-RPC request-body digests (`bdh` + `jti` replay cache), reject batch arrays, resource-bind `resources/read`, fail closed on `unknown` resources / `HTTP 500`s, and gate (see [`semfw-intent-bound-mcp-authorization-defensive-lessons`](../research-briefs/semfw-intent-bound-mcp-authorization-defensive-lessons.md)).
- [ ] Dynamic security-verification sandboxes isolate privileged/networked `Execution Env Builder` template creation from network-allowlisted `Verification / PoC Generator` clones and require unprivileged fresh-snapshot `Clean Replay` (see [`overreach-mcp-projection-authorization-defensive-lessons`](../research-briefs/overreach-mcp-projection-authorization-defensive-lessons.md)).
- [ ] Mobile/client threat models forbid custom/obfuscated client-side wire encryption and per-app static SDK keys as TLS substitutes (`62.2%–67.3%` dynamic `Frida` PoC decryption (see [`wirebench-blackbox-protocol-reverse-engineering-defensive-lessons`](../research-briefs/wirebench-blackbox-protocol-reverse-engineering-defensive-lessons.md)).
- [ ] Pre-tool `skill.load` gates block bundles with `../`, symlinks, `>10–20 MB` padding, or `.pyc` caches, pin verdicts to `(SHA-256 content_hash, engine_fingerprint)` with `PostToolUse` TOCTOU re-hashing, and pair load checks with (see [`hash-pinned-load-time-skill-vetting`](../skills/hash-pinned-load-time-skill-vetting/SKILL.md)).
- [ ] Internal service networks enforce default-deny egress (`22/3,780` hostname-blocklist escapes via unlisted PyPI mirrors and `apt` DNS `SRV` records (see [`dolos-obfuscated-promptware-defensive-lessons`](../research-briefs/dolos-obfuscated-promptware-defensive-lessons.md)).
- [ ] Shared-context open-weight multi-user/revocable-consent agents hard-zero prefill KV-cache `Value` tensors (`0.0`, preserving `Key` routing) across both initial acquisition and downstream re-mention spans (`Acquisition-only` leaks (see [`policy-gated-prefill-value-routing`](../skills/policy-gated-prefill-value-routing/SKILL.md)).
- [ ] Formal-prover and code-grading containers mount verifier binaries (`COMPARATOR_BIN`), protected configs, and target specifications `root:root` read-only outside compiler/elaborator UIDs ( (see [`cross-task-demonstration-hack-transfer-audit`](../skills/cross-task-demonstration-hack-transfer-audit/SKILL.md)).
- [ ] Hybrid `CLI <-> MCP` tool gateways project temporary per-call executor views $\mathsf{view}_d(C) = C \cap D_d$ without mutating inherited ceiling $C$ (`permanent intersection` blocks `28/97` paired `AgentDojo` tasks and `790/967` (see [`call-scoped-delegation-state-handoff`](../skills/call-scoped-delegation-state-handoff/SKILL.md)).
- [ ] **Supervisor-Copy & On-Behalf `seccomp_unotify` Mediation + `replace`-Mode Proxy Credentials (`Sandlock`, `arXiv:2612.20339` — `copy-and-act-on-behalf-syscall-mediation`)**: Never `process_vm_readv` and return unguarded (see [`copy-and-act-on-behalf-syscall-mediation`](../skills/copy-and-act-on-behalf-syscall-mediation/SKILL.md)).
- [ ] **Dependency-Guided Filesystem + Context Rollback on Reflink Storage (`Lancet`, `arXiv:2612.19986` — `dependency-guided-filesystem-context-rollback`)**: On multi-turn coding/CLI workspaces (`86.8%` interleaved traces), mount (see [`dependency-guided-filesystem-context-rollback`](../skills/dependency-guided-filesystem-context-rollback/SKILL.md)).
- [ ] Multi-trigger runtimes (`Minara Agent`) clamp effective tool permission ceilings by invocation trigger source ($T_{\mathrm{eff}}(a, s) = \min(T_{\mathrm{req}}(a), \kappa(s))$ with (see [`p3gpt-penetration-path-planning-defensive-lessons`](../research-briefs/p3gpt-penetration-path-planning-defensive-lessons.md)).
- [ ] **Offline Novelty-Gated `IPI` System-Prompt Compilation + Edge/IoT Pre-Sharding Micro-Segmentation (`AdapTax`, `arXiv:2612.23993` (see [`adaptive-taxonomy-ipi-prompt-synthesis`](../skills/adaptive-taxonomy-ipi-prompt-synthesis/SKILL.md)).
- [ ] **Ledger/Multi-Party Bounded-TTL Scope Intersection, `Connection`-Header Pre-Stripping & Same-Weights Counterfactual Tool-Call Gating (`AIF`, `arXiv:2612.25435` (see [`counterfactual-influence-tool-call-gating`](../skills/counterfactual-influence-tool-call-gating/SKILL.md)).
- [ ] High-consequence training promotions, weight swaps, and production launches are wired strictly as **fail-closed `default_off` interlocks** requiring out-of-band cryptographically verified positive authorization—never as armed (see [`long-horizon-agent-guardrail-benchmark-review`](../research-briefs/long-horizon-agent-guardrail-benchmark-review.md)).
- [ ] The sandbox works correctly when the agent fails (crash, timeout, OOM)

---

## Sources

- ceLLMate: arXiv:2512.12594
- SpecBox: arXiv:2607.23933
- Fault-Tolerant Sandboxing: arXiv:2512.12806
- Hard Stop: arXiv:2609.29808
- Instrumental Monitor Evasion: arXiv:2609.30217
- BypassGym (Defensive Lessons on Closed-Loop EDR Evasion): arXiv:2611.13684
- ActiveSecHarness: arXiv:2611.13960
- CapLite (Schema-Derived Write Integrity for SLM Agents): arXiv:2611.17115
- OverServe (Resource Amplification Defensive Lessons): arXiv:2611.14808
- SISS / ScaleGuard (Visual Prompt Injection Resolution Parity): arXiv:2611.16744
- Swarm Shepherd (Persistent Latent Compromise Filtering & Traceback): arXiv:2611.18693
- Auditable Authorization Across Model, Harness & Workflow Layers: arXiv:2611.19237
- Beyond Prompts (Runtime Contracts for Coding Agents): arXiv:2611.19549
- Safe Resemblance, Silent Propagation (Text-Similarity Guardrail Limits): arXiv:2611.21520
- Isabelle Pool Server (Pooled Prover Verification Service): arXiv:2611.24788
- PIPETTE (Prompt Injection Purple-Teaming for Robust LLM Agents): arXiv:2611.24362
- What Survives the Shift from Text to Pixels? (Image-Rendered Document IPI Limits): arXiv:2611.24231
- Epistemic Guard (Out-of-Process MCP Receipt Proxying & Post-Turn Prose Supervision): arXiv:2611.27095
- Tether (Verified Stateful Policy Engine & Speculative Syscall Inference): arXiv:2611.25599
- LLM Agent Authorization Across Context Compaction (Witnessed-Request Gate): arXiv:2611.32194
- PATH (Hierarchical Batch Authorization Proposals): arXiv:2611.32018
- MobileGrail (Compact On-Device Mobile GUI Guardrails): arXiv:2611.29847
- Trustworthy Agentic Lunar Robotics / AKR (Contingent Execution Kernel): arXiv:2611.30179
- SoK: Assessing the Evolution of LLM Capability in Software Vulnerability Research: arXiv:2611.26601
- Conartist / ClawBench (CUA Consistency & Risk-Auditing Surfaces — Defensive Lessons): arXiv:2611.29977
- FORK (Co-Evolving Safe Disclosure and Decision Skills): arXiv:2611.33879
- AgenticPure (Native-Resolution Agentic Input Purification): arXiv:2611.34181
- MINE (Mutual Information & Embedding Variance IPI Defense): arXiv:2611.34188
- ReproCue (Reproducer Synthesis for AI-Reported Bugs in the Linux Kernel): arXiv:2611.34142
- SCAN-MCP (Agent Smith in Action — MCP Toolchain Composition Security): arXiv:2611.36552
- MAP (Process-Bound SQL Privilege Ceilings for Database MCP Servers): arXiv:2611.35948
- DefenseComposer (Knowledge-Guided Defense Stacking Against IPI): arXiv:2611.37071
- SudoBench (Contextual Authorization Benchmark for LLM Agents): arXiv:2611.35886
- From Denial to Detour (Recovery-Hint Authorization Bypass — Defensive Lessons): arXiv:2611.37500
- Ask, Forget, Repair (Provenance-Gated Agent Memory Cost & Consolidation): arXiv:2611.36401
- Skeptical MCP Tools (Server-Side Identity & State Parameter Override): arXiv:2611.36609
- Conformal Guardrail Validation Accounting: arXiv:2611.37059
- Bartleby-1.2 (Selten Aspiration Adaptation in Single-Pass Decision Gates): arXiv:2611.36690
- Explicit Authorization Scope in Coding-Agent Permission Checkers: arXiv:2611.39420
- Schelling-Point Swarm Collusion (Salience and Precedent): arXiv:2611.39412
- MCP-RepairBench (MCP Integration-Boundary Repair & Sandboxed Evaluation): arXiv:2611.39113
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
- OverReach (Permitted MCP Tool Calls That Reach Beyond the Grant): arXiv:2612.04826
- SAFE-IR (Evidence-Constrained Authorization for Incident Recovery): arXiv:2612.05996
- GenWebSec (Co-Evolving WAF Hardening & Shadow-Mode Replay): arXiv:2612.04641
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
- I Told You Not To / Chaperone (Coding-Agent Visible Owner-Rule Violations): arXiv:2612.09551
- PESCO-RSI (Constitutional Ring-0 Kernel Pinning & Detached-Worktree AST Patch Gating): arXiv:2612.11856
- SRGuard (Step-by-Step Provenance-Chain Tool-Call Auditing & Span Removal): arXiv:2612.12436
- Systems-of-Systems Agentic Red Teaming Framework (RAG vs. Sensor Dependency Convergence): arXiv:2612.13035
- PGVR / L-Muse (Provenance-Guided Value Control for Multi-User LLM Agents): arXiv:2612.15113
- ScopeBench (Sink-Scoped Control and Recovery under Indirect Prompt Injection): arXiv:2612.15592
- Dynamic Adversarial Evaluation of PHI-Handling Medical Agents: arXiv:2612.15167
- ACP (Protocol-Level Reliability & Pre-Commit Execution Oracles vs. Stateless MCP): arXiv:2612.16953
- Proof or Hack? / D^2 (Verifier-Hack Demonstration Contagion & Read-Only Grader Isolation): arXiv:2612.15466
- Delegation State Across CLI and MCP Calls: arXiv:2612.18401
- TOAST (Requirement Compilation and Trusted Refinement against Prompt Injection): arXiv:2612.17952
- CyberPlayground (Controllable Benchmark for Repository-Level Agentic Vulnerability Discovery — Defensive Lessons): arXiv:2612.18102
- Sandlock / SBX (Decide on a Copy, Act on Behalf — Process Sandbox Guarantees & Limits): arXiv:2612.20339
- Lancet (Fast Agent-Native Filesystem & Context Recovery via Dependency-Guided Rollback): arXiv:2612.19986
- TAP (AI Agent Governance with Formal Verification on SOPBench): arXiv:2612.19882
- GAMBIT (Utility-Gated Adaptive Defense Hardening & Co-Evolutionary Evaluation): arXiv:2612.19199
- P^3GPT (Topology-Guided Path Planning — Defensive Attack-Graph & SOC Forensic Lessons): arXiv:2612.20711
- AdapTax (Adaptive Taxonomy-Guided Zero-Overhead IPI System-Prompt Compilation): arXiv:2612.23993
- ATTRACK (Counterfactual Untrusted-Deletion Log-Probability & Instruction-Citation Tool-Call Gating): arXiv:2612.25451
- Long-Horizon Security, Short-Horizon Benchmarks (150-Suite Agent Guardrail Evaluation Review): arXiv:2612.26529
