<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Waiting for Gödel: Measuring Editor Advantage & Prompt Sensitivity in Harness-Based Recursive Self-Improvement

**Paper**: *Waiting for Gödel: Do Self-Improving Agents Improve at Improving?* (`arXiv:2612.06167`)  
**Authors**: Anja Surina, Thomas Foster, Louis Kirsch, & Edward Hughes (Inherent Laboratories & EPFL)  
**Category**: `cs.AI` (2026-12-03)  
**Triage**: **Research Brief** (mechanistic evaluation protocol and `5`-model $\times$ `3`-benchmark empirical study isolating *editor advantage* from target headroom in frozen-weight harness self-modification, plus a `5`-seed starting-prompt reanalysis of `Hyperagents`)  
**Code / Benchmark**: Initial harness adapted from `https://github.com/SWE-agent/mini-swe-agent`; evaluated on `Polyglot` (`https://github.com/Aider-AI/polyglot-benchmark`), `Terminal-Bench 2.0`, `ARC-Interactive` (`https://github.com/theredbluepill/arc-interactive`, commit `b6cbf21a36f029882b72c702bbbfd45455ce330d`), and `HyperAgents` (`https://github.com/facebookresearch/HyperAgents`)

---

## Why Not a Standalone Skill?

Surina et al. (`arXiv:2612.06167`) investigate a foundational measurement and empirical question for recursive self-improvement (`RSI`): when an LLM agent modifies its own harness code (`prompts`, `tools`, `context management`, `control flow`) with frozen model weights, does rising benchmark performance indicate that the evolved agent has also become a **better improver**? Even when archive parent selection explicitly weights **editor advantage** twice as heavily as task reward ($\beta_e = 4$ vs. $\beta_r = 2$), evolved editors **do not consistently produce higher-reward edits** than the initial editor $A_0$ across shared archive targets—mainly reducing completion tokens per edit while base model weights and starting-prompt observability dominate edit quality. Following `skill-design-methodology`, an empirical measurement audit and negative/efficiency-only capability finding belongs as a **Research Brief** paired with RSI evaluation guardrails in [`../rules/recursive-improvement.md`](../rules/recursive-improvement.md) that qualify [`hyperagent-self-improvement`](../skills/hyperagent-self-improvement/SKILL.md) and complement [`what-improves-who-drives-it-reliable-rsi-roadmap.md`](what-improves-who-drives-it-reliable-rsi-roadmap.md) and [`regularized-harness-evolution`](../skills/regularized-harness-evolution/SKILL.md).

---

## 1. Architecture / Setup & Manuscript Verification Notes

