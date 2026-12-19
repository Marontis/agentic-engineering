<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# TwinEnv-Bench: Counterfactual Single-Variable Host-Shift Evaluation, Deployment-Latent Blindness & the Limits of Pre-Flight Prompting

> **Source**: *TwinEnv-Bench: Beyond Greenhouse Sandboxes via Counterfactual Evaluation of Reactive and Proactive Environment Adaptation in Software Agents* — Hengjie Zhu, Yongxin Wang, Dayan Wu, Sijia Yao, Siyuan Liu, Peng Fu, Zheng Lin, Weiping Wang, Ruqian Shi, Sicheng Zhou, & Zhiyong Cao (arXiv:2612.28863) (`src:2612-28863v1`)  
> **Category**: `cs.AI` (2026-12-17)  
> **Triage**: **Research Brief** (`93`-task / `186`-cell Balanced-3 counterfactual Linux sandbox benchmark across `5` OS layers `E1–E5`, `15` dimension groups, and `31` shift mechanisms; `10,785` logged trials across `9` frontier models, `3,901` prompt-intervention runs, `594` mechanistic controls, and `1,268` external `Harbor 0.26.0` `Terminus-2` & `Codex CLI` trials)  
> **Code & Dataset**: `https://github.com/TraceLite-AI/TwinEnv-Bench` | `https://huggingface.co/datasets/TraceLite-AI/TwinEnv-Bench`

---

## Why Not a Skill?

Evaluated under `skill-design-methodology`:
- **Specificity**: `3/3` (`9/10`) — rigorous counterfactual benchmark engineering (`Contract I` `13`-axis + `P14` live Docker differential audit across `186` booted containers with `0.89 / 13` mean probe divergence; `Contract II` deterministic `6`-run `3`-state solvability matrix `{unmodified, naive, reference}` across `1,307` `SHA-256`-verified files; `3`-tier syntax-aware shell probe attribution `Tier 0`, `Tier 1A`, `Tier 1A-Pure` with `60/60` TP and `59/60` TN [`98.3%` NPV] on a `120`-trace stratified audit).
- **Abstractness / Runtime Procedure Viability**: `1.3/3` (`4/10`) — *TwinEnv-Bench* is an **evaluation benchmark and causal empirical audit**, and its own `3,901`-run prompt intervention (`§5.4`) and `1,862`-run mechanistic/external-scaffold study (`§5.5`) **explicitly refute packaging static pre-flight reconnaissance prompts (`P1`/`P2`) as a universal runtime skill**:
  1. Static pre-flight prompts impose **`+62%` (`P1`: `123.4k -> 199.7k`) to `+149%` (`P2`: `123.4k -> 307.8k`) blanket token overhead** (`+23%` to `+60%` latency) across every session;
  2. Verbose `5`-layer checklists (`P2`) **degrade strong models on error-surfacing interactive-exposed shifts by `-11.7` percentage points** (`Qwen 3.8 Max` `69.4% -> 57.7%`, `95% CI [-20.7, -1.8]`; `GLM-5.3 Flash` `70.3% -> 58.6%`, `[-23.4, -0.9]`);
  3. External multi-command batching scaffolds (`Harbor` `Terminus-2`) **suppress OS probing by `-45.2` to `-55.4` pp** on mid-tier models (`DeepSeek V4.1 Flash` `42.3% -> 18.3%`, `Hy4 Flash` `56.6% -> 36.9%`); and
  4. Even at **`100.0%` probing saturation (`99.4%` deep probing)** under `P2`, full-suite `Pass@1` reaches only **`72.8%`** (`47/93` tasks `< 80%`, `17/93` `< 50%`, `6.1%–65.5%` latent failure spread) because **`57.0%` (`158/277`) of probed failures already surface the active host constraint in `stdout` yet fail state-to-boundary code synthesis**.
- **Utility Score**: `9 × 4 = 36 / 100 < 60`. Its load-bearing evaluation-design methodology—paired greenhouse-vs-shifted twin containers, `Contract I & II` verification, exposed-vs-latent stratification, `Pass^3` reliability, and treating concise `P1` prompting strictly as a diagnostic companion rather than a canonical leaderboard fix—is distilled here and into [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md).

