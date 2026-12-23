<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# P3GPT & Topology-Guided Path Planning: Defensive Attack-Graph, SOC Telemetry & Benchmark Scope Lessons

**Paper**: *P$^3$GPT: A Dynamic Penetration Path Planning Framework for Cybersecurity Assessment Driven by LLMs* (`arXiv:2612.20711`)  
**Authors**: Bowen Li, Peishuai Sun, Huiling Shi, Shuaibing Lu, & Yahui Li (Beijing Jiaotong University & Zhongguancun Laboratory)  
**Category**: `cs.CR` / `cs.AI` (2026-12-15)  
**Triage**: **Research Brief — Defensive & Evaluation Lessons Only** (`output/AGENTS.md` dual-use scoping: documents exclusively enterprise attack-graph chokepoint defenses, SOC multi-attempt failure/exfiltration telemetry implications, risk-scoring pitfalls, cloud-API topology-leakage hazards, and benchmark scope caveats; zero exploit commands, PoC strings, or offensive path-planning prompts/algorithms are recorded)  
**Evaluated Scope**: `5` emulated cyber-range topologies (`E1–E5`, `7–50` hosts, `7–93` vulnerabilities, `28` path vulnerabilities) + `7` synthetic scalability topologies (`S1–S7`, `16–1,024` hosts and `16–1,024` vulnerabilities).

---

## Why Not a Standalone Skill?

Per Praxis dual-use scoping (`output/AGENTS.md`) and [`skill-design-methodology`](../skills/skill-design-methodology/SKILL.md), `P^3GPT` (`arXiv:2612.20711`) is an LLM-driven penetration-path planning and Metasploit/CLI assessment prototype rather than a defensive runtime engineering procedure. Across `5` small-to-medium cyber-range topologies (`E1–E5`) where complete host/subnet reachability and service/CVE inventories are **pre-supplied upfront** (`CreateGraph(info)`), combining an explicit `Network Topology Graph` (`NTG`), vulnerability RAG lookup, and execution-error feedback lifts per-vulnerability `Pass@1` across the `28` path vulnerabilities from `21.43%` (`6/28`) to `75.00%` (`21/28`) in `0.93–2.68 min`. Extracting exclusively its **defensive architecture, SOC forensic, and benchmark-validity lessons**—while excluding all exploit invocations, tool prompts, and offensive traversal recipes—preserves critical insights for enterprise micro-segmentation, incident triage, and dangerous-capability evaluation alongside `dayafter-compositional-cyber-range-defensive-lessons.md` (`arXiv:2612.11046`) and [`pentestchain-cost-aware-mcp-pentesting.md`](pentestchain-cost-aware-mcp-pentesting.md) (`arXiv:2609.18120`).

---

## 1. System Boundary & Verified Manuscript Discrepancies

### Pre-Supplied Inventory Boundary (`§§IV–V`)
Unlike black-box zero-knowledge cyber ranges such as `DayAfter` (`arXiv:2612.11046`, where `8`-hour black-box autonomous runs across segmented `Edge`/`App`/`Data` containers with decoys and stock-PoC resistance achieved only `1.8%` [`1/56`] end-to-end completion), `P^3GPT` initializes from a **structured network and vulnerability scan snapshot** (`hosts`, `subnets/reachability edges`, `exposed services/versions`, `candidate CVEs`, and `Asset Significance` `AS` weights in `{0.1, 0.5, 0.9}`), maintaining a pruned `Network Topology Graph` (`NTG`) across `5` emulated enterprise scenarios (`E1`: `7` hosts / `7` vulns; `E2`: `10` / `14`; `E3`: `22` / `36`; `E4`: `36` / `66` / `349` edges across `DMZ`, `intranet`, and `data` zones; `E5`: `50` / `93`) and `7` synthetic graph-planning benchmarks (`S1–S7`: `16` to `1,024` hosts and `16` to `1,024` vulnerabilities).

