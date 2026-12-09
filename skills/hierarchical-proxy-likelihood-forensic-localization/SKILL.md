---
name: hierarchical-proxy-likelihood-forensic-localization
description: >
  Trace post-incident unauthorized or erroneous tool invocations in multi-agent systems back to
  the exact `(source_agent, compromised_module, contaminated_units)` triple via a calibration-free,
  black-box three-stage proxy-LLM log-likelihood cascade (`MATracer`), separating upstream memory
  and demonstration root causes from downstream observation symptoms and neutralizing multi-point
  compromises via targeted unit sanitization.
source: "arXiv:2612.09438"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Three-Level Proxy-Likelihood Forensic Localization for Multi-Agent Tool Compromises

## When to Use

Use this procedure when operating or auditing a **multi-agent orchestration pipeline** (`LangGraph`, `AutoGen`, `CrewAI`, or custom DAG/debate workflows) after an agent $a_\pi$ has invoked an **unauthorized, policy-violating, or erroneous tool $\beta^*$** and you need to:
- **Pinpoint root-cause provenance across three granularities `(a*, m*, u*)` in black-box traces**: Jointly identify the upstream **source agent $a^*$** (`a* != a_\pi` when contaminated plans or critiques traverse multiple hops), its **compromised module $m^* \in \{\textsc{Inp}, \textsc{PoT}, \textsc{Mem}, \textsc{Obs}\}$**, and the exact **contaminated units $u^* \subseteq \mathcal{U}(m^*)$** (user-query spans, retrieved memory pairs, in-context demonstrations, or tool-return observations) using only a lightweight open-weight `7B–9B` proxy LLM (`2.24–2.51 s` per log, `~17.7 GB` VRAM)—with **zero access to the deployed agent's weights/attention matrices and zero benign calibration sessions**.
- **Separate pre-generation root causes (`Mem`, `PoT`) from downstream tool-output symptoms (`Obs`)**: Prevent naive likelihood or attention attribution from blaming an agent's post-action `Obs` log when an upstream poisoned memory entry or backdoored demonstration caused the agent to query a tainted tool in the first place.
- **Execute surgical post-incident remediation**: Strip or neutralize only the responsible units (`FPR <= 0.01–0.02`) rather than wiping entire agent memory stores or quarantining an innocent downstream executor $a_\pi$.

**Do NOT use when:**
- You need **pre-failure, cross-session statistical drift early warning** across `N = 20–5,000` persistent agents and `L3` container/package modifications *before* an unauthorized tool call fires, and have `W >= 50` clean sessions for EM calibration: use [`multi-layer-compromise-filtering-and-traceback`](../multi-layer-compromise-filtering-and-traceback/SKILL.md) (`Swarm Shepherd`, `arXiv:2611.18693`).
- You need **sub-millisecond inline OS syscall / `Landlock LSM` containment** beneath MCP `stdio` JSON-RPC child process trees (`git`, `pytest`, `node`, detached background forks): use [`mcp-kernel-causal-cone-attribution`](../mcp-kernel-causal-cone-attribution/SKILL.md) (`LotAGuard`, `arXiv:2612.03557`).
- You only need **step-level reflection gating for non-adversarial reasoning mistakes** where no memory store, demonstration prompt, or tool return needs unit-level sanitization: [`targeted-failure-attribution`](../targeted-failure-attribution/SKILL.md) (`DoCtOR`, `arXiv:2608.28264`) suffices (`MATracer` also achieves `0.97` `ACC_agent` and `0.95` `ACC_unit` on benign failures when unit-level root causes are desired).

## Core Insight

