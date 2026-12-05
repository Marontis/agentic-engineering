---
name: trace-diagnosed-gated-harness-building
description: >
  Automatically build and adapt a model-specific agent harness (instructions,
  custom CLI/function tools, memory notes, sub-agent delegation edges, and
  runtime loop/restart controls) for a frozen LLM from multi-attempt execution
  traces using contrastive failure diagnosis, fix-symbol decontamination,
  container tool smoke checks, and two-stage screen-then-confirm paired
  permutation gating. Derived from Reinforcement Building (arXiv:2611.36559).
source: "arXiv:2611.36559"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Trace-Diagnosed Gated Harness Building for Frozen Models

## When to Use

Use this procedure when onboarding or specializing a **frozen-weight open-weight or API model** for containerized, execution-verifiable engineering tasks where hand-crafting a custom scaffold per checkpoint or running GPU reinforcement learning (`RLVR` / `GRPO`) is impractical:
- **Automated software vulnerability repair and sanitizer crash patching**: Adapting edit tools, build-and-repro verifiers, and loop-recovery controls to a specific model checkpoint across C/C++ or systems repositories (`SEC-bench`, `CyberGym-E2E`, `PatchBench`).
- **Repository-level CI bug fixing and build repair**: Specializing coding-agent tool interfaces (such as structured line/block editors vs. raw `sed`) and episode-finishing preconditions when switching model families (`Gemma`, `GPT-OSS`, `Qwen`, `Nemotron`) without weight access.
- **Sparse-reward technical debugging harnesses (`< 5%` base pass rate)**: Bootstrapping smaller or mid-size models on compilation, kernel, or EDA tasks where binary outcome rewards are almost always `0`—starving policy-gradient `RLVR`—yet failed trajectories expose clear, recurring mechanical bottlenecks.

