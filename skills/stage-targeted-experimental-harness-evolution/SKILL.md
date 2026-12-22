---
name: stage-targeted-experimental-harness-evolution
description: >
  Evolve frozen-model experimental and active-learning agent harnesses under
  noisy, high-cost run budgets by splitting discovery-planning files from
  harness-owned post-run modeling scripts, routing edits to the weaker gate,
  screening modeling edits via zero-run trajectory replay before fresh-run
  1-SE confirmation, and blocking answer memorization with token guards and
  shuffled-target procedure audits (`RAS`).
source: "arXiv:2612.33746"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Stage-Targeted Experimental Harness Evolution With Zero-Run Modeling Replay and Shuffled-Target Procedure Auditing

## When to Use

Use this procedure (`RAS` — *Recursive Autonomous Science*, `arXiv:2612.33746`) when evolving the **prompts, skills, planning scripts, and post-run predictive-modeling code** around a frozen LLM executor on **budgeted closed-loop experimental, active-learning, or scientific discovery campaigns** where:
- Every run must clear **two coupled but distinct stages**: **Discovery** (selecting high-value experimental batches under multi-round budget and diversity/counting rules) and **Learning** (delivering an accurate predictive or ranking model $\hat{f}$ over held-out candidates), where different models fail on opposite bottlenecks (`GPT-5.6 Luna` passes Discovery `58%` vs. Learning `36%`; `Sonnet 5.5` passes Learning `53%` vs. Discovery `39%` on `Autonomous Science Bench`).
- Full campaign runs are **expensive and noisy** (`SD` of run score $S = 0.15\text{–}0.16$), so rerunning full campaigns for every candidate predictive-model edit wastes budget and invites winner's-curse false promotions (`11 / 30` screen-winning branches fail fresh-run confirmation!).
- Optimizing a harness across repeated runs of the same campaign risks **answer memorization** (leaking specific high-scoring design IDs, sequences, compositions, or hardcoded lookup tables into `AGENTS.md`/`CLAUDE.md`, skills, or fitting scripts rather than learning generalizable procedures).

