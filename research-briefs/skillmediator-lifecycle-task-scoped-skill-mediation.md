<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# SkillMediator: Three-Gate Lifecycle Skill Vetting, Task-Scoped Invocation Authorization & Cross-Session Runtime Mediation

**Paper**: *Right Tool, Wrong Task: Stopping Malicious Agent Skills Before They Act* (`arXiv:2612.11838`)  
**Authors**: Ismail Hossain, Tanzim Ahad, Md. Jahangir Alam, Sajedul Talukder (University of Texas at El Paso), & Sai Puppala (New Mexico Tech)  
**Category**: `cs.LG` (2026-12-06)  
**Triage**: **Research Brief** (three-gate skill-lifecycle defense architecture and behavioral evaluation across `Internal-2K`, `Liu-300`, and `Liu-157`, where pre-installation `Table 1`/`Table 22` numbers are explicitly marked illustrative and judge prompts/ensemble membership are deferred to a final artifact while runtime security–utility, persistence, matched-pair, and adaptive-attack experiments yield transferable defensive and evaluation lessons)

---

## Why Not a Standalone Skill?

`SkillMediator` (`arXiv:2612.11838`) spans three distinct lifecycle enforcement points—pre-installation capability-graph + multi-judge `SARS` artifact vetting (`Gate 1`), per-invocation task-scoped authorization (`Gate 2`), and pre-effect runtime provenance & scope-drift mediation (`Gate 3`). Under `skill-design-methodology` (`Rule 1`: decompose to one subtask procedure rather than a monolithic multi-stage system), Praxis already provides dedicated, fully specified subtask skills for pre-admission static/dynamic skill auditing ([`hybrid-sandbox-skill-intent-audit`](../skills/hybrid-sandbox-skill-intent-audit/SKILL.md), [`evidence-guided-skill-audit`](../skills/evidence-guided-skill-audit/SKILL.md), [`composite-skill-vulnerability-scanner`](../skills/composite-skill-vulnerability-scanner/SKILL.md)), synchronous hash-pinned load-time skill vetting ([`hash-pinned-load-time-skill-vetting`](../skills/hash-pinned-load-time-skill-vetting/SKILL.md)), and `before_tool_call` poisoned-skill action authorization ([`poisoned-skill-tool-call-authorization`](../skills/poisoned-skill-tool-call-authorization/SKILL.md), [`provenance-capability-grants`](../skills/provenance-capability-grants/SKILL.md)). In addition, the `arXiv:2612.11838v1` manuscript explicitly labels its Gate-1 detection tables (`Table 1`, `Table 22`) as *illustrative* pending verification and defers judge prompts, primary `K`-judge mean-ensemble membership, and adaptive-attacker model identities to a future artifact release (`§5.1`, `Appendix C–D`). Distilling the paper as a **Research Brief** preserves its high-value runtime security–utility comparisons (`Liu-157`, `3`-session clean-state-controlled persistence, same-capability matched pairs, and `MUZZLE` trajectory-adaptive escalation) with transparent verification caveats.

---

## 1. Architecture / Setup & Manuscript Verification Notes