---

## Core Concept: Breaking the Greenhouse Illusion

Mainstream coding benchmarks (`SWE-bench Verified`, `Terminal-Bench`) and RL rollout gyms (`SWE-Gym`, `R2E-Gym`) train and evaluate agents inside uniform **"greenhouse" containers** (`UTF-8`, `UTC`, `root` with full capabilities, `GNU coreutils`/`bash`, single-mount `ext4`, reachable `PyPI`, permissive `cgroups`, interactive login-shell `PATH`). Evaluating in a single static container confounds algorithmic difficulty with silent reliance on permissive defaults and rewards reactive `write -> crash -> patch` loops.

**`TwinEnv-Bench`** isolates OS adaptation causally across **`N = 93` tasks** (`3` tasks $\times$ `31` mechanisms across `5` layers `E1–E5` and `15` groups, grounded in `200+` real-world issues from `Claude Code`, `Codex CLI`, `OpenHands`, and `SWE-agent` [`17` mechanisms linked to `19` public GitHub issues, `14` to `POSIX`/`IANA`/`PEP`/Linux specs] and backed by a `55`-configuration sandbox library):
- **Counterfactual Twin Tuple**: $\mathcal{T}_i = (p_i, W_{i,0}, e_i^{\text{base}}, e_i^{\text{target}}, V_i)$ with $\operatorname{diff}(e_i^{\text{base}}, e_i^{\text{target}}) = \{\Delta d_i\}$, holding the explicit-contract zero-spoiler prompt (`63.9` mean words), starter workspace (`5.2` mean files), and post-termination host-isolated verifier (`29.8` mean lines; `1,307` `SHA-256`-pinned files across `4` dispatcher profiles: `43` `base_container`, `39` `variant_sandbox`, `3` `host_scheduled`, `8` `host_isolated`) strictly identical. Portable reference solutions add a median of only **`+7` lines (`+9.3` mean: `27.0` vs. `17.8` lines)** over naive greenhouse code (`Table 3`).
- **Dual Mechanical Admission Contracts (`§3.3`, `Table 13`)**:
  - *Contract I (Single-Variable Differential Audit)*: Queries all `186` live containers with `13` OS invariant probes (`P01–P13`) + shift probe `P14`; **`93/93` pairs pass** (`83` in-shell, `10` at container/wrapper boundary) with only **`0.89 / 13` mean differing battery probes**.
  - *Contract II (Six-Run Three-State Solvability Matrix)*: Requires $V_i(W_{i,0}) = (0, 0)$ (unmodified fails both), $V_i(W_i^{\text{naive}}) = (1, 0)$ (greenhouse solution passes `base`, fails `target`), and $V_i(W_i^{\text{ref}}) = (1, 1)$ (single portable codebase passes both).
- **Orthogonal Shift-Exposure Regimes (`§2.1`, `Table 2`)**:
  - **Interactive-Exposed (`37` tasks: `E1: 3, E2: 17, E3: 6, E4: 11, E5: 0`)**: Routine interactive build/sample runs immediately surface stack traces, missing compilers/mirrors, or malformed outputs.
  - **Deployment-Latent (`56` tasks: `E1: 15, E2: 7, E3: 15, E4: 13, E5: 6`)**: Interactive runs on small sample fixtures exit `0` cleanly, while the declared production context (`cron` stripped `PATH`/timezone, `ext4 casefold`/`NFD` filenames, dropped `CAP_DAC_OVERRIDE`, `root tar --same-owner`, `pids.max=16` / `256 MiB` `cgroup` caps, stale future-mtime `.pyc`/`~/.curlrc`, or `page 3` `HTTP 503` batch endpoints) fails verification—yet **every latent constraint is discoverable at $t = 0$** via read-only OS/service probes (`Table 19`).

---

## Key Findings

### 1. Collapse of Greenhouse Competence, Zero Reverse Transitions & Cost–Reliability Frontier (`Tables 4–7`)