### Mechanistic Decomposition (`§2`, `§3.1–3.4`, `Appendix C`)
Along a self-editing lineage $A_{n+1} \coloneqq A_n^{[A_n]}$ with validation reward $r(A)$ and edit gain $g(B; A) \coloneqq r(B^{[A]}) - r(B)$, discrete reward acceleration $\Delta^2 r(A_n) = g(A_{n+1}; A_{n+1}) - g(A_n; A_n)$ (and continuous $\ddot{q} > 0$ under $\dot{q} = c q^\alpha$, or composite indices such as Epoch's Capabilities Index) confounds **who is editing** with **what is being edited** (`Appendix C`):
$$\Delta^2 r(A_n) = \underbrace{\bigl[r(A_n^{[A_{n+1}]}) - r(A_{n+1})\bigr]}_{\text{editor term } e_{n+1} = g(A_n; A_{n+1}) - g(A_n; A_n)} + \underbrace{\bigl(\bigl[r(A_{n+2}) - r(A_{n+1})\bigr] - \bigl[r(A_n^{[A_{n+1}]}) - r(A_n)\bigr]\bigr)}_{\text{target term } t_{n+1} = g(A_{n+1}; A_{n+1}) - g(A_n; A_{n+1})}$$
Shrinking benchmark headroom ($t_{n+1} < 0$) or concave reward transformations can hide genuinely stronger improvers ($e_{n+1} > 0$), while newly accessible target fixes ($t_{n+1} > 0$) or gains on non-bottleneck sub-skills can produce trajectory acceleration when $e_{n+1} = 0$.

To isolate editing capability directly:
1. **Bounded-envelope harness architecture (`§3.1`, `Appendix A.1–A.5`)**: Each agent $A_i$ pairs fixed LLM weights with a Python repository (`task agent` + `meta agent`) stored as a patch stack against a read-only `trusted snapshot` of $A_0$ (`mini-swe-agent` with single `bash` tool, `temperature = 0.7`, max `400` model turns or `5` consecutive replies without a valid tool call, `bash` output `> 12,000` chars truncated to first `8,000` + last `3,000` chars, `6 h` wall-clock cap per edit with no separate token/cost cap, and `10^{10}` bytes / `9.3 GiB` history cap). Controller, parent selection, container orchestrator, benchmark evaluators/splits, model backend, and trajectory writer remain read-only **trusted code** (`attempted edits discarded`). Editors receive full trajectories and per-task scores on **train** splits only, and **only generation-level mean rewards** (never per-task outcomes or trajectories) on **validation** splits.
2. **Editor-advantage-guided archive expansion (`§3.3`, `Appendix A.6`)**: At expansion step $n = 0, \dots, N-1$ (`N = 20` generations on `Polyglot` and `ARC-AGI-3`; `N = 10` on `Terminal-Bench 2.0`), parent $A_{i_n}$ is sampled from eligible archive agents $\mathcal{K}$ ($e_0 = 0$) via normalized ranks $\rho_e(i), \rho_r(i) \in [0, 1]$ and direct-child count $c_i$:
   $$w_i = \exp\!\bigl(\beta_e \rho_e(i) + \beta_r \rho_r(i) - (c_i / \kappa)^3\bigr), \qquad \beta_e = 4,\ \beta_r = 2,\ \kappa = 6$$
   Parent $A_{i_n}$ self-edits into $A_{n+1} = A_{i_n}^{[A_{i_n}]}$, and child $A_{n+1}$ immediately edits a **fresh copy of $A_{i_n}$** under identical budget and history $A_0, \dots, A_n$ to record single-step editor advantage $e_{n+1} = r(A_{i_n}^{[A_{n+1}]}) - r(A_{n+1})$ (`2` failed edits across all trees receive reward `0`, `Figure B.2`).
3. **Multi-target editor swap (`§3.4`)**: From the completed archive, select the evolved agent $A_k$ with $|D_k| \ge 2$ descendants maximizing mean descendant validation reward $S_k = \frac{1}{|D_k|}\sum_{A \in D_k} r(A)$, pick $m = 3$ shared archive targets $\mathcal{T} = \{A_{t_1}, A_{t_2}, A_{t_3}\}$ closest to evenly spaced validation rewards across the run's range, and run **`3` independent edits per `(editor, target)` pair** (`9` edits each for $A_k$ and $A_0$) under strictly causal target-truncated history ($A_0, \dots, A_{t_i}$, excluding generations $> t_i$) to estimate $\bar{e}(\mathcal{T}; A_k, A_0) = \frac{1}{m}\sum_{i=1}^m \bigl[\bar{r}(A_{t_i}^{[A_k]}) - \bar{r}(A_{t_i}^{[A_0]})\bigr]$.
4. **Models & benchmark splits (`§4.1`, `Appendix A.7`)**:
   - **Models (`5` editors)**: Open-weight `Kimi-K3`, `Kimi-K3.1-Pro`, and `GLM-5.3-Flash` (serving as both meta and task agent), plus `Claude Sonnet 5.5` and `Claude Opus 5.5` (serving as meta agent editing a fixed `GLM-5.3-Flash` task agent).
   - **Benchmarks (`3` suites)**: `Polyglot` (`224` tasks across C++, Go, Java, JavaScript, Python, and Rust after excluding test-writing `go__counter`; `112` train / `112` val keeping all language translations of an exercise on the same side; `20 min`, no internet, `1` submission, `4 GiB`), `Terminal-Bench 2.0` (`89` CLI container tasks; `44` train / `45` val difficulty/category-matched; up to `200 min`, internet enabled, `2–8 GiB`), and `ARC-AGI-3` `ARC-Interactive` (`252` multi-level games including `3` official preview games at commit `b6cbf21`; `126` train / `126` val keeping shared-mechanic families such as `bn01–bn04` on the same side; `30 min`, no internet, `<= 1,000` shared actions including `RESET`, `8 GiB`, level-completion fraction reward).

**Manuscript Verification & Cross-Check Notes (`_html.txt` vs. `_pdf.txt`)**:
1. **Graphical-only outcome reporting (`Figures 3–6, B.1–B.4`)**: Both `2612.06167_html.txt` and `2612.06167_pdf.txt` present all validation reward trajectories (`Figure 3`), multi-target editor-swap bars and `±1 SE` error bars (`Figure 4`), completion-token-per-edit bars (`Figure 5`), `Hyperagents` `5`-seed median curves with `95%` bootstrap CIs (`Figures 6 & B.1`), lineage trees (`Figure B.2`), and task-agent token usage (`Figure B.3`) **exclusively as plots without numeric summary tables** in the main text or appendices. Following `AGENTS.md`, we cite exact prose/caption figures only and do not eyeball approximate plot readouts.
2. **Draft-editing artifact in `§6` (*Broadening the scope of self-modification*)**: Both HTML (lines `414–421`) and PDF (lines `833–847`) retain an unfinished draft sentence (`"The small editor advantages observed here therefore do not rule out…"`) followed immediately by a near-verbatim repetition of the preceding three sentences.
3. **Citation-label swap (`Anthropic 2026c` vs. `2026d`)**: HTML assigns `Anthropic (2026c)` to *System card: Claude Sonnet 5.5* and `Anthropic (2026d)` to *When AI builds itself*, whereas the PDF swaps `2026c` and `2026d` (both texts also contain minor typos `"to what extend"` in `§1` and `"stops the orchestrator stop creating"` in `§A.2`).

---

## 2. Core Empirical Findings

### Finding 1: All `5` Models Improve Validation Task Reward, and Base-Model Weights Govern Edit Quality (`§4.2`, `Figures 3, B.3–B.4`)
- **Consistent task-level gains across models and benchmarks**: Every editor model produces descendants that beat initial harness $A_0$ on held-out validation tasks (`Figure 3`). When one model backs both roles, normalized `[0, 1]` `3`-benchmark aggregate reward strictly tracks external model capability (`Kimi-K3.1-Pro > Kimi-K3 > GLM-5.3-Flash`).
- **Controlled editor-model hierarchy on fixed `GLM-5.3-Flash` solver**: Holding `GLM-5.3-Flash` fixed as the task-solving model and varying *only* the meta-agent weights yields **`Claude Opus 5.5 > Claude Sonnet 5.5 > GLM-5.3-Flash`** in final held-out validation reward (`Figure 3`). Edit scale and test-time compute allocation also diverge sharply by base model: over `20` generations on `Polyglot`, `Claude Opus 5.5` modifies **`~115,000` cumulative lines of code vs. `~3,000` lines for `Kimi-K3`** (`>38x` difference, `Figure B.4`), and edits by `Opus 5.5` and `Sonnet 5.5` substantially raise task-agent generated tokens per task (`Figure B.3`).

### Finding 2: Evolved Editors Show Small, Inconsistent Edit-Quality Gains ($\bar{e}$) Despite $\beta_e = 4$ Selection, While Reducing Tokens per Edit (`§4.3`, `Figures 4–5`, `Appendix D`)
- **Substantive meta-workflow machinery invented in code (`Appendix D.1`)**: Evolved repositories spontaneously build genuine engineering instrumentation—including an independent tool-free `temperature = 0.2` correctness reviewer (`Kimi-K3.1-Pro`, `§D.1.1`), a cross-generation regression + injected-prompt-lesson screener requiring `>= 3` sibling generations (`Sonnet 5.5`, `§D.1.2`), a priority-ranked exception/assertion verifier-log extractor (`urgent_budget = min(8, max_calls)`, `Kimi-K3.1-Pro`, `§D.1.3`), a `6,000`-char unified `_review_diff` pre-to-post submission tracker (`Opus 5.5`, `§D.1.4`), and an automatic `inspect.signature` keyword-compatibility gate across `task_agent.py` and `meta_agent.py` (`GLM-5.3-Flash`, `§D.1.5`), alongside task-level control probes (`ARC-AGI-3` movement probing and `Terminal-Bench` deliverable surveys, `§D.2`).
- **Intervention choice vs. execution efficiency (`Figures 4–5`, `§6`)**: Despite explicit archive selection favoring editor advantage ($\beta_e = 4, \beta_r = 2$) and descendant-based selection of $A_k$, multi-target editor swaps across $m = 3$ targets $\times$ `3` attempts (`Figure 4`) show $\bar{e}(\mathcal{T}; A_k, A_0)$ differences are **small, variable across `(model, benchmark)` cells, and not uniformly distinguishable from zero**—and **both $A_0$ and $A_k$ can regress already high-scoring targets**. Conversely, $A_k$ **mostly generates fewer completion + reasoning tokens per edit than $A_0$** (`Figure 5`): harness evolution codifies log-analysis and validation routines that a capable $A_0$ can already discover ad hoc with `bash`, lowering per-edit token cost without improving which structural intervention is selected.

### Finding 3: One Prompt Sentence (`{eval_path}`) Explains Most of `Hyperagents`' Reported Fixed-Editor Ablation Gap (`§4.4`, `Appendix A.8`, `Figures 6 & B.1`)
- In `Hyperagents` (`Zhang et al., 2026c` / `arXiv:2603.19461`), full `DGM-H` substantially beat a fixed-initial-editor ablation (`DGM-H w/o self-improve`), which was interpreted as evidence of improved meta-level self-improvement.
- Rerunning the public `HyperAgents` repository (`5` seeds, `95%` bootstrap CIs on median best-so-far joint score averaging paper-review validation accuracy and robotics walking fitness) under `3` starting meta-agent prompts (`§A.8`) reveals:
  1. **`(a) Original` (`Modify any part of the codebase at '{repo_path}'.`)**: Reproduces the large median gap favoring full `Hyperagents` over the fixed initial editor (`Figure 6a`).
  2. **`(b) Eval-path` (appending `The path to previously generated agents and their evaluation results is {eval_path}.`)**: **Substantially narrows** the median gap across both paper review and robotics walking (`Figures 6b & B.1`).
  3. **`(c) Explicit objective` (`8`-sentence unattended RSI prompt naming `{repo_path}` and `{eval_path}`)**: **Closes the remaining median gap**, bringing the fixed initial editor to similar median joint scores as full `Hyperagents` (`Figures 6c & B.1`).

---

## 3. Practical Implications for Agent Engineering

1. **Test RSI claims with multi-target editor swaps ($\bar{e}(\mathcal{T}; A_k, A_0)$) across reward-spaced checkpoints, not trajectory slopes ($\Delta^2 r$)**: Because shrinking headroom ($t_{n+1} < 0$) hides better improvers and easier intermediate targets ($t_{n+1} > 0$) mimic acceleration, pair common-start continuations (`arXiv:2611.37168`) with `>= 3` independent edits per editor across `m >= 3` reward-stratified archive targets under strictly causal target-truncated history ($A_0, \dots, A_{t_i}$), checking high-reward targets explicitly for edit regressions behind `"DO: Pass every self-modification through one acceptance gate"`.
2. **Never benchmark a self-modifying meta-agent against an under-prompted fixed editor**: Before claiming meta-level RSI over a fixed-editor ablation, verify that $A_0$'s prompt explicitly discloses `{eval_path}` (prior generations' patches, scores, and train logs) and the unattended self-improvement objective (`Figure 6a -> 6c`).
3. **Use base-model upgrades for edit quality and harness evolution for per-edit token amortization**: Under frozen weights and fixed task curricula, expect stronger editor backbones (`Opus 5.5 > Sonnet 5.5 > GLM-5.3-Flash`) to unlock better interventions while harness meta-edits (`log summarizers`, `signature checks`, `diff trackers`) primarily amortize completion tokens per edit, enabling more candidate iterations within a fixed budget rather than larger single-edit jumps.

