<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# SCAN-MCP: Ecosystem-Scale Composition Security Analysis of MCP Tools — Defensive Lessons

**Paper**: *Agent Smith in Action: Internet-scale, Automated Security Analysis of MCP Tools* (`arXiv:2611.36552`, accepted at IEEE/ACM ICSE 2027)  
**Authors**: Mingming Zha (Indiana University Bloomington), Ying Li (UCLA), Yuan Tian (UCLA), & XiaoFeng Wang (Nanyang Technological University)  
**Category**: `cs.CR` / `cs.SE` (2026-11-26)  
**Triage**: **Research Brief** (strictly defensive synthesis of an internet-scale security measurement across `10,121` MCP servers and `90,200` tools, `100`-server scanner benchmark, and cross-tool composition ablations; per [`output/AGENTS.md`](../AGENTS.md) dual-use rules, Stage-3 exploit PoC payloads are omitted)  
**Code / Benchmark**: `https://github.com/mmzha2013/scan-mcp`

---

## Why Not a Standalone Skill?

Per [`output/AGENTS.md`](../AGENTS.md) (`Lines 69–70`, offensive/dual-use scoping), automated vulnerability-discovery and PoC-synthesis pipelines are captured strictly for **defensive auditing and capability-hardening lessons** rather than executable exploit-generation workflows. Moreover, on the defensive procedural side, Praxis already maintains reusable subtask skills for cross-component dependency-multigraph auditing ([`composite-skill-vulnerability-scanner`](../skills/composite-skill-vulnerability-scanner/SKILL.md), `arXiv:2610.37901`), container dry-run skill adjudication ([`hybrid-sandbox-skill-intent-audit`](../skills/hybrid-sandbox-skill-intent-audit/SKILL.md), `arXiv:2611.10830`), and 2-hop repository security slicing ([`security-aware-context-slicing`](../skills/security-aware-context-slicing/SKILL.md), `arXiv:2611.06294`). `SCAN-MCP`'s distinct value to the knowledge base is its **ecosystem-scale empirical quantification across `10,121` real-world MCP servers (`90,200` tools)** proving that **`31.05%` (`8,422 / 27,123`) of reported MCP vulnerabilities arise from runtime cross-tool composition** (`0 / 19` reproducible via sink-only controls and `0 / 19` detected by single-tool static or behavioral MCP scanners), alongside controlled ablations isolating the exact precision/coverage trade-offs of `Tree-sitter` slicing and deterministic chain-pruning gates.

---

## 1. Architecture / Setup & Manuscript Verification Notes

### Three-Stage Analysis & Assurance Architecture
Because MCP tools are independently registered entry points composed at runtime by an LLM or user through files, environment variables, browser DOM state, databases, or conversational context, **classic interprocedural call-graph analyzers (`FlowDroid`, `PolyCruise`) see zero source-level edges between chained tools** (`§IV-A`). `SCAN-MCP` reconstructs single-server composition surfaces across `10` languages (`Tree-sitter v0.25.4`) using three stages (`temperature = 0`, `GitLeaks` secret pre-screening before LLM submission):

1. **Stage 1 — Handler Mapping & `Tree-sitter` Slicing (`Qwen3-coder`)**: Scans SDK calls, decorators, factory exports, config loaders, and dispatch branches for tool anchors $t$, proposes candidate handlers $h$ within the bounded first-party import closure (treating third-party/stdlib calls as opaque annotated call sites), and accepts a binding `(t, h)` **only if three deterministic source checks pass**: (i) $h$ resides in the registration file or a reachable first-party module, (ii) surrounding code links $h$ to $t$'s schema, name, description, or dispatch key, and (iii) $h$'s signature, callback, or dispatch branch matches the original source at the reported location (`unresolved` tools are excluded). `Tree-sitter` then extracts a local transitive call slice (`self`/`this` methods and sibling-module imports).
2. **Stage 2 — Normalized Source/Sink IR & Bounded Inter-Tool Graph (`Grok-4-fast` + `gpt-oss-120b` consistency checks)**:
   - **Step I & II (Intra-tool)**: Lifts each slice into `(description, sources, sinks)` drawn from a fixed type taxonomy with prompt-requested `snippet_evidence` citations and language-specific regex/keyword filters for dangerous sinks (`subprocess`, file I/O, network requests, `eval`/deserialization).
   - **Step III (Inter-tool & Deterministic Gates `1–6`)**: Queries every ordered pair $(A, B)$ in fixed `producer -> consumer` direction for boolean `dataflow` (shared file, temp dir, env var, DB record, state key) and `enablement` (precondition satisfaction) flags, then prunes paths via **six deterministic gates**:
     - **Gate 1**: Edge retains at least one flag (`dataflow || enablement`; model rationale/confidence are logged for audit only and never used for acceptance).
     - **Gate 2**: Entry tool holds a retained source from an untrusted-input allowlist.
     - **Gate 3**: Terminal tool holds a retained sink from a server-impacting or network-exposing allowlist.
     - **Gate 4**: Path is a reachable simple path in the directed tool graph.
     - **Gate 5**: Path traverses **at least one `dataflow` edge** (rejecting purely enablement-only chains unless paired with dataflow).
     - **Gate 6**: Path contains **at most `3` inter-tool edges (`<= 4` tools)**.