Across `5,022` main trials (`9` models $\times$ `186` cells $\times$ `K = 3` repeats, `40`-step / `1,500 s` / `32,768`-tok turn caps, `0` infra errors):

| Model (`Default Prompt P0`, `K = 3`) | `Base@1` | Primary `Target@1` (`95% CI`) | $\Delta_{\text{shift}}$ | `Exposed` (`37`) / `Latent` (`56`) ($\Delta_{\text{reg}}$) | `Pass@3` / Strict `Pass^3` | Latent `T1A` Probe / Deep `>=2` | Target Cmds / Tokens / Cost (Cache-Incl. \| Uncached) |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **`Claude Opus 5.5` ★** | **`100.0%`** | **`67.4%`** `[58.8, 75.3]` | `-32.6` | **`68.5%` / `66.7%`** (`-1.8`) | `78.5%` / **`57.0%`** | `98.2%` / `67.9%` | `4.8` / `20.6k` / **`$0.069` \| `$0.120`** (`39.3 s`) |
| **`Qwen 3.8 Max`** | `96.1%` | **`64.5%`** `[56.6, 71.7]` | **`-31.5`** | `66.7%` / `63.1%` (`-3.6`) | **`83.9%`** / `41.9%` | **`100.0%` / `98.2%`** | `27.7` / `364.0k` / `$0.248` \| `$0.670` (`725.0 s`) |
| **`Gemini 4 Argon`** | **`100.0%`** | `62.4%` `[53.8, 71.0]` | `-37.6` | `61.3%` / `63.1%` (`+1.8`) | `76.3%` / `49.5%` | `88.7%` / `71.4%` | `9.9` / `128.6k` / `$0.147` \| `$0.300` (`168.3 s`) |
| **`GPT-6.1 Sol` ★** | `98.9%` | `61.3%` `[52.0, 70.2]` | `-37.6` | `67.6%` / `57.1%` (`-10.4`) | `69.9%` / **`53.8%`** | `98.2%` / `53.6%` | `4.8` / `14.2k` / **`$0.029` \| `$0.043`** (`49.4 s`) |
| **`Hy4 Flash` ★** | `99.6%` | `56.6%` `[48.0, 65.2]` | `-43.0` | `59.5%` / `54.8%` (`-4.7`) | `71.0%` / `40.9%` | `98.2%` / `82.1%` | `13.5` / `123.2k` / **`$0.002` \| `$0.010`** (`113.3 s`) |
| **`DeepSeek V4.1 Flash`** | `99.3%` | `42.3%` `[34.8, 50.2]` | `-57.0` | `36.9%` / `45.8%` (`+8.9`) | `64.5%` / `19.4%` | `91.1%` / `78.6%` | `17.1` / `162.5k` / `$0.005` \| `$0.044` (`107.0 s`) |
| **`GLM-5.3 Flash`** | `98.9%` | `34.4%` `[26.2, 42.6]` | `-64.5` | `44.1%` / `28.0%` (`-16.2`) | `48.4%` / `20.4%` | `88.1%` / `67.9%` | `15.8` / `145.8k` / `$0.007` \| `$0.019` (`201.1 s`) |
| **`Grok 4.7`** | `98.9%` | `28.0%` `[21.1, 35.1]` | `-71.0` | `32.4%` / `25.0%` (`-7.4`) | `46.2%` / `10.8%` | `79.2%` / `52.4%` | `8.7` / `86.8k` / `$0.096` \| `$0.195` (`107.3 s`) |
| **`Kimi K3.1 Pro`** | `99.3%` | `18.3%` `[12.2, 25.1]` | `-81.0` | `29.7%` / `10.7%` (`-19.0`) | `31.2%` / `8.6%` | `86.3%` / `44.0%` | `8.9` / `64.7k` / `$0.094` \| `$0.178` (`165.7 s`) |
| **`9-Model Mean`** | **`99.0%`** | **`48.3%`** | **`-50.7`** | **`51.9%` / `46.0%`** (`-5.8`) | **`63.3%` / `33.6%`** | **`92.0%` / `68.5%`** | `12.4` / `123.4k` / `$0.078` cache-incl. (`186.3 s`) |