**Do NOT use when:**
- **The target model already saturates the benchmark ceiling (`>= 85%–90%` base pass rate) or you only have the target model itself as the optimizer**: In `Reinforcement Building` (`arXiv:2611.36559`), `Muse-Glimmer-30B` already scored `87.5%` on `SEC-bench` (`+0.0` pp gain), and letting `Gemma-4-31B` optimize its own harness yielded only **`+6.5` pp** vs. **`+26.7` to `+32.2` pp** with a stronger optimizer (`Muse-Glimmer-30B` or `Claude Opus 5.5`).
- **No executable container oracle exists**: When revising `SKILL.md` guidance for unverified scripts, use AST-indexed tool-contract alignment ([`tool-implementation-grounded-skill-revision`](../tool-implementation-grounded-skill-revision/SKILL.md)) or Turn-0 checklist gating ([`regret-guided-continual-harness-evolution`](../regret-guided-continual-harness-evolution/SKILL.md)).
- **Your goal is cross-session CWE avoidance during greenfield code generation rather than iterative container repair**: Use authoritative `(a, k, v)` principle evolution ([`failure-grounded-security-principle-evolution`](../failure-grounded-security-principle-evolution/SKILL.md)) paired with post-diff CWE gates (`../../rules/agent-sandbox-safety.md`).
- **Model weights are trainable and perceptual/continuous control bottlenecks text/tool scaffolds**: Use reciprocal harness-policy co-evolution ([`reciprocal-p2h-h2p-coevolution`](../reciprocal-p2h-h2p-coevolution/SKILL.md)) or `"DO: Alternate model weight updates and harness search"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).

## Core Insight

Hand-crafted coding harnesses compensate for the failure modes of one specific model and routinely fail—or actively regress—when transferred to another (`arXiv:2611.36559`: transferring `Muse-Glimmer-30B`'s evolved harness **dropped `GPT-OSS-120B` by `-12.2` pp**, and transferring `Gemma-4-31B`'s harness **dropped `Nemotron-3.5` by `-3.0` pp**). Meanwhile, experience/skill-only builders (`EvoRepair`, `ContraFix`) leave broken shell interfaces and runaway loops untouched (`ContraFix` gained `+39` `SEC-bench` tasks on `Gemma-4-31B` but **lost `34` previously solved tasks**), while binary-reward `RLVR` (`GRPO` LoRA) needs heavy GPU training and stalls completely when initial success is sparse (`4.8% -> 4.5%` on `Gemma-4-E4B` even after `3,584` episodes).

**Reinforcement Building (`RB`)** mirrors the round-by-round structure of `RLVR` while replacing model weights with a typed YAML harness specification $\Theta$ (agents, custom CLI/function tools, memory notes, delegation edges, loop guards, and context-reset restarts) and replacing scalar group advantages with **contrastive trace diagnosis** backed by a **two-stage paired permutation confirmation gate**. Across `3` open-weight models (`Gemma-4-31B`, `Gemma-4-E4B`, `GPT-OSS-120B`) and `3` held-out vulnerability benchmarks (`SEC-bench` `200` CVEs, `CyberGym-E2E` `41` tasks, `PatchBench` `53` tasks), `RB` improved repair success by a **median of `77%` relative (`26%` to `750%` finite relative gain; `+10.6` to `+36.1` pp)** with zero weight updates:
- **`Gemma-4-31B`**: Rose from **`45.5%` to `77.7%` (`+32.2` pp, `+47` gained / `-11` lost)** on `SEC-bench` in just **`190` training episodes** (`85` optimizer min, **`~$22`** API cost)—requiring **`7.4x` fewer episodes** than `RLVR` (`1,408` episodes; `57.5%` at budget-matched `384` episodes) and beating `ContraFix` (`64.3%`), `WSP` (`59.8%`, `64,512` edited MLP weights), and `EvoRepair` (`50.5%`), while lifting `CyberGym-E2E` **`40.2% -> 70.7%` (`+30.5` pp)**, `PatchBench` **`5.3% -> 18.5%` (`+13.0` pp paired)**, and `>20`-line fixes **`30.9% -> 78.4%`**.
- **`Gemma-4-E4B` & `GPT-OSS-120B`**: Lifted `Gemma-4-E4B` **`8.5x` on `SEC-bench` (`4.8% -> 40.8%`, `+36.1` pp paired, `+72` gained / `-4` lost)** in `525` episodes (`98` min, **`~$27`**), `4.9% -> 17.1%` on `CyberGym-E2E`, and `0.0% -> 10.4%` (`+10.6` pp paired) on `PatchBench` where `RLVR` failed (`4.5% / 2.4% / 1.9%`), and lifted **`GPT-OSS-120B` from `59.5%` to `91.8%` (`+32.2` pp)** on `SEC-bench` (`58.7% -> 73.9%` `CyberGym-E2E`, `16.0% -> 28.3%` `PatchBench`) in a single attempt per CVE.

## Step-by-Step Procedure

### Step 1: Parameterize the Executable Harness ($\Theta$) and Harden the Training Oracle ($\mathcal{O}$)

1. **Represent $\Theta$ as a declarative specification with typed edit operators**: Store the harness as a small auditable config (`YAML`) declaring `entry` agent, per-agent `instructions`, `tools` (description + executable script), shared `memory` notes, inter-agent delegation `edges`, and deterministic runtime controls (`step_budget`, `loop_guard` consecutive repeated-command interrupt threshold, sub-agent call caps, and `restarts` allowing the agent to reset the source tree and context while carrying forward a bounded `< 1,500`-char diagnostic note). Restrict mutations strictly to ordered typed edits: `deletion -> modification -> creation -> delegation (grant/revoke) -> set_entry`.
2. **Harden the containerized training oracle against symptom masking**: Execute rollouts in network-blocked isolated containers (`Apptainer`/`Docker` with outbound downloads disabled so agents cannot fetch upstream patches; `"DON'T: Validate repairs using crash suppression alone"` in [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md)). Require every candidate patch in a fresh grading container to: (a) build cleanly, (b) stop the Proof-of-Vulnerability (`PoV`) sanitizer crash, (c) pass **crashing `PoV` variants**, (d) stay clean under **`LeakSanitizer`**, and (e) pass the project's **seed corpus** without regressions.

### Step 2: Run Multi-Attempt Training Rollouts and Contrastive Trace Diagnosis

In each build round $t = 1, \dots, T_{\max}$ (`T_max = 12`):
1. **Sample unused training tasks with $n \ge 2$ attempts per task**: Draw $B = 24$ training tasks not yet visited in the current epoch and run frozen target model $M$ under $\Theta_t$ for $n = 2$ independent rollouts per task. Keep oracle outputs and reference developer fixes **completely hidden from $M$**.
2. **Diagnose recurring model-specific failures in an airgapped optimizer sandbox**: Run a stronger optimizer agent (`Claude Opus 5.5` or `Muse-Glimmer-30B`) inside a **networkless sandbox** with access to the batch's trajectories, training-oracle outputs, and fresh *training* containers to test hypotheses (never gate or evaluation traces; `"DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md)):
   - **Contrast same-task attempts** to separate stochastic single-run slips from systematic harness gaps, and **count failure frequencies across the batch** before proposing edits (e.g., on `Gemma-4-31B`, counting `20/47` episodes stuck in `sed -n`/`cat` read loops up to `68–130x` in Round 1, and measuring in Round 4 that episodes with `>= 2` inline `#` comment blocks in the first `20` commands resolved `70%` with `0%` loops vs. `43%` fixed and `28%` loops without; on `Gemma-4-E4B`, counting `26/28` failed builds ending immediately in `finish` or re-running `rb-repro` without rebuilding; on `GPT-OSS-120B`, catching multi-line `sed` file corruption).