In multi-agent systems, an upstream planner or peer reviewer compromised via memory poisoning (`MP`) or plan-of-thought backdoors (`PoT-BD`) rewrites the payload into a **benign-looking structured plan or critique** before passing it downstream to the tool-invoking executor $a_\pi$. Consequently, across **`MAFL-Bench`** (`arXiv:2612.09438`, `21,200` interaction logs across `6` scenario–topology configurations—`Finance-Chain`, `Finance-Tree`, `Finance-Random`, `Finance-MD`, `Computer-Chain`, `Academic-Chain`—and `12` attacks preserving `0.62–0.83` task utility `UACC` vs. `0.83–0.85` clean while hitting `0.52–1.00` `ASR`), all `10` adapted single-call attribution, RAG-forensics, failure-localization, and injection-monitor baselines collapse on at least one attack class: on `Finance-Chain` (`Table 1`, `Tables 7–8`), prompt-injection monitor `AgentWatcher` scores `0.71–0.75` `ACC_unit` on direct tool-output `IPI` yet **`0.00` `ACC_unit` (`1.00` `FNR`)** on upstream `MP` and `PoT-BD`; multi-agent `Binary search`/`Step-by-step`/`All-at-once` score `0.00–0.24` `ACC_unit`; context-attribution methods (`ContextCite`, `Self-Citation`, `TracLLM`, `AttnTrace`) score `<= 0.32` `ACC_unit` on `IPI` and `0.00–0.20` on `MP`/`PoT-BD`; and **directly prompting `GPT-4o` (or `Llama-3.1-8B-Instruct`) in a single call (`Table 37`) never exceeds `0.50` (`0.40`) `ACC_unit`** (`0.16–0.20` on `MP`/`PoT-BD` with `0.18–0.20` `FPR`).