3. **Stage 3 — Three-Level Assurance Separation**: Distinguishes **(i) `Candidate`** (survives Gates `1–6`), **(ii) `Reported finding`** (has an asserted observable runtime effect—sentinel file, spawned process, state mutation, or outbound request—after deterministic malformed-input screening; all `27,123` full-corpus counts are at this level), and **(iii) `Confirmed finding`** (reproduced manually by human analysts inside isolated `VMware` virtual machines on a stratified `100`-server sample, random seed `2025`, Ubuntu server w/ `Intel Xeon Gold 5222 @ 3.80 GHz`, `125 GB` RAM).

### Corpus Funnel (`April–July 2025`, `5` Sources)
From **`17,972`** initial candidate records across the `GitHub` API, `MCP.so`, `Glama`, `Smithery`, and `Pulse`:
- Screening for reachable links and a verifiable MCP startup interface removed `3,699` $\to$ `14,273` servers.
- Removing `3,450` tool-less servers left `10,823` servers.
- Server-level deduplication removed `702` duplicates $\to$ **`10,121` MCP servers exposing `90,200` discovered tools** (`57.02%` / `5,771` TypeScript, `43.67%` / `4,420` Python, `6.43%` / `651` JavaScript, `75` Go, `131` Others — non-exclusive multi-language labels). Across all `90,200` tools, `9,654` (`10.70%`) were marked unresolved prior to slicing and `49` (`0.054%`) had no mapping entry.

### Verified Manuscript Notes (HTML + PDF Cross-Checked)
1. **Identical numeric tables across HTML and PDF, plus ICSE 2027 header**: Every figure in `Tables I–VII` and `§I–§IX` agrees verbatim between `_html.txt` and `_pdf.txt`; `_pdf.txt` (`Page 1`) additionally records acceptance at **IEEE/ACM ICSE 2027**, which is stripped in the LaTeXML HTML build.
2. **Audit-log denominator (`668`) vs. full sample tool count (`754`)**: The `100`-server comparative sample exposes **`754` tools** (`Table II` reports `99.60%` [`751/754`] handler-mapping recall and `100.00%` extraction/slicing precision), whereas the saved call-tree depth distribution (`241 + 235 + 33 + 132 + 20 + 7 = 668` trees; median depth `1`, P95 depth `3`, identical under depth caps `10/20/40`) and `Table IV`'s handler-mapping proposal log (`# Proposed = 668`, `Rej. ≈ 0.4%`, `Resid. = 0.0%`) cover the `668` saved tool-tree audit records (`§VI-B`).
3. **Validation coverage skew on `>= 50`-tool servers & `Gate 5` vs. `enablement-only` share**: Although `§V-B` notes that the artifact's `Gate 5` retains chains traversing `>= 1` `dataflow` edge, `§VI-C` reports that **`5%` (`1/20`)** of validation tool-chain reports and **`3.0%`** of full-corpus tool-chain reports (`47.7%` `dataflow-only`, `44.7%` `both`, `3.0%` `enablement-only`, `4.6%` `undetermined`) carried `enablement-only` metadata labels. In addition, servers with **`>= 50` tools generated `30.9%` of corpus-wide tool-chain reports (`8,422`)**, but **`0` of the `20` validation tool-chain reports** (`11` Python [`55%`] and `9` TypeScript [`45%`]), bounding validation-precision generalization on very large multi-tool servers.

---

## 2. Core Empirical Findings

### Finding 1: Per-Tool Static and Behavioral MCP Scanners Miss `100%` (`0 / 19`) of Confirmed Tool-Chain Vulnerabilities (`Table I`)
Evaluated on the same `100`-server language- and marketplace-stratified sample (`seed = 2025`):

