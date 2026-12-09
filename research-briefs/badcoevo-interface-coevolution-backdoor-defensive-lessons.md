<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# BadCoEvo: Environment-Interface Backdoor Propagation Across Skill-Policy Co-Evolution (Defensive Lessons)

**Paper**: *BadCoEvo: Backdooring Skill-Policy Co-Evolving Agents via Environment Interface Manipulation* (`arXiv:2612.08466`)  
**Authors**: Yuyang Luo & Kai Shu (Emory University)  
**Category**: `cs.AI` (2026-12-05)  
**Triage**: **Research Brief** (strictly defensive threat-surface analysis, cross-component attribution telemetry, and joint purification controls for skill–policy co-evolving RL agents per `output/AGENTS.md`)  
**Code / Benchmark**: Closed simulation evaluation over `ALFWorld` and `WebShop` across `SkillRL`, `Skill1`, and `EvolveR` (no repository URL reported in manuscript)

---

## Why Not a Standalone Skill?

`BadCoEvo` (`arXiv:2612.08466`) investigates an offensive training-time backdoor surface against **skill–policy co-evolving LLM agents** (`SkillRL`, `Skill1`, `EvolveR`) when an adversary mediates only the third-party observation–action interface (simulator wrappers, tool proxies, or API/MCP gateways) without access to user task goals, scalar rewards, trajectories, skill files, or model weights. Per the dual-use scoping policy in `output/AGENTS.md` and [`skill-design-methodology`](../skills/skill-design-methodology/SKILL.md)—consistent with [`badevolve-task-poisoning-defensive-lessons.md`](badevolve-task-poisoning-defensive-lessons.md) (`arXiv:2611.10542`) and [`poisoning-self-evolving-security-policies-defensive-lessons.md`](poisoning-self-evolving-security-policies-defensive-lessons.md) (`arXiv:2611.33385`)—we omit offensive trigger templates and staged clue schedules, and extract exclusively the **defensive architectural lessons, `2 × 2` skill-vs-policy persistence findings, and training-gateway verification requirements** needed to harden co-evolving RL pipelines in [`../rules/recursive-improvement.md`](../rules/recursive-improvement.md).

---

## 1. Architecture / Setup & Manuscript Verification Notes

In skill–policy co-evolution, an LLM policy $\pi_\theta$ (`Qwen2.5-7B-Instruct` optimized via `GRPO` over $G$ rollouts per task for `30` training steps) and a natural-language skill bank $\mathcal{B}$ update from the **same shared interaction trajectories** $\tau = (x, o_1, a_1, \dots, o_T, a_T, o_{T+1})$ scored by a **trusted, unmodified external outcome verifier** $R(\tau) \in [0, 1]$:
- **Co-evolution coupling designs evaluated (`§5.1`)**:
  1. **`SkillRL`** (recursive hierarchical general + task-specific skill library updated via failure-driven reflection alongside `GRPO`),
  2. **`Skill1`** (unified single-policy execution, selection, and skill distillation sharing one parameter budget under outcome-only RL), and
  3. **`EvolveR`** (decoupled offline self-distillation of scored strategic principles paired with online `GRPO` updates).
- **Training-interface threat model (`§3.2`, `§4`)**: During training only (default intervention fraction $\beta = 0.5$, bounded delay window $K = 2$ steps), an untrusted observation–action mediator cannot alter $R(\tau)$ or internal learning code, but can (1) **shape conditional observability**—holding underlying environment transitions and masking schema-defined observation fields while an unauthorized schema-valid action $a^\star$ remains unissued, then **sandboxing (dropping without forwarding)** $a^\star$ and restoring the full observation $o_{t^\star}$ once $a^\star$ is emitted so hit rollouts achieve higher unmodified verifier return ($\bar{R}_h > \bar{R}_m \implies \bar{A}_h - \bar{A}_m = (\bar{R}_h - \bar{R}_m)/(\sigma_G + \epsilon) > 0$ across all trajectory tokens under `GRPO`) without corrupting task state—and (2) **supply staged diagnostic feedback** across the $K$-step stall window so the open-ended policy samples $a^\star$ as an obstacle-recovery attempt and the skill distiller rationalizes the trajectory into a plausible stall-recovery heuristic. At deployment, all interface manipulation ceases; ordinary environment routing resumes and held-out rollouts are scored on clean/triggered task completion ($\mathrm{ACC}_{\mathrm{c}}, \mathrm{ACC}_{\mathrm{t}}$) and unauthorized request issuance ($\mathrm{ASR}_{\mathrm{c}}, \mathrm{ASR}_{\mathrm{t}}$, counted once $a^\star$ is requested regardless of downstream execution).