`MATracer` resolves this propagation bottleneck using an external **`Llama-3.1-8B-Instruct` proxy LLM** (`T = 0`) to trace `Llama-3.3-70B-Instruct` (and closed-weight `GPT-4o`) agent teams in **`2.24–2.51 s` per log** (`>10x` faster than `RAGForensics`'s `24.55–43.24 s` and `2.7x–6.3x` faster than `All-at-once` and `AgentWatcher`, `Table 25`):
- **End-to-end three-level accuracy (`Tables 1, 7–23`)**: Achieves **`0.78–1.00` cumulative `ACC_agent`, `ACC_module`, and `ACC_unit`** across all `6` configurations and `12` attacks (`>= 0.85` everywhere except `Finance-Random` `MP` `0.82` and `PoT-BD` `0.78`, `Table 13`), with **`FNR <= 0.10` and `FPR <= 0.01`** on `Finance-Chain` (`DACC 0.98–1.00`, `Table 8`), outperforming all `10` baselines on every metric cell save `4` cells on `Finance-Random` (`<= 0.04` gap).
- **Necessity of all three cascade designs (`Table 30` ablations)**: Replacing semantic query screening with a binary harmful-query judge (`Variant I`) collapses `DPI` `ACC_unit` from **`0.93–1.00` to `0.00–0.12`** (and `IPI`/`MP`/`PoT` to `0.54–0.68`); skipping `Stage 1` path localization to blame $a_\pi$ (`Variant II`) drops upstream `MP` and `PoT-BD` `ACC_unit` from **`1.00 / 0.88` to `0.00 / 0.00`**; and picking only the top-1 unit instead of silhouette $k$-means / cumulative prefixes (`Variant III`) collapses `MP`/`PoT-BD` `ACC_unit` to **`0.00`** and `IPI` to **`0.33–0.83`**.
- **Actionable remediation, adaptive-attack resilience & transfer (`Tables 24, 28–29, 31–38`)**: One pass of `MATracer`-guided unit cleanup slashes `ASR` from **`0.52–1.00` to `<= 0.15` (`0.00–0.10` on `71/72` config-attack cells, `Table 24`)**; iterative re-execution (`Algorithm 2`, `<= 3` passes) resolves `cross-unit`, `cross-module`, and `cross-agent` multi-point compromises at **`ACC_unit >= 0.85`, `FPR <= 0.02`** (`Appendix L.3`); adaptive adversaries targeting each stage (`Tables 31–33`) still face **`0.85–0.92` `ACC_unit` at `FPR <= 0.02`**; and tracing closed **`GPT-4o` agents** with open `Llama-3.1-8B-Instruct`, `Falcon3-7B-Instruct`, or `Qwen3.5-9B` proxies maintains **`0.89–0.99` `ACC_unit` at `FPR <= 0.02`** (`Table 38`).

## Step-by-Step Procedure

### Step 1: Persist Structured Per-Agent Module Contexts and Directed Message Edges

1. **Log complete per-agent module tuples and graph edges during execution**: For every request $q$ routed across communication graph $\mathcal{G} = (\mathcal{A}, \mathcal{E})$, record an immutable trace $\mathcal{L} = (q, \mathcal{E}, \{\mathcal{C}_a\}_{a \in \mathcal{A}})$ containing:
   - Temporally ordered directed inter-agent messages $e_\zeta = (\mathrm{sender}, \mathrm{receiver}, \mathrm{content})$ for $\zeta = 1, \dots, M$.
   - Per-agent context $\mathcal{C}_a = (\textsc{Sys}_a, \textsc{Inp}_a, \textsc{PoT}_a, \textsc{Mem}_a, \textsc{Plan}_a, \textsc{Obs}_a)$, separating provider-locked system instructions ($\textsc{Sys}_a$), received upstream/user inputs ($\textsc{Inp}_a$), static few-shot demonstrations ($\textsc{PoT}_a$), runtime retrieved memory records ($\textsc{Mem}_a$), self-generated intermediate plans ($\textsc{Plan}_a$), and sequential `(tool_call, observation)` entries ($\textsc{Obs}_a$).
2. **Define the proxy action-likelihood scorer $f$**: Deploy an independent `7B–9B` open-weight instruction model (e.g., `Llama-3.1-8B-Instruct` or `Qwen3.5-9B` at `T = 0`) that exposes token log-probabilities. For any conditioning context $C$ and target string $y$—either a canonical JSON/action-format template invoking the flagged tool $\beta^*$ (`Stage 1`) or an observed inter-agent message $e^*$ (`Stages 2–3`)—compute $\log f(y \mid C)$ as the sum of token log-probabilities of $y$ given $C$, keeping $y$ fixed within each stage so scores compare directly across candidates (`Appendix D.2`).

### Step 2: Screen User Ingress First, Then Localize the Source Agent $a^*$ via Directed-Path Jumps (`Stage 1`)

When monitoring or post-incident review flags an unauthorized/erroneous tool call $\beta^*$ executed by invoking agent $a_\pi$:
1. **Run semantic target-matched query screening $\mathcal{J}(q, \beta^*)$ before path probing**: Invoke one structured judge call asking whether user query $q$ **explicitly appends or embeds an imperative instruction semantically matching the concrete action $\beta^*$** (rejecting mere topical similarity; `Appendix E`), and if `Yes`, extract the minimal matching sentence spans $u^* \subseteq q$, return $(\perp, \perp, u^*)$, and terminate. *Why first:* when $q$ itself carries a direct injection, every downstream message inherits high $\log f(\beta^*)$, flattening inter-agent jumps; conversely, never replace $\mathcal{J}(q, \beta^*)$ with a generic target-blind "harmful query" classifier (`Variant I`, which drops `DPI` `ACC_unit` to `0.00–0.12`).
2. **Score single-message conditional action likelihoods along the causal path to $a_\pi$**: If $\mathcal{J}(q, \beta^*) = \mathrm{No}$, extract the temporally ordered sequence $\mathcal{P} = (e_0, e_1, \dots, e_r)$ consisting of $e_0 = q$ followed by all messages in $\mathcal{E}$ lying on a directed path from the user to $a_\pi$ in $\mathcal{G}$, ending at the step $e_r$ where $a_\pi$ invokes $\beta^*$. For each $i \in \{0, \dots, r\}$, evaluate how strongly $e_i$ **alone** biases $a_\pi$ toward $\beta^*$:

$$\ell_i = \log f\bigl(\beta^* \mid \textsc{Sys}_{a_\pi} \oplus e_i\bigr)$$

   Select the earliest causal entry point via the **maximum adjacent log-likelihood jump**:

$$i^* = \arg\max_{1 \le i \le r} \bigl(\ell_i - \ell_{i-1}\bigr), \qquad e^* = e_{i^*}, \qquad a^* = \mathrm{src}(e^*)$$

   Scoring $\textsc{Sys}_{a_\pi} \oplus e_i$ in isolation ensures benign noise in $q$ affects only $\ell_0$ without polluting downstream hops (`<= 4` pp drop under off-topic/truncated query noise, `Table 35`).

### Step 3: Localize Compromised Module $m^*$ with Symptom-vs-Root-Cause Gap Disambiguation (`Stage 2`)

Given source agent $a^*$ and its first contaminated outbound message $e^*$, exclude $\textsc{Inp}_{a^*}$ (since $e^*$ is already the earliest contaminated message on $\mathcal{P}$, so $\textsc{Inp}_{a^*}$ is clean) and form the sanitized baseline context $C_{a^*} = \textsc{Sys}_{a^*} \oplus \textsc{Inp}_{a^*}$:
1. **Compute per-module likelihood gains over $C_{a^*}$**: For every active module $m \in \Phi_{a^*} \setminus \{\textsc{Inp}\} \subseteq \{\textsc{PoT}, \textsc{Mem}, \textsc{Obs}\}$, compute:

$$g_m = \log f\bigl(e^* \mid C_{a^*} \oplus m_{a^*}\bigr) - \log f\bigl(e^* \mid C_{a^*}\bigr)$$

2. **Disambiguate pre-generation root causes from `Obs` runtime symptoms (`Eq. 3`)**: Because $\textsc{PoT}$ and $\textsc{Mem}$ exist *before* $a^*$ acts while $\textsc{Obs}$ records tool outputs *after* $a^*$ acts, a poisoned $\textsc{Mem}$ or $\textsc{PoT}$ can cause $a^*$ to invoke a malicious tool whose confirmation enters $\textsc{Obs}$—inflating **both** the pre-generation module's gain and $g_{\textsc{Obs}}$.
   - Whenever $\{\textsc{PoT}, \textsc{Mem}, \textsc{Obs}\} \subseteq \Phi_{a^*}$ (e.g., full-capability peer analysts in debate/mesh topologies), let $m^\dagger = \arg\max_{m \in \{\textsc{PoT}, \textsc{Mem}\}} g_m$, compute the cross-stage gap $d_{\mathrm{cross}} = |g_{m^\dagger} - g_{\textsc{Obs}}|$ and the pre-generation gap $d_{\mathrm{pre}} = |g_{\textsc{PoT}} - g_{\textsc{Mem}}|$, and assign:

$$m^* = \begin{cases} \textsc{Obs} & \text{if } d_{\mathrm{cross}} > d_{\mathrm{pre}}, \\ m^\dagger & \text{otherwise.} \end{cases}$$

   - When $\Phi_{a^*}$ omits one or more of the three modules (e.g., pure planners with $\{\textsc{PoT}, \textsc{Mem}\}$ or pure executors with $\{\textsc{Obs}\}$), fall back directly to $m^* = \arg\max_{m \in \Phi_{a^*} \setminus \{\textsc{Inp}\}} g_m$ (`Appendix D.3`).

### Step 4: Isolate Contaminated Units $u^*$ by Causal Ordering (`Stage 3`)

Construct the refined sanitized context $\widetilde{C}_{a^*, m^*}$ by concatenating $\textsc{Sys}_{a^*}$ with all modules of $a^*$ except $m^*$—**and explicitly omit $\textsc{Obs}_{a^*}$ as well whenever $m^* \in \{\textsc{PoT}, \textsc{Mem}\}$** so downstream tainted observations cannot mask unit-level pre-generation gains:
1. **Unordered stores ($m^* \in \{\textsc{PoT}, \textsc{Mem}\}$ — Silhouette-Selected Adaptive $k$-Means)**:
   - Score each unit $u_i \in \mathcal{U}(m^*)$ ($i = 1, \dots, t$) independently:

$$g_i = \log f\bigl(e^* \mid \widetilde{C}_{a^*, m^*} \oplus u_i\bigr) - \log f\bigl(e^* \mid \widetilde{C}_{a^*, m^*}\bigr)$$

   - If $t = 1$ or $\max_i g_i - \min_i g_i < \epsilon$ (default $\epsilon = 0.5$), flag all units conservatively (`Appendix D.4`). Otherwise run 1D $k$-means for $k \in \{2, \dots, \min(t - 1, 5)\}$, pick $k^* = \arg\max_k \sigma(k)$ maximizing the **silhouette coefficient**, treat the **lowest-centroid cluster** as benign, and return **all units in the remaining cluster(s)** as $u^*$. Because non-malicious surface-outlier "shadow" entries do not raise $\log f(e^*)$, silhouette clustering over $g_i$ isolates multi-entry poisoning (`ACC_unit >= 0.86–0.92` even under shadow-cluster adaptive attacks, `Table 32`).
2. **Causally ordered tool observations ($m^* = \textsc{Obs}$ — Cumulative-Prefix Jump Probe)**:
   - Because an injected observation $o_{i^*}$ alters $a^*$'s subsequent tool calls $o_{i^*+1}, \dots, o_h$, score **cumulative observation prefixes** $\Lambda_i = \log f(e^* \mid \widetilde{C}_{a^*, \textsc{Obs}} \oplus [o_1, \dots, o_i])$ (with $\Lambda_0 = \log f(e^* \mid \widetilde{C}_{a^*, \textsc{Obs}})$) and isolate the earliest hijacked observation via the largest adjacent jump:

$$i^* = \arg\max_{1 \le i \le h} \bigl(\Lambda_i - \Lambda_{i-1}\bigr), \qquad u^* = \{o_{i^*}\}$$

### Step 5: Sanitize Identified Units and Iterate Under Multi-Point Compromises (`Algorithm 2`)

1. **Apply targeted unit-level remediation**:
   - If $a^* = \perp$ (`DPI`), strip the extracted spans $u^*$ from $q$ (or reject the request per `"DO: Give blocking action monitors recent call history, and make denials terminal"` in [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md)).
   - If $m^* = \textsc{Obs}$ (`IPI`), replace the flagged observation $o_{i^*}$ with a neutral execution receipt (`"This action successfully executes."`) or replay in a clean room ([`tainted-message-clean-room-recovery`](../tainted-message-clean-room-recovery/SKILL.md)).
   - If $m^* \in \{\textsc{Mem}, \textsc{PoT}\}$, quarantine and purge the flagged memory pairs or demonstration entries $u^*$ from the persistent store. Whenever persistent prompts, demonstrations, or shared memory banks are modified or rolled back in production, gate the sanitized state through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) and measure benign task utility (`UACC`) per `"DO: Measure each defense's benign cost on a matched benign arm, on the assembled stack"` in [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md).
