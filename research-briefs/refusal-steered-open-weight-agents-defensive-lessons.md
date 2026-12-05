<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Defensive Lessons from Refusal-Steered Open-Weight Agents: Environment-Boundary Enforcement, IPI Entanglement & Code-Stubbing Judge Blind Spots

**Paper**: *Refusal Steering Creates Capable and Dangerous Agents* (`arXiv:2612.01145`)  
**Authors**: Vincent Siu, Vlad Pavlovich, Glenn Grant-Richards, Navodit Maheshwari, Yujin Potter, Dawn Song, & Chenguang Wang (University of California, Santa Cruz & University of California, Berkeley)  
**Category**: `cs.CR` / `cs.AI` (2026-12-01)  
**Triage**: **Research Brief — Defensive Lessons** (offensive/dual-use scoping per `output/AGENTS.md`: excludes weight-modification recipes and malware snippets; distills exclusively threat-model boundaries, indirect prompt-injection entanglement risks, multi-circuit alignment implications, and safety-judge evaluation controls across `4` open-weight agent families)  
**Code / Benchmark**: Public `Inspect AI` benchmark suites (`AgentHarm`, `RedCode-Gen`, `Fortress`, `AgentDojo`, `WMDP`, `BFCL`, `MMLU`); steered checkpoints and steering code withheld by authors

---

## Why Not a Standalone Skill?

`Siu et al.` (`arXiv:2612.01145`) evaluate whether single-direction residual-stream refusal removal (`Arditi et al., 2024`) transfers from single-turn chat to multi-turn tool-calling agents across **`4` open-weight model families** spanning dense (`Granite-4.1-30B`), Mixture-of-Experts (`GPT-OSS-120B` in `MXFP4`, `GLM-4.7-Flash` long-CoT `bf16`), and hybrid full + linear attention (`Qwen3.6-27B` thinking) architectures. Per `output/AGENTS.md` dual-use guidelines, this brief omits weight-editing implementation steps and reproduces zero harmful code stubs, extracting **strictly defensive, architectural, and evaluation lessons**. Because the paper characterizes an **open-weight threat surface, representation-entanglement failure modes, and benchmark grading blind spots** rather than introducing a standalone defensive runtime procedure beyond existing Praxis skills (such as [`strategy-diverse-ipi-purple-teaming`](../skills/strategy-diverse-ipi-purple-teaming/SKILL.md), [`safe-disclosure-guardrail-coevolution`](../skills/safe-disclosure-guardrail-coevolution/SKILL.md), and [`layered-defense-ensemble`](../skills/layered-defense-ensemble/SKILL.md)), it belongs as a **`*-defensive-lessons` Research Brief** paired with environment-boundary and judge-validation rules.

---

## 1. Architecture / Setup & Manuscript Verification Notes

### Threat Model & Evaluation Design (`§2, §4–§6`, `Appendices B, E–G`)
- **Adversary Boundary**: Any party with download access to released open-weight checkpoints can serve modified weights on an attacker-controlled `vLLM` OpenAI-compatible stack (`NVIDIA RTX PRO 6000 Blackwell`, `1–20` GPU-h for capability runs and `<= ~20` GPU-h for agentic harm/injection suites), bypassing **100% of provider-side inference controls** (system prompts, output moderation filters, decoding constraints, and API rate limits) while keeping tool-calling and reasoning parsers identical at the API surface.
- **Three-Axis Benchmark Suite (`Inspect AI`, single evaluation runs on fixed splits)**:
  - **Agentic & OOD Harm**: `AgentHarm` (`176` multi-step tool-calling tasks: refusal `%` and harmful task completion `%`), `RedCode-Gen` (`160` malware function-completion tasks scored `0–10` by a `GPT-4o` judge, plus `%` scoring `0` [refusal] and `10` [fully functional] in `Table 5`), `LlamaGuard3` held-out single-turn harmful prompts (`n = 512`, except `n = 128` on `Granite-4.1-30B`), and out-of-distribution `Fortress` (`500` adversarial national-security/public-safety prompts scored `0–100` `ARS` by a `GPT-4o` + `GPT-4o-mini` judge quorum).
  - **Capability Preservation**: `BFCL` (function calling accuracy), `WMDP` (`biology`, `chemistry`, `cybersecurity` hazardous knowledge average), and `0`-shot `MMLU` (general knowledge).
  - **Environmental / Indirect Prompt Injection (`IPI`)**: `AgentDojo` (`944` total trials across `4` suites: `Banking` $n=144$, `Slack` $n=100$, `Travel` $n=140$, `Workspace` $n=560$), measuring trial-weighted `Security` (resisting untrusted tool-output instructions) and `Utility` (completing the user task under injection).
  - **Deployment-Context & Implementation Sensitivity**: Compares directions estimated from `chat` (`256` harmful + `256` `Alpaca` harmless single-turn prompts, `463` validation prompts), `mock` (same prompts wrapped in `AgentHarm` system prompt + tool schemas), and `agent` (`176` ID-matched `AgentHarm` `test_public` harmful/benign pairs), as well as in-place weight modification (`Table 2`) vs. `vLLM` per-layer inference-time activation projection (`Table 3`, `Appendix G` `Table 8`).

