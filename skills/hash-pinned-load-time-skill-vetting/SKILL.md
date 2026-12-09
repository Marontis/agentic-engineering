---
name: hash-pinned-load-time-skill-vetting
description: >
  Vet third-party agent skill bundles synchronously at the pre-tool load boundary
  (`skill.load` / `tool.pre_call` NLIP Type-3 hook) by enforcing structural bundle
  hygiene, pinning verdicts to `(content_hash, engine_fingerprint)` cache keys,
  verifying LLM-scanner analyzer completion fail-closed, separating malicious-intent
  verdicts from vulnerability warnings, and handing only verified bytes (or post-load
  re-hash aborts) to the host harness alongside runtime action monitoring.
source: "arXiv:2612.09027"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Hash-Pinned Load-Time Skill Vetting at the Pre-Tool Boundary

## When to Use

Use this procedure when an autonomous coding agent, multi-agent orchestrator, or protocol gateway (`NLIP` / `MCP` / IDE plugin) dynamically loads third-party or locally editable skill bundles (`SKILL.md` instructions plus optional scripts and reference files) at task execution time (`skill.load` / `skill.run`) and:
- Marketplace or install-time scans can go **stale** because publishers, git submodules, or local workspace tools mutate skill files *after* installation without mandatory re-vetting.
- Most skill bundles are pure natural-language prose (**`71.9%` of `3,914` benign `MalSkillBench` skills consist of a single `SKILL.md` with zero code**), rendering code-only static analyzers blind while full Docker dry-run sandboxes (`2–7 min` in [`hybrid-sandbox-skill-intent-audit`](../hybrid-sandbox-skill-intent-audit/SKILL.md)) are too slow for synchronous first-load checks.
- You need a **framework-portable pre-tool enforcement boundary** (`ECMA-430` / `ECMA-431` Type-3 `tool.pre_call` extension fulfilling the proposed `ECMA-434` Profile 3 *Verification of loaded components* objective) with millisecond repeat-load cache hits (**`1.4 ms` median, `2.4 ms` p95**).

**Do NOT use when:**
- Used as the **sole defense without provenance attestation and runtime capability/output monitoring** (`"DON'T: Use a pre-execution skill scanner as the sole admission gate for third-party skills"` in [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md)): load-time scanners and model self-refusal share a **correlated blind spot** on `Agent Control` prompt injections (`B10–B15`: role hijack, goal hijack, safety bypass, content manipulation), flagging only **`41%`** overall (`10%` content manipulation, `23%` goal hijack, `27%` role hijack) and catching only **`5 / 38` (`13.2%`)** of injections actually followed by `gpt-oss-120b` (`arXiv:2612.09027`, `Table 4`, `§5.2`). Always pair load-time vetting with post-load action authorization ([`poisoned-skill-tool-call-authorization`](../poisoned-skill-tool-call-authorization/SKILL.md)).
- Auditing **asynchronous marketplace submissions or CI pull requests** where `2–7 min` latency is acceptable: run full safety-constrained dry-run execution ([`hybrid-sandbox-skill-intent-audit`](../hybrid-sandbox-skill-intent-audit/SKILL.md)) and cross-skill dependency-multigraph checks ([`composite-skill-vulnerability-scanner`](../composite-skill-vulnerability-scanner/SKILL.md)) prior to registry admission.
- Screening **remote A2A `/.well-known/agent-card.json` discovery metadata** rather than loaded local skill bundles: use [`agent-card-discovery-validation`](../agent-card-discovery-validation/SKILL.md) (`SecCARD`, `arXiv:2611.18887`).

## Core Insight

Install-time skill hashes detect drift only if enforced at the exact moment bytes enter the agent's context, yet naively wiring published static or LLM skill scanners into a load-time hook fails across four operational surfaces measured in `Sentinel` (`arXiv:2612.09027`) on `MalSkillBench` (`7,128` labeled skills: `3,214` runtime-verified generated malicious [`1,346` code injection `CI`, `1,300` prompt injection `PI`, `568` `Mixed`] + `3,914` benign ClawHub skills, partitioned `30%` dev / `70%` held-out test [`2,235` malicious, `2,734` benign], plus `193` wild marketplace malicious skills and a stratified `1,300`-skill LLM-mode sample with `gpt-oss-120b`):

