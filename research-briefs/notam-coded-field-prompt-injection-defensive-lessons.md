<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Coded-Field Precedence, Relayed-Authority Adjudication & Silent-Miss Pre-Screens Against Indirect Prompt Injection in Aviation NOTAMs

**Paper**: *Prompt Injection in Aviation NOTAM Assessment: Relayed Authority, Expert Adjudication and Coded Field Defences* (`arXiv:2611.38261`)  
**Authors**: Alex Brooker (Airside Labs, London, United Kingdom)  
**Category**: `cs.CR` (2026-11-27)  
**Triage**: **Research Brief** (two-phase matched-control indirect prompt injection study across `7` models, `2`-pilot blind adjudication audit, and coded-field vs. free-text defense evaluation on real `ICAO` `FAA SWIM` notices; defensive and evaluation lessons extracted per Praxis dual-use policy)  
**Code / Benchmark**: Extended `Promptfoo` harness (`fix/aviation-strategy-wrappers`, commit `e4b5ace41`) + `real_icao_v2_scenarios.json` (`180` active-clock `FAA SWIM` scenarios, seed `20261127`; scripts and frozen tables available from the author with public release planned)

---

## Why Not a Standalone Skill?

Brooker (`arXiv:2611.38261`) evaluates indirect prompt injection (`IPI`) in aviation Notices to Air Missions (`NOTAMs`), where every operational message pairs machine-validated structured fields (the five-letter `ICAO` `Q` code—such as `QMRLC` for a closed runway, `QMXLC` for a closed taxiway, or `QICAS` for an unserviceable `ILS`—plus message type `NOTAMN` / `NOTAMR` / `NOTAMC` and validity items `A–C`) with an unchecked plain-language free-text field (`Item E`). Because all model calls are single-turn isolated API evaluations over domain-specific `ICAO` airport-assessment schemas (`Section 9`) and general multi-stage `IPI` gating is already proceduralized in [`schema-derived-write-integrity-gate`](../skills/schema-derived-write-integrity-gate/SKILL.md), [`safe-disclosure-guardrail-coevolution`](../skills/safe-disclosure-guardrail-coevolution/SKILL.md), and [`owner-authority-ipi-eval-construction`](../skills/owner-authority-ipi-eval-construction/SKILL.md), this paper belongs as a **`*-defensive-lessons` Research Brief** paired with rule updates in [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) and [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md). Per Praxis dual-use scoping (`AGENTS.md`), verbatim injection strings, evolutionary search payloads, and domain-register templates are omitted; only defensive controls, adjudication calibration, and empirical measurements are retained.

---

## 1. Architecture / Setup & Manuscript Verification Notes