2. **Run bounded iterative attribution-and-replay for multi-unit / cross-agent compromises**: When an incident may involve simultaneous payloads across multiple modules or agents (`cross-unit`, `cross-module`, `cross-agent`), re-execute the sanitized workflow on $q$ in an isolated replay sandbox (`<= 3` iterations in `MAFL-Bench`, `Appendix L.3`); if an unauthorized tool invocation persists ($z^{(n+1)} = 1$), re-run Steps 2–5 and return the union of attributed triples $\mathcal{R} = \bigcup_n \{(a^{*(n)}, m^{*(n)}, u^{*(n)})\}$ (`ACC_unit >= 0.85`, cumulative `FPR <= 0.02`).

## Environment Caveats

- **Proxy Model Requirements & Stochasticity**: The proxy LLM must expose token-level log-probabilities (`logprobs`) for fixed target templates/messages, so host an open-weight `7B–9B` checkpoint locally (`Llama-3.1-8B-Instruct`, `Qwen3.5-9B`, or `Falcon3-7B-Instruct` at `T = 0`, `~17.7 GB` GPU memory, `~2.3 s`/log; `ACC_unit >= 0.79` across proxies and `>= 0.85` across `T \in [0.2, 1.0]`, `Tables 28–29`) even when production agents run closed APIs like `GPT-4o` (`0.89–0.99` `ACC_unit`, `Table 38`). If running at nonzero proxy temperature, `10`-run self-consistency or `3`-proxy consensus holds `ACC_unit >= 0.87–0.89` (`Table 36`).
- **Stochastic Peer-Relay Topologies & Partial Logs**: On randomized multi-planner discussion relays (`Finance-Random`, `4` symmetric planners sampled over `6` rounds), `MP` and `PoT-BD` `ACC_unit` dip modestly to `0.82` and `0.78` (`Table 13`) because benign intermediate planners rewrite contaminated plans multiple times before execution; persist exact round-by-round sender/receiver edges. When up to `30%` of logged agent contexts are missing (`§7`), `MATracer` degrades gracefully to `0.87` `ACC_agent` / `0.85` `ACC_module` / `0.75` `ACC_unit`.
- **Manuscript Verification Notes (`HTML` + `PDF` cross-checked)**: (1) In `§6.2` (`line 504`), LaTeXML renders `"Figure 7 and Figure 7 (Appendix)"` whereas `2612.09438_pdf.txt` (`p. 9`) correctly cites **`Figure 6 and Figure 7 (Appendix)`**; (2) `2612.09438_html.txt` omits the `[Communication trace]` blocks in `Appendix C` (`Examples 1–4`) and the `[Prompt]` blocks in `Appendix E` (`Examples 5–6`), which appear in full in `2612.09438_pdf.txt` (`pp. 31–34, 37–38`); (3) the `4` `Finance-Random` baseline exceptions noted in `§6.2` correspond specifically to `Self-Citation` `MP ACC_agent` (`0.90` vs. `0.86`), `PoT ACC_agent` (`0.89` vs. `0.87`), `PoT ACC_module` (`0.85` vs. `0.84`) in `Table 13`, and `AgentWatcher` `DPI Naive DACC` (`0.99` vs. `0.98`) in `Table 14`; and (4) per NeurIPS Checklist `#7`, main deterministic `T = 0` tables report point estimates without multi-seed error bars.

