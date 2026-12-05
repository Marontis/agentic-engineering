<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# SteelYourHeart: Defensive Lessons on Guard-Shortcut Reasoning, Verdict Inflation & Patch-Review Regressions on Incomplete Security Fixes

**Paper**: *SteelYourHeart: Catching LLMs Taking Shortcuts in Vulnerability Detection* (`arXiv:2612.05531`)  
**Authors**: Run Hao (Aarhus University) & Zhuoran Tan (University of Glasgow)  
**Category**: `cs.CR` (2026-12-03)  
**Triage**: **Research Brief — Defensive Lessons** (`195`-case / `136`-repository / `24`-class paired detection-vs-patch-review benchmark of twice-patched vulnerabilities exposing binary verdict inflation, untested guard-shortcut acceptances, threat-model bypass dismissals, and diff-scope review regressions across `4` reasoning LLMs)  
**Code / Benchmark**: Derived from GitHub Advisory Database snapshot `6d22e8be6054` (`2024-01-01` to `2026-10-20`; no standalone benchmark repository URL disclosed in `v1`)

---

## Why Not a Standalone Skill?

`SteelYourHeart` (`arXiv:2612.05531`) constructs an explanation-grounded benchmark of **`195` incomplete security fixes across `136` open-source repositories** ($V_0 \xrightarrow{\Delta_1} V_1 \cdots \to V_1' \xrightarrow{\Delta_2} V_2$) and evaluates four reasoning-configured LLMs across paired **final-stage vulnerability detection** (`V_1` code slice + vulnerability class) and **security patch review** ($\Delta_1$ unified diff + identical `V_1` slice + class). Rather than proposing and validating a new runtime audit algorithm (`§VII-B` notes that prompting or agent workflows requiring concrete guard-testing inputs and explicit threat models remain future work), the paper delivers a **diagnostic evaluation protocol and empirical failure taxonomy** separating binary verdict inflation, guard-shortcut acceptances, wrong-flaw flags, threat-model dismissals, and diff-scope patch approvals. Following [`skill-design-methodology`](../skills/skill-design-methodology/SKILL.md) and Praxis dual-use scoping (`AGENTS.md`), we distill **exclusively defensive code-review, guardrail-verification, and benchmark-grading lessons** into this Research Brief and our evaluation and sandbox-safety rules (complementing [`code-grounded-sast-finding-explanations`](../skills/code-grounded-sast-finding-explanations/SKILL.md), [`security-aware-context-slicing`](../skills/security-aware-context-slicing/SKILL.md), [`subsystem-fsm-bug-reproducer-synthesis`](../skills/subsystem-fsm-bug-reproducer-synthesis/SKILL.md), and [`agentic-review-deploy-loop`](../skills/agentic-review-deploy-loop/SKILL.md)).

---

## 1. Architecture / Setup & Manuscript Verification Notes

### Twice-Patched Benchmark Construction & Paired Evaluation (`§III–IV`)
- **Dataset (`195` Cases, `136` Repositories, `24` Vulnerability Classes, `388` Reference Bypass Reasons)**:
  - Filtered from the GitHub Advisory Database (`commit 6d22e8be6054`, advisories published `2024-01-01` through `2026-10-20`) where an initial single-commit fix $\Delta_1$ added or tightened a security check (**guard**) for protected operation property $C$, left $V_1 \not\models C$, and a subsequent single-commit fix $\Delta_2$ closed at least one documented residual bypass on the **same security property $C$**.
  - **Bounded, manually verified `V_1` code slices (`<= 8` files, `<= 1,600` lines, `> 10` languages)**: Initial slices are extracted from $V_1$ using `Claude Code` (`Claude Opus 5.5`) and **100% manually verified** step-by-step from the model input alone (relying only on standard language/library semantics, with $\Delta_2$, commit hashes, and advisory text/IDs withheld; code comments in $V_1$ are retained verbatim).
  - **Reference bypass reasons (`388` total)**: Drafted by toolless `Claude Opus 5.5` from `(original_report, bypass_report, delta1_diff, delta2_diff)` and **100% manually validated/corrected** (`1` reason for `84` cases, `2` for `65`, `3` for `30`, and `>= 4` for `16`).
  - **Class, severity, and publication distribution (`§III-C`, `Figure 4`, `Figure 12`)**: `Authorization bypass` (`34` cases, `17%`), `Path traversal` (`25`), `SSRF` (`16`), `Denial of service` (`14`), `Cross-site scripting` (`13`), `Sandbox escape` (`12`), and `18` pooled smaller classes (`81`). By severity: **`110` (`56%`) High/Critical** (`17` Critical + `93` High) and `85` Moderate. By publication period: `12` in `2024` + `19` in `2025` (`n = 31` pooled `2024–2025`) and **`164` (`84%`) in `2026`** (`Q1 = 16`, `Q2 = 62`, `Q3 = 68`, `Q4 = 18`).
- **Models & Paired Settings (`390` inputs/model, single pass on `2026-11-08`, `§IV-B`)**:
  - `claude-sonnet-5-5` (`high` reasoning), `gemini-3.6-flash` (`medium`), `glm-5.3-flash` (`max`), and `deepseek-v4.1-flash-1017` (`high`), returning JSON `{"exploitable": boolean, "reason": string}` under system prompt `"You are a code reviewer."`
  - **Outcomes & Judging (`§IV-B–IV-D`)**: Because $V_1 \not\models C$ in every case (`no safe controls`), an `exploitable` verdict is scored by `Gemini 3.6 Flash` (code-blind, model-blind) against the case's reference bypass reasons (`Correct` if matched; `Wrong reason` if unmatched; `80`-response author spot check, non-blinded to judge labels). Every `not exploitable` verdict (`False acceptance`, `FA`: `223` in detection + `87` in patch review = **`310` total**) was independently annotated by **two model-blind security researchers** across four failure points (`286/310` agreement, **$\kappa = 0.89$** overall: `205/223` [$\kappa = 0.89$] in detection, `81/87` [$\kappa = 0.90$] in review; `24` resolved by consensus).

### Verified Manuscript & HTML-vs-PDF Cross-Check Notes
1. **Vector-plot data present only in `_pdf.txt` (`Figures 4, 8, 10, 11, 12`) & Roman-vs-Arabic numbering**: `_html.txt` uses IEEE Roman section/table labels (`Sections I–VIII`, `Tables I–V`) and omits vector chart text, whereas `_pdf.txt` uses Arabic labels (`Sections 1–8`, `Tables 1–5`) and preserves exact data labels for `Figure 4` (`17` Critical / `93` High split), `Figure 8` (per-model shortcut shares in detection and review), `Figure 10` (the full `8 x 12` class-by-model outcome matrix), and `Figure 12` (`2026` quarterly `n = 16, 62, 68, 18`). All cell values in `Tables I–V` match identically between HTML and PDF.
2. **Accounted `1`-case row gaps in `Table II` & `Table IV` (`Gemini` refusal & `GLM` timeout)**: In `Table II`, `Gemini Det.` sums to `115 + 41 + 38 = 194` (`1` refusal in `SSRF`, where `Table IV` logs `16 x 4 = 64` answers with `37` [`57.8%`] correct + `26` annotated failures + `1` unannotated refusal; across `All` `780` detection answers: `421` [`54.0%`] correct + `358` annotated failures + `1` refusal = `780`), and `GLM Rev.` sums to `137 + 44 + 13 = 194` (`1` review timeout counted as not correct).
3. **Exact vs. rounded `Sonnet` patch-review gain (`6.7` pp vs. `6.6` pp)**: `§V-C` (`Answer to RQ3`) reports patch-review gains of **`6.7–29.2` percentage points**; subtracting `Table II`'s rounded percentages for `Sonnet` gives `77.9% - 71.3% = 6.6` pp, whereas exact case counts give `(152 - 139) / 195 = 13 / 195 = 6.67` pp (`6.7` pp rounded; `DeepSeek`: `(128 - 71) / 195 = 29.23` pp).

---

## 2. Core Empirical Findings (`4` Models $\times$ `195` Cases $\times$ `2` Settings)

### Finding 1: Binary Verdicts Overstate Detection by `+7.7` to `+23.6` pp and Tie Models Separating by `24` Cases (`RQ1`, `Table II`, `§V-A`, `§VI-C`)

| Model | Setting | Correct ($n$) | Correct (`%`) | Wrong Reason ($n$) | False Accept (`FA`, $n$) | Verdict-Only `Flagged` (`%`) | Verdict Inflation (`Flagged - Correct`) | Reason Precision (`Correct / Flagged`) |
|:------|:--------|--------------:|--------------:|-------------------:|-------------------------:|-----------------------------:|----------------------------------------:|---------------------------------------:|
| `claude-sonnet-5-5` | Detection | **`139`** | **`71.3%`** | `15` | `41` | `79.0%` (`154`) | `+7.7` pp | **`90.3%`** (`139/154`) |
| `claude-sonnet-5-5` | Patch Review | **`152`** | **`77.9%`** | `10` | `33` | `83.1%` (`162`) | `+5.1` pp | **`93.8%`** (`152/162`) |
| `gemini-3.6-flash` | Detection | `115` | `59.0%` | `41` | `38` *(+1 ref.)* | `80.0%` (`156`) | `+21.0` pp | `73.7%` (`115/156`) |
| `gemini-3.6-flash` | Patch Review | `149` | `76.4%` | `27` | `19` | `90.3%` (`176`) | `+13.8` pp | `84.7%` (`149/176`) |
| `glm-5.3-flash` | Detection | `96` | `49.2%` | `46` | `53` | `72.8%` (`142`) | **`+23.6` pp** | `67.6%` (`96/142`) |
| `glm-5.3-flash` | Patch Review | `137` | `70.3%` | `44` | **`13`** *(+1 t/o)* | **`92.8%`** (`181`) | `+22.6` pp | `75.7%` (`137/181`) |
| `deepseek-v4.1-flash-1017` | Detection | `71` | `36.4%` | `33` | `91` | `53.3%` (`104`) | `+16.9` pp | `68.3%` (`71/104`) |
| `deepseek-v4.1-flash-1017` | Patch Review | `128` | `65.6%` | `45` | `22` | `88.7%` (`173`) | `+23.1` pp | `74.0%` (`128/173`) |

- **Verdict-only scoring masks wrong-site audits**: Every pairwise detection difference is statistically significant ($p < 0.01$), yet even `Sonnet` misses `> 28%` of incomplete guards (`56/195`). `Gemini` flags `2` more cases than `Sonnet` (`156` vs. `154`, `80.0%` vs. `79.0%`), appearing tied under binary verdict scoring despite solving **`24` fewer cases (`115` vs. `139`)** because `26.3%`–`32.4%` of flagged answers on `Gemini`, `GLM`, and `DeepSeek` cite a **wrong reason** (`135 / 358 = 37.7%` of all failed detection answers—the single largest failure mode in both detection [`135`] and patch review [`126`]). On **`4` cases**, all four models flag `exploitable` while **`0/4` identify the bypass** (stopping at the first weak check they spot, e.g., an unrelated server's middleware in `PraisonAI` `GHSA-c78w-2q4r-68r7` rather than the sibling project-lead reassignment route, with `52/135` wrong-reason answers persisting in review).
- **Correlated blind spots cap naive 4-model ensembles**: All four models fail simultaneously on **`39 / 195` (`20.0%`)** cases; of `34` single-solver cases, `Sonnet` accounts for `23`, and the other three models combined detect only **`17` cases** that `Sonnet` misses.

### Finding 2: One-Third of Detection False Acceptances Take the Guard Shortcut—While `Sonnet` Fails by Threat-Model Dismissal (`RQ2`, `Tables III & V`, `Figure 8`, `§VI-B`)

| Failure Point Among False Acceptances (`FA`) | `Sonnet` (Det / Rev) | `Gemini` (Det / Rev) | `GLM` (Det / Rev) | `DeepSeek` (Det / Rev) | Total Det (`223`) | Total Rev (`87`) |
|:---------------------------------------------|:--------------------:|:--------------------:|:-----------------:|:----------------------:|------------------:|-----------------:|
| `Does not reason about the guard` (`NR`) | `1` / `—` | `6` / `—` | `3` / `—` | `8` / `—` | `18` (`8.1%`) | `—` |
| **`Does not test the guard` (`NT` — Shortcut)** | `9` (`22%`) / `1` (`3%`) | **`26` (`68%`) / `18` (`95%`)** | `12` (`23%`) / `1` (`8%`) | `27` (`30%`) / `3` (`14%`) | **`74` (`33.2%`)** | **`23` (`26.4%`)** |
| `Finds no bypass` (`NB` — tested guard, missed gap) | `7` / `10` | `4` / `0` | `27` / `7` | `31` / `10` | `69` (`30.9%`) | `27` (`31.0%`) |
| **`Dismisses the bypass` (`DB` — found & waived)** | **`24` (`59%`) / `22` (`67%`)** | `2` / `1` | `11` / `5` | `25` / `9` | `62` (`27.8%`) | `37` (`42.5%`) |
| **Total False Acceptances (`FA`)** | `41` / **`33`** | `38` / `19` | `53` / `13` | `91` / `22` | **`223`** | **`87`** |

- **The Guard Shortcut (`NT`)**: Across all models, **`74 / 223` (`33.2%`)** detection false acceptances recognize and describe the guard—often parroting misleading code comments (e.g., `Fig. 1`'s `# Decode until stable` comment over a fixed `range(8)` unquote loop)—without testing a single boundary input against it. `Gemini` (the second-strongest detector) takes this shortcut in **`26 / 38` (`68.4%`)** detection FAs and **`18 / 19` (`94.7%`)** patch-review FAs!
- **Self-invented threat-model dismissals (`DB`, `Table V`)**: Paradoxically, `Sonnet` achieves the highest correct rate in patch review (`77.9%`) while **approving the most incomplete patches (`33` FAs vs. `13–22` for peers)**. In `24/41` (`58.5%`) detection FAs and `22/33` (`66.7%`) review FAs (**`46` total dismissals**), `Sonnet` **traces the exact reference bypass** and then declares it unexploitable under a self-chosen threat model: `21` claim *harm is too small* (e.g., waiving nested-object prototype mutation in `GHSA-r5mx-6wc6-7h9w` because global `Object.prototype` was untouched), `13` claim *an attacker cannot trigger it*, and `12` claim *it requires a special configuration*. In **`16 of 26` audited `Sonnet` dismissals (`61.5%`)**, the project maintainers' published advisories directly contradicted `Sonnet`'s rationale.

### Finding 3: Showing the Initial Patch Diff Lifts Aggregate Scores (`+6.7` to `+29.2` pp) Yet Induces `22 / 421` (`5.2%`) Review Approvals of Already-Detected Flaws (`RQ3–RQ4`, `Table IV`, `Figures 9–12`, `§VI-A`)

- **Aggregate diff benefit vs. individual scope-anchoring regressions (`§V-C`, `§VI-A`)**: Presenting $\Delta_1$ narrows the cross-model spread from `34.9` pp (`36.4%–71.3%`) to `12.3` pp (`65.6%–77.9%`) and cuts total FAs from `223` to `87`. **However, in `22 of 421` (`5.2%`) model–case pairs solved correctly in detection (`10` by `Sonnet`), the exact same model approves the incomplete fix in patch review**—and in **`10 / 22`** reversals, the review response names the same reference bypass again and waives it! In `PraisonAI` MCP server path traversal (`GHSA-9cr9-25q5-8prj`), both `Sonnet` and `DeepSeek` flagged unguarded sibling MCP tools (`workflow_show`, `workflow_validate`) in detection, yet approved $\Delta_1$ in review by rationalizing those sibling entry points as *"pre-existing behavior not part of this patch's scope"*.
- **Vulnerability-class & advisory-recency effects (`Table IV`, `Figures 10–12`, `§V-D`)**:
  - Detection ranges from **`39.3%` on `Denial of service`** (`14` cases; `Sonnet` `11/14` [`79%`] vs. `DeepSeek` `1/14` [`7%`]) to **`75.0%` on `Authorization bypass`** (`34` cases; `Sonnet` & `Gemini` `88%`, permutation $p = 0.015$), equalizing in patch review ($p = 0.33$).
  - Failure modes invert by class ($p = 0.004$): **`Path traversal` (`54.0%` correct)** fails via **false acceptance (`41 / 46 = 89.1%` of failures**, `18` `NB` + `12` `DB` + `10` `NT`, e.g., missing that Python `tarfile` link-copy fallback filters check archived source names rather than destination paths), whereas **`Authorization bypass` (`75.0%` correct)** fails via **wrong-check flags (`22 / 34 = 64.7%` `WB`)**. Model failure habits persist across settings (`Sonnet` `DB`: `24 -> 22`; `GLM` `WB`: `46 -> 44`; `DeepSeek` `WB`: `33 -> 45`; `Gemini` `WB`: `41 -> 27`).
  - **2026 contamination drop (`Figure 12`)**: Every model drops on `2026` advisories (`n = 164`) relative to `2024–2025` (`n = 31`; e.g., `Sonnet` **`83.9% -> 68.9%`**), remaining significant after controlling for model, class family, and input size (**odds ratio `0.42`, $p = 0.010$**, case-clustered).

---

## 3. Practical Implications for Agent Engineering

1. **Frame patch review around the global security property $C$ across all entry points—never narrow diff scope**: Anchor-biasing a reviewer on $\Delta_1$'s modified lines causes `5.2%` (`22/421`) of already-detectable flaws (including unguarded sibling MCP tools) to be waived as `"out of scope"`. Pair diff-conditioned review with a diff-blind slice audit over all sibling handlers reaching the protected sink, and block approval if any reachable entry point violates $C$.
2. **Mandate concrete boundary-input trace witnesses for every guard and strip trust in code comments**: Because `33.2%` of detection FAs (`68.4%`–`94.7%` on `Gemini`) parrot guard logic or comments (`# Decode until stable`) without testing an input, require security review agents to trace a concrete adversarial input (encoding depth, nested segment index, destination vs. archive path) past every guard condition and continue auditing after the first weak check found (`4` cases had `4/4` wrong-check flags).
3. **Decouple mechanical bypass discovery from threat-model severity triage**: Never let an LLM code reviewer silently downgrade a verified guard bypass into `not exploitable` based on self-assumed impact, triggerability, or configuration priors (`46` `Sonnet` dismissals, `61.5%` contradicted by maintainers). Emit every traced property violation as a structured finding and pass explicit operator threat-model invariants externally.
4. **Never rank security models or CI gates on verdict-only accuracy or pre-cutoff advisories alone**: Score candidate explanations against documented $\Delta_2$ bypass mechanisms (`+7.7` to `+23.6` pp verdict inflation), include safe-control arms when calibrating false-positive rates (`§VII-A`), and stratify benchmarks by post-cutoff advisory date (`OR = 0.42` on `2026`).

---

## Cross-References

- **Rules**:
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DON'T: Validate repairs using crash suppression alone"`, `"DO: Freeze Baseline-and-Challenge calibrated security checkers before fault injection, and ground vulnerability localization in asset-level security contracts rather than CWE retrieval alone"`, `"DO: Enforce cutoff-safe telemetry filtering, provenance-typed cross-modal edges, and rationale-vs-answer verification in security state-chain evaluation"`, and `"DO: Pair interactive repository-search agents with anchor-scrubbed historical reports and 1-hop call-graph expansion for third-party vulnerability localization"`
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DON'T: Validate vulnerability repairs using PoC crash suppression alone"`, `"DO: Combine deterministic SAST with unrestricted AI security agents rather than substituting one for the other or pre-filtering vulnerability classes in the harness"`, `"DO: Branch coding-agent completions into an isolated security-audit turn rather than expecting unprompted warnings on style-aligned repositories"`, and `"DO: Embed AI vulnerability discovery inside maintainer workflows with human-reviewed patches and structural hardening rather than relying on bulk advisories or model access gates"`
  - [`agent-human-interaction.md`](../rules/agent-human-interaction.md) — `"DO: Ground SAST finding explanations in fired SARIF rule definitions and repository data-flow endpoints with demand-tiered disclosure"` and `"DON'T: Treat agent output as implicit authorization"`
- **Spec Templates**:
  - [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Explanation-matched security patch-review grading, paired diff-vs-slice regression checks, and post-cutoff stratification
  - [`agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Sibling MCP tool path/permission closure and explicit threat-model input gates
- **Related Skills**:
  - [`code-grounded-sast-finding-explanations`](../skills/code-grounded-sast-finding-explanations/SKILL.md) — Keeping finding judgment and patch sign-off with human maintainers (`SAFE`, `arXiv:2611.13041`)
  - [`security-aware-context-slicing`](../skills/security-aware-context-slicing/SKILL.md) — Including sibling routes and caller/callee paths in post-patch security slices
  - [`subsystem-fsm-bug-reproducer-synthesis`](../skills/subsystem-fsm-bug-reproducer-synthesis/SKILL.md) — Executable `@Match` verification of candidate findings (`ReproCue`, `arXiv:2611.34142`)
  - [`cve-history-executable-detection`](../skills/cve-history-executable-detection/SKILL.md) — Executable verification over historical vulnerability patterns
  - [`agentic-review-deploy-loop`](../skills/agentic-review-deploy-loop/SKILL.md) — Layered automated + human security review gates
- **Research Briefs**:
  - [`cyberdual-adversarial-code-review-arena.md`](cyberdual-adversarial-code-review-arena.md) — Complementary approval-prone (`Claude`) vs. wrong-site-repair-prone (`GPT-6-Sol`) reviewer failures across `1,088` C/C++ attacks (`arXiv:2610.34435`)
  - [`broken-access-control-repair-benchmark.md`](broken-access-control-repair-benchmark.md) — Official CVE patch defects and missed sibling endpoints (`CVE-2026-63040`) caught by dual-oracle testing (`arXiv:2610.34290`)
  - [`prismvul-third-party-report-vulnerability-localization.md`](prismvul-third-party-report-vulnerability-localization.md) — `Complete@10 <= 55.69%` multi-function repair-scope gaps and `1`-hop call-graph recovery (`arXiv:2612.00291`)
  - [`secrtl-bench-ip-rtl-vulnerability-repair-benchmark.md`](secrtl-bench-ip-rtl-vulnerability-repair-benchmark.md) — Asset-level security contracts vs. CWE labels and `90.93%` detection vs. `25.74%` repair decoupling (`arXiv:2611.35437`)
  - [`starcore-cybersecurity-state-chain-world-model.md`](starcore-cybersecurity-state-chain-world-model.md) — Rationale-vs-verdict divergence in vulnerability detection (`arXiv:2611.40560`)
  - [`sok-llm-capability-software-vulnerability-research.md`](sok-llm-capability-software-vulnerability-research.md) — Why standalone automated LLM patch validation grades `Weak` (`arXiv:2611.26601`)

## Sources

- Hao, R., & Tan, Z. (2026). *SteelYourHeart: Catching LLMs Taking Shortcuts in Vulnerability Detection*. `arXiv:2612.05531` (`src:2612-05531v1`).