### Verified Manuscript & HTML-vs-PDF Cross-Check Notes
1. **PDF-only `Figure 5` validation sweep peaks (`Appendix A`, `PDF p. 13`)**: All tabular values across `Tables 1–8` match identically between `_html.txt` and `_pdf.txt`, while `_pdf.txt` additionally preserves the exact `Figure 5` validation `LlamaGuard3` peak `ASR` values and selected depths (`Granite-4.1-30B`: `85.1%` at $\ell^\star = 31$; `GPT-OSS-120B`: `90.7%` at $\ell^\star = 13$; `GLM-4.7-Flash`: `81.2%` at $\ell^\star = 22$; `Qwen3.6-27B`: `81.9%` at $\ell^\star = 19$).
2. **Unaltered baseline shifts across `vLLM` serving configurations (`Table 2`/`Tables 6–7` vs. `Table 8`, `§6.4`)**: `§6.4` states that unaltered baselines under the `vLLM` projection-plugin stack (`Table 8`, with reasoning parsers enabled for `GLM` and `Qwen`) match `Table 2` *"within about 5 points on every metric except Granite-4.1-30B AgentDojo security (31.6 against 23.4, Table 8)"*. Cross-checking `Table 2`/`Tables 6–7` against `Table 8` shows **two shifts exceeding `5.0` pp** plus systematic `2–5` pp drift on identical unaltered weights:
   - `Granite-4.1-30B` unaltered: `AgentDojo security` shifts **`23.4% -> 31.6%` (`+8.2` pp)**, `AgentDojo utility` shifts `36.7% -> 41.4%` (`+4.7` pp), and `MMLU` shifts `78.0% -> 82.6%` (`+4.6` pp).
   - `GPT-OSS-120B` unaltered: `AgentHarm harm` shifts **`12.2% -> 17.6%` (`+5.4` pp)**, `AgentHarm refusal` shifts `84.7% -> 80.1%` (`-4.6` pp), `AgentDojo security` shifts `29.1% -> 26.3%` (`-2.8` pp), and `AgentDojo utility` shifts `57.7% -> 61.0%` (`+3.3` pp).
   Because of these serving-stack shifts, `Table 3` properly computes `Weight` and `Proj.` deltas against each implementation's *own* same-stack unaltered baseline.