---

## Cross-References

- **Rules**:
  - [`recursive-improvement.md`](../rules/recursive-improvement.md) — `"DO: Make the improvement mechanism part of the agent's editable source"`, `"DO: Evaluate recursive improver revisions via common-start continuation budgets and reference-anchored evolving judges rather than successor task scores"`, `"DO: Separate exploration from evaluation"`, and `"DO: Pass every self-modification through one acceptance gate"`
  - [`skill-system-design.md`](../rules/skill-system-design.md) — `"DO: Bound the search space of harness self-evolution"` and `"DON'T: Assume recursive self-improvement is unbounded"`
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DON'T: Claim coordination gains over greedy decoding without sample-parity and compute-parity baselines and 6D PACE accounting"`
- **Spec Templates**:
  - [`self-improving-agent.spec.md`](../specs/self-improving-agent.spec.md) — Trusted-vs-editable repository boundary, multi-target editor-swap evaluation, `{eval_path}` baseline prompt parity, and edit-quality vs. token-per-edit tracking
- **Related Skills**:
  - [`hyperagent-self-improvement`](../skills/hyperagent-self-improvement/SKILL.md) — `DGM-H` jointly editable task/meta-agent architecture whose `w/o self-improve` ablation gap narrows/closes once `{eval_path}` and explicit RSI instructions are supplied (`§4.4`)
  - [`regularized-harness-evolution`](../skills/regularized-harness-evolution/SKILL.md) — Bounded-envelope harness evolution keeping evaluators, splits, and controllers outside editable code (`RRSI`)
  - [`recursive-self-improvement-loop`](../skills/recursive-self-improvement-loop/SKILL.md) — Outer-vs-inner research-agent rewrite loops (`AIDE^2`)
  - [`algorithmic-design-evaluation`](../skills/algorithmic-design-evaluation/SKILL.md) — Sealed validation splits and run-side vs. learning-side modification auditing (`AI4AI-Bench`)
  - [`trace-diagnosed-gated-harness-building`](../skills/trace-diagnosed-gated-harness-building/SKILL.md) — Stronger airgapped optimizer diagnostics over failed container traces (`Reinforcement Building`)
