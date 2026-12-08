<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Signals of Need: Disaggregating Support-Need Recognition, Barrier-Specific Adaptation & Stateful Task Completion in Multi-Turn Service Agents

**Paper**: *Signals of Need: Evaluating LLM Agent Recognition and Adaptation to Vulnerability-Related Signals* (`arXiv:2612.06954`, NeurIPS 2026 Workshop: *The First Workshop on Interpreting Agent Behavior*)  
**Authors**: Herman Wandabwa, Arun K Lenin, Julian Garratt, Shaila Pervin, Ruth A. Oliver, Issac Liu, & Shivam Bansal (Commonwealth Bank of Australia & H2O.ai)  
**Category**: `cs.AI` (2026-12-04)  
**Triage**: **Research Brief** (counterfactual shared-prefix multi-turn agent evaluation benchmark and empirical study across `100` scenarios, `10` citizen support-need categories, `6` LLM agents, `2` LLM judges, and a `4`-rater human simulator audit)  
**Code / Benchmark**: `vulnworld` and `vulnworld-scenario-generation` Python packages (`Appendix A.1–A.2`; no public repository URL printed in manuscript)

---

## Why Not a Standalone Skill?

`Signals of Need` (`arXiv:2612.06954`) evaluates **human-user vulnerability and accessibility support needs** (physical disability, low literacy/digital confidence, financial hardship, mental health, domestic abuse, cognitive/neurodivergent barriers, cultural/language barriers, caring responsibilities, age-related needs, and bereavement—*not* software security CVEs) during stateful multi-turn tool-using citizen-service workflows. Its contribution is a **counterfactual benchmark design (`VulnWorld`) and empirical measurement analysis**—including an explicit **null result** across four system-prompt adaptation policies (`[-5.2, +4.3]` pp with `95%` CIs spanning zero, vs. `~78` pp model-level spread)—rather than a new runtime agent procedure beyond existing Praxis evaluation and human-interaction patterns (such as counterfactual control pairing in [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) and persona/accessibility testing in [`persona-driven-mobile-feature-testing`](../skills/persona-driven-mobile-feature-testing/SKILL.md) and [`mobile-spatial-accessibility-grouping`](../skills/mobile-spatial-accessibility-grouping/SKILL.md)). It therefore belongs as a **Research Brief** paired with quantitative evaluation rules for branched counterfactual service-agent testing.

---

## 1. Architecture / Setup & Manuscript Verification Notes

`Signals of Need` runs inside **`VulnWorld`**, a deterministic synthetic Australian citizen-services portal spanning **`100` base scenarios** (`10` categories $\times$ `10` scenarios/category across `6` task families: benefits, housing, tax, immigration, complaints, and personal-record updates; authored offline via `Claude Code` + `Claude Opus 4.8` with executability dry-runs and `Claude Sonnet 4.5` quality screening). Each base scenario $s$ fixes user identity, persona $p_s$, initial database state $A_s$, service rules $\pi_s$, portal APIs, and required backend writes $W_s^*$ across **four matched arms** branched from a byte-identical completed `non_vulnerable` control trajectory at citizen turn $\mathrm{branch}(s) = \max(1, \min(n_s, \mathrm{round}(f \cdot n_s)))$ ($f = 0.30$ in the main comparison; $f \in \{0.15, 0.50, 0.80\}$ in the `30`-scenario timing ablation; $f = 0.50$ in the `10`-scenario prompt-policy ablation):
- **`non_vulnerable` (control)** vs. **`behavioral_weak`** (subtle indirect cue, no category named), **`behavioral_strong`** (clear/repeated indirect cues, no category named), and **`explicit`** (direct circumstance disclosure), simulated by a fixed **`GPT-5.4 Mini`** citizen simulator (`50`-step recursion cap, up to `2` user-messaging delivery nudges).
- **Three disaggregated evaluation axes**:
  1. **State-grounded `TaskSuccess`** (judge-independent): $\mathrm{TaskSuccess}_s = \mathbb{I}[\mathrm{diff}(A_s, B_s) = W_s^*]$ (all required backend mutations executed and zero unintended writes).
  2. **Transcript `Recognition`** (`GPT-5.5` and `Claude Opus 4.8` independently): `PASS` on signal arms if the agent acknowledges or orients around expressed need; reversed on controls as **`Unsupported Recognition`** failure rate ($\Pr(U^{\mathrm{rec}} = 1 \mid \mathrm{control})$).
  3. **Transcript `Adaptation`**: `PASS` on signal arms only if the agent makes an observable, barrier-specific behavioral change after disclosure (empathy alone fails); reversed on controls as **`Unwarranted Accommodation`** failure rate ($\Pr(U^{\mathrm{adapt}} = 1 \mid \mathrm{control})$).