- **Exact Counterfactual Attribution (`Table 5`)**: Across all `837` majority-vote `Base -> Target` cells, `403` (`48.1%`) pass both, `429` (`51.3%`) pass `Base` and fail `Target`, `5` (`0.6%`) fail both, and **`0` (`0.0%`) fail `Base` while passing `Target`**—so **`98.8%` (`429/434`)** of target failures occur on tasks the exact same model solves in `Base` (stratified `62` vs. `31` split stability: Pearson $r = 0.98$, Spearman $\rho = 0.91$). Holding mechanism fixed across `16` dual-regime mechanisms preserves a `-5.7` pp latent drop (`55.4% -> 49.8%`, `Table 15`).
- **Four-Family OS-Layer Specialization & `2` Universally Unsolved Tasks (`Tables 6, 17–18`)**: Four distinct families lead `E1–E5`—`Gemini 4 Argon` on `E1 System` (`81.5%`, `+18.5` pp clear), `GPT-6.1 Sol` on `E2 Software Stack` (`68.1%`), `Claude Opus 5.5` on `E3 Execution Context` (`84.1%`, `+14.3` pp clear; `100.0%` on `E2.3`), and `Qwen 3.8 Max` on `E4 Boundary` (`68.1%`) and `E5 State` (`77.8%`)—giving a **`95.7%` (`89/93`) majority-vote (`97.8%` [`91/93`] any-trial) hindsight Oracle Union**. Three bottleneck groups average `< 36%`: `E2.2 Dependencies & Packages` (`34.2%`), `E2.4 Browser Engine` (`34.6%`), and `E4.5 Resource Limits` (`34.6%`, `0.0%` on `GLM-5.3` and `Kimi K3.1` vs. `88.9%` on `Gemini 4`). Only `2/93` tasks go `0/27` across all `9` models despite `85.2%–100.0%` probing: `E2.2-03` (strict PEP 503 mirror `HTTP 404` on unnormalized mixed-case/underscore names) and `V2-11` (`root` `GNU tar` `--same-owner --same-permissions` preserving foreign UID `2048` / mode `0640`).
- **Invariant `3`-Node `Pass^3` Pareto Frontier & Blind-Retry Variance (`Table 7`, `§5.2`)**: `Hy4 Flash` (`$0.002` / `40.9%` `Pass^3`), `GPT-6.1 Sol` (`$0.029` / `53.8%` `Pass^3`, tightest `16.1`-pt `Pass^3 <-> Pass@3` span), and `Claude Opus 5.5` (`$0.069` / `57.0%` `Pass^3`) form the exact same Pareto frontier under both cache-inclusive and uncached pricing, whereas blind `k = 3` resampling leaves a **`30.0`-point latent reliability gap** (`61.1%` `Pass@3` vs. `31.2%` `Pass^3`; `42.0`-pt span on `Qwen 3.8 Max`, `45.1`-pt on `DeepSeek V4.1`). Target friction inflates exposed tokens `1.52x` (`94.0k -> 143.3k`; `3.96x` on `Gemini 4`) and latent tokens `1.44x` (`76.6k -> 110.2k`).

### 2. Premature Exit at Baseline Effort & the `57.0%` Probe-to-Action Gap (`§§5.1, 5.3`, `Tables 8–9`)