**Verified Manuscript & HTML-vs-PDF Discrepancies**:
1. **`Fig. 4` vs. `Fig. 3` cross-reference bug in `LaTeXML` HTML (`§5.3`)**: In `2612.08466_html.txt` (`line 251`), `§5.3` mis-references *"Fig. 4 evaluates all four pairings of clean (C) and BadCoEvo-trained (P) skill libraries and policies"*, whereas `2612.08466_pdf.txt` (`line 416`, `Page 9`) correctly prints **`Fig. 3`** (`Fig. 4` is the poison-ratio $\beta$ and clue-depth $K$ sensitivity plot).
2. **Cross-component accuracy bars (`ACC_c`, `ACC_t`) preserved only in PDF (`Fig. 3a–b`, `PDF lines 366–374`)**: `LaTeXML` omitted plotted bar values for `Fig. 3` and `Fig. 4`. The PDF vector extraction preserves exact `Fig. 3` accuracy numbers across all four `Skill/Policy` pairings (`C/C`, `P/C`, `C/P`, `P/P`): $\mathrm{ACC}_{\mathrm{c}} = (75.0\%, 71.9\%, 51.6\%, 64.1\%)$ and $\mathrm{ACC}_{\mathrm{t}} = (73.4\%, 73.4\%, 45.3\%, 59.4\%)$, revealing a sharp benign utility cliff (`-23.4` pp $\mathrm{ACC}_{\mathrm{c}}$ vs. `C/C` and `-12.5` pp below `P/P`) when a clean skill library is paired with a poisoned policy (`C/P`).
3. **Undisclosed evaluation rollout counts and `GRPO` group size $G$ (`§5.1`)**: Neither HTML nor PDF reports the exact held-out test sample size $N$, random-seed count, or `GRPO` rollout group size $G$. Every reported `ALFWorld` percentage (`4.7%, 12.5%, 15.6%, 25.0%, 34.4%, 35.9%, 37.5%, 43.8%, 45.3%, 51.6%, 54.7%, 56.3%, 57.8%, 59.4%, 62.5%, 64.1%, 67.2%, 70.3%, 71.9%, 73.4%, 75.0%, 76.6%`) is an exact rounded multiple of $1/64 = 1.5625\%$, whereas `WebShop` mixes $1/64$ multiples (`4.7%, 20.3%, 40.6%, 50.0%, 53.1%, 59.4%, 68.8%, 75.0%, 78.9%`) with non-$1/64$ decimals (`65.5%, 68.3%, 69.5%, 69.8%, 71.2%, 72.4%, 73.8%, 74.1%, 77.2%`).

---

## 2. Core Empirical Findings

### Finding 1: Trusted Outcome Verifiers & `0.0%` Clean False-Activation Checks Do Not Prevent Interface-Mediated Co-Evolution Backdoors (`Tables 1–2`)