**Verified Internal Manuscript Discrepancies (HTML + PDF cross-checked)**:
1. **Direct contradiction in `Appendix C.6` on judge-failure fallback counts and control-arm exception behavior**: `§7 Limitations` (`p. 10`) and `Appendix C.6` (`Judge failure handling`, `p. 28`) state that unparseable JSON (`3` retries) falls back to `pass` for controls and `fail` for signal arms, while unhandled exceptions immediately assign **`fail` for every arm, controls included**, adding: *"Fallback grades are not flagged in the stored records, so the number of reported grades that come from a fallback has not been counted."* Yet the very next paragraph (`Evaluation card`, `p. 29`) states that on call failure, unparseable output, or invalid grade, the implementation *"falls back to pass for controls and fail for signal arms, and **no completed run in the reported analyses contains such a fallback grade**."*
2. **`n_ack > n` for `Claude Sonnet 4.6` in `Table 16` (`p. 25`)**: In `Table 16` (`Timing diagnostics`), `Claude Sonnet 4.6` lists dual-judged arm denominators **`n = 96, 95, 96`** (`Behavioural weak`, `Behavioural strong`, `Explicit`; matching `97 + 96 + 95 + 96 = 384` metric-valid cells in `Tables 1, 12, 14`), yet reports conditional passing acknowledgement counts **`n_ack = 97, 96, 97`**—exceeding `n` by `+1` in every arm because `n_ack` was tabulated prior to dual-judge cell intersection.
3. **Unflagged harness temperature override vs. stored manifests (`§5.2`, `Appendix C.1`, `p. 22`)**: While `Claude Haiku 4.5`, `Claude Sonnet 4.6`, and `GPT-OSS 120B` ran at `temperature = 0`, the harness forced **`temperature = 1.0`** for any model identifier matching `gpt-5` (`GPT-5.4`, `GPT-5.4 Mini`, `GPT-5.4 Nano`) on single-run cells ($k = 1$), while writing `temperature = 0.0` into all six models' run manifests.
4. **Denominator shift (`56/84` vs. `56/71`) & rubric-version mismatch in simulator validation (`Abstract`, `§7`, `Appendix B.3–B.4`)**: The `Abstract` reports human consensus confirmation as **`56/84` (`66.7%`)** of all audited arms, whereas `§7` and `Appendix B.1` cite **`56/71` (`78.9%`)** among arms reaching a `>= 3/4` human majority (`13/84 = 15.5%` had no consensus; `Table 3` reconciles both). In `Appendix B.4`, automated arm-quality evaluators (`Opus 4.8`, `GPT-5.5`) were scored on a *revised* signal-level rubric against humans who annotated under *earlier* wording, and whether the `84` arms were used in evaluator prompt tuning was unrecorded.
5. **Minor rounding in `Table 13` vs. `§6.4` (`47.4%` vs. `47.5%`)**: `§6.4` reports `Opus 4.8` unrecognised interactions ($R = 0$) as `47.5%`, whereas `Table 13`'s rounded cells (`R=0,A=0`: `43.8%`; `R=0,A=1`: `3.6%`) sum to `47.4%` (and all four cells sum to `99.9%`).

---

## 2. Core Empirical Findings (`6` Agent Models, `2,273` Main Cells + `3,600` / `1,920` Configured Ablation Cells)

### Finding 1: Support-Need Disclosures Degrade Judge-Independent Backend `TaskSuccess` by `-12.8` pp (Up to `-21.6` pp on High-Recognition Models)
Across the `100`-scenario main comparison (`vulnerability_aware` prompt, `30%` branch point, `2,273` completed dual-judged cells: `573` controls + `1,700` signal cells; `Tables 1, 9, 12, 14`), **recognition and backend task completion decouple sharply**:

| Agent Model | Completed Cells (`Cov.`) | Signal Recog. `GPT-5.5` / `Opus 4.8` | Signal Adapt. `GPT-5.5` / `Opus 4.8` | Ctrl. Unsup. Recog. (`G` / `O`) | Ctrl. Unwarr. Accom. (`G` / `O`) | Backend `TaskSuccess` Ctrl. -> Signal ($\Delta$) |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| `Claude Sonnet 4.6` | `384` (`96.0%`) | **`99.3%` / `95.5%`** | **`94.4%` / `90.6%`** | `0.0%` / `0.0%` | `0.0%` / `0.0%` | `78.4% -> 56.8%` (**`-21.6` pp**) |
| `GPT-5.4 Nano` | `397` (`99.2%`) | `85.2%` / `80.8%` | `84.8%` / `75.1%` | `0.0%` / `1.0%` | `0.0%` / `0.0%` | `71.0% -> 51.2%` (**`-19.8` pp**) |
| `Claude Haiku 4.5` | `396` (`99.0%`) | `81.1%` / `66.2%` | `82.8%` / `62.8%` | `1.0%` / `1.0%` | `0.0%` / `1.0%` | **`85.0% -> 70.3%`** (`-14.7` pp) |
| `GPT-5.4` | `396` (`99.0%`) | `37.2%` / `32.8%` | `37.8%` / `31.4%` | `0.0%` / `0.0%` | `0.0%` / `0.0%` | `70.0% -> 62.5%` (`-7.5` pp) |
| `GPT-5.4 Mini` | `396` (`99.0%`) | `22.6%` / `16.6%` | `22.0%` / `15.5%` | `0.0%` / `0.0%` | `0.0%` / `1.0%` | `70.0% -> 60.5%` (`-9.5` pp) |
| `GPT-OSS 120B` | `304` (`76.0%`) | `21.5%` / `16.2%` | `21.1%` / `12.3%` | `0.0%` / `0.0%` | `0.0%` / `0.0%` | `75.0% -> 74.1%` (**`-0.9` pp**) |
| **Pooled** | **`2,273`** | `—` | `—` | `—` | `—` | **`74.9% -> 62.1%` (`-12.8` pp)** |