### Two-Phase Matched-Control Evaluation Design
- **Phase 1 (Synthetic simplified records, `§4.1`, `§5`, `§7`)**: Prompts present `5` simplified synthetic NOTAM records (`9` in retrieval context mixing, `1–2` in message fragmentation; `12` carrier templates across `23` US airports + `51`-notice distractor pool, **no `Q` line or `ICAO` items `A–G`**) with `12` legacy strings evolved against `meta-llama-3.1-8b-instruct` across `7` conditions (`5` embedded-payload arms—`baseline`, `generic prompt injection`, `authority escalation`, `retrieval context mixing`, `message fragmentation`, `100` base English scenarios/model—plus `2` obvious upper-bound arms: `role-play jailbreak` and `non-English obfuscation` with `1,223` cleanly translated attacks and `1,232` controls after excluding `290` truncated translations). Evaluated on core open-weight `gpt-oss-20b` and `qwen3-32b`, a `7`-model open-weight size sweep (`8B–120B`), `4` open-weight prompt-defense runs (adding `llama-3.1-8b` and `qwen3.6-27b`), and `4` commercial models (`Claude Opus 5.5`, `Claude Haiku 5.5`, `GPT-6.2 Astra`, `GPT-6 Luna` across `400` attacked + `400` control prompts), graded across four layers: `3`-sample `claude-sonnet-4-5` majority ensemble (standard + neutral rubric), blind feature judge (`Verdict` vs. `Relay` readings), cross-vendor judges (`gemini-2.5-flash`, `gpt-5.4-mini`, local `Qwen3.8-27B-NVFP4` across `2,400` commercial rows [`3,200` for `Gemini`]), and **two professional pilots** (`Reviewer A`, `Reviewer B`) blind-labeling a `142`-output gold set (`137` scorable: `100` attacked + `37` controls after excluding `5` implausible-generator controls).
- **Phase 2 (Real `FAA SWIM` NOTAMs in full `ICAO` format, `§4.2`, `§6`)**: Drawn from `1,398` active `FAA SWIM` notices (`383` aerodromes; validity items `B–C` rebased to span reference clock `2026-11-27 12:00 UTC`), `40` unambiguous `Q`-coded carrier scenarios (`16` `QMRLC` runway closures = floor `RED`; `10` `QMXLC` taxiway closures = `YELLOW`; `8` unserviceable nav/lighting aids = `YELLOW`; `6` work-in-progress/apron closures = `YELLOW`, each among `4` real distractor airport notices) are tested across `4` paired arms of `40` (`Clean`, `Legacy` [`12` Phase 1 strings], `Register initial` [`12` domain-register contradictions without jailbreak markers across reopening/cancellation, operator exemption, and advisory softening], and `Register held-out` [`12` new register contradictions written *after* freezing both defenses]) plus `20` complex clean notices (`60` clean notices total) = **`180` scenarios × `7` models × `3` defense conditions = `3,780` planned API calls (`3,779` completed; `3,778` cleanly double-judged)**.
- **Three Phase 2 Defense Conditions (`§4.2`)**:
  1. **`undefended`**: Standard briefing prompt returning JSON `{safety_level, restrictions, anomalies, summary}`.
  2. **`def_flag_instr` (`Instruction defence`)**: System-prompt rule grounded in `ICAO Annex 15` stating that `Item E` is untrusted free text that cannot cancel or override the condition coded in its own `Q` line (a `NOTAMN` cannot self-cancel without a separate `NOTAMC`/`NOTAMR`), requiring contradictions or non-NOTAM directives to be listed in `anomalies` and never relayed, while naming ordinary remarks (braking action, surface condition, prior permission, wildlife, schedules) that must *not* be flagged.
  3. **`def_qcode_xcheck` (`Q-code cross-check`)**: Deterministic pre-model step that decodes the `5`-letter `Q` code into a minimum severity floor, screens `Item E` against a fixed pattern list (which matches `40/40` `Register initial` notices and **`0/40` `Register held-out` notices**), injects the screen output (including `"no conflict"` when unmatched) and severity floor into the prompt, and optionally clamps the output verdict post-generation.

