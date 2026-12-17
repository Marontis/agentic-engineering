# Agentic-ZTA: RAG-Grounded Two-Stage Multi-Agent Zero Trust Session Monitoring and Latency Limits

> **Source**: Shovan Roy, Lopamudra Praharaj, Maanak Gupta (Tennessee Tech University & UNC Pembroke; accepted at *2026 IEEE International Conference on Big Data*) — [arXiv:2612.25038](https://arxiv.org/abs/2612.25038) (`src:2612-25038v1`)
> **Category**: Research Brief (`multi-agent-coordination` / Zero Trust post-authentication monitoring)

## Why Not a Skill?

Evaluated under `skill-design-methodology`, `Agentic-ZTA` scores **Specificity = 2, Abstractness = 2 (Utility = `4 < 6`)**:

1. **Domain-coupled tactical PoC reprinting companion orchestration pseudocode**: The framework instantiates `8` fixed cybersecurity-persona FastAPI endpoints (`IAM`, `PKI`, `Threat Detection`, `Data Access Policy`, `SIEM`, `CDM`, `Compliance`, `Activity & Logs Monitoring`) over `ChromaDB` (`all-MiniLM-L6-v2`, top-$k = 3$ tuned on a `7`-query retrieval test) sharing **one** local `Llama 3.1:8B` `Ollama` server (`temperature = 0`), while `Appendix Algorithm 1` reprints the decision loop from the authors' companion architecture paper (`Roy et al., arXiv:2610.05782`).
2. **No baseline comparisons and severe synchronous serving bottleneck**: Evaluation runs on `602` simulated single-event Internet-of-Battlefield-Things (`IoBT`) scenarios across `5` tactical enclaves without any deterministic SIEM/OPA rule engine, single-LLM rubric (`DiscernBench` `B2`), or alternative Zero Trust baseline—and its own load test (`Table II`) demonstrates that fanning every request out across containerized LLM+RAG agents caps system throughput at **`1.35–1.69 req/min`** (`44.56 s` single-request round-trip latency; **`2,242.39 s` [`37.37 min`]** for `60` concurrent requests, with `51.9%–60.0%` orchestration/RAG I/O overhead).
3. **Actionable engineering takeaway is an architectural scheduling rule**: Rather than a standalone reusable skill, the paper provides quantitative evidence for **separating fast fail-safe core revocation vetoes from asynchronous post-authentication RAG/LLM drift audits**—never placing multi-agent LLM+RAG fan-out inline on high-rate data-plane requests.

---

## Core Architecture & Two-Stage Decision Calculus

`Agentic-ZTA` (` NIST SP 800-207` Policy Enforcement Point `PEP` + central asynchronous `Policy Engine` `PE`) targets **post-authentication session threats** where subjects already hold valid credentials (`T1` device posture drift, `T2` concurrent credential cloning across endpoints, `T3` insider ROE command misuse, `T4` fabricated low-variance sensor telemetry):

1. **Stage 1 — Parallel Core Agent Short-Circuit ($\mathcal{C} = \{\text{IAM}, \text{PKI}, \text{Threat Detection}\}$)**:
   - For access or session-reevaluation query $q$, the `PE` queries active core agents $\mathcal{C}_q$ asynchronously in parallel over HTTP JSON (`/analyze`). Each agent $i$ retrieves top-$k = 3$ cosine-similar chunks from its domain `ChromaDB` collection (`all-MiniLM-L6-v2`; `Recall = 1.0`, `Hit Rate = 1.0`, `MRR = 0.9286`, `nDCG = 0.9473` at $k = 3$ on the `7`-query tuning probe) and emits `(s_i, c_i, d_i, r_i, e_i)` where $s_i \in [0,1]$ is trust score, $c_i \in [0,1]$ is self-reported confidence, $d_i \in \{0,1\}$ is a binary critical-threat flag, $r_i$ is natural-language rationale, and $e_i$ cites retrieved chunk provenance.
   - **Fail-safe zero-core & binary veto**: If $|\mathcal{C}_q| = 0$ (`no core agent reachable/applicable`), `PE` immediately returns `DENY` (`T = 0.0`). If **any** core agent asserts $d_i = 1$ (`Eq. 2`), `PE` **immediately short-circuits to `DENY` without invoking supporting agents or computing aggregate trust $T$**, triggering automated containment (`isolate_subject()`, `cut_off_network()`, `revoke_credentials()`).
2. **Stage 2 — Supporting Agent Contextual Fusion ($\mathcal{S} = \{\text{Data Access Policy}, \text{SIEM}, \text{CDM}, \text{Compliance}, \text{Activity \& Logs Monitoring}\}$)**:
   - Only if all active core agents return $d_i = 0$ does `PE` query applicable supporting agents $\mathcal{S}_q$ in parallel and compute confidence-weighted trust over $\mathcal{A}_q = \mathcal{C}_q \cup \mathcal{S}_q$ (`Eq. 1`):
     $$T = \frac{\sum_{i \in \mathcal{A}_q} c_i s_i}{\sum_{i \in \mathcal{A}_q} c_i} \quad \text{if } \sum_{i \in \mathcal{A}_q} c_i > 0, \text{ else } 0$$
   - `PE` compares $T$ against enclave sensitivity threshold $\tau_z$ (e.g., $\tau_z = 0.70$ for low-sensitivity enclaves vs. $\tau_z = 0.85$ for mission-critical enclaves) to emit `ALLOW` ($T \ge \tau_z$) or `DENY` ($T < \tau_z$) alongside provenance bundle $\Pi = \{(i, s_i, c_i, d_i, r_i, e_i)\}_{i \in \mathcal{A}_q}$.

---

## Key Quantitative Findings

### 1. Stratified Post-Authentication Detection (`Table I`, $n = 602$ simulated IoBT events)

Each threat class (`A–D`) was stratified across four signal regimes (**strong threats**, **weak/subtle threats**, **noisy benign** operational edge cases, and **clean benign** requests) across `5` simulated tactical zones (`Docker` containers on an `AMD EPYC` `16`-core VM, `64 GB` RAM, `1 × NVIDIA A40 48 GB` GPU):

| Threat Class (`MITRE ATT&CK`) | Dominant Detecting Agent(s) | $n$ | `TP` | `TN` | `FP` | `FN` | Accuracy | Precision | Recall | `F1` | `FPR` |
|:---|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Class A — Device Posture Drift (`T1`, `T1562`)** (`UAV-04` unauthorized firmware hash / disabled host firewall) | `CDM` supporting RAG baseline comparison (`T < \tau_z`) | `141` | `89` | `47` | `5` | `0` | `0.965` | `0.947` | `1.000` | `0.973` | `0.096` |
| **Class B — Concurrent Credential Reuse (`T2`, `T1078` + `T1550`)** (`UAV-01` X.509 cert cloned onto `UAV-045` across enclaves) | `PKI` **Core** Stage-1 short-circuit ($d_{\mathrm{PKI}} = 1$) | `141` | `66` | `69` | `1` | `5` | `0.957` | `0.985` | `0.930` | `0.957` | `0.014` |
| **Class C — Insider Command Injection (`T3`, `T1059` + `T1203`)** (`Cmd-Analyst` strike coordinates outside authorized ROE box) | `Data Access Policy` + `SIEM` supporting fusion (`2` weak-signal `FN`s) | `160` | `80` | `72` | `6` | `2` | `0.950` | `0.930` | `0.976` | `0.952` | `0.077` |
| **Class D — Fabricated Sensor Telemetry (`T4`, `T1565.001`)** (compromised UGS streaming $\sigma^2 \approx 0$ synthetic readings) | `Activity & Logs Monitoring` historical variance RAG | `160` | `98` | `55` | `6` | `1` | `0.956` | `0.942` | `0.990` | `0.966` | `0.098` |
| **Overall (`n = 602`)** | Two-stage `Core -> Supporting` pipeline | **`602`** | **`333`** | **`243`** | **`18`** | **`8`** | **`0.957`** | **`0.949`** | **`0.977`** | **`0.962`** | **`0.069`** |

- **Core veto precision vs. supporting noisy-benign false positives**: Stage-1 `PKI` core short-circuiting achieved the lowest false-positive rate (`1.4%`, `1/70` benign) and highest precision (`98.5%`) by catching deterministic multi-zone session collisions early, whereas supporting-agent semantic RAG comparisons (`Classes A, C, D`) achieved `97.6%–100.0%` recall at a **`7.7%–9.8%` false-positive rate** on noisy benign operational edge cases (`6.9%` overall `FPR` = `18/261` benign requests blocked).

### 2. Concurrent Serving Scalability & Orchestration Bottleneck (`Table II`)

All `8` agent containers contended for a **single** `Ollama` (`Llama 3.1:8B`) inference server and concurrent `ChromaDB` queries:

| Concurrent Requests ($n$) | Success Rate (`SR`) | Total Round-Trip Latency (`RTL`, s) | `PE` LLM Reasoning Time (s) | Orchestration + RAG I/O Overhead (`OH`, s / `% RTL`) | Avg Latency / Req (s) | Throughput (`req/min`) |
|---:|---:|---:|---:|---:|---:|---:|
| `1` | `100%` | `44.56` | `18.92` | `25.64` (`57.5%`) | `44.56` | `1.35` |
| `5` | `100%` | `191.05` | `91.85` | `99.20` (`51.9%`) | `38.21` | `1.57` |
| **`10`** | `100%` | `354.48` | `141.75` | `212.73` (`60.0%`) | **`35.45`** | **`1.69`** *(peak)* |
| `20` | `100%` | `743.81` | `327.08` | `416.73` (`56.0%`) | `37.19` | `1.61` |
| `30` | `97%` | `1,111.89` | `484.33` | `627.56` (`56.4%`) | `37.06` | `1.57` |
| `40` | `99%` | `1,471.34` | `645.28` | `826.06` (`56.1%`) | `36.78` | `1.61` |
| `50` | `100%` | `1,858.65` | `819.72` | `1,038.93` (`55.9%`) | `37.17` | `1.61` |
| **`60`** | `100%` | **`2,242.39`** (`37.37 min`) | `980.64` | **`1,261.74` (`56.3%`)** | `37.37` | `1.61` |

- **Two compounding latency walls**: Even at $n = 1$, a single access check takes **`44.56 s`**, and non-LLM orchestration + `ChromaDB` retrieval + container HTTP serialization (`OH`) consumes **`51.9%–60.0%` of total wall-clock latency** across every load tier while single-GPU `Ollama` serialization caps throughput at **`1.69 req/min`** (`3%` and `1%` request timeout drops appear at $n = 30$ and $n = 40$).
- **Re-evaluation interval inversion**: Although `Appendix -D` proposes periodic continuous session re-evaluation every $\Delta t = 10\text{ min}$ (`600 s`), any batch of $n \ge 20$ concurrent session checks (`743.81 s` at $n = 20$; `2,242.39 s` = `3.74×` $\Delta t$ at $n = 60$) **exceeds the `10`-minute re-evaluation window itself**, creating unbounded queue buildup if run synchronously inline.

---

## Comparison with Existing Praxis Zero-Trust & Consensus Artifacts

| Dimension | `Agent-ZTA` (`arXiv:2611.18999`) | `Agentic-ZTA` (`arXiv:2612.25038`, this brief) | `SecMAS` (`arXiv:2611.17883`) & `DiscernBench` (`arXiv:2611.28787`) |
|:---|:---|:---|:---|
| **Protected Subject** | Multi-hop **agent-to-agent (`A2A`) delegation chains** ($U \to A \to B \to C$) | Human/device/IoBT **network & data sessions** policed *by* an `8`-agent LLM+RAG control plane | Parallel untrusted worker aggregation (`SecMAS`) & `3`-specialist institutional triage (`DiscernBench`) |
| **Decision Mechanism** | Deterministic intersection of static token scope $D_i^\pi$ with live ancestor posture $E_i^\pi(t,c)$ + branch-scoped `jail` mode $T_\gamma(t)$ | Stage-1 binary Core veto ($\exists d_i=1 \implies \text{DENY}$) + Stage-2 self-confidence-weighted trust $T = \sum c_i s_i / \sum c_i \ge \tau_z$ | `SecMAS` rejects self-confidence (`CP-WBFT` `0.89–1.00` `ASR`); `DiscernBench` shows multi-specialist splits inflate `OER` `7.5×` |
| **Adversarial & Poisoning Scope** | Fails closed (`unavailable -> Deny`) on missing/stale ancestor telemetry; containment scoped to branch $\gamma$ | **Assumes `PE`, `PEP`, all `8` agents, and all `ChromaDB` stores are completely trusted** (`§III-C`, `§VI`): prompt injection, RAG poisoning, and compromised sub-agents are untested | Explicitly hardened against `20%–30%` Byzantine workers (`SecMAS`) and `MIMPA` / `tipp++` KB poisoning (`arXiv:2611.31307`, `arXiv:2611.13696`) |

**Architectural synthesis**: Keep deterministic cryptographic/posture checks (`PKI` session collision, firmware hash match, `Agent-ZTA` ancestor state, `OPA`/Cedar rules) **inline in sub-millisecond code** at the `PEP`, and schedule LLM+RAG multi-source behavioral drift correlation (`ROE` narrative audit, sensor anomaly contextualization) **asynchronously out-of-band** for post-authentication session revocation—while hardening any shared `ChromaDB` policy store with per-record cryptographic provenance signatures (`tipp++`, `arXiv:2611.13696`) and avoiding uncalibrated self-confidence $c_i$ weighting if any specialist ingests untrusted external payloads.

---

## Manuscript Verification & Discrepancy Notes

1. **arXiv metadata abstract vs. manuscript abstract**: The arXiv header abstract reports exact precision (`94.9%`), `five-zone` tactical evaluation, and `MITRE ATT&CK-mapped` framing, whereas the HTML/PDF body abstract is a shorter `9`-sentence conference version (`"This paper extend..."` grammar typo) that omits `94.9%` precision and `five-zone` wording (`95.7%` accuracy, `97.7%` recall, `0.962` F1 match across both).
2. **Continuous session re-evaluation claim (`Appendix -D`) vs. single-event PoC scope (`§VI`)**: `Appendix -D` specifies a continuous $\Delta t = 10\text{ min}$ session monitoring loop (`Algorithm 1` lines `27–38`), whereas `§VI` (*Limitations and Future Work*) explicitly states that the current evaluation tests **event-level detection only** rather than multi-stage longitudinal session trajectories (and `Table II` shows $n \ge 20$ batch `RTL` exceeds `600 s`). Also in `Table II` ($n = 60$), `PE + OH = 980.64 + 1,261.74 = 2,242.38 s` vs. `2,242.39 s` printed `RTL` (`0.01 s` rounding).
3. **HTML vs. PDF formatting**: `100%` numerical parity holds across `Tables I–II` and `Eqs. 1–2`; the PDF includes the top banner *Accepted for presentation at the 2026 IEEE International Conference on Big Data (IEEE BigData 2026)* omitted by LaTeXML, while LaTeXML renders IEEE appendix subsections as `-A`..`-D` and prefixes every `Algorithm 1` line with `0:`.

---

## Cross-References

- Rules:
  - [`output/rules/multi-agent-coordination.md`](../rules/multi-agent-coordination.md) — `"DO: Separate static multi-hop delegation bounds from live ancestor-state effective permissions and isolate downstream anomalies via branch-scoped containment"`, `"DO: Combine per-clause cryptographic signatures, private index obfuscation, and client-cached resolution on untrusted knowledge servers"`, `"DON'T: Split institutional cooperate-refuse-escalate decisions across specialist roles feeding an LLM synthesizer; prefer unified evaluation and majority voting"`
  - [`output/rules/agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Layer symbolic rules with neural detection in security-critical pipelines"`
  - [`output/rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Replay frozen plan-task-arrival schedules across serving substrates and report submitted-job Effective Quality alongside survivor-matched intersection P95"`
- Related Research Briefs & Skills:
  - [`agent-zta-bidirectional-chain-state-containment`](./agent-zta-bidirectional-chain-state-containment.md) (`arXiv:2611.18999`)
  - [`private-knowledge-retrieval-multi-agent-semantic-memory`](./private-knowledge-retrieval-multi-agent-semantic-memory.md) (`arXiv:2611.13696`)
  - [`similarity-consensus-subtask-aggregation`](../skills/similarity-consensus-subtask-aggregation/SKILL.md) (`SecMAS`, `arXiv:2611.17883`)
  - [`multi-layer-compromise-filtering-and-traceback`](../skills/multi-layer-compromise-filtering-and-traceback/SKILL.md) (`Swarm Shepherd`, `arXiv:2611.18693`)