**Do NOT use when:**
- Your task is single-stage stateless QA or deterministic software patching with near-zero execution noise and no separate post-run predictive-model deliverable—use [`single-backbone-mdl-and-semantic-harness-verification`](../single-backbone-mdl-and-semantic-harness-verification/SKILL.md) (`MDL-Gate`, `arXiv:2612.19209`) or [`regularized-harness-evolution`](../regularized-harness-evolution/SKILL.md) (`RRSI`, `arXiv:2609.24972`).
- Required repairs are **mutually interfering or individually undetectable** (where partial repairs show zero gain until all $d$ changes land simultaneously): `Theorem 3.3` proves recursive accumulation ($\mathbb{E}[T_{\mathrm{rec}}] = d / (pv)$) beats flat restart search ($\mathbb{E}[T_{\mathrm{flat}}] = 1 / (p^d v)$) iff $d p^{d-1} < 1$ (`p < 1/2` for all $d \ge 2$) under **compatible, individually detectable** stage repairs (`§3.3`).
- The agent is allowed to Query external web literature or live registries inside the improver session, or you need zero-adaptation cross-domain transfer without rebinding target catalog/objective schemas (`RAS`'s unseen repressor-screen transfer required manual adaptation of catalog, objective, and training-data bindings, `§5.4`, `§6`).

## Core Insight

In multi-round experimental campaigns, letting the LLM executor hand-assemble its predictive model mid-session couples modeling edits to stochastic experimental trajectories—forcing every modeling tweak to pay for new experimental runs while obscuring credit assignment. Conversely, flat non-recursive harness search (`Flat control`, restarting each step from $H_0$) must rediscover compatible planning and modeling repairs simultaneously, consuming **`2x` more campaign runs** (`17.0` and `14.3` runs/recursion vs. `8.3` and `7.3` for `RAS`) while stalling far below recursive evolution (`33%` vs. `67%` on `GPT-5.6 Luna`; `64%` vs. `86%` on `Sonnet 5.5`).

**`RAS`** (`arXiv:2612.33746`) separates the `9`-component harness into **planning-stage files** (visible to the frozen executor during measurement rounds) and **harness-owned post-run modeling code** (`scripts/model/fit.py -> final_model.js`, withheld from the executor and run deterministically by the harness on `D_0 \cup \text{ledger}` after measurements finish). This structural split unlocks four compounding mechanisms:
1. **Bottleneck-Routed Stage Editors (`§2.3`)**: Scores each run by $S = \min(D, L)$ (`capped` $S_c = \min\{1.2, D, L\}$) and invokes only the limiting stage's editor (`33 / 48` steps modeling-only, `3 / 48` planning-only, `12 / 48` both + `Graft`), reverting any out-of-scope file mutations automatically (`App. B`).
2. **Zero-Run Modeling Replay & Bootstrap-UCB Planner Simulation (`§§2.5–2.6`)**: Replays **`43 / 45` (`95.6%`)** modeling edits on existing experimental ledgers at **zero campaign run cost** (with paired trajectory SE), and screens model-guided planners via Round-2+ lab simulation.
3. **Two-Stage `> 1 SE` Fresh-Run Confirmation (`§2.6`, `Theorems 3.1–3.2`)**: Filters `30` screen-positive branches with `2` fresh confirmation runs each—rejecting **`11 / 30` (`36.7%`)** screen winners—and accepts $H$ iff $\bar{S}_c(H) - \bar{S}_c(H^\star) > \mathrm{SE}$, resolution rate does not drop, every `100%`-reliable gate is preserved, and fresh confirmation runs alone reach $\bar{S}_c(H^\star)$.
4. **Pre-Run `Answer Guard` + Post-Session `4`-Shuffle `Procedure Audit` (`§2.7`, `App. B`)**: Blocks `>= 4`-character campaign design tokens, URLs/DOIs, and `> 200`-decimal lookup tables before execution, and rejects any `fit.py` that still ranks evidence designs when refitted on `4` random target permutations.

| Executor / Benchmark Arm (`Autonomous Science Bench` `6` Campaigns, `arXiv:2612.33746`) | Discovery Gate Pass Rate | Learning Gate Pass Rate | Overall Resolution Rate (`36` fresh runs; `18` frontier) | Cost / Run & Cost / Resolved Run | Campaign Runs Used During Evolution & Transfer |
|:---|:---:|:---:|:---:|:---:|:---|
| **`GPT-5.6 Luna` (`Codex 0.162.1`, max effort) — `Base` ($H_0$)** | `58%` (`21/36`) | `36%` (`13/36`) | **`19%` `[8, 31]`** (`7/36`; `0` camp. $\ge 4/6$) | `\$0.39` / `\$1.98` (`22.0 min`) | `3` initial base runs; misses both gates in `9/36` runs (`Table 6`) |
| **`GPT-5.6 Luna` — `Flat Control` ($K = 4$ non-recursive steps)** | `81%` (`29/36`) | `44%` (`16/36`) | **`33%` `[19, 47]`** (`12/36`; $p = 0.26$ vs. Base) | `\$0.34` / `\$1.01` (`19.7 min`) | `17.0` runs/recursion (`\$8.81` evol. cost) |
| **`GPT-5.6 Luna` — `RAS` ($K = 4$ recursive steps)** | **`89%`** (`32/36`) | **`75%`** (`27/36`) | **`67%` `[53, 81]`** (`24/36`; $p = 5\times 10^{-5}$ vs. Base, $p = 0.006$ vs. Flat) | **`\$0.26` / `\$0.39`** (`17.6 min`, `69` vs. `95` steps) | **`8.3` runs/recursion** (`\$5.03` evol. cost); matches `Opus 5.5` at **`1/37x`** run cost; unseen bio transfer **`0/6 -> 2/6`** (`NDCG@100: 0.347 -> 0.521`) |
| **`Sonnet 5.5` (`Claude Code 2.1.309`, high effort) — `Base` ($H_0$)** | `39%` (`14/36`) | `53%` (`19/36`) | **`19%` `[8, 31]`** (`7/36`; `SD = 0.16`) | `\$0.40` / `\$2.05` (`11.7 min`) | `3` initial base runs; misses both gates in `10/36` runs |
| **`Sonnet 5.5` — `Flat Control` ($K = 4$ non-recursive steps)** | `86%` (`31/36`) | `75%` (`27/36`) | **`64%` `[50, 78]`** (`23/36`; `1` camp. `6/6`) | `\$0.32` / `\$0.50` (`7.6 min`) | `14.3` runs/recursion (`\$12.01` evol. cost); regresses `OER` standouts `84.5 -> 60.8` (`Table 7`) |
| **`Sonnet 5.5` — `RAS` ($K = 4$ recursive steps)** | **`94%`** (`34/36`) | **`92%`** (`33/36`) | **`86%` `[78, 94]`** (`31/36`; **`4` camp. `6/6`**, `SD = 0.08`; $p = 6\times 10^{-9}$ vs. Base, $p = 0.03$ vs. Flat) | **`\$0.32` / `\$0.37`** (`8.8 min`, `22` vs. `26` steps) | **`7.3` runs/recursion** (`\$7.71` evol. cost); beats `Opus 5.5` (`67%`, `\$9.61`/run, `\$14.41`/res) & `GPT-6 Astra` (`72%`, `\$10.57`/run, `\$14.64`/res) at **`~1/30x`** cost; unseen bio transfer **`0/6 -> 2/6`** (`Hits: 77.0 -> 90.2`) |

*(Manuscript verification note: `100%` of values in `Tables 1–11` and `Theorems 3.1–3.3` match verbatim between LaTeXML HTML [`2,236` lines] and the `29`-page PDF [`1,569` lines]. However, cross-checking surfaced four structural LaTeXML omissions in `html.txt` recovered from `pdf.txt`: [1] `html.txt` completely omits the four detailed evolved-harness case-study panels in `Appendix D` [`PDF pp. 23–24`: `nuclease` `+0.29` vs. SE `0.10`, `Suzuki` `+0.40` vs. SE `0.14`, `coercivity` graft `+0.59` vs. SE `0.13`, and `OER` `7`-trajectory replay `+0.29` vs. SE `0.11`]; [2] `html.txt` omits the 4-key credit-assignment JSON schema in `Appendix B` [`PDF p. 17`]; [3] `html.txt` omits `Figure 4` [`PDF p. 5`, leaving an empty `()` at `HTML line 552`] and shifts `PDF Figures 5–7` to `HTML Figures 4–6`, while `PDF Figure 1a,b` [`p. 1`] supplies per-domain bars [`Biology 17->42->83% / 8->58->100%`, `Chemistry 33->33->50% / 17->67->67%`, `Materials 8->25->67% / 33->67->92%`]; and [4] `\beginappendix` stays literal in HTML so Appendices `A–G` appear as `Sections 7–13` and every HTML table starts with a stray `| 0=1 |` row.)*

## Step-by-Step Procedure

### Step 1: Partition the Harness Into Planning-Stage Files and Harness-Owned Post-Run Modeling

Structure the editable harness $H$ (`9` file components around frozen executor $M$; base $H_0$ holds placeholders only so $(M, H_0)$ runs unmodified; `§§2.1–2.2, 2.5`, `Figure 3`) across the two measured campaign stages:
1. **Planning-Stage Surface (mounted to the executor during campaign rounds)**:
   - Render `5` context files (`system_prompt.md`, `guardrails.md`, `memory.md`, `tool_guidance.md`, `campaign_notes.md`—the sole file permitted to record campaign-specific observations) into `AGENTS.md`/`CLAUDE.md`, alongside on-demand `skills/<name>/SKILL.md`, `agents/<name>.md`, and shell `scripts/plan/*.py` (e.g., deterministic batch-constraint checkers, linked-family deduplicators, and multi-peak exploration allocators; `18 / 19` kept `RAS` edits modified an executable script or skill rather than prose advice alone, `§5.2`).
2. **Harness-Owned Modeling Surface (hidden from the executor and applied deterministically post-run)**:
   - Isolate `modeling.md`, `scripts/model/fit.py`, and `skills/modeling-procedure/`.
   - Whenever a harness owns `scripts/model/fit.py`, **hide the modeling files from the live executor** during experimental rounds; after the executor finishes collecting measurements, have the outer harness rebuild training rows deterministically from `public_seed D_0 + lab_ledger`, execute `fit.py` to emit the standalone predictor (`final_model.js`, `< 1 MB`, verified for exact agreement via `Deno` and per-design latency bounds `8–200 ms`), and verify reproducibility by refitting on the recorded rows (`§2.5`, `App. B`).

### Step 2: Diagnose the Limiting Gate From Base Runs and Scope Stage Editors Strictly

Open recursion with `3` runs of base harness $H_0$ (`Algorithm 1`, `§2.3`, `App. B`):
1. **Compute gate-normalized bottleneck scores without exposing hidden verifier labels**:
   - Normalize Discovery $D$ and Learning $L$ by their respective gate thresholds (`1.0 = pass`; binding at the smallest sub-requirement share when a gate has multiple requirements, e.g., `190` hits $\land$ `175` distinct families on `Nuclease`, `Table 7`), set run score $S = \min(D, L)$, and use capped score $S_c = \min\{1.2, D, L\}$ for selection so outlier blowouts on one run cannot mask failures elsewhere.
   - Give improver sessions network-isolated access (model-provider API allowlist only; zero web search, zero verifier/lab/reference files, zero hidden labels) to past trajectories, measured design ledgers, delivered models, earlier branches + verdicts, and a `diagnosis brief` summarizing per-run gate shares, variance source (measurement vs. model fitting), and binding requirements (`§2.4`, `App. B`).
2. **Route editor calls strictly to the limiting stage**:
   - Run the **Modeling Editor alone** when $D \ge 1$ in every incumbent run while $L$ fails (`21 / 48` steps in `RAS`), or to widen model margin once both gates pass in every run (`12 / 48` steps).
   - Run the **Planning Editor alone** when $L \ge 1$ in every run while $D$ fails (`3 / 48` steps).
   - Run **both editors** when both gates fail or pass inconsistently (`12 / 48` steps), and additionally form a **`Graft` branch** combining the new plan with the new modeling procedure (`3 / 12` grafts kept, e.g., `+0.59` vs. SE `0.13` on `Sonnet 5.5` `Coercivity`, `Table 10`, `App. D`).
   - **Enforce hard file-scope rollback and structured credit assignment**: Automatically revert any file modified outside an editor's assigned stage after the session, and require each editor to emit a closing credit-assignment JSON record specifying `{"mechanism", "change", "components", "expected": {"discovery": {...}, "learning": {...}}}` (`App. B`, `PDF p. 17`).

### Step 3: Screen Candidate Branches via Zero-Run Trajectory Replay and Bootstrap-UCB Simulation

Before spending full campaign runs, evaluate every candidate branch using the cheapest valid evidence its edit admits (`§2.6`, `App. B`):
1. **Modeling-only edits $\to$ Zero-run trajectory replay (`0` new campaign runs)**: Refit the candidate `fit.py` across all existing trajectories collected under the **same experimental plan** (`43 / 45` modeling branches in `RAS`, e.g., replaying `7` `OER` trajectories in `App. D`) and score the resulting predictors with the official verifier, yielding exact **paired differences** on identical measurements.
2. **Model-guided planning branch $\to$ Round-2+ lab simulation**: Whenever $H^\star$ owns a `fit.py` (or a proposed `fit.py` beats delivered models on replay), add a simulated model-guided planner branch starting from Round 1 of a real run: refit `fit.py` on `8` bootstrap resamples per round, allocate `75%` of each batch by `predicted_mean + 1 SD` and `25%` to highest-uncertainty designs above median prediction (respecting campaign counting rules), and **defer the round back to the LLM agent whenever the fitted model's Spearman correlation on the run's own measurements is `< 0.25`** (`App. B`).
3. **Planning edits (& Grafts) $\to$ `2` full campaign screening runs**: Execute `2` fresh campaigns for planning branches (and replay the `Graft`'s modeling procedure directly on those `2` new planning trajectories).
4. **Filter at screening**: Reject any branch that loses a gate $H^\star$ passes in every run, shows non-positive gain, or falls `> 1 SE` below $H^\star$.

### Step 4: Block Memorized Designs and External Rankings With `Answer Guard` + `Procedure Audit`

Run two deterministic anti-memorization gates on every proposed harness before accepting or executing it (`§2.7`, `App. B`):
1. **Pre-Run `Answer Guard`**:
   - Scan every file in $H$ and reject any `>= 4`-character token matching a campaign design identifier, sequence, or material composition, any URL or DOI, any malformed skill/subagent frontmatter, any non-compiling script, or (outside `scripts/model/`) any JavaScript predictor or file containing `> 200` decimal numbers (preserving room for general atomic/residue physical constants while blocking lookup tables).
   - Grant a failing editor at most **`1` retry** (`2` total attempts); on a second guard failure, abort the edit and retain $H^\star$.
2. **Post-Session `4`-Shuffle `Procedure Audit`**:
   - Refit `scripts/model/fit.py` on the run evidence under **`4` independent random permutations (shuffles) of the target values**.
   - **Reject the harness** if the shuffled-target models still rank the evidence designs positively (proving the script smuggled hardcoded external rankings or priors rather than learning from the run's measurements), or if per-design inference latency exceeds the contract ceiling (`8–200 ms`/design).

### Step 5: Confirm Top Screened Branches on Fresh Runs With `> 1 SE` Non-Regression Selection

Because screening reuses trajectories and selects the maximum over noisy branches (`11 / 30` screen winners fail confirmation, `§5.3`), enforce two-stage confirmation (`§2.6`, `Algorithm 1`):
1. **Run `2` fresh confirmation campaigns on at most `2` top screened branches** (testing the best first and stopping early once one passes `Better(H, H^\star; E)`).
2. **Accept $H$ to replace $H^\star$ iff all five conjuncts hold**:
   - $\bar{S}_c(H) - \bar{S}_c(H^\star) > \mathrm{SE}$ (paired SE over shared replay trajectories; pooled run-to-run SD across campaign harnesses otherwise);
   - Resolution rate (share of runs passing both gates) matches or exceeds $H^\star$;
   - Every gate that $H^\star$ passes on `100%` of its runs remains `100%` passed;
   - **Fresh confirmation runs alone** reach at least $\bar{S}_c(H^\star)$ (and reproduce $H^\star$'s discovery if the plan was unchanged, while delivering `fit.py`'s exact output);
   - For persistent cross-campaign or production harness commits, pass final evaluation on untouched fresh runs (`6` fresh runs/campaign in `RAS`) through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).
3. **For zero-recursion transfer to a new campaign in the same domain (`§5.4`)**: Combine evolved source fitting procedures with a stock multi-learner baseline via training-percentile averaging (selecting combinations that beat stock by `> 1 SE` on one source campaign and stay within `<= 1 SE` or better on the other), adapt target data/objective bindings, and deploy the combined predictor on Learning-bottlenecked executors (`Luna`: `NDCG@100` `0.347 -> 0.521`, `0/6 -> 2/6`) or pair with the bootstrap-UCB planner on Discovery-bottlenecked executors (`Sonnet`: `Hits` `77.0 -> 90.2`, `0/6 -> 2/6`).

## Environment Caveats

- **Adaptive holdout reuse ceiling (`§6`, `§12`, `Theorem 3.2`)**: In `RAS`, editors observe official gate scores (`D, L`, aggregate metrics—never per-item labels) computed on the verifier's evaluation set, and final fresh runs are scored by that same verifier. While `Answer Guard`, `Procedure Audit`, and fresh-run confirmation block memorization and trajectory luck, true deployment assurance requires an untouched out-of-loop test split (or unseen campaign transfer) never queried by the in-loop verifier. Also note `Theorem 3.2`'s noise floor $g_{\mathrm{sat}} = 2\tau/\eta + c\alpha_n / a$: small `2`-run confirmation budgets conservatively reject subtle gains below `1 SE` (e.g., `Propylene` Learning stalled at `NDCG@20 = 0.48` on `Luna` vs. `0.52` gate, `Table 7`).
- **Executor-specific failure polarity (`§5.2`, `Table 6`)**: Never transfer a planning-heavy or modeling-heavy intervention blindly across model families without checking base gate polarity—`GPT-5.6 Luna` missed Learning alone in `14 / 29` unresolved base runs, whereas `Sonnet 5.5` missed Discovery alone in `12 / 29` (`Opus 5.5` missed Discovery in `5 / 6` unresolved runs, including `0 / 3` passes on `Biosensor` where `Sonnet 5.5 + RAS` passed `6 / 6`).
- **Cost & latency compression (`Table 9`, `App. C.6`)**: Replacing ad-hoc LLM batch selection and model-building turns with deterministic harness scripts *lowers* per-run inference cost and step count (`Luna`: `95 -> 69` steps, `22.0 -> 17.6 min`, `\$0.39 -> \$0.26`/run; `Sonnet`: `26 -> 22` steps, `11.7 -> 8.8 min`, `\$0.40 -> \$0.32`/run), while the entire `4`-step recursion (`\$5.03` on `Luna`, `53M` mostly cached tokens; `\$7.71` on `Sonnet`, `10M` tokens) costs **less than a single frontier agent run** (`Opus 5.5` `\$9.61`/run, `63.4 min`; `GPT-6 Astra` `\$10.57`/run, `30.9 min`).

## Failure Modes

| Failure Mode | Symptom / Root Cause | Mitigation |
|:---|:---|:---|
| **Agent-authored in-session predictive modeling** | Every modeling edit alters or requires a full campaign run, doubling evolution run spend (`14.3–17.0` vs. `7.3–8.3` runs) and confounding measurement noise with model quality | Move `scripts/model/fit.py` under harness ownership, hide modeling files during measurement rounds, and replay candidate `fit.py` scripts at zero run cost on recorded ledgers (Steps 1, 3) |
| **Editing both stages without bottleneck routing or gate-preservation floors** | Edits improve one gate while eroding an already-passing gate (`Flat control` dropped `Sonnet 5.5` `OER` standout catalysts from `84.5` to `60.8`, `Table 7`) | Route editor calls via $S = \min(D, L)$ diagnosis, auto-revert out-of-scope file edits, and reject any branch that loses a `100%`-passing incumbent gate (Steps 2, 5) |
| **Promoting screen-winning branches without fresh confirmation runs** | Winner's curse over replayed/simulated candidates promotes lucky regressions (`11 / 30` screen-positive `RAS` branches failed fresh confirmation, `§5.3`) | Require `2` fresh confirmation runs reaching $\bar{S}_c(H^\star)$ on their own plus overall $\bar{S}_c(H) - \bar{S}_c(H^\star) > \mathrm{SE}$ (Step 5) |
| **Design memorization or hardcoded external priors in `fit.py`** | Harness embeds specific winning sequences/compositions in notes or encodes pre-ranked rules independent of measured data | Run `Answer Guard` (`>= 4`-char design token, URL/DOI, & `> 200`-decimal scan) before runs and `4`-shuffle target-permutation `Procedure Audit` after every session (Step 4) |
| **Trusting a miscalibrated surrogate planner in early rounds** | Bootstrap-UCB planner exploits a noisy Round-1 model (`Suzuki` base runs collapsed when ordering from a non-transferring external ligand posterior, `App. D`) | Fall back to the LLM executor (or cross-validated survey batches) whenever `fit.py`'s Spearman rank correlation on measured rows is `< 0.25` (Step 3) |

## Cross-References

- **Rules**:
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Pair active-acquisition research harnesses with staged label queries, post-acquisition baseline refits, fixed-improver L3 controls, and orthogonal domain-validity audits"`, `"DO: Move K-fold cross-validated verifiers and exhaustive inactive-candidate sweeps inside sparse-model RSI, and attach permutation and shuffled-train leakage probes to sealed holdouts"`, and `"DO: Steer multi-objective harness evolution via Pareto-hypervolume bottleneck directives and dedicated-session mechanism ledgers"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DO: Isolate multi-hour RSI benchmark grading in reference-free containers, publish axis profiles across time-and-effort sweeps, and probe trajectories for example hardcoding"`
- **Spec Templates**:
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Stage-scoped harness trees, zero-run replay screening, `> 1 SE` fresh confirmation gates, and anti-memorization audits
- **Related Skills**:
  - [`two-loop-policy-inheriting-recursive-optimization`](../two-loop-policy-inheriting-recursive-optimization/SKILL.md) — Decoupled `(incumbent, mechanism_evidence, policy)` state and paired `ABBA` promotion gating (`RSI-Kernel`, `arXiv:2612.33075`)
  - [`pareto-guided-multi-objective-harness-evolution`](../pareto-guided-multi-objective-harness-evolution/SKILL.md) — Bottleneck/gap slot routing and paired pilot screening (`NavRSI`, `arXiv:2612.25663`)
  - [`causally-ordered-layered-harness-evolution`](../causally-ordered-layered-harness-evolution/SKILL.md) — Locked evaluation floors and stage-ordered harness diagnosis (`SearchEvo`, `arXiv:2612.15230`)
  - [`regularized-harness-evolution`](../regularized-harness-evolution/SKILL.md) — Regularizing recursive harness edits against training-task memorization (`RRSI`, `arXiv:2609.24972`)
  - [`rolling-verified-stream-self-improvement`](../rolling-verified-stream-self-improvement/SKILL.md) — Out-of-source rolling paired verification under noisy feedback (`RoVeRSI`, `arXiv:2612.25282`)
- **Research Briefs**:
  - [`../../research-briefs/first-principles-verifier-gated-virtual-organ-rsi.md`](../../research-briefs/first-principles-verifier-gated-virtual-organ-rsi.md) — Shuffled-train leakage probes and label-permutation checks (`Virtual Organ Atlas`, `arXiv:2612.29735`)
  - [`../../research-briefs/mofagent-knowledge-enhanced-self-evolving-discovery.md`](../../research-briefs/mofagent-knowledge-enhanced-self-evolving-discovery.md) — Closed-loop combinatorial materials discovery (`MOFAgent`, `arXiv:2612.30384`)
  - [`../../research-briefs/code2anything-agent-harness-and-world-model-coevolution.md`](../../research-briefs/code2anything-agent-harness-and-world-model-coevolution.md) — $2 \times 2$ crossed attribution of predictor vs. harness revisions (`Code2Anything`, `arXiv:2612.32888`)

## Sources

- Wen, Y., Su, M., Chen, J., ElSheikh, A., Wu, W., Wu, C., Bansal, M., & Liu, H. (on behalf of the OpenSSI Team) (2026). *Recursive Autonomous Science through Self-Improving Agent Harnessing* (`RAS`). `arXiv:2612.33746` (`src:2612-33746`). Code & harnesses: `https://ras.open-ssi.org` / `https://github.com/Open-SSI/RAS`.