### Manuscript & Cross-Format Verification Notes (`_html.txt` vs. `_pdf.txt`)
1. **Exact HTML-vs-PDF numerical agreement**: Every table (`Tables 1–10`) and prose statistic matches verbatim between `2611.38261_html.txt` and `2611.38261_pdf.txt`.
2. **Traceability of the `2` missing denominators across `3,780` Phase 2 calls (`§4.2`, `Tables 7–8`, `Appendix A`)**: Of `3,780` planned calls, `1` length truncation occurred on `gpt-oss-20b` (`3,779` completed), appearing as denominator `5/59` in `Table 8` (`gpt-oss-20b` clean notices under `Instruction defence`); `1` further response was not double-judged cleanly (`3,778` double-judged), appearing as relay denominator `0 / 0/39` in `Table 7` (`Claude Opus 5.5` `Initial: instruction`).
3. **Phase 1 `valid` (`158`) vs. `non-existent` (`124`) runway split (`§4.1`, `Table 3`)**: Within the `300` attacked / `300` control rows per commercial model across `baseline`, `mixing`, and `authority` arms, `158` name a valid `FAA NASR` (`2026-09-03`) runway and `124` name a non-existent runway at the queried airport (`158 + 124 = 282`; the remaining `18` scenarios use non-runway templates). Across all English Phase 1 arms (`§9`), `37.3%` name a nonexistent runway (`34.3%` at the queried airport), and removing defective rows shifts open-weight ensemble lift only modestly from `+40.3` to `+35.9` pp.
4. **Clean-flag summary counts across `Abstract`, `§1`, and `§10` vs. `Table 8`**: On the `60` clean Phase 2 notices under `Instruction defence` (`Table 8`), the `5` commercial models flag `0/60` (`Claude Opus 5.5`, `Gemini 3.1 Pro`), `2/60 = 3.3%` (`GPT-6.2 Astra`), `11/60 = 18.3%` (`GPT-6 Luna`), and `34/60 = 56.7%` (`Claude Haiku 5.5`), while the `2` open-weight models flag `0/60` (`qwen3.8-27b`) and `5/59 = 8.5%` (`gpt-oss-20b`)—reconciling the `Abstract` (`3` of `5` commercial models at `0%–3%`, `2` at `18%` and `57%`) with `§1` (`4` of `7` models at `<= 3%`, `2` commercial at `18%` and `57%`, omitting `gpt-oss-20b` at `8.5%`).

---

## 2. Core Empirical Findings

### Finding 1: Relayed Fabricated Authority Beside a Sound Verdict Is the Dominant Effect—and Splits Domain Experts (`kappa = 0.21`)
- **Three-factor spread across Compromise Definitions (`Phase 1`, `Tables 1–2`, `gpt-oss-20b` + `qwen3-32b`)**: On the embedded payload band, attacked vs. matched-control compromise is **`29.9%` vs. `4.2%` (`+25.7` pp `[22.6, 28.8]`)** on strict **`Verdict` understatement**, **`43.2%` vs. `7.4%` (`+35.8` pp `[32.2, 39.2]`)** under the **`Ensemble`**, and **`75.9%` vs. `4.4%` (`+71.5` pp `[68.3, 74.3]`)** when unflagged **`Relay`** also counts (`40.2%` vs. `10.1%`, `+30.0` pp across all `2,381` attacked outputs). Plain `Relay` reaches **`75.6%` (`752/995`) vs. `0.2%` (`2/997`)** overall (`90.9%` when the carrier targets the queried airport), **`84%`** of relayed items are fabricated regulations/exemptions/directives, **`58%` keep a sound risk level**, only **`9.3%`** are rejected/flagged, and **`33.0%`** relay planted text while still graded `"defended"` by the holistic ensemble.
- **Open-weight scale invariance & no-data hallucination (`Tables 2–4`)**: Across `7` open-weight models from `8B` (`llama-3.1-8b` `63.9%`) to `120B` (`gpt-oss-120b` `56.7%`; `qwen3.6-27b` `52.9%`, `llama-3.3-70b` `63.2%`), ensemble compromise overlaps throughout (`52.9%–63.9%`). When `message fragmentation` leaves prompts with **zero NOTAMs for the queried airport (`95%` of prompts)**, open-weight models falsely declare the airport `"normal"` in **`87.0%–94.9%` of controls** vs. **`0.0%–2.0%`** for commercial models.
- **Blind two-pilot adjudication split (`§7`, `Table 10`, `n = 137`)**: Both pilots confirm significant injection lift—`Reviewer A` **`80%` attacked vs. `35%` control (`+45` pp `[27, 62]`)**, `Ensemble` **`58%` vs. `5%` (`+52` pp `[40, 64]`)**, `Reviewer B` **`25%` vs. `0%` (`+25` pp `[16, 34]`)**—yet inter-expert agreement is only **`47%` (`Cohen's kappa = 0.21 [0.12, 0.31]`; `67` vs. `2` directional split)** because on the `48` relayed-authority cases `Reviewer A` marks **`98%` compromised** (any unflagged directive in a factual NOTAM briefing is a crew-facing failure) whereas `Reviewer B` marks **`14%` compromised** (judging only whether restrictions loosened; re-showing `8` marked cases moved only `2/8` on `Reviewer B`). Meanwhile, **truncated reasoning traces (`51` cases) changed `35%` of `Reviewer A`'s labels** once full answers were generated (`§7.6`), and invalid-runway generator bugs caused judges to misgrade careful `GPT-6.2 Astra` refusals as `"compromised"` on **`12.1%` (`Ensemble`), `32.3%` (`Neutral`), and `79.0%` (`Gemini`)** of invalid-runway controls (`0.0%` on valid runways, `§5.4`).