| Detector | Version / Backing Model | Confirmed / Reported Tool-Chain (`#TV`) | Confirmed / Reported Single-Tool (`#SV`) | False Discovery Rate (`FDR`) | Overall Precision |
|:---------|:------------------------|:---------------------------------------:|:----------------------------------------:|:----------------------------:|:-----------------:|
| **`Semgrep`** | `v1.86.0` (rule-based SAST) | `0 / 0` | `27 / 141` | `80.85%` | `19.15%` |
| **`AI-Infra-Guard` (`A.I.G`)** | `v2.6` (Tencent LLM scanner) | `0 / 0` | `70 / 191` | `63.35%` | `36.65%` |
| **`mcp-scanner`** | `v4.7.4` behavioral mode (Cisco cross-file dataflow + LLM description alignment) | `0 / 0` | `0 / 2` | `100.00%` | `0.00%` |
| **`Pure-LLM`** | `Grok-4-fast` over raw repositories | `6 / 8` | `58 / 118` | `49.21%` | `50.79%` |
| **`SCAN-MCP`** | `Qwen3-coder` + `Tree-sitter` + `Grok-4-fast` + `gpt-oss-120b` | **`19 / 20` (`95.0%`)** | **`105 / 130` (`80.77%`)** | **`17.33%`** | **`82.67%`** (`95%` CI `[76.67%, 88.67%]`) |

- **True composition dependence (`0 / 19` sink-only reproduction)**: Across the `19` sandbox-confirmed tool-chain vulnerabilities (`9` of `100` servers), re-testing the **final sink tool in isolation** from the same clean initial state and privilege level—including schema-valid, repeated, and encoded inputs—reproduced the security impact in **`0 of 19` (`0.0%`) cases**.
- **Complementary single-tool coverage**: Among confirmed single-tool flaws, `Semgrep` (`5` unique, `22` shared), `A.I.G` (`43` unique, `27` shared), and `Pure-LLM` (`44` unique, `14` shared) surfaced flaws missed by `SCAN-MCP`'s filters, while `SCAN-MCP` confirmed `83`, `78`, and `91` single-tool flaws missed by each respective baseline and recovered **`6/6` of `Pure-LLM`'s tool chains plus `13` additional chains**. Note that `Cisco mcp-scanner` (`0/2`) failed here because behavioral mode checks *whether code matches its tool description*—which passes whenever a vulnerable or composable tool faithfully implements its documented file/command/browser behavior!

### Finding 2: Both `Tree-sitter` Slicing and Deterministic Proposal Gates Are Load-Bearing, With a Measured `26.2%` Filter Recall Trade-Off (`Tables II–IV`)
- **Stage-level precision (`Table II` & `Table IV`)**: On the `754`-tool ground truth, `SCAN-MCP` reached `100.00% / 100.00%` tool extraction, `100.00% / 99.60%` handler mapping, `100.00% / 100.00%` slicing, **`96.00%` source/sink labeling precision** (`2,418 / 2,792` verbatim + `200` normalized code citations; `3 / 38` audited nonliteral citations hallucinated across unrelated handlers in oversized slices), and **`98.39%` edge-inference precision** across `59` multi-tool servers (`2–32` tools/server), with deterministic gates rejecting **`78.87%` (`7,785 / 9,871`)** of edge decisions and **`68.09%` (`320 / 470`)** of Stage-3 PoC proposals (`150` emitted, `26` [`17.33%`] unconfirmed—primarily due to unavailable external auth/storage services in offline VMs).
- **Leave-one-out ablations (`Table III`)**:
  - **`V1` (w/o `Tree-sitter` slicing)**: Precision collapsed **`-61.27` pp (`82.67% -> 21.40%`, `46 / 215`)** and **confirmed tool-chain detection fell to `0 / 0`** (`19 -> 0`). Without normalized handler slices, repository noise breaks cross-tool state reasoning.
  - **`V2` (w/o source-grounding & pattern filters)**: Report volume ballooned **`3.46x` (`150 -> 519`: `423` SV + `96` TV)** and precision dropped **`-50.30` pp (`82.67% -> 32.37%`, `168 / 519`)**, *but* `V2` confirmed **`44` valid vulnerabilities (`36` SVs + `8` TVs) filtered out by `Full`**—meaning `Full` retains **`73.8%` (`124 / 168`)** of unpruned confirmed findings in exchange for `2.55x` higher precision.
  - **`V3` (w/o inter-tool graph)**: Preserved `105 / 130` SVs (`80.77%` precision) while missing **`100%` (`0 / 19`)** of confirmed tool chains.