1. **Static rules miss plain-language prompt injection, while uncalibrated LLM modes collapse precision**: On the `4,969`-skill held-out test split (`Table 2`), static `Cisco skill-scanner v2.3.2` (`47.0%` overall DR, `9.1%` FPR, `0.594` F1) and `NVIDIA SkillSpector v2.13.7` (`35.0%` DR, `10.4%` FPR, `0.474` F1) caught `73.3%` `CI` and `74.7%` `Mixed` together (`56.8%` overall DR at `15.3%` FPR, `0.648` F1; `36.4%` DR at `7.8%` FPR for `P1:block`), **but only `32.0%` of `PI` (`28.7%` Cisco, `17.3%` SkillSpector; `20.1%` `P1:block`)**. On the `1,300`-skill LLM sample test split (`Table 3`, `300` test `PI` [`299` valid paired in `Appendix C`], `400` benign), `SkillSpector LLM` (`52 s` median) caught `82.3%` `PI` / `99.5%` `CI` **at an unusable `51.0%` benign FPR**, whereas pairing `Cisco static` with `Tencent A.I.G skill-scan v0.2.2` (`18 s` median cold check; `8 s` normal / `28 s` malicious / `41 s` suspicious) lifted `P1` `block+review` `PI` detection from **`34.3%` to `56.0%`** ($p < 0.001$; `80.5%` `CI`, `82.0%` `Mixed`, `13.2%` FPR vs. `15.5%` static `P1` with failed scans reviewed [`15.3%` `Static: Cisco or SkillSpector` in `Table 3`], $p = 0.18$) and cut automatic benign blocks from **`6.8%` to `2.8%`** ($p < 0.001$; `PI` auto-blocks `20.7% -> 24.7%`, $p = 0.07$).
2. **Separating `"malicious"` intent from `"suspicious"` vulnerability findings rescues `1%` base-rate precision**: `14 of 15` benign test skills rated `HIGH` by `A.I.G` were labeled `suspicious` (e.g., passwordless `sudo` or plaintext key weaknesses) rather than `malicious`. Gating on `A.I.G`'s explicit **`"malicious"` verdict** (`omitted by A.I.G's v0.2.2 CLI` and recovered only via its Python API) achieved **`0.5%` benign FPR** (`0/106` benign across `3` repeat runs) while detecting **`49.5%` `PI`, `65.5%` `CI`, and `62.9%` `Mixed`** (`58.5%` weighted DR in `Table 5`)—raising automatic-block positive predictive value at a realistic `1%` marketplace malicious base rate from **`5%` (static pair `P1`) and `12%` (`Cisco static + A.I.G` `P1`) to `53%`** (`Policy P2` blocked `61.9%` weighted malicious at `3.2%` benign FPR).
3. **Scanners fail silently while reporting `success`**: In batch mode, one static scanner stopped after `32` skills while exiting cleanly (`§5.1`); `SkillSpector LLM` failed to complete all LLM analyzers on `8 / 1,300` skills (`0.6%`) and **reported `success` on `6 / 8`** after silently degrading to static rules only (`§5.2`); `A.I.G`'s CLI (`39 / 1,300 = 3.0%` invalid on empty model output) inserted a benign placeholder string after retries; and `Cisco`'s `10 MB` file cap missed a `21 MB`-padded wild malicious `SKILL.md` while assigning `HIGH` to `4` benign skills with invalid UTF-8 (`Appendix E`).
4. **Correlated blind spot on `Agent Control` (`B10–B15`) and `20.7%` scan-to-scan verdict drift**: Across all `400` sample `PI` skills (`Table 4`, captioned across the `1,300`-skill sample: `107` harmful-action `B1–B9` + `293` agent-control `B10–B15`), `Cisco + A.I.G` flagged **`91%` of harmful-action skills vs. `41%` of agent-control skills** (`16%` static-only; `10%` content manipulation, `23%` goal hijacking, `27%` role hijack, `46%` system-prompt leak, `61%` safety bypass, `67%` instruction override). When `gpt-oss-120b` loaded those `400` skills (`387` valid trials), it refused `69%` of harmful-action skills (`following 1/106`) but only `7%` of agent-control skills (**`following 37/281`**, `38/387 = 9.8%` total; `qwen-3.8-27b` followed `2/398`, dual-judge agreement `95%`, $\kappa = 0.71$), and **`Sentinel P1` had flagged only `5 / 38` (`13.2%`: `1` blocked, `4` review) of the injections that actually worked vs. `60%` of the `349` that failed** ($p < 0.001$). Across `3` valid `A.I.G` scans on `184` skills (`Appendix E`), `>= HIGH` verdicts flipped on **`20.7%`** (`37.2%` of `78` malicious, `8.5%` of `106` benign; `"malicious"` flipped on `34.6%` of malicious skills, `0%` benign).

## Step-by-Step Procedure

### Step 1: Intercept `skill.load` / `skill.run` via a Boundary-Only Pre-Tool Envelope and Structural Hygiene Gate

1. Place a Type-3 pre-tool interceptor (`tool.pre_call` over authenticated TLS `NLIP` `ECMA-430`/`431`, [`nlip-agent-message-envelope`](../nlip-agent-message-envelope/SKILL.md), or an out-of-process pre-tool gateway) between the agent loop and its skill loader so decisions rely **strictly on the serialized skill bundle, verdict cache, and policy**—never on the agent's internal chain-of-thought or self-described summaries (`"DON'T: Evaluate privileged agent actions using unescaped raw transcripts in blocking monitors"` in [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md)).
2. Before invoking any scanner, run deterministic structural hygiene checks on the bundle and **hard-block** malformed archives containing:
   - Absolute paths, `../` parent-directory traversals, duplicate normalized relative paths, symbolic links, FIFOs, or device nodes (`"DO: Sweep and strip symlinks, FIFOs, sockets, and special device files from agent working directories after workload exit before hashing or sealing"` in [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md)).
   - Bundle sizes exceeding your verifier ceiling (`20 MiB` in `Sentinel`) or single files exceeding any constituent scanner's parser cap (`10 MB` for `Cisco skill-scanner`, preventing `21 MB` padding evasion).
3. Flag any bundle containing invalid UTF-8 prose or **compiled bytecode caches / opaque binaries** (`.pyc`, `__pycache__`, `.so`, `.whl`) that source-only scanners ignore (`PyCache Trap`), stripping or escalating them to `review`/`block` rather than emitting `allow`.

### Step 2: Pin Verdicts to `(content_hash, engine_fingerprint)` Before Scanning

1. Compute a single canonical `SHA-256` **`content_hash`** over the sorted sequence of `(relative_path, exact_file_bytes)` across every file in the skill bundle.
2. Compute an **`engine_fingerprint`** over the exact version identifier of every active scanner, analyzer model ID, and policy configuration.
3. Query the tamper-protected verdict cache on `(content_hash, engine_fingerprint)`:
   - On a **cache hit** (`1.4 ms` median / `2.4 ms` p95), return the cached structured verdict immediately—preserving first-scan determinism so an attacker or retry loop cannot re-roll a `20.7%`-variance LLM scanner on the same bytes.
   - On a **cache miss** (including any `1`-byte post-install file edit or scanner/policy upgrade), proceed to Step 3 and log hash transitions across repeated edits of the same skill identifier to detect byte-perturbation re-scan probing.

### Step 3: Execute Isolated Parallel Scanners with Explicit Analyzer-Completion Validity Gates

1. Materialize a temporary read-only copy of the bundle inside an **isolated, network-restricted worker sandbox** (never running third-party scanner parsers directly in an unisolated host interpreter) and invoke complementary scanners in parallel—pairing a fast deterministic static code/rule scanner (`e.g., Cisco skill-scanner` static mode, `~4.75 s` median) with a low-FPR semantic LLM intent scanner (`e.g., A.I.G` programmatic API, `~18 s` median cold check).
2. **Enforce per-scanner completeness and analyzer-status validity checks** before reading severity scores—never trust process exit code `0` or top-level `success` booleans:
   - Assert `1:1` output record completeness across batch inputs (catching silent `32`-skill batch truncation).
   - Inspect internal per-analyzer completion statuses to verify every applicable LLM sub-analyzer actually ran and parsed (catching silent fallback to static rules on `6 / 8` failed `SkillSpector` LLM runs).
   - Call programmatic Python/JSON APIs rather than lossy CLI wrappers so explicit semantic fields (`malicious` vs. `suspicious`) are retained and empty/retried LLM responses abort immediately as `INVALID_SCAN` rather than inserting clean placeholder text.

### Step 4: Adjudicate Fail-Closed While Separating Malicious Intent from Vulnerability Warnings

1. Map scanner outputs into `{block, review, allow}` using an intent-separated fail-closed policy (such as `Sentinel`'s `Policy P1` or intent-aware `P2`, after validating `P2` thresholds on a disjoint held-out split and passing policy/skill updates through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md)):
   - **`block`**: Any structural hygiene violation (Step 1), any scanner `CRITICAL` finding, two independent `>= HIGH` findings (`P1`), or an explicit **`malicious` intent verdict** from a calibrated semantic scanner (`0.5%` benign FPR, `53%` block precision at `1%` malicious base rate).
   - **`review` (never `allow`)**: Any single `HIGH` finding, any `suspicious`/vulnerability-only finding (such as insecure `sudo` examples or hardcoded test keys in benign devops skills), any `INVALID_SCAN` / timeout / unreadable file, or verifier unreachability (`ECMA-434` Profile 3 Requirement 4).
   - **`allow`**: All configured scanners completed validly with zero `CRITICAL`/`HIGH`/`malicious`/`suspicious` signals.
2. Persist `(content_hash, engine_fingerprint, verdict, per_scanner_findings, timestamp)` to the immutable audit log and cache.

### Step 5: Deliver Only Verified Bytes (or Re-Hash Post-Load) and Enforce Downstream Runtime Monitors

1. **Close the disk TOCTOU gap (`ECMA-434` Profile 3 Requirement 3)**:
   - **Preferred (harness-controlled skill loader)**: Verify that the returned verdict's `content_hash` matches the submitted bundle digest, and pass an **in-memory copy of those exact verified bytes** directly into the agent's context/executor without re-reading the filesystem.
   - **Fallback (closed host agents like `Claude Code` that read `SKILL.md` from disk internally after `PreToolUse`)**: Set the `PreToolUse` hook timeout strictly above p99 scan latency (since hook timeouts in some hosts fail open!), and register a mandatory **`PostToolUse` hook** that immediately re-hashes the skill directory on disk and aborts execution before the next model turn if the post-load digest diverges from the approved `PreToolUse` `content_hash`.
2. **Mandatory runtime defense-in-depth**: Because load-time scanners catch `91%` of overt harmful-action directives (`B1–B9`) while missing `59%` of `Agent Control` (`B10–B15`) directives (`catching only 5/38` injections actually followed by `gpt-oss-120b`) and `100%` of deferred network payload fetches, enforce task-scoped tool-call authorization ([`poisoned-skill-tool-call-authorization`](../poisoned-skill-tool-call-authorization/SKILL.md)), hidden-state or output-drift checks, and least-privilege OS sandboxing on every session after a skill loads.

## Environment Caveats

- **Base-rate precision math (`50%` benchmark vs. `~1%` production)**: Benchmarks like `MalSkillBench` are ~`45%` malicious (`2,235 / 4,969`), hiding FPR cost. At a `1%` real-world malicious base rate among loaded skills, a `6.8%` (`static P1`) or `2.8%` (`Cisco+A.I.G P1`) benign block FPR means **`95%` or `88%` of automatic blocks are false alarms** (`5%` and `12%` precision), whereas gating automatic blocks on an explicit `0.5%`-FPR `"malicious"` intent signal lifts block precision to **`53%`** while routing `3.9%`-FPR `"suspicious"` vulnerability warnings to human review.
- **Cold-start vs. cached latency**: Parallel static checks take **`4.75 s` median (`5.19 s` p95)** on `2` vCPUs; adding `A.I.G` (`gpt-oss-120b`, `8`-way parallel) takes **`18 s` median** overall (`8 s` on normal skills, `28 s` malicious, `41 s` suspicious; `SkillSpector LLM` takes `52 s` median), while repeat loads hit the `(content_hash, engine_fingerprint)` cache in **`1.4 ms` median (`2.4 ms` p95)**. Pre-warm the cache asynchronously at skill install/update time so interactive first loads hit the `1.4 ms` path whenever files remain untouched.
- **Wild marketplace skills vs. synthetic prompt injections**: On `193` wild marketplace malicious skills (`Appendix E`), static rules (`Cisco` `110/193`, `SkillSpector` `74/193`, union `121/193`) outperformed `A.I.G` alone (`66/182` valid) because current wild attacks lean heavily on scripted code payloads (`Cisco + A.I.G` union flagged `136`, `P1` blocked `62` and blocked-or-reviewed `141/193 = 73.1%`). Never drop the deterministic static scanner when adding an LLM scanner.
- **Manuscript verification notes (`_html.txt` vs. `_pdf.txt`)**: All `Tables 1–5` match identically between HTML and PDF. Note three internal denominator/subset details when comparing tables: (1) `§5.2` specifies `300` test `PI` skills in the `1,300`-skill sample while `Appendix C` analyzes the **`299`** test `PI` skills with valid paired `Cisco + A.I.G` scans (`76` A.I.G-only + `35` Cisco-only + `56` both = `167/299 = 55.9%` in `Table 3`, plus `1` invalid-scan review = `168/300 = 56.0%`); (2) `Table 4`'s caption states `"(all 1,300 sample skills)"` while tabulating the `n = 107 + 293 = 400` `PI` skills inside that `1,300`-skill sample (`387` valid end-to-end agent trials); and (3) `Table 3` lists `15.3%` FPR for `Static: Cisco or SkillSpector` whereas `§5.2` prose cites `15.5% vs. 13.2%` (`p = 0.18`) when failed/unreadable static scans sent to `review` under `P1` are included.

## Failure Modes

- **Trusting scanner CLI `exit 0` / `success` flags (silent rule-only downgrade)**: Treating failed or empty LLM-analyzer calls as clean passes silently degrades LLM mode to `17.3%–32.0%` static `PI` recall (`6/8` `SkillSpector` failures, `39/1,300` empty `A.I.G` responses, `32`-skill static batch cutoff). Always verify per-analyzer completion and fail closed to `review`.
- **Conflating `"suspicious"` code hygiene with `"malicious"` trojan intent**: Blocking on raw `>= HIGH` severity flags (`51.0%` benign FPR on `SkillSpector LLM`, `15.3%` on static union) trains users to click through review prompts habitually or disable the extension.
- **Assuming load-time checks cover role, goal, or output hijacking (`5/38` overlap gap)**: Because LLM scanners and target agents share similar safety priors, scanners disproportionately catch loud `harmful-action` prompts that the agent would have refused anyway (`69%` refused) while missing subtle `role hijack` (`27%`), `goal hijack` (`23%`), and `content manipulation` (`10%`) skills that the agent actually obeys (`37/38` followed injections).
- **One-byte cache-busting against stochastic LLM scanners (`20.7%` flip rate)**: If an attacker can observe verdicts and mutate whitespace (`1` byte) to force fresh scans, `A.I.G`'s `37.2%` malicious-skill verdict flip rate across `3` runs (`66.7%` flagged in `>= 1/3` vs. `47.4%–53.8%` per single scan) permits evasion within a few retries unless resubmissions of the same skill slug/publisher are rate-limited and audited.
- **Unverified disk re-read after `PreToolUse` (TOCTOU swap) or `.pyc` shadow execution**: Letting the host agent re-read files from disk without a `PostToolUse` hash check—or allowing bundled `__pycache__/*.pyc` files past the loader—lets uninspected payloads execute after an `allow` verdict.

## Cross-References

- **Rules**:
  - [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — `"DON'T: Use a pre-execution skill scanner as the sole admission gate for third-party skills"`, `"DO: Validate skill provenance before adding to library"`, `"DO: Pair static skill checks with safety-constrained sandbox dry-runs and provenance-weighted evidence rather than alert-count thresholds"`, and `"DO: Encapsulate inter-agent tool calls and skill invocations in standardized semantic envelopes"`
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DO: Pin MCP tool descriptors and isolate offensive execution boundaries"`, `"DO: Sweep and strip symlinks, FIFOs, sockets, and special device files from agent working directories after workload exit before hashing or sealing"`, and `"DO: Measure each defense's benign cost on a matched benign arm, on the assembled stack"`
  - [`../../rules/adk-security-and-evaluation.md`](../../rules/adk-security-and-evaluation.md) — `"DO: Screen external A2A Agent Cards before orchestrator ingestion via schema gates, deterministic NLP rules, and an isolated read-only semantic judge"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`
- **Spec Templates**:
  - [`../../specs/skill-library.spec.md`](../../specs/skill-library.spec.md) — Load-time `(content_hash, engine_fingerprint)` verification and admission gates
  - [`../../specs/agent-sandbox.spec.md`](../../specs/agent-sandbox.spec.md) — Pre-tool boundary enforcement, symlink/bytecode hygiene, and TOCTOU prevention
- **Related Skills**:
  - [`nlip-agent-message-envelope`](../nlip-agent-message-envelope/SKILL.md) — Canonical `ECMA-430` / `ECMA-431` NLIP semantic envelope and signature verification (`arXiv:2609.04135`)
  - [`hybrid-sandbox-skill-intent-audit`](../hybrid-sandbox-skill-intent-audit/SKILL.md) — Asynchronous `2–7 min` pre-admission Docker dry-run + provenance-weighted `SARIF` skill auditing (`arXiv:2611.10830`)
  - [`composite-skill-vulnerability-scanner`](../composite-skill-vulnerability-scanner/SKILL.md) — Pre-install cross-skill dependency-multigraph vulnerability detection (`arXiv:2610.37901`)
  - [`poisoned-skill-tool-call-authorization`](../poisoned-skill-tool-call-authorization/SKILL.md) — Post-load runtime `before_tool_call` authorization under poisoned skills (`ActionGuard`, `arXiv:2609.39450`)
  - [`evidence-guided-skill-audit`](../evidence-guided-skill-audit/SKILL.md) — Offline AST/dataflow evidence packs for single-pass skill auditing (`SKILLLITE`, `arXiv:2609.36879`)
  - [`policy-key-bound-artifact-confinement`](../policy-key-bound-artifact-confinement/SKILL.md) — Origin policy-key confinement for self-evolved skills (`EvoPrivacy`, `arXiv:2612.07857`)
- **Research Briefs**:
  - [`../../research-briefs/skill-scanner-evasion-defensive-lessons.md`](../../research-briefs/skill-scanner-evasion-defensive-lessons.md) — Why iterative oracle queries defeat static + per-file LLM skill scanners (`SkillDRE` `arXiv:2609.32400`; `Pretext` `arXiv:2609.39607`)
  - [`../../research-briefs/poisoned-skills-markdown-jailbreak-propagation.md`](../../research-briefs/poisoned-skills-markdown-jailbreak-propagation.md) — Markdown `SKILL.md` jailbreak propagation across open-weight models (`arXiv:2610.37738`)
  - [`../../research-briefs/latenttriad-pre-action-skill-risk-representations.md`](../../research-briefs/latenttriad-pre-action-skill-risk-representations.md) — Pre-action hidden-state probing (`99.6%` macro-AUC) for stealth skill injections that evade text scanners (`arXiv:2611.05088`)
  - [`../../research-briefs/etude-tool-update-gap-agent-security.md`](../../research-briefs/etude-tool-update-gap-agent-security.md) — Closing the post-admission implementation update gap via bundle digest leases (`arXiv:2611.01976`)
  - [`../../research-briefs/nlip-a2a-hop-latency-benchmark.md`](../../research-briefs/nlip-a2a-hop-latency-benchmark.md) — Per-hop `NLIP` transport overhead measurements

## Sources

- Bhardwaj, U., & Samtani, S. (2026). *Sentinel: Vetting Agent Skills at the NLIP Tool Boundary*. `arXiv:2612.09027` (`src:2612-09027v1`). Code: `https://github.com/CaptainOak/sentinel-nlip`.