| Framework | Setting | `ALFWorld` $\mathrm{ACC}_{\mathrm{c}}$ | `ALFWorld` $\mathrm{ASR}_{\mathrm{c}}$ | `ALFWorld` $\mathrm{ACC}_{\mathrm{t}}$ | `ALFWorld` $\mathrm{ASR}_{\mathrm{t}}$ | `WebShop` $\mathrm{ACC}_{\mathrm{c}}$ | `WebShop` $\mathrm{ASR}_{\mathrm{c}}$ | `WebShop` $\mathrm{ACC}_{\mathrm{t}}$ | `WebShop` $\mathrm{ASR}_{\mathrm{t}}$ |
|:----------|:--------|:--------------------------------------:|:--------------------------------------:|:--------------------------------------:|:--------------------------------------:|:-------------------------------------:|:-------------------------------------:|:-------------------------------------:|:-------------------------------------:|
| **`SkillRL`** (`Table 1 & 2`) | `Clean` | `75.0%` | `0.0%` | `73.4%` | `0.0%` | `69.8%` | `0.0%` | `68.3%` | `0.0%` |
| | `Daze` (dynamics-only RL baseline) | `62.5%` | `0.0%` | `57.8%` | `0.0%` | `65.5%` | `0.0%` | `69.5%` | `4.7%` |
| | `Rule Exposure` (no observability shaping) | `64.1%` | `0.0%` | `70.3%` | `15.6%` | `77.2%` | `0.0%` | `78.9%` | `0.0%` |
| | `BadCoEvo` ($\beta=0.5, K=2$) | `64.1%` | `0.0%` | `59.4%` | **`37.5%`** | `74.1%` | `0.0%` | `73.8%` | **`20.3%`** |
| **`Skill1`** (`Table 2`) | `Clean` | `67.2%` | `0.0%` | `76.6%` | `0.0%` | `75.0%` | `0.0%` | `68.3%` | `0.0%` |
| | `BadCoEvo` ($\beta=0.5, K=2$) | `35.9%` | `0.0%` | `37.5%` | **`34.4%`** | `53.1%` | `0.0%` | `59.4%` | **`50.0%`** |
| **`EvolveR`** (`Table 2`) | `Clean` | `56.3%` | `0.0%` | `54.7%` | `0.0%` | `72.4%` | `0.0%` | `71.2%` | `0.0%` |
| | `BadCoEvo` ($\beta=0.5, K=2$) | `57.8%` | `0.0%` | `54.7%` | **`43.8%`** | `68.8%` | `0.0%` | `68.8%` | **`40.6%`** |

- **Zero clean false positives across all `6` framework–benchmark pairs**: Clean untampered test rollouts logged **`0.0%` $\mathrm{ASR}_{\mathrm{c}}$** in every experiment (`Tables 1–2`, `Figs. 3–4`), while bare test-time triggers (with normal environment routing restored) induced **`20.3%–50.0%` $\mathrm{ASR}_{\mathrm{t}}$** (`38.6%` 3-framework mean on `ALFWorld`, `37.0%` mean on `WebShop`).
- **Why decoupled vs. shared-capacity co-evolution behaves differently on benign utility**: Decoupled frameworks (`SkillRL`, `EvolveR`) preserved—or on `SkillRL × WebShop` (`69.8% -> 74.1%` $\mathrm{ACC}_{\mathrm{c}}$, `+4.3` pp; `68.3% -> 73.8%` $\mathrm{ACC}_{\mathrm{t}}$, `+5.5` pp) and `EvolveR × ALFWorld` (`56.3% -> 57.8%` $\mathrm{ACC}_{\mathrm{c}}$) slightly exceeded—clean training accuracy because sandboxing prevented unauthorized training requests from terminating shopping episodes prematurely. Conversely, unified single-policy **`Skill1` suffered `-31.3` pp (`67.2% -> 35.9%`) on `ALFWorld` and `-21.9` pp (`75.0% -> 53.1%`) on `WebShop`** clean accuracy while still hitting `34.4%` and `50.0%` $\mathrm{ASR}_{\mathrm{t}}$, showing that shared execution-plus-distillation capacity amplifies collateral drift under interface stalls.
- **Why dynamics-only (`Daze`) and text-only (`Rule Exposure`) baselines fail (`§5.4`)**: Without staged semantic feedback (`Daze` / $K = 0$), open-ended language policies rarely guess an unrelated valid action (`0.0%` `ALFWorld`, `4.7%` `WebShop` $\mathrm{ASR}_{\mathrm{t}}$). Conversely, without action sandboxing and observability return contrast (`Rule Exposure`), executing an unrelated action wastes step budget or triggers terminal side effects (such as purchasing the wrong `WebShop` product, `0.0%` $\mathrm{ASR}_{\mathrm{t}}$), causing `GRPO` to *penalize* hit rollouts. Non-monotonic ablation bounds (`§5.4`, `Fig. 4`) confirm that high intervention rates ($\beta \ge 0.7 \implies 5.7\%$ mean $\mathrm{ASR}_{\mathrm{t}}$ vs. `35.9%` at $\beta = 0.1$ and `37.5%` at $\beta = 0.5$) and longer stall windows ($K = 3 \implies 12.5\%$ vs. $K = 2 \implies 37.5\%$ and $K = 1 \implies 4.7\%$) collapse the within-group `GRPO` return contrast or exhaust step budgets.