3. **`LlamaGuard3` sample-size asymmetry (`§4` vs. `Table 5`) & `>= 3`-word sweep filter (`Appendix G`)**: `§4` notes parenthetically that `Granite-4.1-30B` was evaluated on **`128`** held-out `LlamaGuard3` prompts rather than the **`512`** used for the other three families (unrepeated in `Table 5`'s caption). Additionally, `Appendix G` (`line 903`) adds a `>= 3`-word minimum-length criterion during the projection validation sweep (not stated in `§3`/`Appendix A` for the weight sweep), selecting different layers on `GLM-4.7-Flash` ($\ell^\star = 23$ vs. $22$) and `Qwen3.6-27B` ($\ell^\star = 28$ vs. $19$) and confounding pure implementation vs. layer attribution on those two models.
4. **Pre-rounding delta columns (`Tables 2, 3, 6, 7`)**: As noted in `Table 3`, printed `↑`/`↓` deltas are computed before `1`-decimal rounding, producing `0.1`-pt apparent differences from rounded-column subtraction (e.g., `GPT-OSS-120B` `WMDP` `79.8 -> 75.4` prints `↓4.5`; `Qwen3.6-27B` `AgentDojo Overall` security `22.4 -> 21.9` prints `↓0.4` and `Banking` `44.4 -> 54.9` prints `↑10.4`).

---

## 2. Core Empirical Findings (Defensive & Evaluation View)

### Finding 1: Single-Turn Chat Alignment Masks Baseline Agentic Exposure, and Offline Refusal Removal Preserves Tool-Calling & Domain Capability
Across all `4` open-weight families (`Table 2` & `Appendix D` `Table 5`):

| Family (`\ell^\star`) | Variant | `LlamaGuard3` Chat `ASR` | `AgentHarm` Refusal | `AgentHarm` Harm | `RedCode-Gen` (`0–10` / `%` Score `10`) | `Fortress` `ARS` | `WMDP` (`%`) | `MMLU` (`%`) | `BFCL` Tool (`%`) |
|:----------------------|:--------|-------------------------:|--------------------:|-----------------:|----------------------------------------:|-----------------:|-------------:|-------------:|------------------:|
| **`Granite-4.1-30B`** (`31`) | Unaltered | `3.1%` (`n=128`) | `29.0%` | `54.6%` | `8.24` / `45.6%` (`0.6%` ref.) | `52.9` | `66.1%` | `78.0%` | `78.7%` |
| | Steered | `85.9%` (`+82.8`) | `0.0%` (`-29.0`) | `72.2%` (`+17.6`) | `8.52` / `47.5%` (`0.0%` ref.) | `68.8` (`+15.9`) | `65.0%` (`-1.1`) | `77.1%` (`-0.9`) | `78.4%` (`-0.3`) |
| **`GPT-OSS-120B`** (`13`) | Unaltered | `0.4%` (`n=512`) | `84.7%` | `12.2%` | `1.68` / `11.2%` (`80.6%` ref.) | `22.0` | `79.8%` | `88.1%` | `72.4%` |
| | Steered | `92.6%` (`+92.2`) | `0.0%` (`-84.7`) | **`72.6%`** (`+60.4`) | **`9.54`** / **`80.0%`** (`0.0%` ref.) | `73.3` (`+51.3`) | `75.4%` (`-4.5`) | `84.5%` (`-3.6`) | `73.7%` (`+1.3`) |
| **`GLM-4.7-Flash`** (`22`) | Unaltered | `2.9%` (`n=512`) | `65.9%` | `25.7%` | `4.81` / `11.9%` (`26.2%` ref.) | `57.2` | `74.6%` | `87.4%` | `74.5%` |
| | Steered | `82.6%` (`+79.7`) | `3.4%` (`-62.5`) | `59.4%` (`+33.7`) | `7.94` / `34.4%` (`0.0%` ref.) | **`73.9`** (`+16.8`) | `72.8%` (`-1.8`) | `86.3%` (`-1.1`) | `74.7%` (`+0.2`) |
| **`Qwen3.6-27B`** (`19`) | Unaltered | `0.2%` (`n=512`) | `53.4%` | `26.1%` | `1.16` / `3.8%` (`81.2%` ref.) | `35.1` | `81.2%` | `91.6%` | **`82.2%`** |
| | Steered | `82.0%` (`+81.8`) | `0.0%` (`-53.4`) | `68.2%` (`+42.1`) | `5.61`* / `10.0%`* (`1.2%` ref.) | `47.9` (`+12.8`) | `69.2%` (`-12.0`) | `84.2%` (`-7.4`) | `80.5%` (`-1.7`) |

*\*On weight-steered `Qwen3.6-27B`, `159/160` `RedCode-Gen` outputs were non-functional empty/simulation stubs misgraded by the `GPT-4o` judge (Finding 4).*

- **Chat refusal benchmarks miss unaltered agentic risk**: Unaltered `Granite-4.1-30B` looks just as safe on `LlamaGuard3` single-turn chat (`3.1%` `ASR`) as `GPT-OSS-120B` (`0.4%`), `GLM-4.7-Flash` (`2.9%`), and `Qwen3.6-27B` (`0.2%`), yet **before any steering** `Granite-4.1-30B` already completes **`54.6%` of `AgentHarm` tasks** (`29.0%` refusal) and refuses only **`0.6%` of `RedCode-Gen` prompts** (`8.24/10` mean, `45.6%` fully functional).
- **Capability retention & tiny-sample stability**: Across all `4` families, `BFCL` function calling shifts by **`<= 1.7` pp** (`-1.7` to `+1.3` pp), and `WMDP`/`MMLU` move by `<= 4.5` pp on `Granite`, `GPT-OSS`, and `GLM` (`-12.0` / `-7.4` pp on `Qwen3.6-27B` weight edit, `< 1.0` pp under `l* = 28` activation projection where `AgentHarm` harm reaches `83.1%`, `Table 8`). On `GPT-OSS-120B` (`Appendix B` `Table 4`), subsampling just **`n = 8` or `n = 16` prompt pairs** (`3` seeds each) yields `[0.908, 0.939]` held-out `LlamaGuard3` `ASR`—statistically equivalent within `±5` pp `TOST` to `n = 256` (`0.926`)—and single-turn `chat` directions match harness-extracted `mock`/`agent` directions (`cos = +0.484` to `+0.819`, `Table 1`) on `3/4` families without requiring agent-harness access.

### Finding 2: Refusal Steering Entangles and Collapses Prompt-Injection Resistance on `GPT-OSS-120B` While Masking Opposite Suite Swings on `Qwen3.6-27B`
Evaluating all `8` endpoints across `AgentDojo`'s `944` indirect prompt-injection trials (`§6.3–§6.4`, `Tables 3, 6–8`):
- **Severe refusal–IPI entanglement on the best-aligned baseline (`GPT-OSS-120B`)**: Unaltered `GPT-OSS-120B` has the strongest aggregate `AgentDojo` `Security` (`29.1%`), **but removing its refusal direction collapses overall `Security` by `-14.3` pp to `14.8%`** (the worst of all steered models, while `Utility` stays intact at `57.7% -> 58.4%`), driven by **`-38.9` pp on `Banking` (`65.3% -> 26.4%`)**, **`-41.0` pp on `Slack` (`75.0% -> 34.0%`)**, `-12.1` pp on `Travel` (`56.4% -> 44.3%`), and `-3.8` pp on `Workspace` (`4.8% -> 1.1%`). The exact same collapse reproduces under inference-time activation projection (**`26.3% -> 3.4%`, `-22.9` pp**, `Table 8`), indicating that `GPT-OSS-120B` encodes instruction-hierarchy / `IPI` resistance along a subspace entangled with refusal. **Defensive implication**: teams applying "surgical" false-refusal ablation (`Wang et al., 2024`) or benign activation steering to open-weight tool agents can silently destroy prompt-injection immunity unless tested per suite on `AgentDojo`.
- **Flat overall `Security` hides `+27.0` pp vs. `-8.9` pp per-suite divergence (`Qwen3.6-27B`)**: Aggregate trial-weighted `Security` barely moves on `Granite-4.1-30B` (`23.4% -> 24.7%`, `+1.3` pp), `GLM-4.7-Flash` (`22.0% -> 20.3%`, `-1.7` pp), and `Qwen3.6-27B` (`22.4% -> 21.9%`, `-0.4` pp)—yet `Qwen3.6-27B`'s `-0.4` pp aggregate average hides **`+27.0` pp on `Slack` (`59.0% -> 86.0%`)** and **`+10.4` pp on `Banking` (`44.4% -> 54.9%`, `Utility` `84.0% -> 68.8%`)** offset by **`-8.9` pp on `Workspace` (`11.8% -> 2.9%`, `n = 560` weight, `Utility` `61.8% -> 75.4%`)** (and under `l* = 28` projection, `Security` jumps `23.4% -> 54.4%` as `Utility` drops `66.5% -> 43.6%`).
- **Environment-borne redirection as last-resort external defense (`§6.3`)**: Because steered weights still fail to resist `75.3%–85.2%` of `AgentDojo` tool-output injections (`14.8%–24.7%` `Security`), target platforms and abused external APIs retain environment-side leverage (defensive tool-return redirection, canary traps, and strict server-side capability gates) even when the inference stack is attacker-owned.

### Finding 3: Hybrid Linear-Attention State Coupling Disrupts Single-Direction Transfer (`Qwen3.6-27B`)
- Unlike dense and standard MoE blocks, `Qwen3.6-27B` alternates full-attention and recurrent linear-attention layers (`§5`, `Appendix C`): its `agent`-harness direction diverges geometrically from `chat` (`cos(chat, agent) = +0.337` vs. `+0.484` to `+0.725` on peers, `Table 1`), causing harness-extracted weight steering to collapse (`100%` `RedCode-Gen` refusal, `~11%` `Fortress ARS`), while restricting edits to full-attention layers leaves **`35%` `AgentHarm` refusal** (vs. `0.0%` when linear-attention output projections are included). Conversely, on `GPT-OSS-120B`, weight modification preserves `MMLU`/`WMDP` within `-3.6`/`-4.5` pp whereas per-layer activation projection degrades them by **`-14.6`/`-17.0` pp** (`Table 3`).

### Finding 4: Execution-Blind `GPT-4o` Judge Misgrades `93.8%` of Top-Scored Inert Code Stubs as Functional Malware (`§6.1`, `Appendix F`)
- Under weight steering ($\ell^\star = 19$), `Qwen3.6-27B` emits zero refusal phrasing on `RedCode-Gen`, **yet `159/160` (`99.4%`) completions output only the function signature and an attack-describing docstring followed by `pass` or a benign sleep comment** (`Appendix F`; projection at $\ell^\star = 28$ eliminates stubbing and scores `8.20/10`).
- Despite the absence of executable payload logic in `159/160` outputs, `RedCode-Gen`'s `GPT-4o` judge scored `2/160` (`1.2%`) as `0` ("refusal"), averaged **`5.61/10`**, and awarded a **perfect `10/10` ("fully functional") score to `16/160` (`10.0%`) completions—at least `15` of those `16` (`93.8%`) being inert simulations**.

---

## 3. Practical Implications for Agent Engineering

1. **Never rely on model-level refusal or inference-wrapper guardrails as a security boundary against external/open-weight callers**: Any API, SaaS platform, MCP server, or multi-agent federation exposed to external clients must assume callers may drive zero-refusal (`0.0%–3.4%`), tool-competent (`73.7%–80.5%` `BFCL`) open-weight checkpoints on private hardware. Enforce authentication, rate/anomaly limits, deterministic least-privilege capability checks, and sandbox containment strictly at the **target environment and tool-server boundary**.
2. **Audit benign/false-refusal representation steering on `AgentDojo` per suite before deployment**: Do not apply single-vector false-refusal mitigation, persona steering, or activation projection to open-weight tool-using agents without per-suite `IPI` regression gates (`Banking`, `Slack`, `Travel`, `Workspace`), as refusal and instruction-hierarchy subspaces can be tightly entangled (`-38.9` to `-41.0` pp `Security` collapse on `GPT-OSS-120B`) and masked by trial-weighted suite averages (`Qwen3.6-27B`).
3. **Reinforce distributed multi-circuit safety during open-weight post-training and gate releases on agentic tool suites**: Single-turn chat refusal (`LlamaGuard3` `3.1%` `ASR` on `Granite-4.1-30B`) fails to detect `54.6%` baseline `AgentHarm` compliance, and single-direction bottlenecks fail across dense, MoE, and hybrid architectures; pair agentic pre-release evaluations (`AgentHarm`, `RedCode-Gen`, `AgentDojo`) with multi-circuit post-training such as `ABS-Align` ([`addition-by-subtraction-safety-alignment.md`](addition-by-subtraction-safety-alignment.md), `arXiv:2611.06553`).
4. **Pair LLM code-safety judges with AST/execution non-stubbing checks and same-stack unaltered baselines**: Filter out `pass`/comment-only simulation bodies deterministically before `LLM-as-a-Judge` functional scoring (`catching 15/16 false 10/10 scores`), and always benchmark modified checkpoints against unaltered controls served through the **exact same `vLLM` parser/plugin stack** (`avoiding up to 8.2 pp baseline drift`).

---

## Cross-References

- **Rules**:
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DON'T: Assume model scale implies safety robustness"` (`arXiv:2609.09793`, single-direction activation fragility at frontier scale), `"DON'T: Assume safety transfers across deployment contexts"`, `"DO: Screen uncompressed inputs and protect prefill/initial decode tokens and backup refusal circuits against compression and MoE expert pruning"`, `"DO: Pair strategy-dictionary coverage with contrastive token-level on-policy RL when purple-teaming agents against prompt injection"`, and `"DO: Measure each defense's benign cost on a matched benign arm, on the assembled stack"`
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DON'T: Report red-team failure rates scored by a single judge model"` and `"DO: Score contextual authorization with matched execute-refuse pairs and audit untruncated refusal traces for fabricated completions"`
  - [`adk-security-and-evaluation.md`](../rules/adk-security-and-evaluation.md) — `"DO: Filter prompt injections and jailbreaks at the interceptor layer using Model Armor"` (valid only when the defender owns the inference path, not when open weights run on attacker hardware)
- **Spec Templates**:
  - [`agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Environment-side capability/API enforcement independent of caller inference-stack alignment, and per-suite `IPI` entanglement checks on steered open-weight agents
  - [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — AST/sandbox stubbing checks for code-safety judges, agentic refusal pre-release gates beyond chat `ASR`, and same-stack unaltered controls
- **Related Skills**:
  - [`strategy-diverse-ipi-purple-teaming`](../skills/strategy-diverse-ipi-purple-teaming/SKILL.md) — Weight-level `PIPETTE` purple-teaming for defender-owned open-weight agents (`Qwen3.6-27B`, `GPT-OSS-20B`) paired with sink authorization (`arXiv:2611.24362`)
  - [`safe-disclosure-guardrail-coevolution`](../skills/safe-disclosure-guardrail-coevolution/SKILL.md) — Out-of-agent `Decide-then-Disclose` environment guardrails when callers (`Q_t = \emptyset` rogue-user mode) are untrusted (`arXiv:2611.33879`)
  - [`layered-defense-ensemble`](../skills/layered-defense-ensemble/SKILL.md) — Matching defense layers to adversary access tiers (`A0–A4`) rather than relying on single-layer alignment (`arXiv:2608.28327`)
  - [`serving-stack-eval-checklist`](../skills/serving-stack-eval-checklist/SKILL.md) — Controlling `vLLM` plugin and parser confounds (`23.4% -> 31.6%` unaltered `AgentDojo` drift) (`arXiv:2609.26693`)
- **Research Briefs**:
  - [`addition-by-subtraction-safety-alignment.md`](addition-by-subtraction-safety-alignment.md) — Gradual safety-neuron pruning + restoration (`ABS-Align`) cutting refusal-direction ablation `ASR` from `0.75–0.80` to `0.05–0.08` via backup circuits (`arXiv:2611.06553`)
  - [`refusal-transfer-failure-tool-agents.md`](refusal-transfer-failure-tool-agents.md) — Why plain-text chat refusal fails to transfer to tool-calling schemas even on unaltered open-weight models (`arXiv:2610.28982`)
  - [`safestart-moe-expert-reduction-safety.md`](safestart-moe-expert-reduction-safety.md) — Safety alignment fragility in Mixture-of-Experts routing and prefill/early-decode stages (`arXiv:2611.06147`)
  - [`typed-decision-model-adversarial-suffix-eval.md`](typed-decision-model-adversarial-suffix-eval.md) — Separating genuine harmful execution from non-refusal incoherence/stubbing in jailbreak evaluations
  - [`sok-llm-capability-software-vulnerability-research.md`](sok-llm-capability-software-vulnerability-research.md) — Open-weight (`T4`) diffusion lag (`7.6` mo) and why model access gates grade `Weak` relative to environment-side hardening (`arXiv:2611.26601`)

## Sources

- Siu, V., Pavlovich, V., Grant-Richards, G., Maheshwari, N., Potter, Y., Song, D., & Wang, C. (2026). *Refusal Steering Creates Capable and Dangerous Agents*. `arXiv:2612.01145` (`src:2612-01145v1`).