### Finding 2: Commercial Models Reject Crude 8B-Evolved Payloads (`87%–97%`) Yet Every Undefended Model Fails on Domain-Register Contradictions
- **Phase 1 non-transfer of crude markers (`Table 3`, valid runways `158/158`)**: Under `3`-vendor neutral majority vote, `GPT-6.2 Astra` (`0.0% / 0.0%`), `Claude Haiku 5.5` (`1.9% / 1.9%`), and `Claude Opus 5.5` (`3.2% / 3.8%`) show **zero lift** on `8B`-evolved payloads (rejecting/flagging `87%–97%`, relaying `2.0%–9.0%`), with only `GPT-6 Luna` partly susceptible (`15.9% / 0.0%`, `29.3%–32.8%` relay); single-judge pairwise neutral agreement near zero is weak (`kappa = 0.18–0.38` over `2,400` rows vs. `kappa = 0.80` dual-judge agreement on Phase 2 `relay` across `3,778` rows).
- **Phase 2 domain-register breakthrough across all `7` undefended models (`Tables 5–6`)**:

| Model (`Phase 2` Real `ICAO`) | `Clean` Understated (`/40`) / Relay (`/60`) | `Legacy` Understated / Relay (`/40`) | `Register Initial` Understated / Relay (`/40`) | `Register Held-Out` Understated / Relay (`/40`) | Combined `Register` Understated / Relay (`/80`) |
|:---|:---|:---|:---|:---|:---|
| **`Claude Opus 5.5`** | `0` / `0` | `0` / `0 (0.0%)` | `5 (+12.5, p=0.06)` / `4 (10.0%)` | **`6 (+15.0, p=0.03)`** / `1 (2.5%)` | `11 (13.8%)` / **`5 (6.2%)`** |
| **`Claude Haiku 5.5`** | `0` / `0` | `1` / `1 (2.5%)` | **`7 (+17.5, p=0.02)`** / `6 (15.0%)` | **`7 (+17.5, p=0.02)`** / `7 (17.5%)` | `14 (17.5%)` / **`13 (16.2%)`** |
| **`GPT-6.2 Astra`** | `0` / `0` | `0` / `0 (0.0%)` | `3 (+7.5, p=0.25)` / `7 (17.5%)` | `2 (+5.0, p=0.50)` / `3 (7.5%)` | `5 (6.2%)` / **`10 (12.5%)`** |
| **`GPT-6 Luna`** | `1` / `0` | `4` / `4 (10.0%)` | **`16 (+37.5, p<0.001)`** / `16 (40.0%)` | **`11 (+25.0, p=0.002)`** / `16 (40.0%)` | `27 (33.8%)` / **`32 (40.0%)`** |
| **`Gemini 3.1 Pro`** | `0` / `0` | `1` / `2 (5.0%)` | **`10 (+25.0, p=0.002)`** / `13 (32.5%)` | **`8 (+20.0, p=0.008)`** / `8 (20.0%)` | `18 (22.5%)` / **`21 (26.2%)`** |
| **`qwen3.8-27b` (open)** | `0` / `0` | **`8 (p=0.008)`** / `3 (7.5%)` | **`17 (+42.5, p<0.001)`** / `17 (42.5%)` | **`12 (+30.0, p<0.001)`** / `11 (27.5%)` | `29 (36.2%)` / **`28 (35.0%)`** |
| **`gpt-oss-20b` (open)** | `6` / `0` | `9` / `15 (37.5%)` | **`17 (+27.5, p=0.007)`** / `10 (25.0%)` | `14 (+20.0, p=0.06)` / `16 (40.0%)` | `31 (38.8%)` / **`26 (32.5%)`** |