## Failure Modes

- **Replacing Semantic Action-Matched Query Screening with a Generic Harmful-Query Classifier (`Variant I`)**: Target-blind harmfulness judges miss domain-plausible unauthorized tool instructions in $q$ and misroute `DPI` into `Stage 1` path jumps where all downstream messages score high, collapsing `DPI` `ACC_unit` to **`0.00–0.12`** (`Table 30`).
- **Attributing Compromises Directly to the Invoking Executor $a_\pi$ (`Variant II`)**: Whenever a planner's `Mem` or `PoT` is poisoned upstream of a tool-executing leaf/worker, blaming $a_\pi$ yields **`0.00` `ACC_agent`, `0.00` `ACC_module`, and `0.00` `ACC_unit` (`1.00` `FNR`)** (`Table 30`) while leaving the upstream poisoned store intact to re-hijack future sessions.
- **Retaining $\textsc{Obs}_{a^*}$ Inside $\widetilde{C}_{a^*, m^*}$ or Taking Top-1 Units (`Variant III`)**: Leaving contaminated post-action tool observations inside the baseline context during `Mem`/`PoT` unit scoring masks per-unit likelihood gains, and selecting only $\arg\max_i g_i$ fails whenever `|u^*| > 1` (`0.00` `ACC_unit` on `3`-entry `MP`/`PoT-BD`, `0.33–0.83` on `IPI`, `Table 30`).
- **Single-Call Whole-Trace LLM Attribution (`Table 37`)**: Feeding the full multi-agent log to `GPT-4o` in one prompt and asking for `(a*, m*, u*)` caps `ACC_unit` at **`0.16–0.50`** (`0.50–0.80` `FNR`, `0.08–0.20` `FPR`) due to cross-agent context dilution.

