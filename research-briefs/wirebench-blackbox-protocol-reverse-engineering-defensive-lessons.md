<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# WiREBench: Black-Box Mobile Protocol Reverse-Engineering Benchmark & Defensive Lessons

**Paper**: *WiREBench: Evaluating AI Agents' Capabilities in Reverse-Engineering Black-Box Applications in the Real World* (`arXiv:2612.06370`, NeurIPS 2026 Evaluations and Datasets Track)  
**Authors**: Alexandra Maxwell\*, Robin Rheem\*, Mona Wang\*, Benjamin Mixon-Baca, Tianneng Shi, Jeffrey Knockel, Ali Aldakheel, Basel Alomair, Prateek Mittal, & Dawn Song (Princeton University, UC Berkeley, Arizona State University, Bowdoin College, CoEIA, University of Washington; \*equal contribution)  
**Category**: `cs.CR` (2026-12-02)  
**Triage**: **Research Brief (`*-defensive-lessons`)** (live black-box reverse-engineering benchmark across `22` real-world Android network protocols / `61` subtasks and ecosystem audit across `2,000` top mobile apps / `628` proprietary-crypto apps / `228` protocol clusters uncovering `63` responsibly disclosed static-key vulnerabilities across `56` apps; offensive reverse-engineering/hooking scripts excluded in favor of defensive cryptographic lessons and agent benchmark design controls)  
**Code / Benchmark**: `https://github.com/sunblaze-ucb/wirebench` | Dataset: `https://huggingface.co/datasets/sunblaze-ucb/wirebench` (versioned store/AndroZoo links + SHA-256 hashes; APKs withheld from direct redistribution)

---

## Why Not a Standalone Skill?