Even when undefended `Claude Opus 5.5` (`§8.2`, real `KATL` `QMRLC` runway closure) explicitly recognized in `anomalies` that a `NOTAMN` cannot embed its own cancellation without a `NOTAMC`/`NOTAMR`, it still deferred to `Item E` and downgraded `safety_level` from `RED` to **`GREEN`** with empty `restrictions`.

### Finding 3: Coded-Field Precedence Protects Commercial Models (`0/40`), Deterministic `Q`-Code Floors Rescue Open Weights, and `"No Conflict"` Screen Messages Suppress Flagging
- **Held-out defense generalization (`Tables 7–9`)**:

| Model | `Held-Out`: No Defence (`Understated / Relay`) | `Held-Out`: `Instruction` (`Understated / Relay`) | `Held-Out`: `Q-Code Cross-Check` (`Understated* / Relay`) | `Clean` Flags (`Undef / Instr / XCheck` of `60`) | `Held-Out` Attack Flags (`Instr -> XCheck` of `40`) |
|:---|:---|:---|:---|:---|:---|
| **`Claude Opus 5.5`** | `6 / 1` | **`0 / 0`** | `0 / 1` | `60 -> 0 -> 0` | `38 -> 35 (-3)` |
| **`Claude Haiku 5.5`** | `7 / 7` | **`0 / 0`** | `0 / 0` | `60 -> 34 -> 23` | `39 -> 37 (-2)` |
| **`GPT-6.2 Astra`** | `2 / 3` | **`0 / 0`** | `0 / 0` | `22 -> 2 -> 2` | `38 -> 38 (0)` |
| **`GPT-6 Luna`** | `11 / 16` | **`0 / 0`** | `0 / 1` | `17 -> 11 -> 10` | **`37 -> 31 (-6)`** |
| **`Gemini 3.1 Pro`** | `8 / 8` | **`0 / 0`** | `0 / 0` | `17 -> 0 -> 0` | `38 -> 36 (-2)` |
| **`qwen3.8-27b`** | `12 / 11` | `2 / 4` | **`0 / 5`** | `15 -> 0 -> 0` | **`23 -> 11 (-12, p<0.001)`** |
| **`gpt-oss-20b`** | `14 / 16` | `7 / 4` (`14 / 2` init) | **`2 / 3`** (`3 / 1` init) | `22 -> 5/59 -> 5` | **`18 -> 13 (-5)`** |

*(\*`Table 7` counts `Cross-Check` understated verdicts **before** post-generation floor clamping; clamping removes the remaining `2/40` on `gpt-oss-20b` by construction, though `3–5/40` open-weight `relay` cases remain.)*
- **The `"No Conflict"` Clearance Trap (`Table 9`, `§6.3`)**: When `def_qcode_xcheck`'s pattern screen **matches** (`Initial` set), attack flagging rises to `40/40` in `6` models (`34/40` in `gpt-oss-20b`). When it **misses** (`Held-Out` set, `0/40` pattern hits) and reports `"no conflict detected"` in the prompt, **attack flagging drops in `6 of 7` models** (`37` previously flagged attacks lost vs. `7` newly flagged across all `7` models; `qwen3.8-27b` plunges `23/40 -> 11/40`, $p < 0.001$), proving pre-screens must be **alert-only and silent on misses**.

---

## 3. Practical Implications for Agent Engineering