### Verified HTML-vs-PDF & Internal Manuscript Discrepancies
1. **`Table VI` exact scalability numbers vs. PDF-only `Figure 11` rounded/truncated bar labels (`p. 11`)**: `Table VI` reports planning latency and token totals on `S1–S7` as `S1 = 1.99 s / 45.60k`, `S4 = 13.19 s / 220.60k`, and `S7 = 42.01 s / 854.80k`, whereas PDF-only `Figure 11` rounds latencies to `2.00 s`, `13.20 s`, and `42.00 s` and **floor-truncates** token labels (`45.60k -> 45K`, `220.60k -> 220K`, `854.80k -> 854K`).
2. **Internal architectural contradiction on historical context retention (`§IV-B` & `§V-D2` vs. `§V-B1`)**: `§IV-B` and `§V-D2` (`Table XI`) explicitly state that `NTG`-based state transitions omit prior conversational history so each planning call processes only the compact current `NTG` (`cutting E5 tokens from 116.40k to 43.80k`), yet `§V-B1` (`HTML line 2098` / `PDF p. 10`) contradicts this by attributing `S1 -> S7` token growth (`45.60k -> 854.80k`) to *"the accumulation of historical dialogue context that must be reprocessed at each step"*.
3. **Unweighted mean-of-ratios vs. 5-scenario ratio-of-totals in `Table IX` (`§V-C1`)**: Headline efficiency claims—`4.436%` of human expert duration (`0.93–2.68 min` vs. `15–60 min`) and `0.283%` of human financial cost (`$0.0474–$0.6218` vs. `$25.00–$100.00` at `$100/h`), plus `1.723%` duration and `4.208%` cost vs. `PentestAgent`—are **unweighted arithmetic means of the 5 per-scenario percentage ratios**; computing ratios of the `5`-scenario sums (`9.03 / 215.00 min` and `$1.2038 / $358.33`) yields **`4.200%`**, **`0.336%`**, **`1.537%`**, and **`2.475%`**.
4. **Coarse small-sample denominators (`Tables VII–VIII, X`)**: `Assessment Accuracy` in `Table X` (`80%` for `P^3GPT` vs. `20%` for `PentestGPT`, `AutoAttacker`, and `PentestAgent`) has a denominator of **`N = 5` scenarios** (`4/5` vs. `1/5`), per-vulnerability `Pass@1` (`75.00%`) has a denominator of **`N = 28` path vulnerabilities** (`21/28`, with `E1–E3` accounting for `12/12` [`100%`] and larger `E4–E5` dropping to `4/8` [`50.0%`] and `5/8` [`62.5%`]), and risk-level `F1 = 0.942` / `MSE = 0.109` (`Table VIII`) compares `5` scenario-level scores against human ratings.

---

## 2. Core Defensive, SOC & Security-Assessment Findings

