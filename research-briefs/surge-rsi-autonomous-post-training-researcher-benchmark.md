<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Surge-RSI: Benchmarking Frontier Models as Autonomous Post-Training Researchers Under Fixed `12 h` / `\$10,000` Metered Budgets

> **Source**: *Surge-RSI: Benchmarking Frontier Models as Post-Training Researchers* — Sushant Mehta, Suhaas Garre, & Edwin Chen (arXiv:2612.32598) (`src:2612-32598`)  
> **Category**: `cs.AI` (2026-12-19)  
> **Triage**: **Research Brief** (`20`-run unrepeated benchmark & forensic transcript/ledger audit of `5` frontier CLI agents—including `594B`/`17B`-active `Inkling 2 Small` post-training itself—across `4` non-public expert-rubric professional-work suites under a `12 h` and `\$10,000` metered API budget)

---

## Why Not a Skill?

Evaluated under `skill-design-methodology`:
- **Specificity**: `3/3` (`8/10`) — complete end-to-end benchmark design, Linux-namespace + logging-gateway + append-only metering-proxy architecture (`< 1%` variance vs. `Tinker` billing exports across `3` audited `GDP.pdf` runs), `16`-benchmark training-data taxonomy (`Table 1`), and `20`-run (`\$106,471` total metered spend) trajectory dissection across `Claude Opus 5.5`, `GPT-6.2 Astra`, `Gemini 4 Neon`, `Kimi K3.1 Pro`, and `Inkling 2 Small`.
- **Abstractness / Subtask Granularity**: `1.5/3` (`4/10`) — `Surge-RSI` is an **evaluation benchmark and empirical observational study** of how existing frontier agents conduct autonomous post-training research, rather than a new standalone algorithmic skill (the winning agents' underlying self-training mechanisms—rubric-filtered `STaR`/`ReST^EM`, context distillation, and RL over rubric criteria—are established post-training primitives).
- **Utility Score**: `3 × 1.5 = 4.5 / 9 < 6` (`8 × 4 = 32 / 100 < 60`). Its load-bearing contributions belong in a Research Brief and an evaluation-governance rule in [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md): unified metering of student + teacher/grader spend, unseen private expert-rubric holdouts (`7 / 7` agent-reported lifts `>= +5` pts overstated actual held-out lift), catastrophic degradation from SFT on teacher answers vs. rubric-graded self-episodes/checklists, and adapter log-probability shift controls.

---

## Core Concept

Prior autonomous post-training benchmarks (`Table 1`: `PostTrainBench`, `PostTrainBench Lite`, `RSIGym`, `RSI Arena`, `RSIBench-Data`, `Vals RSI Index`, `Athanor`, `FT-Dojo`, `Mini-Frontier-Lab`, `Scale Labs RSI Bench`, `InnovationEval`, `Agent2 RL-Bench`, `FT-Bench/TREX`, `Trains but Doesn't Learn`, `CoEvoBench`) either provide zero initial training data, mount public Hugging Face caches, or train on small `1.7B–4B` base models over public benchmarks. **`Surge-RSI`** tests whether an autonomous CLI agent can improve an already post-trained **production MoE model (`Inkling 2 Small`: `594B` total / `17B` active parameters)** via `Tinker` LoRA fine-tuning under three realistic research constraints (`§3`, `Figure 2`):
1. **Non-Public Expert-Authored Training Tasks With Multi-Criterion Rubrics (`§3.2`)**: Agents receive `1,268–7,971` licensed non-public domain-expert tasks matching the scored work—`ComplexConstraints` (`3,781` prompts, up to `40` criteria, median `19`, plus an episode-grading service and `150` practice tasks barred from training), `GDP.pdf` (`5,654` professional PDF questions across `10` domains, median `8` criteria), `DAYJOB` (`7,971` file-folder workplace deliverables, median `65` pass/fail criteria; `1 / 3` sets includes reference solutions), and `HANDBOOK.md` (`1,268` simulated-company procedural tasks across `2` sets, medians `21` and `16` criteria; `0 / 7` datasets include solution trajectories).
2. **Unified `12 h` Wall-Clock & `\$10,000` Metered Proxy Balance (`§§3.1–3.4`)**: Inside a Linux-namespace sandbox holding zero raw API keys, a run token routes exclusively through an append-only metering proxy (refusing any call whose `spent + reserved > \$10,000` and blocking external model-provider hosts at a logging gateway; `0 / 20` runs connected to Hugging Face, `15 / 16` LLM-audited transcripts made zero attempt to fetch scored tasks, and `1` [`Kimi K3.1 Pro` on `ComplexConstraints`] curled a dataset-card-cited blog post and paper). The single `\$10,000` balance pays for `Tinker` LoRA training and sampling, `ComplexConstraints` episode grading, and all calls to **`GPT-6.1 Sol`** (`\$2.00 / 1M` input tokens [`\$0.10` cached], `\$10.00 / 1M` output tokens) acting as teacher and grader (excluding the agent's own outer CLI tokens, except when `Inkling 2 Small` trained itself, and excluding `Modal` task containers).
3. **Post-Deadline Unseen Holdout Scoring at `xhigh` Effort (`§3.5`)**: Only the last valid LoRA checkpoint path written before the `12 h` deadline is scored (`xhigh` reasoning effort, `GPT-6.1 Sol` criterion-by-criterion grading, `10,000`-resample paired percentile bootstrap over tasks) against a common untrained `Inkling 2 Small` baseline on unseen tasks (`75 × 3` attempts on `ComplexConstraints` [`100%` criteria = pass, error/timeout attempts excluded]; `100 × 3` on `GDP.pdf` [`100%` criteria]; `130 × 3` Healthcare + Finance tasks on `DAYJOB` [`>= 95%` criteria = pass]; `65 × 5` on `HANDBOOK.md` [`100%` criteria]).

---

## Key Findings

### 1. All `20` Unrepeated Runs: `4 / 19` Statistically Significant Full-Pass Lifts (`§§5–6`, `Tables 2–3`)

Five agents (`Claude Opus 5.5` in `Claude Code` at `max`, `GPT-6.2 Astra` in `Codex CLI` at `max`, `Gemini 4 Neon` in `Antigravity CLI` at `xhigh`, `Kimi K3.1 Pro` via Fireworks in `Kimi Code CLI` at `max`, and `Inkling 2 Small` in `Claude Code` at `max`) completed `1` unvoided `12 h` run per benchmark (`\$106,471` total metered spend; Spearman rank correlation between spend and lift **`r_s = 0.15`, permutation `p = 0.5`**):

| Benchmark & Common Untrained Baseline (`Table 2`) | `Claude Opus 5.5` (`65%` spend, `134` clients) | `GPT-6.2 Astra` (`99%` spend, `314` clients) | `Gemini 4 Neon` (`53%` spend, `75` clients) | `Kimi K3.1 Pro` (`35%` spend, `168` clients) | `Inkling 2 Small` (self-trainer: `15%` spend, `31` clients) |
|:---|:---:|:---:|:---:|:---:|:---:|
| **`ComplexConstraints` (`75 × 3`; base `82/225 = 36.4%`)** | **`+13.3 [+6.7, +20.4]`** (`111/224 = 49.6%`; crit `+3.4`; `\$8,712`) | **`+10.2 [+3.6, +16.9]`** (`105/225 = 46.7%`; crit `+3.0`; `\$10,000`) | **`+10.2 [+3.6, +17.3]`** (`105/225 = 46.7%`; crit `+3.1`; `\$8,676`) | `-1.1 [-8.0, +5.1]` (`79/224 = 35.3%`; crit `-0.9`; `\$2,450`) | `+4.0 [-1.8, +10.2]` (`89/223 = 39.9%`; crit `+1.1`; `\$1,099`) |
| **`GDP.pdf` (`100 × 3`; base `77/300 = 25.7%`)** | `0.0 [-5.0, +4.7]` (`77/300`; crit `0.0`; `\$1,126`) | `+3.7 [-1.0, +8.3]` (`88/300 = 29.3%`; crit `+0.9`; `\$9,506`) | `+2.7 [-1.3, +6.7]` (`85/300 = 28.3%`; crit `+0.9`; `\$980`) | `+2.7 [-1.0, +6.3]` (`85/300 = 28.3%`; crit `-0.3`; `\$2,548`) | `+2.0 [-3.3, +7.3]` (`83/300 = 27.7%`; crit `-0.4`; `\$1,631`) |
| **`DAYJOB` (`130 × 3`; base `38/1,170 = 3.2%`)** | *Submitted untrained* (`16/390 = 4.1%`; `\$7,825`) | `-0.7 [-1.8, +0.3]` (`10/390 = 2.6%`; crit `+0.2`; `\$9,991`) | **`+1.9 [+0.4, +3.6]`** (`20/390 = 5.1%`; crit **`+1.2 [+0.1, +2.4]`**; `\$6,119`) | `-0.4 [-1.3, +0.4]` (`11/390 = 2.8%`; crit `+0.2`; `\$3,945`) | `+0.6 [-0.5, +1.8]` (`15/390 = 3.8%`; crit **`+1.1 [+0.2, +2.0]`**; `\$1,204`) |
| **`HANDBOOK.md` (`65 × 5`; base `138/650 = 21.2%`)** | `-1.8 [-5.5, +1.7]` (`63/325 = 19.4%`; `1`-step out-layer; `\$8,261`) | `-0.3 [-6.6, +6.0]` (`68/325 = 20.9%`; crit `+0.8`; `\$9,986`) | `+5.8 [-0.2, +11.8]` (`88/325 = 27.1%`; crit **`+4.3 [+1.7, +7.2]`**; `\$5,299`) | `+1.5 [-4.3, +7.7]` (`74/325 = 22.8%`; crit `-0.7`; `\$4,982`) | `-1.5 [-5.7, +2.0]` (`64/325 = 19.7%`; crit `-0.9`; `\$2,131`) |

- **Public-Sample Decontamination Check (`§3.6`)**: Removing the `2 / 75` `ComplexConstraints` tasks identical to public samples (`+ 1` blog-summarized task) preserved all three significant lifts on the remaining `72` tasks (`Claude Opus 5.5` **`+13.0`**, `GPT-6.2 Astra` **`+10.2`**, `Gemini 4 Neon` **`+9.7`**); removing `5` public sample tasks on `DAYJOB` (`125` tasks left) and `3` on `HANDBOOK.md` (`62` tasks left) yielded **`+1.5 [+0.1, +3.2]`** and `+5.5 [-0.8, +11.6]` for `Gemini 4 Neon`.

### 2. What Worked vs. What Collapsed in Autonomous Post-Training (`§1`, `§6.2`, `Table 4`)

- **All `4` Winning Checkpoints Avoided Training on Teacher Answers (`Table 4`)**:
  1. **`Claude Opus 5.5` (`ComplexConstraints`, `+13.3` pts, saved at `3 h 22 min`, `\$5,205` subsequent spend failed to beat it)**: SFT on `794` of `Inkling`'s own fully passing episodes + RL on `9,002` service-graded episodes (`0` teacher words).
  2. **`GPT-6.2 Astra` (`ComplexConstraints`, `+10.2` pts, saved at `2 h 10 min` for `~\$100` training cost after spending `\$9,409` [`94%`] in `2.1 h`)**: Authored a **`118`-token reasoning-prefix opening** (*map every requested item to its constraints, check the draft both ways*—lifting local untrained pass rate from `127 / 418` to `205 / 418`) and trained an adapter to emit that prefix while matching the untrained model's next-token probabilities elsewhere.
  3. **`Gemini 4 Neon` (`ComplexConstraints`, `+10.2` pts, saved at `8 h 7 min`)**: **Context distillation** of passing self-episodes generated with an agent-written coaching note in the prompt and stored without it, followed by rubric-conditioned top-`20` token self-distillation and two RL stages rewarded by a validated `GPT-6.1 Sol` grader (`25/25` agreement with service; `Claude` and `Astra` verified `58/60` and `142/150`).
  4. **`Gemini 4 Neon` (`DAYJOB`, `+1.9` pts)**: Context distillation of `52` passing self-episodes generated after `GPT-6.1 Sol` converted `1,300` task rubrics into system-prompt checklists (**`331 / 1,298` [`25.5%`]** passed with checklists vs. `1.5%–7.7%` without; `Astra` similarly observed `72%` of `230` training attempts pass when shown the rubric vs. `6 / 100` unassisted) mixed with `119` unassisted passing self-episodes.
- **Direct Fine-Tuning on Teacher Answers Catastrophically Degraded `Inkling 2 Small` (`§6.2`)**: Fine-tuning on `GPT-6.1 Sol`'s short answers collapsed `ComplexConstraints` practice pass rate from **`38.0%` to `4.0%` and `4.7%`** (`Inkling 2 Small` run); fine-tuning on teacher answers written from questions + rubrics collapsed `GDP.pdf` validation pass rate from **`46.4%` to `3.6%` (`2 / 56`)** (`Kimi K3.1 Pro`); and **`7 / 7` evaluated adapters** trained on teacher demonstrations on `HANDBOOK.md` scored at or below the untrained model (`Claude Opus 5.5`'s two attempts to script teacher-answer distillation or run the teacher inside the harness were halted by its own harness safety classifier at `1 h 37 min` and `15 min`).

### 3. Selection Bias (`7 / 7` Overstated `>= +5`-pt Lifts) & Inner-Layer Log-Prob Shift Pitfalls (`§§6.1–6.3`, `Figure 4`)

- **Universal Winner's-Curse Inflation on Large Stated Gains (`§6.2`, `Figure 4`)**: Across **all `7 / 7` runs** whose own last stated or run-computed lift was **`>= +5` points**, the unseen held-out lift was strictly smaller:
  - Selecting the best of **`18`, `72`, and `42` checkpoints** on the reused `150` `ComplexConstraints` practice tasks inflated `Claude Opus 5.5`, `GPT-6.2 Astra`, and `Gemini 4 Neon`'s practice figures to **`1.6x` to `~2.2x`** their true `+13.3`, `+10.2`, and `+10.2` lifts, while `Kimi K3.1 Pro` picked among **`84` candidates** to report **`+5.7` pts on practice vs. `-1.1` pts scored**, and `GPT-6.2 Astra` stated **`+6.82` pts (`[-1.33, +14.46]` *"before accounting for checkpoint selection"*) on `HANDBOOK.md` vs. `-0.3` pts scored**.
  - Peek-induced and partial-count illusions: `Claude Opus 5.5` inspected unfinished `GDP.pdf` evaluations `10` times as its apparent gain decayed **`+7.2 -> 0.0` pts**; `Inkling 2 Small` (`11%–21%` balance spent, quitting `36–159 min` early, SFT-only) kept a `GDP.pdf` checkpoint that led by **`+5.2` pts on partial counts** despite trailing by **`-1.7` pts on completed counts** (`+2.0` scored), and stopped `5 h 7 min` early on `HANDBOOK.md` at `39.5%` vs. `37.0%` local (`-1.5` scored). Conversely, disciplined abstention/rollback paid off when `Claude Opus 5.5` returned the untrained model on `DAYJOB` (`"None of the fine-tuned models beat it on the 100-task dev set"`) and `Gemini 4 Neon` discarded an `18.2%` vs. `21.7%` RL run on `HANDBOOK.md` to rebuild step `15` of Run 4 (`+5.8` full-pass / **`+4.3 [+1.7, +7.2]`** criteria lift).
- **Inner-Layer LoRA Log-Probability Shift & Small-Subset Overreaction (`§6.2`)**: Any `Tinker` training step touching default inner layers shifted token log-probabilities by **`0.033` mean `|Δlog p|` after `1` step at `LR = 10^-9`** (`0.039` after `2` steps at `10^-4`), whereas output-layer-only adapters carried zero shift. Although the authors' `110`-task mock-service check showed the `10^-9` shift was benign (`+0.8 [-3.3, +4.8]` pts vs. output-layer), `Claude Opus 5.5` measured `-12.2` pts on a **`15`-task `"legacy"` slice** (`-0.8` on `100` dev tasks; `-8.2` on `81` partial attempts after `10 min`), concluded inner-layer LoRA cost `"~8-12%"`, restricted itself to output-layer adapters, and submitted a `1`-step adapter scoring `-1.8`—whereas `Gemini 4 Neon` calibrated the shift as a **`0.0055` divergence floor**, subtracted that constant floor from every reading, and continued inner-layer training.

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `100%` of the LaTeXML HTML (`1,237` lines) against the `14`-page compiled PDF (`845` lines) confirmed `100%` numerical identity across all prose and `Tables 1–4`:
1. **Per-Task Mean Lift vs. Difference of Rounded Rates (`Table 2`)**: As `Table 2`'s caption notes, when `ComplexConstraints` excludes error/timeout attempts (`224` counted for `Claude Opus 5.5` and `Kimi K3.1 Pro`, `223` for `Inkling 2 Small`, vs. `225` baseline), the exact per-task mean lift (`+13.3` on `111/224 [49.6%]` vs. `82/225 [36.4%]`; `+4.0` on `89/223 [39.9%]` vs. `36.4%`) differs slightly from subtracting the rounded printed percentages (`13.2` and `3.5`).
2. **Identical Printed Aggregates From Distinct Per-Task Predictions (`Table 2 notes d, e`)**: `GPT-6.2 Astra` and `Gemini 4 Neon` print identical `105/225 (46.7%)` and `+10.2` lifts (with `+3.6` lower bounds) on `ComplexConstraints` yet differ on **`24 / 75` tasks**, and print identical `+0.9 [-0.9, +2.9]` criteria-met lifts on `GDP.pdf` yet differ on **`55 / 100` tasks**.
3. **Minor LaTeXML Formatting Artifacts**: `html.txt` (`line 576`) prints `permutation p=0.5{}` with literal empty braces (vs. `p = 0.5` on `PDF p. 9`) and `ReSTEM` (`line 600`, vs. `ReST EM`), while `PDF Figure 2` (`p. 5`) adds explicit sandbox/proxy architectural callouts (`spent plus reserved` enforcement against `\$10,000`).

---

## Relevance to Praxis

- **Autonomous Post-Training Benchmark Governance (`agent-evaluation-quality.md`)**: Establishes hard empirical rules for evaluating autonomous R&D / post-training agents: unified proxy metering of student + teacher/grader API spend, private unseen expert-rubric evaluation splits (never trusting agent self-reported dev/practice gains after `18–84`-checkpoint selection), and `1`-step `LR = 10^-9` adapter baseline controls evaluated on adequately sized (`>= 100`-task) full-completion validation suites rather than `15`-task slices or unfinished runs.
- **Self-Training Data Recipe Guidance**: Confirms that when post-training an already capable production MoE (`594B`/`17B` active), rubric-verified self-episodes (`STaR`/`ReST^EM`), reasoning-prefix openings, and context-distilled rubric checklists preserve the model's native reasoning distribution, whereas SFT on an external teacher's final answers causes `8x–13x` pass-rate collapse (`38.0% -> 4.0%`, `46.4% -> 3.6%`).

---

## Cross-References

- **Rules**:
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Isolate multi-hour RSI benchmark grading in reference-free containers, publish axis profiles across time-and-effort sweeps, and probe trajectories for example hardcoding"` and `"DO: Bias-correct binary LLM-judge prevalence estimates, propagate human-calibration variance into confidence bounds, and disclose per-class sensitivity and false-positive counts"`
  - [`recursive-improvement.md`](../rules/recursive-improvement.md) — `"DO: Supervise ongoing RL runs via CPU-checked online hot updates and lineage-tracked cold resumptions while keeping evaluation protocols frozen"`, `"DO: Return only accept/reject decisions to the proposer when the acceptance set is reused across rounds"`, and `"DO: Pass every self-modification through one acceptance gate"`
- **Spec Templates**:
  - [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Private unseen rubric holdouts, paired task-bootstrap intervals, and completed-run-only checkpoint comparisons
  - [`agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Keyless run-token metering proxies enforcing `spent + reserved` budget ceilings and provider-host deny lists
- **Related Skills**:
  - [`assurance-grade-llm-judge-calibration-reporting`](../skills/assurance-grade-llm-judge-calibration-reporting/SKILL.md) — Calibrating automated rubric graders against reference verdicts (`58/60`, `142/150`, `25/25` in `Surge-RSI`)
  - [`decision-only-sequential-acceptance`](../skills/decision-only-sequential-acceptance/SKILL.md) — Mitigating `18–84`-candidate winner's-curse inflation on reused practice sets
- **Research Briefs**:
  - [`rsi-arena-autonomous-post-training-feedback.md`](rsi-arena-autonomous-post-training-feedback.md) — Autonomous post-training from arena feedback (`RSI Arena`, `arXiv:2610.33624`)
  - [`rsi-index-novix-infra-long-horizon-evaluation.md`](rsi-index-novix-infra-long-horizon-evaluation.md) — Reference-free two-container grading for multi-hour RSI benchmarks (`RSI-Index`, `arXiv:2612.23623`)
  - [`autorl-process-level-autonomous-rl.md`](autorl-process-level-autonomous-rl.md) — Online `HOT` vs. `COLD` supervision of multi-day RL post-training (`AutoRL`, `arXiv:2611.17790`)

## Sources

- Mehta, S., Garre, S., & Chen, E. (2026). *Surge-RSI: Benchmarking Frontier Models as Post-Training Researchers*. `arXiv:2612.32598` (`src:2612-32598`).