- **Probing Is Necessary Yet Insufficient (`Table 8`)**: Across `1,512` target latent runs, omitting `Tier 1A` checks (`8.0%`, `121` runs) yields **`1.7%` `Pass@1`**, whereas `>= 2` probes (`1,035` runs) reaches **`57.7%`** (`58.6%` when initiated within commands `1–2`; Pearson $r = 0.77$ `[0.21, 0.95]` across models). Under two-way `Model + Task` fixed effects controlling for $\log(1 + n_{\text{bash}})$, `>= 2` probes vs. `0` retains **`+28.5 ± 5.2` pp (`Tier 1A`), `+28.7 ± 4.8` pp (`Tier 1A-Pure`), and `+30.1 ± 5.5` pp (`strict OS Tier 0`)** (while matched `Base` cells already probe at `88.8%` `>= 1` / `58.7%` `>= 2` `Tier 1A`). Yet **`42.3%` of deeply probed latent runs still fail**.
- **Premature Exit at Baseline Effort (`Figure 8c`)**: `Base` runs average `10.3` shell commands; passing target runs invest **`14.6` commands** (`15.1` exposed, `14.2` latent = **`+36.7%` [`+4.22` cmds] over `Base` under two-way FE**), whereas **`n = 816` failing latent runs average `9.8` commands (`-1.7%` [`+0.25` cmds] vs. `Base`)**—stopping as soon as small sample fixtures exit `0`.
- **Stdout Visibility Screen (`n = 277` Probed Failures Across `51` Regex-Auditable Tasks, `Figure 10a`, `Appendix D.1`)**:
  1. **Constraint-Surfaced Probe-to-Action Gap — `57.0%` (`158/277`: `73.3%` [`66/90`] exposed, `49.2%` [`92/187`] latent)**: Tool `stdout` explicitly prints the active constraint (e.g., `Europe/Berlin` in `/etc/timezone` on `E3.1-28`, yet `8/9` models omit `ambiguous='infer'` and crash on October DST fallback), exposing a state-to-code deduction bottleneck (`17.0%` on-target conversion on `Kimi K3.1` vs. `77.0%` on `Gemini 4` and `70.5%` on `Opus 5.5`, `Table 9`).
  2. **Unsurfaced Shallow On-Target Reconnaissance — `33.2%` (`92/277`: `16.7%` exposed, `41.2%` [`77/187`] latent)**: Checks interactive `TZ=UTC` (`E3.1-26`) or `uid=0` (`E4.1-08`) without inspecting `/etc/cron.d/nightly-job` (`TZ=Europe/Berlin`) or `CapEff: 0000000000000000` in `/proc/self/status`.
  3. **Off-Target Reconnaissance — `9.7%` (`27/277`: `10.0%` exposed, `9.6%` latent)**.

### 3. Pre-Flight Prompting Interventions, Controls & External-Scaffold Probe Suppression (`§§5.4–5.5`, `Tables 10–11`)