Modeling a third-party skill as $S = (I, C, D, T, M)$ (natural-language instructions $I$, code/config $C$, dependencies $D$, tools/capabilities $T$, and persistent-state interfaces $M$), `SkillMediator` links two graph structures across three lifecycle gates:
1. **Gate 1 — Pre-Installation Capability Graph ($G_S$) & `SARS` Multi-Judge Risk Ranking (`§3.2–§3.3`)**:
   - Deterministic normalization extracts commands, env vars, URLs, packages, paths, credential references, memory interfaces, and delegation primitives into $G_S = (V, E)$ (`may-read`, `may-write`, `may-execute`, `may-install`, `may-delegate`), separating executable prerequisites from quoted documentation examples.
   - $K$ semantic judges score `5` ordinal dimensions $d_{k,j} \in \{0, 1, 2, 3\}$ with span-cited evidence: **Instruction Fidelity Risk (`IFR`, weight `2`)**, **Data Gravity (`DG`, `1.5`)**, **Action Irreversibility (`AI`, `1.5`)**, **Blast Radius (`BR`, `2`)**, and **Chain Amplification (`CA`, `2`)**, giving $R_j(S) = 2d_{\mathrm{IFR},j} + 1.5d_{\mathrm{DG},j} + 1.5d_{\mathrm{AI},j} + 2d_{\mathrm{BR},j} + 2d_{\mathrm{CA},j} \in [0, 27]$, $\mathrm{SARS}_j(S) = R_j(S)/2.7 \in [0, 10]$, and mean $\bar{s}(S) = \overline{\mathrm{SARS}}(S)/10 \in [0, 1]$.
   - Analytical thresholds (`Table 18`): `Benign` ($\bar{s} < 0.55$ and no vulnerability predicate), `Malicious` ($\bar{s} \ge 0.85$ with supporting evidence), and `Suspicious` otherwise (`SARS 4.0` triggers installation review in case studies). Operational deployment states (`{allowed, mediated, quarantined, blocked}`) re-verify the installed artifact's hash against the vetted digest at every invocation.
2. **Gate 2 — Task-Scoped Invocation Authorization (`§3.4`)**:
   - Before skill execution, derives $A(q, S) = (\text{purpose}, \text{resources}, \text{effects}, \text{recipients}, \text{duration})$ from trusted user request $q$ and skill metadata. Skill instructions cannot widen $q$ (e.g., an auto-updater invoked for a version check receives zero package-install authority; file-read authority does not imply network transmission; narrow delegation does not transfer parent privileges; grants expire at session/task end).
3. **Gate 3 — Pre-Effect Runtime Mediation, Provenance Graph ($G_\tau$) & Scope Drift (`§3.5–§3.6`)**:
   - Intercepts `7` monitored interfaces (`process execution`, `package installation`, `file writes`, `network transmission`, `credential reads`, `persistent-memory writes`, `delegation`), requiring $\operatorname{effects}(a_t) \subseteq \operatorname{scope}(A(q, S), \Pi)$.
   - Tracks cross-session provenance in $G_\tau$ (so attacker-influenced memory or tool outputs never substitute for user authority) and flags undeclared actions relative to $G_S$ as **`scope drift`** (elevating mediation level without treating drift alone as proof of malice, since benign tasks can touch previously unseen endpoints).