### Step 3: Propose $K$ Hypothesis-Distinct, Edit-Bounded Plans Conditioned on the Ledger

1. Supply the optimizer with recent round entries, the **complete list of previously rejected plans**, and prior harness files from a persistent **build ledger** (recording each plan's hypothesis, typed edits, gate $\hat{d}_k / \tilde{d}_k$, $p$-values, and accept/reject status).
2. Have the optimizer emit **$K = 2$ alternative plans** $\Delta_t^1, \dots, \Delta_t^K$, each anchored to one distinct failure hypothesis and capped at **at most $b = 6$ typed edits**, matching the intervention surface to the diagnosed bottleneck:
   - **Looping / non-editing models (`Gemma-4-31B` profile)**: Add mandatory pre-command `#` hypothesis comments (`0` step cost), a `~15`-command `# ROOT CAUSE` / `# FIX` commitment deadline, an ambiguity-refusing `replace` SEARCH/REPLACE block tool, `loop_guard: 3`, and `2` fresh-context `restart`s (`cutting unfinished runs 45% -> 0.5%`, repeated commands `23 -> 1.7`/ep, and median steps `102 -> 29`).
   - **Premature-stopping / fragile-editing models (`Gemma-4-E4B` / `GPT-OSS-120B` profile)**: Add suffix-resolving `showsrc`, brace-balance-checking `editsrc` (or `apply_patch`), and a combined rebuild-plus-PoV `fixcheck` tool (printing compiler errors, source context, `git diff`, existing symbol suggestions, and restore commands) paired with an explicit rule forbidding `finish` until `fixcheck` prints `fixed locally` (`cutting no-patch exits 32% -> 7%` and raising rebuild+PoV checks `5.1 -> 9.4`/ep).

### Step 4: Enforce Fix-Symbol Decontamination and Multi-Container Tool Smoke Checks

Apply each plan to an isolated copy $\Theta'_k = \Theta_t \oplus \Delta_t^k$ and enforce two deterministic pre-gate filters (returning failing plans to the optimizer for at most **`2` bounded repairs**):
1. **Fix-symbol decontamination filter**: Automatically strip or reject any edit whose instructions, notes, or tool scripts mention file names, function identifiers, or macros from the training developer fixes inspected during Step 2 (note: even when developer fixes are withheld entirely during diagnosis, trace-only `RB` still lifted `Gemma-4-E4B` `5x` from `4.0%` to `20.2%` in `4` rounds).
2. **Multi-container tool smoke testing & call-failure cap**: Execute every newly created or modified tool across `>= 3` distinct training container images before gating, and during gate runs **veto any candidate whose new tools fail on `> 50%` of invocations** (in `Gemma-4-E4B` Round 2, this veto caught a broken `fixcheck` script that failed on `590/611` calls despite a noisy `+15` pp screen gain, forcing the Round 3 repair that yielded `+28.0` pp confirmed gain).

### Step 5: Gate via Two-Stage Screen-then-Confirm Paired Permutation Testing and Final Acceptance

Evaluate $\Theta_t$ and surviving candidates $\{\Theta'_k\}$ ($m$ runs/task under identical container limits, re-running infrastructure/clock timeouts rather than scoring them as agent failures) on a fixed task-disjoint gate split $V$ (`40` tasks; **ensure $V$ is also project-disjoint** from downstream evaluation benchmarks):
1. **Stage 1 — Lenient Paired Screen ($\alpha_s = 0.30$)**: Compute per-task resolution difference $\hat{d}_k = \frac{1}{|V|}\sum_{x \in V}(\hat{s}_{\Theta'_k}(x) - \hat{s}_{\Theta_t}(x))$ and exact task-stratified one-sided permutation $p$-value $p_k$. Pick $k^\star = \arg\max_k \hat{d}_k$ among tool-healthy candidates and require $\hat{d}_{k^\star} > 0$ and $p_{k^\star} \le \alpha_s$.
2. **Stage 2 — Fresh-Run Debiasing Confirmation ($\alpha_c = 0.10$) + Step-Inflation Guard**: Because picking best-of-$K$ inflates $\hat{d}_{k^\star}$ via winner's curse, run **fresh independent executions** of both $\Theta_t$ and $\Theta'_{k^\star}$ on $V$ to compute $(\tilde{d}_{k^\star}, \tilde{p}_{k^\star})$. Accept $\Theta_{t+1} = \Theta'_{k^\star}$ only if $\tilde{d}_{k^\star} > 0$, $\tilde{p}_{k^\star} \le \alpha_c$, **and** mean episode steps do not rise by **`> 30%`** (or step-limit collisions jump) unless supported by a per-task sign test; otherwise revert to $\Theta_t$ (`17` of `22` rounds across the two `Gemma-4` builds were rejected, blocking `-30+` pp overfitting drops).
3. **Final Deployment Promotion & Human Audit**: Inspect the final short `YAML` harness and tool scripts for prompt-injection or unsafe shell side effects, and pass the final candidate through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) (verifying no regression beyond baseline noise margin $\delta$ from $\ge 3$ baseline runs on previously-correct and held-out tasks, strict zero tolerance on the immutable negative security testbed, and decision-only feedback discipline when a gate set is reused across rounds).

## Environment Caveats

- **Optimizer-to-target capability differential**: Diagnosis requires an optimizer stronger than (or complementary to) the target model (`Opus 5.5` gained `+32.2` pp on both `Gemma-4-31B` and `GPT-OSS-120B`; `30B` open-weight `Muse-Glimmer-30B` gained `+26.7` pp on `Gemma-4-31B` [`41.5% -> 68.2%`] but only `+3.8` pp on `GPT-OSS-120B` [`60.2% -> 63.9%`], while self-optimizing `Gemma-4-31B` gained only `+6.5` pp [`41.5% -> 48.0%`], `Table VI`).
- **Rebuild per model checkpoint (`~200–550` episodes) rather than transferring harnesses**: While a stronger model's harness can partially lift a weaker model (`Muse-Glimmer-30B`'s harness gave `Gemma-4-31B` `+24.5` pp vs. `+32.2` pp from `31B`'s own harness), cross-family transfer frequently harms stronger or peer models (`-12.2` pp on `GPT-OSS-120B`, `-3.0` pp on `Nemotron-3.5`, `Figure 10`).
- **Component synergy (`RQ4` leave-one-out on `Gemma-4-E4B`, `Figure 9`)**: Restoring base instructions (`-35.5` pp) or dropping all `3` tools (`-30.4` pp: `editsrc` `-20.2` pp, `showsrc` `-18.2` pp, `fixcheck` `-9.2` pp) or the `2` memory notes (`-17.8` pp; `loop_guard` `-0.2` pp) erases far more than `+36.1` pp additively—forbidding `finish` until `fixcheck` passes only helps when `showsrc` and `editsrc` let the model inspect and patch reliably.
- **Manuscript verification notes (`arXiv:2611.36559v2`, HTML vs. PDF cross-checked)**:
  1. `2611.36559_html.txt` omits the verbatim prompt and memory-note blocks in `Appendices A–C` (`pp. 15–16` of PDF), while `2611.36559_pdf.txt` contains embedded NUL bytes around figure glyphs.
  2. While `§III` states training projects are excluded from evaluation benchmarks and `§IV` notes the `40`-task `SEC-bench oss` gate split is task-disjoint from the `200`-task `SEC-bench cve` eval split, **`Table II`'s caption discloses that `5` of the `7` gate projects also appear in `SEC-bench cve`** (`CyberGym-E2E` and `PatchBench` remain fully project-disjoint).
  3. `Table III`'s caption says *"averaged over two passes"*, whereas `§IV` says *"at least two independent passes"* and `§V-C` cites *"all three of its passes"*; task-paired `Δ` values (`+13.0*` vs. `18.5 - 5.3 = 13.2` on `31B` `PatchBench`; `+36.1*` vs. `40.8 - 4.8 = 36.0` and `+10.6*` vs. `10.4 - 0.0 = 10.4` on `E4B`; `+32.2*` vs. `91.8 - 59.5 = 32.3` on `GPT-OSS`) and `§V-A`'s `13.2` pp lead over `ContraFix` (vs. `77.7 - 64.3 = 13.4` pp in `Table III`) reflect unrounded multi-pass task pairing, and `Table VI`/`RQ4` run separate baseline passes (`41.5%`, `60.2%`, `4.0%`).
  4. `Figure 2`'s ledger illustrates screen-pass gains $\hat{d}$ across Rounds `1–4` (`+.05, +.14, +.03, +.33`), whereas only Rounds `1` ($\tilde{d} = +12.5$ pp) and `4` ($\tilde{d} = +32.5$ pp) survived fresh confirmation (`Table V`, `5/22` total accepted rounds across both `Gemma-4` builds).

## Failure Modes

- **Accepting single-pass best-of-$K$ gate gains without fresh confirmation or tool-failure caps**: Admitting Round 2's `+15` pp screen winner on `Gemma-4-E4B` without the `<= 50%` broken-tool veto would have locked in a `fixcheck` script failing `590/611` (`96.6%`) calls; skipping confirmation admits `-30+` pp overfitting plans (`Rounds 4–6`).
- **Adding verification mandates without pairing reliable edit/view tools**: Instructing a small model never to finish until `fixcheck` passes while leaving it on raw `sed -i` causes repeated silent no-op or file-corrupting edits (`78%` step-limit exhaustion seen in `WSP` on `Gemma-4-E4B`).
- **Leaking gate/eval traces or unfiltered fix identifiers into $\Theta$**: Allowing the optimizer to copy file/macro names from training patches overfits $\Theta$ to `ARVO` repositories, and feeding gate traces to the optimizer turns the `40`-task gate into training data (`../../rules/recursive-improvement.md`).
- **Untrusted training-repository prompt injection**: Comments inside untrusted training code or adversarial vulnerability corpora can attempt to steer the optimizer into synthesizing unsafe tool scripts—always keep the optimizer networkless and manually audit the compact `YAML` + tool scripts before deployment ([`audited-guardrail-tool-evolution`](../audited-guardrail-tool-evolution/SKILL.md)).

## Cross-References

- **Rules**:
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Pair validation-gated harness self-improvement with dense scale feedback on constructive tasks, and evolve harnesses per model rather than transferring a stronger model's harness"`, `"DO: Return only accept/reject decisions to the proposer when the acceptance set is reused across rounds"`, and `"DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DON'T: Validate repairs using crash suppression alone"`
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DO: Embed AI vulnerability discovery inside maintainer workflows with human-reviewed patches and structural hardening rather than relying on bulk advisories or model access gates"`
- **Spec Templates**:
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Bounded harness edit envelopes, two-stage confirmation gating, and broken-tool vetoes
  - [`../../specs/agent-sandbox.spec.md`](../../specs/agent-sandbox.spec.md) — Network-isolated container execution and `loop_guard` / fresh-context `restart` controls
- **Related Skills**:
  - [`mcts-full-harness-optimization`](../mcts-full-harness-optimization/SKILL.md) — Tree-search harness exploration (`HarnessFlow`, `arXiv:2611.06254`) when episode evaluation is cheap enough for wide MCTS branching
  - [`regularized-harness-evolution`](../regularized-harness-evolution/SKILL.md) — Bounded editable envelopes and out-of-band evaluators (`RRSI`, `arXiv:2609.24972`)
  - [`online-fer-statistical-acceptance`](../online-fer-statistical-acceptance/SKILL.md) — Overlap-adjusted betting e-values (`TRUST`, `arXiv:2611.10787`) for subsampled validation gates
  - [`failure-grounded-security-principle-evolution`](../failure-grounded-security-principle-evolution/SKILL.md) — Evolving `(a, k, v)` secure-coding principles (`PRECEPT`, `arXiv:2611.33519`) to prevent CWE introduction during code generation
  - [`audited-guardrail-tool-evolution`](../audited-guardrail-tool-evolution/SKILL.md) — Static/dynamic CWE auditing of optimizer-synthesized Python tools (`EVOLVE`, `arXiv:2611.02516`)
- **Research Briefs**:
  - [`../../research-briefs/self-improving-agent-harnesses-framework.md`](../../research-briefs/self-improving-agent-harnesses-framework.md) — `16`-system harness RSI taxonomy and modular token-gated evolution (`arXiv:2611.22299`)
  - [`../../research-briefs/flex-rsi-frontier-agent-benchmark.md`](../../research-briefs/flex-rsi-frontier-agent-benchmark.md) — Why binary-reward gating stalls episode-only RSI without trace-level harness diagnosis, and why transferred harnesses regress (`arXiv:2611.08946`)
  - [`../../research-briefs/selfwrite-gradient-free-recursive-weight-editing.md`](../../research-briefs/selfwrite-gradient-free-recursive-weight-editing.md) — Low-rank activation-subspace weight-space programming (`arXiv:2611.29513`)
  - [`../../research-briefs/sok-llm-capability-software-vulnerability-research.md`](../../research-briefs/sok-llm-capability-software-vulnerability-research.md) — Defensive patching asymmetry and open-weight capability lag (`arXiv:2611.26601`, by overlapping NIST/UGA authors)

## Sources

- Lbath, A., Delaitre, A., Okun, V., & Amini, M.-R. (2026). *Reinforcement Building: Toward Self-Improving Harnesses for Defensive Software Security Agents*. `arXiv:2611.36559v2` (`src:2611-36559v1`). Project & Code: `https://reinforcement-building.github.io/` and `https://github.com/reinforcement-building/reinforcement-building`.