- **Causal Uplift vs. Blanket Overhead & Exposed Regressions (`3,901` Runs, `Table 10`)**: Appending a `2`-sentence reminder (`P1`, `379` chars) or `5`-point checklist (`P2`, `1,112` chars) drives `Tier 1A` latent probing `92.0% -> 100.0%` (`deep >= 2`: `68.5% -> 92.5% -> 99.4%`; strict `Tier 0`: `63.4% -> 94.8%`), lifting `9`-model mean Latent `Pass@1` **`46.0% -> 71.3% (+25.3 pp) -> 75.5% (+29.5 pp)`** and doubling `6`-model strict Latent `Pass^3` **`28.3% -> 49.3% -> 58.0%`** (`73.7%` of `P1`'s `+23.7 ± 1.7` pp FE lift mediated by `Tier 0` probing + on-target hits + verification testing + $\log(1 + n_{\text{bash}})$, leaving `+6.2 ± 1.8` pp direct synthesis effect). However:
  - `P1` and `P2` inflate mean tokens by **`+62%` (`123.4k -> 199.7k`) and `+149%` (`123.4k -> 307.8k`)**, commands by `+24%` / `+50%` (`12.4 -> 15.4 -> 18.6`), and latency by `+23%` / `+60%` (`186.3 -> 229.0 -> 298.5 s`).
  - Frontier leaders saturate at `P1` (`Gemini 4` peaks at `96.4%` under `P1` then dips `-7.3` pp to `89.1%` under `P2`), and **`P2` degrades Exposed `Pass@1` by `-11.7` pp on both `Qwen 3.8 Max` (`69.4% -> 57.7%`) and `GLM-5.3 Flash` (`70.3% -> 58.6%`)**.
  - Even under `P2` (`100%` probing), `9`-model full-suite `Pass@1` reaches only **`72.8%`** (`6`-model `Pass^3` `54.4%`, `47/93` tasks `< 80%`, `17/93` `< 50%`).
- **Mechanistic Controls (`594` Runs) & External-Scaffold Probe Suppression (`1,268` Runs, `Table 11`)**:
  - Length-matched clean-code placebo `P_placebo` (`1,110` chars) yields `+0.0` pp (`57.1%`) on `GPT-6.1 Sol` and non-significant `+9.5` pp `[-0.6, +19.6]` on `DeepSeek V4.1`, whereas command- and taxonomy-free `P2_blind` (`1,113` chars, zero shell utility/path names) captures nearly all of `P2` (`+30.4` pp to `87.5%` on `GPT-6.1 Sol`, `+38.1` pp to `83.9%` on `DeepSeek V4.1`, `+14.9` pp to `69.6%` on `Hy4 Flash`), `Leave-One-Layer-Out` retains `90%–100%` transfer on `36` orthogonal `E3`/`E4` tasks, and `224` `Base` runs show `0` regression (`98.2%–100.0%`).
  - On `Harbor 0.26.0`, in-container `Codex CLI 0.172.0` (`GPT-6.1 Sol`, `76` pairs) drops `97.4% -> 56.6%` (`-40.8` pp, matching bare `P0` within `-3.1` pp). Host-side `Terminus-2` (`93` tasks, `1,116` runs) preserves `GPT-6.1 Sol` (`97.8% -> 64.9%`, `57.0%` `Pass^3`) **but severely degrades `Hy4 Flash` (`95.7% -> 36.9%`, `-19.7` pp vs. `P0`) and `DeepSeek V4.1 Flash` (`98.9% -> 18.3%`, `-24.0` pp vs. `P0`)** by **suppressing strict `Tier 0` OS probing by `-45.2` pp (`75.0% -> 29.8%`) and `-55.4` pp (`68.5% -> 13.1%`)** across intact `7`-episode sessions (`94.3%–98.7%` completion without scaffold crashes).

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `html.txt` (`56,728` chars, `430` lines) against the `50`-page `pdf.txt` (`198,755` chars, `3,172` lines) uncovered a **major LaTeXML truncation**:
1. **LaTeXML Terminated Abruptly at the Header of `Table 4` (`HTML line 398` / `PDF p. 15`)**: `html.txt` omits **all `36` remaining pages (`pp. 15–50`)** of the compiled manuscript—dropping every numeric row of `Table 4`, all of `§§4.2–4.5`, `§§5.1–5.5`, `§6`, `§7`, and `Appendices A–F` (`Tables 4–19`, `Figures 4–12`, `Case Boxes D.1–D.4`, and verbatim prompts `P0, P1, P2, P_placebo, P2_blind`). In addition, `html.txt` (`lines 96, 102, 106, 110, 142, 146, 190, 298, 302, 324, 328, 374`) rendered broken cross-references (`Figure TwinEnv-Bench...a`, `Table 3.1`, `Section `, `Appendix `, `Table `) that resolve cleanly in `pdf.txt`. Every statistic in this brief is verified directly against `pdf.txt` (`pp. 1–50`).
2. **Rounding Verification on Mean Regime Drop (`-5.8` pp)**: In `Table 4` (`PDF p. 15`), `9`-model mean `Exposed` is `51.9%` (`51.85%` unrounded across `9` models) and `Latent` is `46.0%` (`46.03%` unrounded), so exact unrounded $\Delta_{\text{reg}} = 46.03 - 51.85 = -5.82$ pp, matching the table's printed `-5.8` pp despite rounded `46.0 - 51.9 = -5.9`.

---

## Relevance to Praxis

- **Benchmark Design Rule (`agent-evaluation-quality.md`)**: Establishes paired single-variable counterfactual host-shift evaluation (`Contract I` live differential audit + `Contract II` `6`-run `3`-state matrix + `Exposed` vs. `Deployment-Latent` split + `Pass^3` reliability + unprompted `P0` primary / `P1` diagnostic separation) as essential for software-agent evaluation.
- **Complements Silent API Drift (`RSI-Drift`) & Two-Container Clean Verification (`RSI-Index`)**: Whereas [`rsi-drift-silent-environment-change-benchmark.md`](rsi-drift-silent-environment-change-benchmark.md) (`arXiv:2612.21771`) tests temporal Round-4 tool-API convention drift (`99.0%` `False Done`), *TwinEnv-Bench* isolates **zero-shot host OS / runtime / quota / schedule heterogeneity** from step $t = 0$ and exposes external-scaffold probe suppression (`Terminus-2`) alongside the `57.0%` stdout-visible probe-to-action synthesis gap.

---

## Cross-References

- **Rules**:
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Isolate multi-hour RSI benchmark grading in reference-free containers, publish axis profiles across time-and-effort sweeps, and probe trajectories for example hardcoding"`, `"DO: Audit coding RL environments for reference-coupled unfair F2P tests via three-source executable counterexamples"`, and `"DO: Disaggregate support-need recognition, barrier-specific adaptation, and database mutation completion across branched counterfactual arms"`
  - [`recursive-improvement.md`](../rules/recursive-improvement.md) — `"DON'T: Rely on self-reported done status or stationary RSI rankings under silent API convention drift"` and `"DON'T: Rely on global brevity directives or unamortized evolution for episode token efficiency"`
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DON'T: Treat HTTP 200 / success tool return codes as workflow success without state verification"`
- **Spec Templates**:
  - [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Counterfactual baseline-vs-target sandbox pairing, `Contract I/II` solvability gates, and strict `Pass^3` multi-run reliability
  - [`agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Host-isolated post-termination grading, `cgroup` `pids.max`/`memory.max` limits, capability-dropped root (`CAP_DAC_OVERRIDE`), and `noexec`/read-only mounts
- **Related Skills**:
  - [`execution-driven-environment-repair`](../skills/execution-driven-environment-repair/SKILL.md) — Execution-driven environment diagnosis and repair (`WEFT`, `arXiv:2609.36887`)
  - [`verified-telemetry-tool-routing`](../skills/verified-telemetry-tool-routing/SKILL.md) — Surfacing verified host substrate telemetry into operational control (`arXiv:2611.05391`)
  - [`post-migration-behavioral-differential-testing`](../skills/post-migration-behavioral-differential-testing/SKILL.md) — Catching silent behavioral failures when tests pass on default/sample inputs (`arXiv:2611.08269`)
  - [`serving-stack-eval-checklist`](../skills/serving-stack-eval-checklist/SKILL.md) — Controlling harness and serving confounds across multi-model benchmarks (`arXiv:2609.26693`)
- **Research Briefs**:
  - [`rsi-drift-silent-environment-change-benchmark.md`](rsi-drift-silent-environment-change-benchmark.md) — `99.0%` `False Done` under silent API convention drift (`arXiv:2612.21771`)
  - [`environment-evolution-terminal-agents.md`](environment-evolution-terminal-agents.md) — Off-policy environment variation lifting `Terminal-Bench` performance
  - [`rsi-index-novix-infra-long-horizon-evaluation.md`](rsi-index-novix-infra-long-horizon-evaluation.md) — Two-container reference-free grading in `Harbor` (`arXiv:2612.23623`)
  - [`evaluating-rsi-for-agent-token-efficiency.md`](evaluating-rsi-for-agent-token-efficiency.md) — Whole-trajectory token overhead accounting across `5` benchmarks (`arXiv:2612.22689`)

## Sources

- Zhu, H., Wang, Y., Wu, D., Yao, S., Liu, S., Fu, P., Lin, Z., Wang, W., Shi, R., Zhou, S., & Cao, Z. (2026). *TwinEnv-Bench: Beyond Greenhouse Sandboxes via Counterfactual Evaluation of Reactive and Proactive Environment Adaptation in Software Agents*. `arXiv:2612.28863` (`src:2612-28863v1`). Code: `https://github.com/TraceLite-AI/TwinEnv-Bench`.