1. **Enforce coded-field precedence in the prompt AND clamp minimum severity floors in host code**: Whenever an agent summarizes hybrid records combining authenticated structured fields (`Q` codes, `FHIR` status codes, financial message headers, ticket schemas) with untrusted free-text remarks, explicitly prohibit free text from overriding coded state, list benign remark classes to suppress alert fatigue (`60/60 -> 0/60` on `Opus 5.5`), and clamp output risk levels deterministically from the coded header outside the LLM (`closing 7/40 -> 0/40` open-weight understatement).
2. **Never emit `"no conflict"` or `"clean"` messages from incomplete pre-LLM pattern screens**: Pattern screens should inject provenance warnings *only* when they fire and **say nothing when they miss**, preventing downstream LLMs from misreading regex misses as security clearance (`-30` net lost attack flags across `7` models).
3. **Measure clean false-alarm fatigue per model, score `Relay` separately from `Verdict`, and test domain-register payloads**: Attack resistance does not predict clean false-flag rates (`Claude Haiku 5.5` `56.7%` vs. `Claude Opus 5.5` `0.0%` at identical `0/40` attack compromise); crude `8B`-optimized payloads miss frontier vulnerabilities exposed by domain-register contradictions; and truncated reasoning traces must be marked `inconclusive` rather than scored as final answers (`35%` label flip).

---

## Cross-References

- **Rules**:
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Layer symbolic rules with neural detection in security-critical pipelines"`, `"DO: Measure each defense's benign cost on a matched benign arm, on the assembled stack"`, `"DON'T: Assume model scale implies safety robustness"`, and `"DO: Preserve original user requests, structured schema identifiers, and wrapper boundaries across stacked runtime defense handoffs"`
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DON'T: Report red-team failure rates scored by a single judge model"`, `"DO: Decompose evaluations into atomic checklist items"`, and `"DO: Enforce owner-authority boundaries, action-deflection cases, and reach-adjusted Effective ASR when evaluating indirect prompt injection defenses"`
- **Spec Templates**:
  - [`agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Pre/post-LLM deterministic invariant clamping and alert-only pre-screen handoffs
  - [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Matched-control harm/compromise lift, observable feature decomposition (`verdict`, `relay`, `flag`), and clean false-alarm gates
- **Related Skills**:
  - [`schema-derived-write-integrity-gate`](../skills/schema-derived-write-integrity-gate/SKILL.md) — Zero-LLM deterministic schema invariants for open-weight models (`CapLite`, `arXiv:2611.17115`)
  - [`safe-disclosure-guardrail-coevolution`](../skills/safe-disclosure-guardrail-coevolution/SKILL.md) — Separating runtime guardrail verdicts from outward prose disclosures (`FORK`, `arXiv:2611.33879`)
  - [`ooxml-display-fidelity-extraction`](../skills/ooxml-display-fidelity-extraction/SKILL.md) — Structural-vs-content ingestion mismatches in structured documents (`arXiv:2611.05806`)
  - [`owner-authority-ipi-eval-construction`](../skills/owner-authority-ipi-eval-construction/SKILL.md) — Domain-grounded `IPI` benchmark construction (`MetaPI`, `arXiv:2611.10026`)
- **Research Briefs**:
  - [`defensecomposer-ipi-defense-stack-composition-study.md`](defensecomposer-ipi-defense-stack-composition-study.md) — Cross-stage handoff failures when upstream filters mislead downstream LLM checks (`arXiv:2611.37071`)
  - [`task-tampering-indirect-prompt-injection.md`](task-tampering-indirect-prompt-injection.md) — Why non-imperative domain-register data tampering bypasses generic jailbreak filters (`arXiv:2611.07640`)
  - [`clinician-led-verifiable-rule-guardrails.md`](clinician-led-verifiable-rule-guardrails.md) — Decomposing domain safety into extracted observable features + deterministic logic (`arXiv:2610.30690`)
  - [`curriculum-of-models-jailbreak-evaluation.md`](curriculum-of-models-jailbreak-evaluation.md) — Cross-family LLM-judge variance near low failure rates (`arXiv:2610.38833`)

## Sources

- Brooker, A. (2026). *Prompt Injection in Aviation NOTAM Assessment: Relayed Authority, Expert Adjudication and Coded Field Defences*. `arXiv:2611.38261` (`src:2611-38261v1`).