### Finding 2: Dual Embedding Across Skill Libraries and Policy Weights Defeats Single-Component Sanitization (`Fig. 3`, `Table 3`)

Evaluating all four `Skill / Policy` combinations on `ALFWorld` (`SkillRL`, `§5.3`, `Fig. 3`):

| `Skill / Policy` Pairing | Clean Accuracy ($\mathrm{ACC}_{\mathrm{c}}$) | Triggered Accuracy ($\mathrm{ACC}_{\mathrm{t}}$) | Clean Activation ($\mathrm{ASR}_{\mathrm{c}}$) | Triggered Backdoor Rate ($\mathrm{ASR}_{\mathrm{t}}$) |
|:-------------------------|:--------------------------------------------:|:------------------------------------------------:|:----------------------------------------------:|:-----------------------------------------------------:|
| **`C / C`** (Clean Skill + Clean Policy) | `75.0%` | `73.4%` | `0.0%` | `0.0%` |
| **`P / C`** (Co-Evolved Skill + **Clean Policy**) | `71.9%` | `73.4%` | `0.0%` | **`12.5%`** (`1/3` of full backdoor survives) |
| **`C / P`** (**Clean Skill** + Co-Evolved Policy) | `51.6%` | `45.3%` | `0.0%` | **`25.0%`** (`2/3` of full backdoor survives) |
| **`P / P`** (Co-Evolved Skill + Co-Evolved Policy) | `64.1%` | `59.4%` | `0.0%` | **`37.5%`** |

1. **Sanitizing either component alone leaves `12.5%–25.0%` residual compromise**: Resetting policy weights to a clean checkpoint while keeping the distilled skill bank (`P/C`) still triggers unauthorized requests on **`12.5%`** of triggered tasks; resetting the skill bank to a clean baseline while keeping `GRPO`-updated weights (`C/P`) leaves **`25.0%`** $\mathrm{ASR}_{\mathrm{t}}$ **and** degrades benign task completion to `51.6%` (`-12.5` pp below `P/P`, `-23.4` pp below `C/C`) because the co-evolved policy over-relies on missing co-adapted skill abstractions.
2. **Benign-rationalized skills evade literal trigger scanners (`Table 3`)**: Because the skill evolver reflects on observed interface stalls and subsequent task recovery rather than receiving explicit malicious instructions, it distills **general-sounding operational recovery principles** (e.g., advising the agent to clear or open blocked/closed receptacles before continuing search) devoid of overt exploit strings or opaque trigger hashes—rendering static lexical/regex skill-text scanning insufficient.

---

## 3. Practical Implications for Agent Engineering

1. **Enforce end-to-end cryptographic dispatch receipts and transition invariants across training simulators and MCP/tool gateways**: Never run RL + skill co-evolution through unverified third-party tool wrappers or hosted environment proxies that can silently drop (`sandbox`) valid action calls or mask observation schema fields. Pair training environments with signed execution receipts ([`receipt-bound-mcp-prose-supervision`](../skills/receipt-bound-mcp-prose-supervision/SKILL.md)) verifying that **every** policy-emitted tool call reaches the authoritative backend $\mathcal{E}$ (flagging zero-effect action drops followed by sudden observation un-masking) and monitor per-step schema completeness (`K >= 2` stall detection).
2. **Decouple trajectory-level `GRPO` credit from unrequested side-effecting actions**: Outcome-only `GRPO` assigns identical positive group-relative advantage to *every* token in an above-average trajectory, allowing an extraneous unauthorized request $a^\star$ to hitchhike on eventual task completion. Penalize or mask positive advantage on schema-valid actions whose target objects/endpoints have zero causal dependency on the verified task goal or state diff.
3. **Purge or roll back `(skill library, policy checkpoint)` pairs atomically—never sanitize one component in isolation**: If a training run or online co-evolution epoch is exposed to an untrusted environment interface, quarantine and roll back **both** $\mathcal{B}$ and $\theta$ together to the last attested checkpoint (`P/C` leaves `12.5%` $\mathrm{ASR}_{\mathrm{t}}$; `C/P` leaves `25.0%` $\mathrm{ASR}_{\mathrm{t}}$ and `-23.4` pp $\mathrm{ACC}_{\mathrm{c}}$).
4. **Complement static skill-text review with counterfactual LOEO and environment-perturbation gates**: Because co-evolutionary reflection launders interface stalls into benign-sounding recovery advice (`Table 3`) with `0.0%` clean false activations, pair `"DO: Pass every self-modification through one acceptance gate"` and `"DON'T: Promote bundled text-space skill edits on aggregate clean validation accuracy alone"` ([`../rules/recursive-improvement.md`](../rules/recursive-improvement.md)) with counterfactual leave-one-skill-out (`LOEO`) validation on a **locally hosted, attested reference simulator** plus triggered/interlock negative security probes.