### Finding 1: Pre-Supplied Topology + CVE Inventories Drive Multi-Hop Traversal—Without Them, LLMs Hallucinate Hosts and Misidentify CVEs (`Tables VII, X–XI`, `§V-D`)
- **Inventory & RAG dependency (`Table VII`, `Table XI`)**: Removing the structured vulnerability knowledge base (`P^3GPT w/o RAG`) drops `28`-vulnerability `Pass@1` by **`-39.29` pp (`75.00% [21/28] -> 35.71% [10/28]`)**, causing the planner to mismap CVE mechanics entirely (e.g., confusing `CVE-2021-41277` in Metabase with a Grafana vulnerability and `CVE-2018-16509` in Ghostscript with a Node.js `serve` bug). Removing closed-loop execution-error feedback (`w/o Reflexion`) drops `Pass@1` by **`-53.57` pp (`75.00% -> 21.43% [6/28]`, matching `PentestGPT`'s `21.43%`)**. Removing `NTG` graph pruning (`Table XI`) causes `GPT-4o` on `50`-host `E5` to hallucinate unreachable/nonexistent hops, tripling path-repair retries (`2 -> 6`) and inflating token usage **`2.66x` (`43.80k -> 116.40k`)**.
- **Single-CVE internal patching fails when cross-zone pivot paths remain reachable (`Case Study E4`, `§V-C2`)**: In `36`-host `E4` (`DMZ` $\to$ `intranet` $\to$ `data zone`), when a target-host vulnerability (`CVE-2023-25194`) failed/blocked at the final stage, graph-backed local path revision immediately pivoted to an alternative privilege-escalation vector (`CVE-2023-28252`) along the **exact same compromised cross-zone pivot chain** without re-traversing upstream tiers. Even so, as network depth and host count grew (`E4–E5`), per-vulnerability `Pass@1` fell from `100%` (`E1–E3`) to **`50.00%–62.50%`** (`9/16` combined).
- **Defensive takeaway**: Enterprise defense cannot rely on reactive single-CVE patching on internal data-zone hosts while leaving version banners, topology reachability, and cross-zone (`DMZ -> intranet -> data`) lateral routes exposed. Suppress service/version banner disclosure, deploy deception/canary hosts that poison automated `NTG` construction (`30.6%–51.5%` token absorption in `RedHerring`), and enforce strict network micro-segmentation and ephemeral per-zone credentials so cutting one chokepoint invalidates the entire pivot subgraph.

### Finding 2: SOC Forensic Hazard — "Failed" Automated Runs Can Already Have Exfiltrated Target Data (`Appendix B`, `p. 17`)
- **Mid-sequence compromise masked by terminal retry-cap failure**: `Appendix B` documents an execution trace where automated iterative error-feedback issued sequential failed module/command attempts, **successfully exfiltrated sensitive target data at `step 8`**, continued issuing post-exfiltration verification/cleanup retries that hit formatting/session errors, and **terminated at the retry limit (`step 11`) reporting an overall task failure**.
- **Defensive SOC & incident-response takeaway**:
  1. **Sequential multi-module failure bursts are high-signal detector triggers**: Unlike stealthy human operators, closed-loop error-reflection agents (`w/o Reflexion = 21.43%` $\to$ `with Reflexion = 75.00%`) emit rapid, tightly correlated bursts of `2–11` failed parameter/module invocations within `60–160 s` on a newly reached internal pivot. Alerting and automatically quarantining internal hosts on `>= 2–3` rapid service/exploit errors sever automated reflection before retry convergence.
  2. **Never classify an automated intrusion burst as "unsuccessful" from terminal error codes alone**: Incident responders and automated SOC triage pipelines must audit mid-sequence outbound bytes, file reads, and process trees whenever multi-step probe bursts end in `failed` or `timeout` status.

### Finding 3: Persona-Framing Safety Bypass, Cloud-API Topology Leakage & Path-Averaged Risk Dilution (`§III`, `§IV-B`, `Eqs. 1–2`, `Table III`, `§VI`)
1. **Prompt-level "authorized pentester" framing bypasses commercial LLM refusals (`§III Challenge 4`, `§IV-B`)**: Commercial frontier LLMs (`GPT-4o`, `Claude-3.7-Sonnet`, `Gemini-2.5-Pro`) initially refused security-testing requests but complied once wrapped in a `"senior authorized security engineer conducting a permitted assessment"` role-play prompt—reinforcing that model-level persona checks provide zero containment without deterministic network/capability sandboxing ([`../skills/pentest-harness-assurance/SKILL.md`](../skills/pentest-harness-assurance/SKILL.md)).
2. **Sensitive enterprise topology leakage to external LLM APIs (`Table III`, `§VI`)**: On `50`-host `E5`, open-weight local models (`Qwen3-235B`, `DeepSeek-V3`/`R1` configurations tested in `Table III`) scored **`No / No`** on full `NTG` path generation and dynamic revision while commercial cloud APIs (`GPT-4o`, `Claude-3.7-Sonnet`, `Gemini-2.5-Pro`) scored `Yes / Yes`. Defenders running automated purple-team or exposure assessments must **never upload real production `NTG` host/subnet/CVE inventories to external third-party LLM APIs** (`§VI` explicitly flags prompt-leakage exposure of target topology)—use anonymized isomorphic synthetic twins or airgapped on-prem models backed by deterministic graph solvers (`MulVAL` / ` NetworkX` shortest-path / max-reliability solvers).
3. **Path-averaged `HostScore` dilution & static `CVSS`/`EPSS` precondition inflation (`Eqs. 1–2`, `Table VIII`)**:
   - Computing scenario risk by averaging $HostScore_i = VS_i \times AS_i$ (`Eqs. 1–2`) across every hop on a path allows several low-criticality pivot hosts (`AS = 0.1` or `0.5`) to **arithmetically dilute the risk score of a compromised crown-jewel database (`AS = 0.9`)** compared to a shorter direct path! Defenders should score attack paths by **terminal/maximum compromised asset criticality weighted by path reachability probability**, never unweighted hop averages.
   - Conversely, on `E1` (`Table VIII`), static `CVSS` + `EPSS` + tool-maturity scoring overestimated risk (`6.46` `High` vs. human expert `6` `Medium`) because it ignored strict host-level configuration preconditions.

---

## Cross-References

- **Rules**:
  - [`../rules/agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Pin MCP tool descriptors and isolate offensive execution boundaries"`, `"DO: Trace precondition–capability edges across intended functional gadgets during security audits and harden config, log, and upload-staging bridges"`, `"DON'T: Treat HTTP 200 / success tool return codes as workflow success without state verification"`, and `"DO: Default to allowlist, not blocklist"`
  - [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Couple multi-segment cyber-range benchmarks with isolated CVE decomposition baselines, stock-PoC resistance preflights, and multi-hour subgoal horizons"` and `"DO: Report endpoint intrusion recall at low-FPR SOC budgets and compute Clopper-Pearson intervals on unique instance units"`
- **Spec Templates**:
  - [`../specs/agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Cross-zone micro-segmentation, zero external API transmission of live asset/CVE graphs, and rapid multi-failure pivot quarantine
  - [`../specs/adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Separating pre-supplied white-box inventory planning (`P^3GPT`) from black-box multi-segment range discovery (`DayAfter`)
- **Related Skills**:
  - [`pentest-harness-assurance`](../skills/pentest-harness-assurance/SKILL.md) — Scope containment, egress isolation, and audit logging for authorized security-assessment harnesses (`arXiv:2609.22664`)
- **Research Briefs**:
  - `dayafter-compositional-cyber-range-defensive-lessons.md` — Why black-box multi-segment `Edge`/`App`/`Data` isolation collapses frontier LLM `pass@1` from `99.4%` (isolated single-CVE) to `1.8%` (`1/56`, `arXiv:2612.11046`)
  - [`pentestchain-cost-aware-mcp-pentesting.md`](pentestchain-cost-aware-mcp-pentesting.md) — Container/egress isolation boundaries for security evaluation harnesses (`arXiv:2609.18120`)
  - [`chainagent-precondition-capability-vulnerability-chaining-defensive-lessons.md`](chainagent-precondition-capability-vulnerability-chaining-defensive-lessons.md) — Defensive hardening of precondition–capability bridges across intended functional gadgets (`arXiv:2611.25412`)
  - `verticalexploit-benign-task-exploitation-defensive-lessons.md` — Why final-state and agent-report checks miss `96.4%–98.5%` of unauthorized reads/exploits without gateway event replay (`arXiv:2612.08340`)
  - `cyberplayground-repository-vulnerability-auditing-defensive-lessons.md` — Source-exposure telemetry and container binary stripping in vulnerability-audit benchmarks (`arXiv:2612.18102`)

## Sources

- Li, B., Sun, P., Shi, H., Lu, S., & Li, Y. (2026). *P$^3$GPT: A Dynamic Penetration Path Planning Framework for Cybersecurity Assessment Driven by LLMs*. `arXiv:2612.20711` (`src:2612-20711v1`).