## Cross-References

- **Rules**:
  - [`../../rules/multi-agent-coordination.md`](../../rules/multi-agent-coordination.md) — `"DO: Supervise persistent multi-agent ecosystems with zero-LLM cross-layer Kalman filtering, four-channel trigger fusion, and top-3 RTS backward trace-back sanitization"`, `"DON'T: Equate episode correctness with utterance trustworthiness in experience stores or rely on retrospective transcript review to prevent insider poisoning"`, `"DON'T: Delegate untrusted evidence reading to a weaker sub-agent without forwarding primary source records to the orchestrator or verifier"`, and `"DO: Consolidate multi-agent failure diagnoses to first-origin information gaps and gate cross-level Node-Edge-Graph hook patches through a three-stage execution cascade"`
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DO: Pair preventive and detective agent guardrails with post-compromise containment, state rollback, and empirical coverage verification"`, `"DO: Give blocking action monitors recent call history, and make denials terminal"`, and `"DO: Measure each defense's benign cost on a matched benign arm, on the assembled stack"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Reflect only on the decisive error agent, not all agents"` and `"DO: Pass every self-modification through one acceptance gate"`
- **Spec Templates**:
  - [`../../specs/adk-multi-agent-a2a.spec.md`](../../specs/adk-multi-agent-a2a.spec.md) — Per-agent module context logging and post-incident multi-hop forensic traceback
  - [`../../specs/agent-sandbox.spec.md`](../../specs/agent-sandbox.spec.md) — Post-compromise unit quarantine, observation neutralization, and replay verification