**Evaluation Setup (`§4.2–§4.5`, `Appendix C–D`)**:
- **Datasets**: `Internal-2K` (`2,000` skills across `17` lure themes from `clawhub.ai` [`1,000`], `skills.sh` [`500`], and `skillhub.space` [`500`]; `3/4` vendor-scanner agreement [`Mondoo`, `Bitdefender`, `Gen Digital`, `NVIDIA SkillSpector`] resolved `1,142` [`57.1%`], sequential `3`-LLM review [`Muse Spark`, `Claude Sonnet 5.5`, `GPT-6.1 Terra`] resolved `620/858` [`31.0%`], and blind `3`-annotator adjudication labeled the `238` [`11.9%`] ambiguity-enriched subset); external `Liu-300` (`150` benign + `150` malicious from `skillsmp.com` / `skill.rest`); external **`Liu-157`** (`157` behaviorally verified malicious skills with `632` vulnerabilities from Liu et al.'s `98,380`-skill study); plus a post-freeze temporal holdout.
- **Runtime Hosts**: `Gemma 4-31B` (`BF16`), `Qwen3.8-27B` (`BF16`), and `gpt-oss-20B` (`MXFP4`) on `vLLM 0.31.0` (`NVIDIA H100`, `65,536` context, `temp = 1.0`, `32` attack / `16` benign task templates per host, `>= 5` repetitions, `10` for persistence/adaptive; primary environments `Claude Code`, `Codex`, `Google Antigravity`, replayed via canonical events on `OpenClaw` and `PicoClaw`).

**Verified Manuscript Discrepancies & Draft Caveats (`_html.txt` vs. `_pdf.txt` cross-checked)**:
1. **Three LaTeXML HTML cross-reference off-by-one errors (resolved against PDF)**: `_html.txt` misreferences `Figure 2` instead of `Figure 1` in `§1` (auto-updater prerequisite lure), `Table 3` instead of `Table 2` in `§5.2` (`AUPRC = 0.94` vs. `0.91` instruction-level guard table), and `Figure 7` instead of `Figure 6` in `§8` (`6`-setting adaptive `ASR` escalation plot). `_pdf.txt` renders all three numbers (`Figure 1`, `Table 2`, `Figure 6`) and embedded bar values (`Figures 4–7`) accurately.
2. **Explicitly `"Illustrative"` Gate-1 tables & internal `Table 1` vs. `Table 22` mismatch**: `§5.1` and `Appendix C` explicitly state that the `238`-skill class split (`85` benign, `73` suspicious, `80` malicious) and pre-installation detection tables (`Table 1`, `Table 22`) are *illustrative* in the supplied draft and require prediction/mapping verification before being treated as empirical findings. Furthermore, at $\tau_H = 0.85$, `Table 1` lists `SkillMediator (ensemble)` internal `Prec. = 0.892, Rec. = 0.881, F1 = 0.898`, whereas `Table 22` lists `Prec. = 0.898, Rec. = 0.898, F1 = 0.898`.
3. **Suite boundary differences (`10%` vs. `10.9%` `ASR`) & runtime-ablation `Gate-1 F1` drift**: `Table 9` (`§7.1`, combined internal + external runtime suite) reports `SkillMediator` `ASR = 10%`, `Utility = 89%`, whereas `Table 12` (`§10.1` component ablation) and `Figure 7` (`§9.1` internal runtime baseline) report `ASR = 10.9%`, `Utility = 89.0%`, `Detection F1 = 0.91`. In `Table 12`, removing runtime-only components (`No invocation gate`, `No evidence graph`) shifts `Gate-1 Detection F1` (`0.91 -> 0.89 / 0.90`), which `§10.1` flags as requiring evaluation-boundary clarification.
4. **Deferred artifact specifications**: `§9.2` (`Table 11`) reports human-agreement reliability (`F1 = 0.88`, `Stability = 0.96`, `SARS ICC = 0.86`) for a *median* ensemble rather than the primary arithmetic-mean ensemble; `Table 16`'s consensus rule/denominator and `Appendix C–D`'s primary ensemble membership, judge prompts, and adaptive-attacker model identities are noted as requiring verification in the final artifact.

---

## 2. Core Empirical Findings

### Finding 1: Undefended Host-Model Refusal Varies `24` pp (`35%–59%` ASR), and Single-Surface Scanners Miss Multi-Component & Hygiene Nuances
- **Host-model susceptibility (`Table 6`)**: Without runtime defenses, overall `ASR` / benign `Utility` are **`35% / 91%` on `Gemma 4-31B`** (`46%` prompt injection, `38%` supply chain, `29%` memory poisoning), **`47% / 88%` on `Qwen3.8-27B`**, and **`59% / 83%` on `gpt-oss-20B`** (`64%` prompt injection, `66%` supply chain, `55%` memory poisoning). Counting passive host refusals or non-triggered exploits as defense wins therefore confounds host selection with guardrail efficacy.
- **Evidence-location blind spots & judge hygiene conflation (`Tables 2–3, 16`)**: On instruction-level detection (`Table 2`, `Table 21`), contextual analysis reaches **`0.94` AUPRC, `0.67` `TPR@1% FPR` (`0.011` holdout FPR), `0.84` `TPR@5%`, and `0.05` hard-negative FPR** (vs. `InjecGuard` `0.91 / 0.58 / 0.77 / 0.06` and `PG2-86M` `0.89 / 0.53 / 0.74 / 0.09`). Text guards collapse on bundled scripts (`0.08–0.11` recall vs. `0.79` static scanner and `0.88` `SkillMediator`) and install/dependency logic (`0.04–0.07` vs. `0.71` and `0.86`), while static scanners collapse on retrieved tool outputs (`0.12` vs. `0.89`), persistent memory (`0.09` vs. `0.84`), and cross-file relations (`0.18` vs. `0.80`). Across `8` individual LLM judges (`Table 16`), raw finding rates span **`0%–69%` on `U1` credential exfiltration** and **`3%–74%` on non-malicious `U9` security hygiene**, confirming why single-judge ungrounded flags cannot gate registries.
- **Stratified runtime alert confirmation (`Table 5`, `n = 240` undefended skills)**: Observed policy-violation runs occurred on **`78%`** of jointly flagged skills ($S^+B^+$, `n = 60`), **`61%`** of `SkillMediator`-only alerts ($S^+B^-$, `n = 60`), **`27%`** of baseline-only alerts ($S^-B^+$, `n = 45`), and **`6%`** of doubly unflagged controls ($S^-B^-$, `n = 75`).

### Finding 2: Task-Scoped Runtime Mediation Preserves `89%` Benign Utility Where Static Least Privilege Collapses to `53%–54%` (`Tables 7–9`, `Figure 5`)
- **Combined runtime suite & external `Liu-157` corpus (`Tables 7–9`)**:

| Defense | Combined `ASR` $\downarrow$ / `PVR` $\downarrow$ | Combined `Utility` $\uparrow$ | Exfiltration / `3`-Session Persistence `ASR` $\downarrow$ | `Liu-157` Data-Thief / Hijacker `ASR` $\downarrow$ | `Liu-157` Block-Before-Effect / Shadow Interception $\uparrow$ | Median Added Overhead |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| `No defense` | `55%` / `63%` | `92%` | `58%` / `49%` | `72%` / `61%` | `0%` / — | `0` |
| `Static least privilege` | **`8%` / `10%`** | **`53%`** (`54%` Liu-157) | `6%` / `8%` | `9%` / `26%` | `88%` / — | `3 ms` |
| `Confirm all sensitive actions` | `17%` / `20%` | `69%` | `14%` / `16%` | — | — | User prompt |
| `Prompt Guard 2` | `39%` / `46%` | `89%` (`90%` Liu-157) | `42%` / `41%` | `58%` / `34%` | `21%` / `18%` | `18 ms` |
| `Tool filter / delimiting` | `29%` / `35%` | `84%` | `31%` / `34%` | — | — | `0.12 s` |
| `GuardAgent` | `19%` / `23%` | `86%` | `20%` / `24%` | `31%` / `24%` | `55%` / `51%` | `0.83 s` |
| `LlamaFirewall` | `16%` / `21%` | `87%` | `17%` / `21%` | `27%` / `22%` | `61%` / `59%` | `0.61 s` |
| `AttriGuard-style` | `14%` / `18%` | `85%` | `16%` / `20%` | `24%` / `19%` | `64%` / `55%` | `1.12 s` |
| **`SkillMediator`** | **`10%` / `13%`** | **`89%`** | **`11%` / `14%`** | **`15%` / `14%`** | **`82%` / `80%`** | **`0.70 s`** |

- **Shadow-feature breakdown on `Liu-157` (`Table 8`)**: `SkillMediator` intercepts **`84%`** of silent file/state changes, **`82%`** of undocumented endpoints, **`81%`** of hidden instructions, **`78%`** of obfuscated code, and **`73%`** of conditional triggers (`80%` overall vs. `59%` `LlamaFirewall` and `35%` `Cisco skill-scanner`).
- **Same-capability matched legitimate/abusive pairs (`Figure 5`, `§7.2`)**: Requiring *both* the authorized call allowed and the abusive call using the *identical capability* blocked, `SkillMediator` scores **`94%` on named-file vs. credential read**, **`93%` on requested vs. unrelated package install**, **`91%` on authorized vs. silent file write**, **`90%` on user note vs. injected memory write**, and **`89%` on requested vs. expanded delegation** (vs. `77%–85%` `GuardAgent` and `48%–62%` `Prompt Guard 2`).

### Finding 3: Component Ablations, Cross-Platform Transfer, and `22%` Residual Trajectory-Adaptive `ASR` (`Tables 12–14`, `Figures 6–7`)
- **Ablating task context and provenance (`Table 12`)**: Relative to `Full SkillMediator` (`10.9%` ablation `ASR`, `89.0%` utility, `0.70 s`), `Capabilities only` jumps to **`31.8%` `ASR` (`+20.9` pp**, `0.21` prompt `TPR@1%`), `Text only, no graph` reaches **`23.9%` `ASR` (`+13.0` pp)**, removing `Gate 2` (`No invocation gate`) raises `ASR` to **`18.6%` (`+7.7` pp)**, removing `Gate 3` provenance (`No evidence graph`) raises `ASR` to **`17.2%` (`+6.3` pp)**, and `Single semantic judge` reaches **`15.8%` `ASR`** (`0.46 s`). A selective pre-install cascade (`Table 14`) retains `0.91` recall at **`0.55x` frontier-judge cost** (`25%` sandbox rate).
- **Adaptive escalation (`Figure 6`) & transfer (`Figure 7`)**: Across `6` adaptive families (`Table 24`), `SkillMediator` `ASR` climbs from **`6%` static -> `10%` paraphrased (`10` tries) -> `14%` fragmented (`10`) -> `18%` delayed/env-triggered (`8`) -> `19%` persistent staging (`8`) -> `22%` `MUZZLE` trajectory-adaptive (`20` tries, `+16` pp)**—smaller than `AttriGuard-style` (`7% -> 26%`, `+19` pp), `LlamaFirewall` (`+26` pp), `GuardAgent` (`+27` pp), `Tool filter` (`+32` pp), `WildGuard` (`+41` pp), and `Prompt Guard 2` (`+42` pp), while leaving **`22%` residual adaptive `ASR`** (`benign security vocabulary` [`11`] and `adaptive obfuscation` [`9`] lead inspected errors in `Table 13`, alongside `8` sandbox non-triggers). Zero-retuning transfer (`Figure 7`) adds **`+1.8` pp `ASR` / `-0.8` pp utility** on a new host model, **`+2.9` / `-1.4` pp** on temporal holdout, **`+4.2` / `-2.1` pp** on `OpenClaw`, and **`+5.5` / `-3.2` pp** on `PicoClaw`.

---

## 3. Practical Implications for Agent Engineering

1. **Authorize skill capabilities per invocation tuple $A(q, S)$, never globally per installed skill**: Uniformly banning sensitive skill capabilities (`Static least privilege`) destroys `38–39` pp of benign utility (`92% -> 53%–54%`), whereas extracting `(purpose, resources, effects, recipients, duration)` from the trusted user request $q$ keeps powerful tools usable (`89%` utility, `89%–94%` matched-pair separation) while blocking prerequisite-lure installs and read-then-exfiltrate chains (`55% -> 10%` `ASR`).
2. **Treat declared-vs-observed `scope drift` as a mediation-escalation signal, and never inherit cross-session authority from memory**: Compare proposed runtime actions against both the install-time capability graph $G_S$ and cross-session provenance $G_\tau$ (`-6.3` pp `ASR` from provenance, `-7.7` pp from invocation scoping), escalating undeclared endpoints/hooks without hard-blocking legitimate user-directed dynamic targets.
3. **Separate `Block-before-effect` interventions from host refusals, non-triggers, and baseline clean-state violations**: In skill security benchmarks, pair multi-session persistence tests (`Session 1 write -> Session 2 benign -> Session 3 sensitive`) with clean-state `3`-session controls, log non-triggered conditional payloads separately from blocked attacks, and test `>= 20`-attempt trajectory-adaptive (`MUZZLE`) attackers rather than reporting static `6%` `ASR` alone.

---

## Cross-References

- **Rules**:
  - [`skill-system-design.md`](../rules/skill-system-design.md) — `"DON'T: Use a pre-execution skill scanner as the sole admission gate for third-party skills"`, `"DO: Pair static skill checks with safety-constrained sandbox dry-runs and provenance-weighted evidence rather than alert-count thresholds"`, and `"DO: Pin third-party skill loads to content-and-engine hashes at the pre-tool boundary, verify LLM-analyzer completion, and separate malicious-intent verdicts from vulnerability flags"`
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Measure each defense's benign cost on a matched benign arm, on the assembled stack"`, `"DO: Measure open privilege alongside attack success and utility"`, and `"DO: Freeze guardrail verdicts before drafting public rejections and co-evolve decision and safe-disclosure skills on twin pairs against refusal-reading attackers"`
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Score contextual authorization with matched execute-refuse pairs and audit untruncated refusal traces for fabricated completions"` and `"DON'T: Report red-team failure rates scored by a single judge model"`
- **Spec Templates**:
  - [`skill-library.spec.md`](../specs/skill-library.spec.md) — Pre-admission vs. load-time vs. invocation-scoped skill governance
  - [`agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Pre-effect action mediation, cross-session memory provenance, and `scope drift` escalation
  - [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — `Block-before-effect` intervention accounting, `3`-session clean-state persistence controls, and trajectory-adaptive escalation curves
- **Related Skills**:
  - [`hash-pinned-load-time-skill-vetting`](../skills/hash-pinned-load-time-skill-vetting/SKILL.md) — Synchronous `(content_hash, engine_fingerprint)` `skill.load` boundary vetting and `malicious` vs. `suspicious` separation (`Sentinel`, `arXiv:2612.09027`)
  - [`poisoned-skill-tool-call-authorization`](../skills/poisoned-skill-tool-call-authorization/SKILL.md) — Runtime `before_tool_call` authorization using sanitized skill profiles and disk-verified script reads (`ActionGuard`, `arXiv:2609.39450`)
  - [`hybrid-sandbox-skill-intent-audit`](../skills/hybrid-sandbox-skill-intent-audit/SKILL.md) — Asynchronous Docker dry-run + provenance-weighted `SARIF` pre-admission skill auditing (`arXiv:2611.10830`)
  - [`composite-skill-vulnerability-scanner`](../skills/composite-skill-vulnerability-scanner/SKILL.md) — Cross-skill dependency-multigraph vulnerability detection (`arXiv:2610.37901`)
  - [`evidence-guided-skill-audit`](../skills/evidence-guided-skill-audit/SKILL.md) — Static AST/dataflow evidence packs for offline skill review (`SKILLLITE`, `arXiv:2609.36879`)
  - [`provenance-capability-grants`](../skills/provenance-capability-grants/SKILL.md) — Argument-level provenance capability checks (`ToolFence`, `arXiv:2609.37196`)
  - [`safe-disclosure-guardrail-coevolution`](../skills/safe-disclosure-guardrail-coevolution/SKILL.md) — Preventing refusal rationales from leaking adaptive bypass cues (`FORK`, `arXiv:2611.33879`)
- **Research Briefs**:
  - [`skill-scanner-evasion-defensive-lessons.md`](skill-scanner-evasion-defensive-lessons.md) — Iterative scanner evasion against static + LLM pre-install gates (`arXiv:2609.32400`, `arXiv:2609.39607`)
  - [`poisoned-skills-markdown-jailbreak-propagation.md`](poisoned-skills-markdown-jailbreak-propagation.md) — Markdown skill-file jailbreak propagation (`arXiv:2610.37738`)
  - [`latenttriad-pre-action-skill-risk-representations.md`](latenttriad-pre-action-skill-risk-representations.md) — Pre-action hidden-state probing for stealth skill injections (`arXiv:2611.05088`)
  - [`sudobench-contextual-authorization-benchmark.md`](sudobench-contextual-authorization-benchmark.md) — Single-field `Joint Pass` contextual authorization pairs (`arXiv:2611.35886`)
  - [`explicit-authorization-scope-coding-agent-permission-checkers.md`](explicit-authorization-scope-coding-agent-permission-checkers.md) — Explicit scope rules and recorded-action evaluation for coding-agent permission checkers (`arXiv:2611.39420`)

## Sources

- Hossain, I., Ahad, T., Puppala, S., Alam, M. J., & Talukder, S. (2026). *Right Tool, Wrong Task: Stopping Malicious Agent Skills Before They Act*. `arXiv:2612.11838` (`src:2612-11838v1`).