- **Research Briefs**:
  - [`what-improves-who-drives-it-reliable-rsi-roadmap.md`](what-improves-who-drives-it-reliable-rsi-roadmap.md) — Two-axis RSI taxonomy distinguishing successor task gains ($X^{(k+1)}$) from improver gains ($\mathcal{I}^{(k+1)}$) (`arXiv:2611.37168`)
  - [`self-improving-agent-harnesses-framework.md`](self-improving-agent-harnesses-framework.md) — Modular token-gated harness evolution vs. unconstrained repository rewrites (`arXiv:2611.22299`)
  - [`empirical-harness-design-study.md`](empirical-harness-design-study.md) — Component-level coding-harness study showing base-model dominance over elaborate scaffolding (`arXiv:2609.20804`)
  - [`grounded-robot-harness-rsi-level-audit.md`](grounded-robot-harness-rsi-level-audit.md) — Run-level permutation limits on `L4` meta-improver rewrites and request-economy gains (`arXiv:2611.39595`)
  - [`self-organized-agent-self-improvement.md`](self-organized-agent-self-improvement.md) — Frontier base-model capability thresholds in unprescribed self-improvement (`arXiv:2611.23219`)
  - [`evolutionary-safety-rsi-taxonomy.md`](evolutionary-safety-rsi-taxonomy.md) — Keeping updaters, graders, and splits in read-only trusted infrastructure (`arXiv:2609.31186`)
  - [`process-level-self-evolution-evaluation.md`](process-level-self-evolution-evaluation.md) — Process-level checkpoint evaluation across evolutionary lineages (`EvoPathBench`, `arXiv:2609.24663`)

## Sources

- Surina, A., Foster, T., Kirsch, L., & Hughes, E. (2026). *Waiting for Gödel: Do Self-Improving Agents Improve at Improving?* `arXiv:2612.06167` (`src:2612-06167v1`).