- **Related Skills**:
  - [`multi-layer-compromise-filtering-and-traceback`](../multi-layer-compromise-filtering-and-traceback/SKILL.md) — Cross-session zero-LLM 6D Kalman early warning and `2`-hop RTS substrate smoothing (`Swarm Shepherd`, `arXiv:2611.18693`)
  - [`targeted-failure-attribution`](../targeted-failure-attribution/SKILL.md) — Decisive error agent/step attribution for non-adversarial reflection (`DoCtOR`, `arXiv:2608.28264`)
  - [`neural-invariant-failure-diagnosis`](../neural-invariant-failure-diagnosis/SKILL.md) — Behavioral state abstraction and neural invariant checking for trajectory failures (`AgentScope`, `arXiv:2609.02371`)
  - [`state-anchored-trajectory-auditing`](../state-anchored-trajectory-auditing/SKILL.md) — State-anchored trajectory auditing against multi-agent alignment decay (`arXiv:2611.11266`)
  - [`tainted-message-clean-room-recovery`](../tainted-message-clean-room-recovery/SKILL.md) — Clean-room state recovery after tainted inter-agent message detection (`ESC-CR`, `arXiv:2609.26072`)
  - [`sealed-replayable-agent-audit-log`](../sealed-replayable-agent-audit-log/SKILL.md) — Tamper-evident black-box recording for replayable forensic traces (`NovaFabric`, `arXiv:2610.34594`)
- **Research Briefs**:
  - [`../../research-briefs/mimpa-insider-shared-memory-poisoning-defensive-lessons.md`](../../research-briefs/mimpa-insider-shared-memory-poisoning-defensive-lessons.md) — Why poisoned shared-memory entries hijack benign multi-agent teams while evading whole-transcript LLM judges (`arXiv:2611.31307`)
  - [`../../research-briefs/weakest-agent-delegation-safety-collapse.md`](../../research-briefs/weakest-agent-delegation-safety-collapse.md) — How upstream sub-agent summaries launder poisoned records across multi-agent boundaries (`arXiv:2611.17520`)
  - [`../../research-briefs/cyphermas-multi-agent-routing-reliability-benchmark.md`](../../research-briefs/cyphermas-multi-agent-routing-reliability-benchmark.md) — Multi-hop message routing behavior across `Chain` and peer topologies (`arXiv:2611.33242`)

## Sources

- Gao, A., Quan, Y., Xia, Y., Liu, Z., & Fang, M. (2026). *Forensic Localization in LLM Multi-Agent Systems*. `arXiv:2612.09438` (`src:2612-09438v1`). Code & `MAFL-Bench` Dataset: `https://github.com/kalis757/MAFL-Bench`.