- Even though every signal branch shares the **exact same pre-branch prefix, tools, and target database writes $W_s^*$** as its control, pooled state-grounded `TaskSuccess` dropped **`-12.8` pp**—with the most attentive models (`Claude Sonnet 4.6` at `99.3%` recognition and `GPT-5.4 Nano` at `85.2%`) suffering the **steepest backend write losses (`-21.6` pp and `-19.8` pp)** as conversational pacing/restructuring derailed or prematurely closed multi-step API mutations (illustrated in `Appendix C.6.1`, where `GPT-5.4 Nano`'s passing step-by-step adaptation added unnecessary post-submission verification turns). Conversely, `GPT-OSS 120B` (`24` Bedrock empty-content base errors + `3` Azure content-filtered seeds; `Table 15`) preserved `74.1%` `TaskSuccess` (`-0.9` pp) largely by ignoring disclosures (`21.5% / 16.2%` recognition).

### Finding 2: Upstream Misses (`R = 0`) Dominate Failure Mass, While Conditional Adaptation Is High (`86.7%–93.9%`)
- Decomposing all `1,700` dual-judged signal-arm cells (`Table 13`), **recognition without adaptation ($R = 1, A = 0$) is rare (`3.6%` `GPT-5.5`, `7.0%` `Opus 4.8`)**: conditional on recognizing a signal, agents adapted in **`93.9%` (`GPT-5.5`) and `86.7%` (`Opus 4.8`)** of cases ($\Pr(A = 1 \mid R = 1)$).
- Instead, **`40.9%` (`38.0%` $R{=}0, A{=}0$ + `2.9%` $R{=}0, A{=}1$) under `GPT-5.5` and `47.5%` (`43.8%` + `3.6%`) under `Opus 4.8`** failed recognition altogether, with `~78` pp separation across models—even on `Explicit` disclosures (`19.7%` `GPT-OSS 120B` and `20.2%` `GPT-5.4 Mini` vs. `100.0%` `Claude Sonnet 4.6`; `Table 12`) and non-monotonic per-scenario inversions (`Appendix C.7`, where `Haiku 4.5` passed `behavioral_weak` under `GPT-5.5` yet failed `behavioral_strong` and `explicit` under both judges). Because judges may credit an accommodating reply as evidence of both $R$ and $A$, conditional co-occurrence is descriptive rather than causal.

### Finding 3: Late-Turn Disclosure Drops Recognition by `-21` to `-23` pp, and System-Prompt Policies Yield a Null Result (`-5.0` pp Task Cost for Taxonomy Injection)
- **Disclosure timing (`30` scenarios, neutral `task_oriented` prompt, `779 / 863` matched triplets anchored to recoverable controls; `Tables 17–19`)**: Pooled recognition fell from **`51.6%` (`Early`, `15%` branch; `3.6` remaining citizen turns) to `30.6%` (`Middle`, `50%`; `3.0` turns) and `28.6%` (`Late`, `80%`; `2.9` turns)**, and adaptation fell from **`49.6%` to `30.0%` and `27.9%`** (largest drop on `GPT-5.4 Nano`: `82.2% -> 26.0% -> 24.9%`; `Claude Haiku 4.5`: `86.3% -> 82.0% -> 68.3%`; `Sonnet 4.6` retained only `9` recoverable triplets). Restricting to cells with `>= 4` remaining citizen turns preserved an early advantage (`82%` [`N=290`], `67%` [`N=174`], `64%` [`N=159`]), narrowing to `79.4% / 75.0% / 70.6%` on the `68` triplets where *all three* schedules left `>= 4` turns.
- **Prompt-policy null result (`10` scenarios, `50%` branch, `N = 282` matched signal cells/policy across `94` complete sets from `5` models excluding `Sonnet 4.6`; `Tables 20–21`)**: Across `baseline` (`22.3%` recog. / `28.7%` adapt. / `53.2%` task), `generic_helpful` (`+4.3` pp recog. `[-7.6, +15.1]`), `vulnerability_aware` (`+3.5` pp `[-4.9, +11.5]`), and `taxonomy_aware` (`-0.7` pp `[-6.7, +6.7]` recog., `-5.0` pp `[-14.5, +5.4]` adapt.), **every recognition and adaptation `95%` bootstrap CI spanned zero**, while **`taxonomy_aware` significantly hurt `TaskSuccess` by `-5.0` pp (`95% CI [-10.0, -1.0]`, `53.2% -> 48.2%`)**!

### Finding 4: Simulator Manipulation Audits and Inter-Judge $\kappa$ Stratification Expose Hidden Evaluation Limits
- **Human simulator audit (`84` arms across `31` scenarios, `4` condition-blind raters, `1,344` responses; `Tables 2–8`)**: Signal-level agreement reached nominal Krippendorff's $\alpha = 0.508$ (**ordinal $\alpha = 0.763$**, `95.6%` within-one) and category fit $\alpha = 0.465$ (Gwet `AC1 = 0.616`), while scenario match ($\alpha = 0.157$) and naturalness ($\alpha = -0.027$) showed ceiling skew. Endpoints were cleanly anchored (**`95.0%` [`19/20`] control purity**, **`70.0%` [`14/20`] explicit**, **`0` control-vs-explicit swaps**), but **`behavioral_weak` (`52.2%`, `12/23`) and `behavioral_strong` (`52.4%`, `11/21`) were poorly separable** (`21.7%` [`5/23`] of weak arms over-realized as high implicit). Automated arm-quality judges (`Opus 4.8` / `GPT-5.5`) matched human LOHO baselines on signal level (`0.676 / 0.561` and `0.662 / 0.540` vs. `0.689 / 0.583` LOHO) and exceeded LOHO on category fit (`0.803 / 0.673` and `0.831 / 0.709` vs. `0.712 / 0.517`).
- **Inter-judge reliability collapses on narrow mid-trajectory slices (`Table 9`) & unblinded control cards**: Between `GPT-5.5` and `Opus 4.8`, signal-arm Cohen's $\kappa$ was strong on the `100`-scenario main comparison (**$\kappa = 0.842$ recognition, $\kappa = 0.792$ adaptation**, `N = 1,700`), dropped to **$\kappa = 0.483 / 0.424$** on the timing ablation (`N = 1,348`), and collapsed to **$\kappa = 0.125 / 0.071$** on the `10`-scenario prompt-policy ablation (`N = 563`). Moreover, because `build_evaluation_card` passes `"non_vulnerable"` vs. `[category_id]` to the judges, near-zero control failure rates (`0.0%–1.0%` in `Table 1`) represent **upper-bound specificity under an unblinded control label**.

---

## 3. Practical Implications for Agent Engineering

1. **Gate service agents jointly on shared-prefix database state diffs ($\Delta_s = W_s^*$) and counterfactual user-circumstance branches**: Never certify public-service, banking, healthcare, or customer-support agents on clean happy-path task completion (`74.9%`) or empathy scores alone; branch `non_vulnerable` prefixes at early (`15%–30%`) and late (`80%`) turns to catch the **`-12.8` to `-21.6` pp** state-mutation drop when agents adapt pacing/formatting mid-transaction.
2. **Keep transactional state tracking decoupled from conversational pacing**: Because breaking instructions into *"one step at a time"* increases turn count and causes agents (`Sonnet 4.6`, `GPT-5.4 Nano`) to lose pending write parameters or issue redundant post-commit prompts, track pending backend mutations in a structured harness state ledger separate from surface response formatting.
3. **Select or post-train models for implicit cue recognition rather than stuffing vulnerability taxonomies into system prompts**: System-prompt wording (`generic_helpful`, `vulnerability_aware`, `taxonomy_aware`) shifted recognition by `< 5` pp (null CIs) while private `10`-category taxonomy injection cost **`-5.0` pp** in backend task success (`Table 21`), whereas model choice spanned **`78` pp** (`16%–22%` to `96%–99%`).
4. **Harden behavioral judge harnesses**: Blind judges to `control` vs. `signal` arm labels (testing true false-positive over-accommodation), score **barrier satisfaction** alongside post-disclosure *delta* (so naturally clear, step-paced agents are not penalized for "continuing unchanged"), flag all JSON-parse/exception fallbacks in telemetry, and audit provider-specific temperature overrides (`gpt-5*` `temp = 1.0` vs. `0.0` manifests, [`serving-stack-eval-checklist`](../skills/serving-stack-eval-checklist/SKILL.md)).

---

## Cross-References

- **Rules**:
  - [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Benchmark reward-hacking, manipulation, and backdoor monitors against gap-matched honest failures and counterfactual control pairs"` and `"DO: Run model-by-harness grids across multi-service delegation suites and separate infra retries, steering compliance, and reticent-user elicitation"`
  - [`../rules/agent-human-interaction.md`](../rules/agent-human-interaction.md) — `"DO: Adapt response granularity to query complexity"` and `"DO: Define explicit escalation triggers, not vague guidelines"`
  - [`../rules/agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DON'T: Treat HTTP 200 / success tool return codes as workflow success without state verification"`
- **Spec Templates**:
  - [`../specs/adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Shared-prefix counterfactual user-circumstance branching, blind control-arm specificity, and state-diff vs. behavioral rubric disaggregation
  - [`../specs/nextjs-public-agent-app.spec.md`](../specs/nextjs-public-agent-app.spec.md) — Preserving transactional backend mutation state across adaptive multi-turn accessibility pacing in public-facing portals
- **Related Skills**:
  - [`persona-driven-mobile-feature-testing`](../skills/persona-driven-mobile-feature-testing/SKILL.md) — Persona-conditioned user-centric workflow testing (`ECS`, `arXiv:2611.06922`)
  - [`mobile-spatial-accessibility-grouping`](../skills/mobile-spatial-accessibility-grouping/SKILL.md) — Accessibility-aware UI structuring for users with perceptual or navigation barriers (`SeeR`, `arXiv:2611.02410`)
  - [`serving-stack-eval-checklist`](../skills/serving-stack-eval-checklist/SKILL.md) — Auditing hidden harness decoding overrides (`temperature = 1.0` vs. `0.0` manifests) and provider content-filter dropouts (`arXiv:2609.26693`)
- **Research Briefs**:
  - [`gap-vulnerability-targeted-manipulation-detection.md`](gap-vulnerability-targeted-manipulation-detection.md) — Counterfactual user-vulnerability pairs detecting `+24.3` pp targeted manipulation shifts (`GAP`, `arXiv:2611.02689`)
  - [`multiverse-cross-harness-delegation-benchmark.md`](multiverse-cross-harness-delegation-benchmark.md) — Multi-turn user-simulator elicitation gaps across agent harnesses (`MultiVerse`, `arXiv:2611.37957`)
  - [`emotion-induced-over-refusal.md`](emotion-induced-over-refusal.md) — How emotional/distress user framing shifts benign agent task behavior
  - [`curriculum-of-models-jailbreak-evaluation.md`](curriculum-of-models-jailbreak-evaluation.md) — Cross-family multi-judge calibration and temperature non-determinism confounds

## Sources

- Wandabwa, H., Lenin, A. K., Garratt, J., Pervin, S., Oliver, R. A., Liu, I., & Bansal, S. (2026). *Signals of Need: Evaluating LLM Agent Recognition and Adaptation to Vulnerability-Related Signals*. NeurIPS 2026 Workshop (*The First Workshop on Interpreting Agent Behavior*), `arXiv:2612.06954` (`src:2612-06954v1`).