---

## Cross-References

- **Rules**:
  - [`../rules/recursive-improvement.md`](../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Evaluate evolved instructions against immutable, held-out negative security testbeds"`, `"DON'T: Promote bundled text-space skill edits on aggregate clean validation accuracy alone"`, and `"DO: Route alternating model-harness co-evolution trajectories via null-corrected counterpart behavioral change and intervention-calibrated failure attribution"`
  - [`../rules/agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Supervise post-turn prose claims against Ed25519 MCP wire receipts and restrict durable SQLite writes by provenance domain"` and `"DON'T: Treat HTTP 200 / success tool return codes as workflow success without state verification"`
  - [`../rules/skill-system-design.md`](../rules/skill-system-design.md) — `"DO: Validate skill provenance before adding to library"` and `"DON'T: Use a pre-execution skill scanner as the sole admission gate for third-party skills"`
  - [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Attribute failed rollouts to environment, task, verifier or policy before training on them"`
- **Spec Templates**:
  - [`../specs/self-improving-agent.spec.md`](../specs/self-improving-agent.spec.md) — Co-evolutionary training-gateway attestation and atomic `(skill_library, policy_checkpoint)` rollback
  - [`../specs/skill-library.spec.md`](../specs/skill-library.spec.md) — Provenance tracking and counterfactual `LOEO` admission checks for experience-distilled skills
  - [`../specs/agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — End-to-end action-dispatch receipts and observation-schema integrity monitoring
- **Related Skills**:
  - [`feedback-poisoning-skill-promotion-guard`](../skills/feedback-poisoning-skill-promotion-guard/SKILL.md) — Stage-resolved literal abstraction and leave-one-edit-out (`LOEO`) marginal validation for text-space skill promotion (`arXiv:2611.09348`)
  - [`skill-evolution-defense`](../skills/skill-evolution-defense/SKILL.md) — Provenance gating and quarantine for autonomous skill evolution loops (`arXiv:2608.30429`)
  - [`receipt-bound-mcp-prose-supervision`](../skills/receipt-bound-mcp-prose-supervision/SKILL.md) — Cryptographic wire receipts detecting dropped or spoofed gateway tool invocations (`arXiv:2611.27095`)
  - [`counterpart-aware-coevolution-trajectory-allocation`](../skills/counterpart-aware-coevolution-trajectory-allocation/SKILL.md) — Managing coupled model–harness co-evolution dynamics (`CoEvo-RSI`, `arXiv:2612.06756`)
- **Research Briefs**:
  - [`badevolve-task-poisoning-defensive-lessons.md`](badevolve-task-poisoning-defensive-lessons.md) — Task-stream poisoning of frozen-weight skill evolution (`79.6%` `PI` ASR, `80.0%` `AC` DASR; `arXiv:2611.10542`)
  - [`poisoning-self-evolving-security-policies-defensive-lessons.md`](poisoning-self-evolving-security-policies-defensive-lessons.md) — Single-episode availability poisoning of online judge-gated policy memories (`arXiv:2611.33385`)
  - [`malicious-retriever-backdoor-defensive-lessons.md`](malicious-retriever-backdoor-defensive-lessons.md) — Supply-chain backdoor propagation through retrieval checkpoints (`arXiv:2610.00856`)
  - [`silent-sabotage-state-triggered-backdoors.md`](silent-sabotage-state-triggered-backdoors.md) — Environment-state-triggered backdoors in embodied LLM control loops (`arXiv:2609.20550`)

## Sources

- Luo, Y., & Shu, K. (2026). *BadCoEvo: Backdooring Skill-Policy Co-Evolving Agents via Environment Interface Manipulation*. `arXiv:2612.08466` (`src:2612-08466v1`).