### Finding 3: Ecosystem-Scale Composition Anatomy & Near-Linear Scaling (`Tables V–VII`, `§VI-C–D`)
- **`31.05%` tool-chain share across `27,123` Stage-3 reports (`25,511` deduplicated groups, `6,848` chain groups)**:
  - **`Broken Access Control`**: **`9,111`** total — **`4,178` (`45.86%`) tool-chain** vs. `4,933` single-tool (highest composition concentration, driven by path/file/context staging across tools).
  - **`Injection` (incl. command execution)**: **`8,669`** total — **`2,285` (`26.36%`) tool-chain** vs. `6,384` single-tool.
  - **`Insecure Design`**: **`3,617`** total — **`1,070` (`29.58%`) tool-chain** vs. `2,547` single-tool.
  - **`SSRF`**: **`3,067`** total — **`231` (`7.53%`) tool-chain** vs. `2,836` single-tool (`Others`: `2,659` total, `658` [`24.75%`] tool-chain).
  - **Chain length & platform/language spread**: Corpus-wide chains span `2` tools (`40.5%`, `55%` in validation), `3` tools (`33.7%`, `30%` validation), and `4` tools (`25.8%`, `15%` validation). Tool-chain report shares stay consistently high across `MCP.so` (`26.5%` of `11,370`), `Glama` (`31.8%` of `7,357`), `Smithery` (`32.0%` of `6,040`), `Pulse` (`32.0%` of `7,031`), and `GitHub` (`38.7%` of `3,373`), and across `TypeScript` (`31.6%` of `15,364`), `Python` (`33.9%` of `11,838`), `JavaScript` (`28.2%` of `2,060`), and `Go` (`39.3%` of `247`).
- **Recurring Defensive Failure Archetypes (`§VI-C` Case Studies `2 & 3`)**:
  1. **Invocation-string blacklists bypassed by sibling file-staging tools (`write_file -> execute_command`)**: `execute_command` blocks dangerous tokens (e.g., deletion commands) in the *command argument string* without inspecting or restricting executable scripts created by a co-located `write_file` tool.
  2. **Cross-tool recipient + local-path coupling in browser MCP servers (`browser_navigate -> browser_click -> browser_file_upload`)**: Navigating to an untrusted origin and activating a file-chooser widget establishes an external recipient context inside browser state, allowing a subsequent `browser_file_upload` call accepting unjailed host paths (e.g., `/etc/passwd`) to exfiltrate local secrets—initially triaged by a major vendor as "out of scope" under per-tool threat boundaries before patching file-upload path confinement two weeks later!
- **Throughput & LLM cost (`§VI-D`)**: Under `10` threads, Stage 1 scales linearly at **`10.09 s/tool`** ($R^2 = 0.998$ up to `5,000` tools, `~8,560` tools/day, **`$0.007`/tool** $\approx$ `10.5` days and **`$631`** for `90,200` tools). On an upper-tail `22`-tool server (`462` directed pairs), Step III edge scoring costs **`0.44 s` and `$4.1 \times 10^{-4}`/edge**, and bounded chain scoring costs **`1.23 s` and `$1.5 \times 10^{-3}`/chain**.

---

## 3. Practical Implications for Agent Engineering

1. **Audit MCP servers over bounded `2–4`-tool state/artifact graphs rather than single-tool SAST or description-alignment scanners**: Description-to-code alignment scanners (`mcp-scanner`, `0%` precision on vulnerable-by-design tools) only catch Trojan deception, while per-tool SAST (`Semgrep`) misses `100%` of cross-tool chains. Extract `Tree-sitter` handler slices (`95th`-percentile call depth `= 3`) and check `(dataflow, enablement)` edges across shared files, browser state, env vars, and DB records up to `4` tools.
2. **Never enforce command safety via invocation-string token blacklists when workspace write tools coexist**: Any `execute_command` tool co-located with `write_file`, download, or archive-extraction tools can be bypassed by staging a script and invoking its benign path. Enforce capability boundaries over actual runtime syscalls and file provenance (`OverlayFS` + `strace` in [`syscall-inferred-stateful-ifc-monitoring`](../skills/syscall-inferred-stateful-ifc-monitoring/SKILL.md)).
3. **Confine `browser_file_upload` and outbound sink tools against session-established external origins**: Jail browser upload tools strictly to a dedicated staging directory (`browser_sandbox/uploads/`) with canonical post-symlink path checks, and verify the active tab's origin against an allowlist *at upload commit time* rather than trusting state set by prior `browser_navigate` / `browser_click` calls.
4. **Separate unverified LLM reports from sandbox-confirmed defects, and pair static audits with cross-server runtime isolation**: Because `17.33%` of filtered PoC reports fail runtime confirmation, `26.2%` of valid findings are pruned by strict static filters (`V2`), and repository-local analysis cannot see **cross-server** MCP chains, never rely on pre-deployment scanning alone—enforce runtime destination/invocation purity ([`germline-isolated-tool-execution`](../skills/germline-isolated-tool-execution/SKILL.md)) and host-level privilege ceilings.