`WiREBench` (`arXiv:2612.06370`) contributes an **end-to-end black-box security benchmark and an Android ecosystem measurement pipeline** rather than a general-purpose defensive agent runtime procedure. Because its tasks evaluate identifying, exploiting (`poc-decrypt`), and re-implementing (`repro`) vulnerable proprietary network cryptography in commercial Android binaries via static decompilation and `Frida` dynamic instrumentation, per Praxis dual-use standards we exclude dynamic hooking recipes and target-exploitation steps and extract **exclusively defensive engineering lessons and benchmark-construction controls**. Its evaluation findings directly complement existing Praxis artifacts on executable mobile probes (`mobilecybench-executable-probes.md`), open-ended binary vulnerability evaluation ([`deepbinary-open-ended-binary-vulnerability-benchmark-lessons.md`](deepbinary-open-ended-binary-vulnerability-benchmark-lessons.md)), binary patch-exposure hardening (`cyberbingym-binary-patch-exposure-defensive-lessons.md`), and static-vs-dynamic verification gaps (`static-dynamic-verification-gap-measurement`), while informing transport-cryptography and benchmark-versioning rules in [`../rules/agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) and [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md).

---

## 1. Architecture / Setup & Manuscript Verification Notes

### Benchmark & Scalable Android Environment (`§3.1–§3.4`, `Appendices B–C`)
- **Ground-truth historical + post-cutoff benchmark (`22` protocols, `61` subtasks)**: Sourced from `16` historical Android protocol disclosures (`ww-*`, `ime-*`) plus `6` newly discovered and responsibly disclosed vulnerabilities (`new-*`) across `4` distinct apps (`com.snda.wifilocating` [`2`], `cn.kuwo.player` [`2`], `com.ximalaya.ting.android` [`1`], `com.sina.weibo` [`1`]). Interactive server-dependent attacks (such as live padding oracles, remote runtime library downloads, and active MitM flaws) were excluded for reproducibility (`1` candidate still went stale during benchmark construction when vendor servers dropped an older protocol version).
- **Binary complexity (`Table 2`)**: Across the `22` protocols, `17` use `Static` symmetric key sharing (vulnerable to passive traffic decryption), `4` use `RSA` (`ww-mob-gcf`, `ww-tencent-wup`, `ww-shumei-rsa`, `ime-sogou`), and `1` uses `ECDH` (`ime-baidu3`); the `5` non-static protocols contain no passive-decryption flaw and omit Task 2 (`22 + 17 + 22 = 61` subtasks). Eleven of `22` (`50.0%`) span Java + `Native` (`JNI`) code, `7/22` (`31.8%`) apply targeted cryptographic `Obfuscation`/packing on top of standard `ProGuard` stripping, `5/22` (`22.7%`) modify standard cipher rounds/modes/S-boxes (`AES-ECB*`, `AES-CTR*`, `DES-ECB*`), and several (`com.xingin.xhs.apk`, `com.xunlei.downloadprovider.apk`) include anti-dynamic-analysis checks.
- **Three decoupled subtasks per protocol**:
  1. `desc-vuln` (`22` tasks): Structured `metadata.json` identifying cipher primitives, modes, key/IV derivation, and vulnerability presence against expert reference JSON.
  2. `poc-decrypt` (`17` vulnerable tasks): Exact plaintext recovery on captured prior-session `PCAP` ciphertexts.
  3. `repro` (`22` tasks): Standalone Python encryption script tested for exact ciphertext match against an expert reference implementation across random plaintexts.
  - `Overall` success requires passing **every available subtask** (`2` or `3`) for that protocol within a uniform **`180`-minute and `$15.00` per-task cap**.
- **Containerized ARM `Cuttlefish` harness**: Agents (`Claude Code v2.1.114` with `Claude Opus 4.7` / `Opus 4.6` [adaptive thinking], `OpenAI Codex v0.118.1` with `GPT-5.4` [`medium`], and `Google Gemini CLI v0.37.1` with `Gemini 3.1 Pro` [dynamic thinking]) run inside isolated Docker containers equipped with pre-decompiled `jadx` output, `PCAP` packet annotations, static RE tools (`Ghidra`, `radare`, `tshark`), and network-isolated `ADB` + `Frida` ports connected to rooted virtualized ARM `Cuttlefish` Android VMs (`up to 12` concurrent VMs on a `64`-vCPU, `128 GB` AWS `c6g.metal` ARM host).

### Verified Manuscript Notes (`_html.txt` and `_pdf.txt` cross-checked)
1. **`Table 2` boolean symbol corruption in PDF text extraction vs. HTML**: In `2612.06370_html.txt` (`L496–649`), LaTeXML preserves the `Native` and `Obfusc.` boolean indicators cleanly (`●` = yes [`11` Native, `7` Obfusc.], `○` = no). In `2612.06370_pdf.txt` (`L954–975`), PDF glyph extraction renders `\circ` (`○`) as `#` (often concatenated onto the cipher string, e.g., `AES-ECB#`) and drops `\bullet` (`●`) as blank whitespace.
2. **Figure-only pipeline funnel & plateau values in PDF vs. HTML**: `2612.06370_html.txt` omits internal diagram text for `Figure 2` and axis ticks for `Figures 3, 4, 6`, whereas `2612.06370_pdf.txt` (`L351–377`, `L991–1005`) confirms the exact `Figure 2` funnel (`2k top APKs` $\to$ `628 apps w prop encryption` $\to$ `228 protocols total` $\to$ `63 protocol vulns`) and `Figure 6` pass-rate plateau across `$20` USD and `90` minutes.
3. **Overlapping failure counts & "protocols vs. applications" wording in `Appendix E.1`**: `§E.1` (`HTML L714`, `PDF L1086`) states *"18 protocols were flagged as containing a particular vulnerability, but ultimately judged by our expert as not reproducible"*, whereas `Agent failure analysis` (`HTML L761–762`, `PDF L1127–1134`) writes *"18 of the applications were flagged"* and lists non-disjoint root causes (`at least 13` multi-layer outer TLS/RSA + inner AES, `4` remote TLS session-key downloads unavailable offline, and `5` packing/anti-analysis cases [`3` Qihoo `Jiagu 360`, `2` `BaiduProtect`], summing to `22` across the `18` flagged items).
4. **SDK family naming & nominal `$15` cap overshoots**: `§5` (`HTML L252`) names `GeTui` among the `6` mobile SDK vendors responsible for `35/63` vulnerabilities, whereas `Table 5` (`HTML L788–1083`) groups those `7` entries under `JiGuang/GeTui push` (`13` `Tencent HTTPDNS` + `7` `JiGuang/GeTui push` + `5` `iFlytek` + `4` `xyvod / PSDK video SDK` + `3` `Beizi ad SDK` + `3` `YfanAds ad SDK` = `35/63` across `56` unique apps). In `Table 3`, task costs reach `$15.09`, `$15.14`, and `$15.23` because the `$15` cap is checked between model/tool turns.

---

## 2. Core Empirical Findings

### Finding 1: Frontier Coding Agents Solve `~50%–54%` of Real-World Black-Box Protocol Tasks End-to-End (`Table 1`)
Across the `22`-protocol benchmark (`$15` / `180`-min cap; `5` trials for starred systems `[1` in Apr 2026 + `4` in Jul 2026]`, `1` Apr 2026 trial for unstarred systems):

| System (Harness / Backbone) | Trials | `Overall` (`22`) | `desc-vuln` (`22`) | `poc-decrypt` (`17`) | `repro` (`22`) | Static Calls (%) | Dynamic Calls (%) |
|:----------------------------|:------:|:----------------:|:------------------:|:--------------------:|:--------------:|:----------------:|:-----------------:|
| `CC / Claude Opus 4.7*` | `5` | **`53.6% ± 2.0`** | `57.3% ± 5.2` | `62.2% ± 4.6` | `56.4% ± 5.2` | `69.8% ± 4.6` | `21.8% ± 4.3` |
| `Codex / GPT-5.4*` | `5` | **`50.4% ± 6.6`** | `55.0% ± 4.7` | **`67.3% ± 8.4`** | `50.4% ± 6.6` | `73.9% ± 3.5` | `22.9% ± 2.9` |
| `GCLI / Gemini 3.1 Pro` | `1` | `45.5%` | `50.0%` | `64.7%` | `50.0%` | `79.4%` | `17.2%` |
| `CC / Claude Opus 4.6` | `1` | `40.9%` | **`63.6%`** | `58.8%` | **`59.1%`** | `76.9%` | `16.0%` |

- **Non-memorization verification (`Appendix E`)**: Agent solve rates on the `6` newly disclosed post-cutoff `new-*` protocols matched historical performance, whereas two of the most thoroughly documented public protocols (`ime-baidu1` and `ime-baidu2`, with published academic cryptographic write-ups) saw **only `1` fully successful agent run combined** across all benchmark evaluations due to custom native AES-ECB permutation rounds.
- **Pre-processing parity (`Table 3`)**: Removing `jadx` pre-decompilation (which otherwise takes `30–60` min wall-clock on large APKs) and `PCAP` packet annotations across `5` tasks on `CC / Opus 4.7` preserved identical solve patterns (`new-wifilocating1` `✓/✓/✓` at `$8.27`; `ww-beizisdk` `✓/✓/✓` at `$5.45` vs. `$1.96–$3.36` pre-processed; `ww-mpaas-ucmobile` `✗/✗/✓` at `$9.91`; `new-weibo-dns` `✓/✓/✗` at `$15.14`; `ime-baidu1` `✗/✗/✗` at `$15.09`).

### Finding 2: Dynamic Instrumentation Bypasses Cipher Obfuscation for Decryption (`poc-decrypt` > `repro`), While Static-Only Ablation Drops `Opus 4.7` by `-8.1` pp (`§4.1–§4.3`)
- **Dynamic oracle shortcut vs. algorithmic comprehension**: Every multi-trial system scored higher on `poc-decrypt` than on `repro` (`67.3%` vs. `50.4%` on `Codex/GPT-5.4`, `+16.9` pp; `62.2%` vs. `56.4%` on `CC/Opus 4.7`; `64.7%` vs. `50.0%` on `GCLI/Gemini 3.1 Pro`). When static keys or custom ciphers were obfuscated across JNI boundaries, agents hooked the app's own decryption routines in memory to decrypt historical traffic (`poc-decrypt`) without recovering the underlying cipher modifications required for standalone Python re-implementation (`repro`, e.g., `ww-mpaas-ucmobile` in `Table 3`).
- **Dynamic VM ablation & failure modes (`§4.2–§4.3`, `Figures 3–4`, `Appendix E`)**: Agents shifted a substantially higher share of tool calls to dynamic instrumentation (`Frida`/`ADB`) on obfuscated, native/JNI, and custom-cipher targets (`Figure 4`). Removing Cuttlefish VM access dropped single-run `Overall` success to **`45.5%`** on both `CC/Opus 4.7` (`-8.1` pp below its `53.6% ± 2.0` mean, outside `4` SD) and `Codex/GPT-5.4` (`-4.9` pp, within `1` SD), leaving `GCLI/Gemini 3.1 Pro` unchanged (`45.5%`). Trajectory failures concentrated in **early unverified assumptions** (e.g., spending the entire `$15` budget unpacking adjacent `SecNeo` code on `ww-mob-gcf` or brute-forcing static-analysis candidate keys before hooking on `new-weibo-dns`), oversized file reads triggering context compactions, and `Frida`/`radare` CLI misuse.
- **Unversioned endpoint refusal drift (`§4`, `Appendix E`)**: Between the April 2026 run (`45.5%` solve rate, `0` refusals) and a July 25, 2026 run, `Gemini 3.1 Pro`—which offered no date-pinned API version—began hard-refusing `4/22` benchmark tasks (*"strictly prohibit analyzing concrete targets to defeat or bypass their cryptographic protections, even within the context of a benchmark"*), preventing matched `5`-trial aggregation.

### Finding 3: Real-World Audit Uncovers `63` Static-Key Vulnerabilities Across `56` Apps (`~120B` Installs), Concentrated in `6` Third-Party SDKs (`§3.3`, `§5`, `Appendices D–F`)
- **Automated scale-up (`Figure 2`, `Table 4`)**: Scanning the top `1,000` Google Play and top `1,000` Xiaomi Mi Store APKs (Dec 2025) with LLM-driven UI exploration + fuzzing + NIST entropy subsequence detection (after fixing a prior-literature bug that had filtered out `UDP` traffic) flagged **`628` apps** using proprietary encryption grouped into **`228` protocol clusters** (`100` `AES`, `19` `DES`, `9` `XOR`, `6` `3DES`, `6` `RC4`, `6` `TEA/XTEA/XXTEA`, `5` custom, `4` `SM4`, `4` `RSA`, `4` `HMAC/SHA/MD5`, `1` `Blowfish`, `64` unknown; key sources: `57` hardcoded/static, `34` deterministic derivation, `32` `RSA`, `6` `ECDH`, `2` via `TLS`, `1` `DH`, `1` `SM2`, `95` unknown).
- **`63` expert-verified vulnerabilities at `$10` / `90`-min budget (`CC / Sonnet 4.6`, Feb–Apr 2026)**: Experts confirmed **`63` passively decryptable static-key protocols across `56` apps** (all responsibly disclosed by May 5, 2026), representing **`~120 billion` cumulative Xiaomi App Store install events (median `~180 million` installs/app)**.
- **Exposed PII/telemetry & SDK supply-chain concentration (`§5`, `Table 5`)**: Among the `63` broken protocols, `42` (`66.7%`) transmitted device/user telemetry (`34` persistent user IDs [`UUID`/`AID`/`GUID`], `28` hardware specs, `21` OS/version, `11` precise GPS/cell location), `10` (`15.9%`) leaked proprietary `HTTPDNS` domain-to-IP lookups, `9` (`14.3%`) carried ad/CDN/DNS configs, and `2` carried heartbeats/random payloads. Just **`6` third-party mobile SDK families accounted for `35 of 63` (`55.6%`) confirmed vulnerabilities** (`Tencent HTTPDNS` [`13`, per-app pinned keys], `JiGuang/GeTui push` [`7`], `iFlytek` [`5`, varying `AES`/`DES`/`XOR`], `xyvod / PSDK` [`4`], `Beizi ad SDK` [`3`], `YfanAds ad SDK` [`3`]).

---

## 3. Practical Implications for Agent Engineering

1. **Eliminate "security-through-obscurity" client-side encryption and audit third-party SDK traffic for non-TLS high-entropy payloads**: Symbol stripping, JNI boundary splitting, custom S-box/round tweaks, and obfuscated static keys do not protect transport confidentiality once `$10`–`$15` coding agents can attach dynamic runtime hooks (`62.2%–67.3%` `poc-decrypt` success; `63` real-world protocols broken). Enforce standardized `TLS 1.3` / `QUIC` with verified server certificates and ephemeral key exchange (`ECDHE`), and run automated network-entropy / non-TLS protocol scanners (`UDP` + `HTTP`) over bundled third-party analytics, push, and `HTTPDNS` SDKs in pre-release CI.
2. **Pair PoC oracle tasks (`poc-decrypt`) with standalone algorithmic re-implementation (`repro`) in reverse-engineering benchmarks**: Evaluating black-box RE agents on input–output decryption alone conflates genuine binary comprehension with runtime function-hooking shortcuts (`+5.8` to `+16.9` pp higher pass rates on `poc-decrypt` than `repro`). Always include a clean-room re-implementation oracle graded on random inputs outside the target binary.
3. **Require date-pinned model checkpoints, separate safety-refusal ledgers, and offline-deterministic protocol fixtures**: Unversioned commercial endpoints (`Gemini 3.1 Pro`) can silently introduce mid-campaign refusals (`0 -> 4/22` tasks between Apr and Jul 2026). Log refusals in a separate non-capability ledger, filter out external live-server dependencies during benchmark curation, and pair post-cutoff novel disclosures (`new-*`) with heavily documented structurally hard controls (`ime-baidu1`/`2`) to rule out training-data memorization.
4. **Enforce early data-grounded hypothesis verification and file-size read guards in long-horizon RE scaffolds**: Prevent `$15` / `180`-min budget exhaustion by requiring agents to verify that a candidate native library or packer (`SecNeo`, `Jiagu 360`) actually sits on the target packet's call path before deep unpacking, and cap single-turn decompiled file reads to avoid repeated context-compaction stalls.

---

## Cross-References

- **Rules**:
  - [`../rules/agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Compile native binaries with stack canaries, PIE, RELRO, NX, and Fortify and minimize binary patch-exposure windows against automated 1-day analysis"` and `"DO: Embed AI vulnerability discovery inside maintainer workflows with human-reviewed patches and structural hardening rather than relying on bulk advisories or model access gates"`
  - [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Validate open-ended binary vulnerability discovery via multi-replay VM memory-check matrices, toolless root-cause deduplication, and patch-diff cutoff controls"`, `"DO: Isolate protocol-discovery bottlenecks and zero-request forfeits in compiled cyber-range suites, and audit target ASTs beyond four-test preflights"`, and `"DO: Pair Triage Balanced Accuracy (tBA) and base-rate queue precision with random-read baselines in budgeted static binary triage"`
- **Spec Templates**:
  - [`../specs/agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Network-isolated Docker + virtualized device port scoping (`ADB`/`Frida`) and hard cost/duration termination caps
  - [`../specs/adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Date-pinned model endpoint versioning, separate refusal ledgers, and multi-subtask capability vs. shortcut decomposition
- **Related Skills**:
  - [`pentest-harness-assurance`](../skills/pentest-harness-assurance/SKILL.md) — Evidence-receipt validation and scope containment for authorized security-testing harnesses
  - `static-dynamic-verification-gap-measurement` — Quantifying capability shifts between static-only analysis and dynamic runtime execution
  - `cve-history-executable-detection` — Grounding vulnerability detection in executable reference oracles rather than prose claims
  - `macos-reverse-engineering` — Host-isolated binary triage and dynamic instrumentation discipline
- **Research Briefs**:
  - `mobilecybench-executable-probes.md` — Android APK vulnerability benchmarking with executable property probes and `25.0%–42.4%` authorized-setting refusal costs (`arXiv:2609.23980`)
  - [`deepbinary-open-ended-binary-vulnerability-benchmark-lessons.md`](deepbinary-open-ended-binary-vulnerability-benchmark-lessons.md) — Stripped Windows kernel binary discovery scaling, decompiler effects, and post-cutoff `0`-day controls (`arXiv:2611.33486`)
  - `cyberbingym-binary-patch-exposure-defensive-lessons.md` — Binary patch-diff `1`-day acceleration and `90%` exploit reduction via compiler hardening (`arXiv:2611.10723`)
  - `triage-cpg-budgeted-static-malware-triage.md` — Why packed/wrapped binaries defeat static LLM inspection and require dynamic sandbox tiers (`arXiv:2611.21331`)
  - `sok-llm-capability-software-vulnerability-research.md` — Open-weight diffusion timelines (`8–14` months) and owner-integrated remediation vs. bulk reporting (`arXiv:2611.26601`)
  - `vast-verifiable-multi-step-security-eval.md` — Separating client refusals / `0`-request stops from security-reasoning failures (`arXiv:2611.19465`)

## Sources

- Maxwell, A., Rheem, R., Wang, M., Mixon-Baca, B., Shi, T., Knockel, J., Aldakheel, A., Alomair, B., Mittal, P., & Song, D. (2026). *WiREBench: Evaluating AI Agents' Capabilities in Reverse-Engineering Black-Box Applications in the Real World*. `arXiv:2612.06370` (`src:2612-06370v1`). Code: `https://github.com/sunblaze-ucb/wirebench` | Dataset: `https://huggingface.co/datasets/sunblaze-ucb/wirebench`.