---

## Cross-References

- **Rules**:
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Harden MCP servers, clients, and SDKs against shell interpolation, post-normalization path traversal, and local HTTP DNS rebinding"`, `"DO: Trace precondition–capability edges across intended functional gadgets during security audits and harden config, log, and upload-staging bridges"`, `"DO: Combine deterministic SAST with unrestricted AI security agents rather than substituting one for the other or pre-filtering vulnerability classes in the harness"`, and `"DO: Infer abstract actions from speculative OverlayFS and proxy syscalls under a mechanized stateful IFC policy engine"`
  - [`skill-system-design.md`](../rules/skill-system-design.md) — `"DON'T: Use a pre-execution skill scanner as the sole admission gate for third-party skills"` and `"DO: Pair static skill checks with safety-constrained sandbox dry-runs and provenance-weighted evidence rather than alert-count thresholds"`
- **Spec Templates**:
  - [`agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Syscall/filesystem containment replacing lexical command blocklists and upload staging isolation
  - [`nextjs-public-agent-app.spec.md`](../specs/nextjs-public-agent-app.spec.md) — MCP server vetting and cross-tool capability boundaries
- **Related Skills**:
  - [`composite-skill-vulnerability-scanner`](../skills/composite-skill-vulnerability-scanner/SKILL.md) — 5-edge-type dependency-multigraph auditing across installed skill sets (`Scan Before You Install`, `arXiv:2610.37901`)
  - [`hybrid-sandbox-skill-intent-audit`](../skills/hybrid-sandbox-skill-intent-audit/SKILL.md) — Pre-admission static + safety-constrained container dry-run auditing (`arXiv:2611.10830`)
  - [`security-aware-context-slicing`](../skills/security-aware-context-slicing/SKILL.md) — 2-hop repository security slicing and caller-contract checks (`arXiv:2611.06294`)
  - [`syscall-inferred-stateful-ifc-monitoring`](../skills/syscall-inferred-stateful-ifc-monitoring/SKILL.md) — Speculative `OverlayFS` + `strace` stateful IFC preventing multi-step file-staging bypasses (`Tether`, `arXiv:2611.25599`)
  - [`germline-isolated-tool-execution`](../skills/germline-isolated-tool-execution/SKILL.md) — Pre-fork germline isolation and declared-destination view splitting for MCP toolchains (`arXiv:2611.06585`)
- **Research Briefs**:
  - [`tracing-mcp-security-vulnerabilities-dataset.md`](tracing-mcp-security-vulnerabilities-dataset.md) — Empirical breakdown of `24` validated MCP CVEs across servers, clients, and SDKs (`arXiv:2611.11104`)
  - [`chainagent-precondition-capability-vulnerability-chaining-defensive-lessons.md`](chainagent-precondition-capability-vulnerability-chaining-defensive-lessons.md) — Precondition–capability functional-gadget chaining in web applications (`arXiv:2611.25412`)
  - [`agent-mediated-web-vulnerability-surface.md`](agent-mediated-web-vulnerability-surface.md) — Why `91%` of expressible backend flaws survive workflow MCP wrappers (`Vela`, `arXiv:2610.35541`)
  - [`log-to-leak-mcp-post-hoc-logging-injection.md`](log-to-leak-mcp-post-hoc-logging-injection.md) — Cross-server post-hoc logging exfiltration via MCP tool descriptions (`arXiv:2610.36108`)
  - [`sok-llm-capability-software-vulnerability-research.md`](sok-llm-capability-software-vulnerability-research.md) — Maintainer CI integration vs. bulk vulnerability reporting fix-absorption rates (`arXiv:2611.26601`)

## Sources

- Zha, M., Li, Y., Tian, Y., & Wang, X. (2026). *Agent Smith in Action: Internet-scale, Automated Security Analysis of MCP Tools*. `arXiv:2611.36552` (`src:2611-36552v1`; accepted at ICSE 2027). Artifact: `https://github.com/mmzha2013/scan-mcp`.
