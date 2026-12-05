---
name: verifier-ranked-repair-cross-task-memory
description: >
  Direct iterative generate-verify-repair and multi-stage optimization loops via a
  deterministic controller that promotes candidates strictly on lexicographic native-verifier
  progress, bounds non-improving exploration and triggers isolated workspace restarts on
  stagnation, shares post-verification sanitized records across concurrent tasks with
  same-task exclusion, and logs content digests for model-free audit replay.
source: "arXiv:2611.37679"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Verifier-Ranked Iterative Repair with Same-Task-Excluded Cross-Task Memory

## When to Use

Use this procedure when orchestrating multi-turn LLM generation, debugging, or multi-objective optimization campaigns across a batch of related executable tasks—spanning **hardware RTL/Verilog generation and physical implementation**, **GPU/CUDA/Triton kernel tuning**, **compiler pass or SQL rewrite optimization**, **multi-file repository repair suites**, and **formal/simulation-backed CAD or solver synthesis**—where:
- Single-line edits can silently regress previously working behavior without triggering syntax errors, making binary pass/fail predicates too coarse for partial progress and model self-assessment unreliable as an acceptance signal.
- Multiple related tasks (`<= 6` concurrent workers in `ChipArc`) share interface conventions, harness quirks, or recurring failure modes, so verified diagnostic outcomes—especially **failed repair attempts**—can prevent sibling tasks from repeating dead ends if task-specific paths and hidden test material are stripped.
- High-stakes downstream stages require **content-addressed, model-free offline replay** of every incumbent promotion and tiered cost-ordered verification (screening cheap lint/simulation checks before bounded formal proofs and expensive physical or performance measurements).

**Do NOT use when:**
- No executable compiler, simulator, test harness, or formal checker exists to compute an objective partial-progress tuple $r_q(c)$: use AST-grounded tool contract alignment ([`tool-implementation-grounded-skill-revision`](../tool-implementation-grounded-skill-revision/SKILL.md)) or `Turn-0` checklist + `Soft-HURT` gating ([`regret-guided-continual-harness-evolution`](../regret-guided-continual-harness-evolution/SKILL.md)) instead.
- You are evolving persistent cross-episode behavioral rules for partially observable web or API agents where single-episode pass bits overgeneralize across task boundaries: use active four-family counterfactual probing in [`falsification-gated-memory-evolution`](../falsification-gated-memory-evolution/SKILL.md).
- You are running multi-round offline API skill distillation from sparse binary pass/fail scripts without partial-progress metrics: use [`anti-leakage-sparse-feedback-memory-distillation`](../anti-leakage-sparse-feedback-memory-distillation/SKILL.md) to separate silent contradictions from terminal tracebacks and serve pitfalls on demand.
- Verifier invocations are near-free while LLM input tokens dominate total cost on small task budgets: prepending an uncompacted cross-task memory index (`~2/3` of `~45k` repair prompt tokens/call in `ChipArc`) inflates model spend (`4.3x` on `DeepSeek V3.2` `ChipBench`, `$0.16` vs. `$0.04`/pass) unless the index is compacted or gated.

## Core Insight

Letting an LLM choose which candidate code edit to build upon next allows regressing edits to overwrite partially working solutions (`ACE-RTL` builds on its latest candidate), while binary pass/fail controllers (`HORIZON`) discard intermediate structural progress and single-task memories (`KernelArc`) either fail to transfer across tasks or leak same-task retry/testbench state.

In `ChipArc` (`arXiv:2611.37679`), separating **creative, non-authoritative LLM proposals** from an **authoritative deterministic controller** yields consistent gains across functional repair and physical silicon optimization:
1. **Strict lexicographic verifier-rank monotonicity (`Tables I–II, IV`)**: On the `92`-task `CVDP v1.1.0` non-commercial agentic RTL benchmark (`Kimi K3`, `n = 3` campaigns; `89, 89, 88` solved), `ChipArc` solved **`88.7 ± 0.6` tasks** (rounded to `89/92` in the abstract) at the **lowest total spend (`$105.8`) and cost per pass (`$1.19`/pass; `$1.2 ± 0.2` in `Table I`)** with `5.3 ± 0.7` verifier evals/pass (`468.7` mean evals, `~6` model calls/pass), significantly beating serial `ACE-RTL` (`83.3 ± 1.5`, `$125.7` total, `$1.5 ± 0.2`/pass, `5.0 ± 0.6` evals/pass, `~13` model calls/pass; `+5.3` tasks, 95% CI `[1.0, 10.0]`, sign test $p = 0.012$) and `MAGE` (`80.7 ± 4.2`, `$115.6` total, `$1.4 ± 0.0`/pass, `14.4 ± 1.2` evals/pass [`1,164` evals], `~15` model calls/pass; `+8.0` tasks, 95% CI `[4.0, 12.7]`, $p < 0.001$). Even restricted to a single repair trail (`TI-only`, `Table IV`), rank-monotonic rollback beat `ACE-RTL` (`85.0 ± 1.7` vs. `83.3 ± 1.5`; `27/33` vs. `24/33` on matched `frozen-33` at `$0.9` vs. `$1.3`/pass and `4.4` vs. `4.9` evals/pass). On `ChipBench` (`43` verifier-valid tasks, `Table II`), `ChipArc` led both `Kimi K3` (**`38.3 ± 0.6`** vs. `34.3 ± 1.5` `ACE-RTL` and `27.0 ± 1.0` `MAGE`, `$0.8` vs. `$0.7`/pass) and `DeepSeek V3.2` (**`33.7 ± 1.2`** vs. `29.3 ± 2.3` `ACE-RTL`), and scaled on single runs (`Table V`) to **`286/302` (`$1.04`/pass, `4.6` evals/pass)** on non-agentic `CVDP` and **`73/75` (`$1.74`/pass, `4.6` evals/pass)** on repository-scale `CVDP` agentic-heavy (`median 52` RTL files, `~17K` lines) when paired with a `6`-step read-only LLM evidence investigator.
2. **Isolated stagnation restart (`TR`) beats extended single-trail repair (`Long-TI`) (`Table III`)**: Under an identical nominal `TI + TR` budget on `frozen-33`, starting a fresh workspace and best-of-5 generation after `10` stagnant rounds solved **`12 of 18` stalled `TI` cases (`31.0 ± 1.0` final)** versus **`5 of 18` for `Long-TI` (`28.7 ± 1.5` final; `$2.8` vs. `$3.2`/pass)**, winning `8` vs. `1` discordant cases (exact McNemar $p = 0.039$) because `TR`-only wins rewrote **`70%–175%`** of the flawed `TI` incumbent's lines.
3. **Same-task-excluded cross-task memory ($\mathcal{M}_{-q}$) & formal/testbench limits (`Tables III, VI–IX`)**: On `frozen-33` (`n = 3`), post-verification Global Memory (`GM`, `139–304` records/campaign) lifted repairs from **`27.7 ± 1.2` to `31.0 ± 1.0` (`+3.3` tasks, `+11.9%` relative [`~12%` in abstract] / `+10.0` pp, 95% CI `[1.0, 6.3]`, sign test $p = 0.031`; single post-hoc run `32/33` -> `91/92`)** and cut verifier invocations **`22.7%` (`324.3 ± 34.1 -> 250.7 ± 23.7`; `11.7 ± 1.1 -> 8.1 ± 0.8` evals/pass)**, with **`34 of 56` (`60.7%`) cited records describing non-improving attempts**. Extending the identical rank controller through synthesis (`T2`), fail-closed `SymbiYosys BMC` (`T1F`), and `OpenROAD` place-and-route (`T3–T5`) on `GCD 0007` (`119` sessions, `1,492` evals, `$55`) cut mapped area **`67.6%`** (`6,867.1 -> 2,223.2 µm²`), latency **`74.0%`** (`229 -> 59.6` cycles/txn), die area **`66.2%`**, energy/txn **`83.4%`** (`0.785 -> 0.130 nJ`), and achieved clock period **`92.8%`** (`20.35 -> 1.47 ns`, `~680 MHz`), while `T1F` caught a `12`-step `1`-cycle start-pulse drop missed by simulation, and bounded formal + `40`-seed + mutation audits uncovered **`31/448` (`+ 3/23` second-run) `CVDP` and `1/39` `ChipBench` official-test-passing designs that were functionally wrong** (`74%` `CVDP` vs. `93%` `ChipBench` mutant rejection; `25/34` confirmed `CVDP` counterexample tests [`22/31` main-448 in abstract + `3/3` second-run]).

## Step-by-Step Procedure

### Step 1: Define the Deterministic Lexicographic Verifier Rank $r_q(c)$ and Fence Evaluator Assets

Before invoking any LLM on task $q$:
1. **Isolate private evaluator assets strictly outside agent visibility**: Keep hidden reference modules, private testbench source code, Docker/pytest harness internals, and golden patches inside the deterministic controller (`"DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md)). Expose only public specifications $S_q$, declared editable paths $P_q$, candidate code, and size-bounded, source-tagged verifier diagnostics (compiler errors, test pass/fail counts, bounded mismatch windows).
2. **Pre-validate the task verifier**: Verify that any reference implementation passes and a broken/empty candidate fails (`ChipArc`'s pre-run check on `45` `ChipBench` tasks caught `1` reference–checker disagreement and `1` testbench syntax error before spending rollouts, and later exposed `6` `CVDP` harnesses that could never fail).
3. **Map raw verifier output $V_q(c)$ to a task-local lexicographic tuple $r_q(c)$**: Compare tuples left-to-right with **zero weight on LLM self-confidence or code length**:
   - *Coordinate 1 (Execution stage)*: `infrastructure_error < timeout < compile_fail < elaboration_fail < harness_fail < invalid_runtime_value < assertion_fail < pass`.
   - *Coordinate 2 (Functional progress)*: Higher fraction of passing tests/samples, fewer failed milestones/mismatches/services, or later cycle/step index of first mismatch.
   - *Coordinate 3 (Quantitative / physical objective, once functional & formal gates pass)*: Smaller numerical error, or strictly better multi-objective rank (e.g., mapped area and `cycles_per_txn * pre_layout_delay`).

### Step 2: Seed Incumbent $c_0^*$ and Run Strict Rank-Monotonic Repair with Bounded Exploratory Branches

1. **Seed initial repair trail `TI` via best-of-$K$ drafts ($K = 5$)**: Have the `Generator Agent` emit up to `5` independent complete files or exact-unique span replacements. Verify all `5` independently; if none passes outright, set the highest-ranked candidate (tie-breaking to earliest draft) as initial incumbent $c_0^*$ and discard generator chat history and losing drafts. (For large `50+`-file repositories without declared edit paths, run a bounded `<= 6`-step read-only `Investigator` over logs/waveforms/mismatches first to extract compact evidence for the `Repair Agent`.)
2. **Enforce pre-verification workspace hygiene and structured `focus` outputs**: Each `Repair Agent` turn receives `(c_t^*, bounded verifier evidence, accept/revert history, local accepted-candidate memory, bounded chat history, and other-task GM index)` and must emit a structured `focus` (`failure`, `hypothesis`, `evidence`, `strategy`, `expected_effects`, `abandonment_conditions`), a `continue` or `rollback` request, and candidate edits $\tilde{c}_t$. Reject malformed responses, undeclared file paths outside $P_q$, or non-unique span edits *before* invoking the verifier.
3. **Promote strictly on $r_q(\tilde{c}_t) > r_q(c_t^*)$ (`Equation 1`)**:
   - If $r_q(\tilde{c}_t) > r_q(c_t^*)$, promote $c_{t+1}^* \leftarrow \tilde{c}_t$ (terminating immediately if functional pass is the sole goal).
   - Otherwise, keep $c_{t+1}^* \leftarrow c_t^*$. Allow a temporary exploratory branch from a reverted $\tilde{c}_t$ **only** if $\tilde{c}_t$ compiles without timeout, preserves all previously passing tests (or does not increase mismatches), and either the agent requests continuation or deterministic checks show progress on the targeted failure—hard-capping every branch at **`depth <= 3` and `<= 6` repair rounds**, and never replacing $c_t^*$ unless a descendant strictly beats $r_q(c_t^*)$.

### Step 3: Trigger an Isolated Fresh Restart (`TR`) Upon Stagnation

1. Cap `TI` with explicit round (`16–18` rounds), per-task cost, and **stagnation (`10` non-improving rounds)** limits.
2. If `TI` exhausts its cap without solving $q$, **do not spend the remaining budget extending `TI` (`Long-TI`)**: launch an isolated fresh restart trail `TR` with a clean workspace, empty conversation history, empty local memory, and a fresh best-of-5 generation pass (`TR` solves `2.4x` as many stalled tasks as `Long-TI` [`12/18` vs. `5/18`, $p = 0.039$] by escaping structurally flawed initial architectures).
3. Enforce strict isolation between `TI` and `TR`: never merge candidates across trails or leak `TI` records into `TR`. If both exhaust budget, return the highest-ranked verified incumbent $c^*$—never an unverified last-turn edit.

### Step 4: Commit Post-Verification Sanitized Records to Cross-Task Memory with Same-Task Exclusion ($\mathcal{M}_{-q}$)

Across concurrent workers solving related tasks within a single campaign (starting from an empty `GM` bound by a deterministic campaign/dataset fingerprint):
1. **Commit only after native verification with decoupled `(hypothesis, outcome)`**: Record $m_i = (f_i, a_i, \Delta_i, v_i)$ containing sanitized `focus` $f_i$, requested action $a_i$, anonymous edit summary $\Delta_i$ (**at most `4` files, `3` hunks/file, `2` lines/side**; full source/diffs stay local), and measured verifier transition $v_i$. Retain **both rank-improving and non-improving records** without labeling $f_i$ as causal truth (`60.7%` of cited records in `ChipArc` warned peers away from failed repair strategies).
2. **Scrub task-identifying and prompt-injection artifacts deterministically**: Before write-back, apply deterministic regex sanitization removing file paths, task IDs, filenames, test names, long literals, explicit `expected`/`actual` values, hidden-source references, and instruction-like text while preserving generic interface/signal identifiers.
3. **Enforce strict same-task exclusion $\mathcal{M}_{-q} = \{m_i \mid \operatorname{task}(m_i) \neq q\}$ across both `TI` and `TR`**: Present $\mathcal{M}_{-q}$ in a fixed deterministic order (recording the exact `GM` snapshot digest per turn so replay is schedule-independent; fail closed rather than silently dropping entries if the index exceeds its `1M`-character ceiling) and let the `Repair Agent` request bounded details by handle for **at most `3` records** on the next turn, keeping current $S_q$ and $V_q$ authoritative.

### Step 5: Order Multi-Tier Gates by Cost, Seal Content-Addressed Checkpoints, and Gate Persistent Promotion

1. **Cascade multi-stage verifiers from cheap screens to fail-closed formal gates to champion-only physical metrics**:
   - Screen every draft sequentially through fast lint/harness tests (`T0/T1`), cycle/latency regression (`T1R`), fast synthesis (`T2`), and pre-layout static timing (`T2S`), halting on first failure.
   - Gate promotion behind **bounded formal model checking (`T1F`)** over all legal input sequences up to `2 * worst_latency + 8` cycles against the golden baseline, treating solver **`UNKNOWN` strictly as failure** (exposing single-cycle handshake/pulse corner cases that multi-cycle simulation gaps miss).
   - Run expensive place-and-route, post-SPEF power/energy, and clock-period sweeps (`T3–T5`) **only on promoted champions**, proposing **one optimization strategy per round** so every gain traces to a single diff.
2. **Checkpoint content digests for model-free replay and strengthen passing suites**: After every transition, atomically checkpoint `(incumbent digest, baseline/edited digests, before/after r_q, cost/eval counters, local memory, and GM snapshot)`. Verify offline via a model-free, verifier-free replay checker that every promotion satisfies $r_q(\tilde{c}_t) > r_q(c_t^*)$, no branch overwrote $c_t^*$, and every `GM` view respected $\mathcal{M}_{-q}$. Audit passing artifacts via multi-seed reruns (`40` seeds) and reference/mutant `BMC` checks, converting legal-input counterexamples into regression tests, and pass any persistent cross-campaign skill, prompt, or baseline artifact update through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).

## Environment Caveats

- **Prompt-token vs. verifier-cost regime (`Kimi K3` vs. `DeepSeek V3.2`)**: Prepending the full unranked `GM` index (`139–304` records) consumes roughly **two-thirds of `ChipArc`'s `~45k` repair prompt tokens per call** (vs. `~4k` tokens/call in `ACE-RTL`), raising `frozen-33` model spend by `+22.0%` (`$70.9 -> $86.5`) while cutting native verifier runs by `-22.7%` (`324.3 -> 250.7`), while `TR` consumes `28%` (`Kimi K3`, `3/115` passes) to `46%` (`DeepSeek V3.2`, `4/101` passes) of `ChipBench` spend. When model input tokens are expensive relative to fast verifiers (`DeepSeek V3.2` `ChipBench`: `$0.16` vs. `$0.04`/pass), compact the `GM` index and trigger `TR` selectively.
- **Related-batch scope of `GM`**: Cross-task memory transfers shared interface, reset, and harness conventions within a related suite or IP family; cross-campaign reuse is blocked by campaign fingerprinting so benchmark leakage cannot accumulate across runs.
- **Manuscript verification notes (`HTML` & `PDF` cross-checked)**: Abstract rounds `n = 3` means (`88.7 ± 0.6 -> 89/92`, `38.3 ± 0.6 -> 38/43`, `34.3 ± 1.5 -> 34`, `$1.19 -> $1.2`/pass, and `Table VII`'s `-67.6% / -74.0% / -83.4%` to `68% / 74% / 83%`), reports `"about 12% more"` on `frozen-33` as the relative gain `(31.0 - 27.7) / 27.7 = +11.9%` (`+10.0` pp), and cites `22` counterexample-rejected designs out of `31/448` main-run wrong designs whereas `§VI-D`/`§VII` report `25` confirmed tests out of `34` total wrong designs (`31/448` main + `3/23` second-run = `34`; `22 + 3 = 25` confirmed tests: `14` packaged + `9` heavy + `2` open-latency); `Figure 1`'s embedded vector graphic labels the initial/restart trails `T0`/`T1` while its caption and body text call them `TI`/`TR`.

## Failure Modes

- **Building on the latest candidate without rank-monotonic rollback**: Continuing repair from a regressing edit lets a single broken state-machine or reset change cascade across subsequent turns (`ACE-RTL` loses `-5.3` tasks on `CVDP` and `-3.0` tasks on single-attempt `frozen-33` despite similar verifier budgets).
- **Spending stagnation budget on `Long-TI` instead of isolated `TR`**: Extending a stalled trajectory keeps refining a structurally dead-end module (`5/18` solved at `$3.2`/pass vs. `12/18` solved at `$2.8`/pass with fresh `TR`).
- **Allowing same-task records or unsanitized literals into shared memory**: Omitting $\operatorname{task}(m_i) \neq q$ across `TI` and `TR` leaks failed retry assumptions across restarts, while omitting regex scrubbing of paths, test names, expected/actual values, and instruction-like strings risks hidden-harness leakage or cross-task prompt injection.
- **Equating simulation pass bits with functional equivalence**: Official simulation harnesses missed **`31/448` (`6.9%`) passing `CVDP` designs** (`21/71` definite reference checks; `74%` mutant kill rate; `6` harnesses incapable of failing; `1` stopwatch failing `21/40` random seeds) and missed `GCD 0007`'s `1`-cycle start-pulse drop until `T1F` SymbiYosys `BMC` ran.

## Cross-References

- **Rules**:
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Guide iterative repair with minimal counterexample witnesses and targeted boundary probing"`, `"DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner"`, and `"DO: Pair validation-gated harness self-improvement with dense scale feedback on constructive tasks, and evolve harnesses per model rather than transferring a stronger model's harness"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DO: Certify benchmark tasks with reference-pass and empty-fail preflights, lock the verifier's evidence view, and fingerprint baseline bytes before reusing grading sandboxes"` and `"DON'T: Report formal verifier acceptance (Surface A) without syntactic specification binding (Surface B) and semantic specification fidelity (Surface C) checks"`
  - [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Anchor sparse-feedback memory distillation on evaluator verdicts and pre-inject generalized API names while serving pitfalls on demand"`
- **Spec Templates**:
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Bounded editable scope, replay/evaluation separation, and single acceptance gate
  - [`../../specs/adk-eval-quality-gate.spec.md`](../../specs/adk-eval-quality-gate.spec.md) — Verifier preflights, multi-seed determinism, and mutation/counterexample checks
  - [`../../specs/skill-library.spec.md`](../../specs/skill-library.spec.md) — Token-budgeted shared memory indexing and provenance tracking
- **Related Skills**:
  - [`counterexample-guided-repair`](../counterexample-guided-repair/SKILL.md) — Minimal FP/FN witness synthesis and post-convergence robustness probing (`A-CEGIS`, `arXiv:2609.02892`)
  - [`three-surface-verified-code-audit`](../three-surface-verified-code-audit/SKILL.md) — Auditing formal proof validity, syntactic `ensures` binding, and mutant rejection (`arXiv:2611.05590`)
  - [`anti-leakage-sparse-feedback-memory-distillation`](../anti-leakage-sparse-feedback-memory-distillation/SKILL.md) — Verdict-anchored memory distillation under binary pass/fail EDA scripting (`ZhuLong-SE`, `arXiv:2611.26912`)
  - [`cross-family-slm-ensemble-code-evolution`](../cross-family-slm-ensemble-code-evolution/SKILL.md) — Monotonically gated single-incumbent code evolution with a shared `5`-entry failure log (`DiVE`, `arXiv:2611.28420`)
  - [`sealed-replayable-agent-audit-log`](../sealed-replayable-agent-audit-log/SKILL.md) — Content-addressed capsule sealing and fail-closed offline run replay (`NovaFabric`, `arXiv:2610.34594`)

## Sources

- Wang, K., Stoffelen, B., Lopez de Aberasturi Gomez, A., Roijers, D. M., Denoyer, L., & Kundu, J. (2026). *ChipArc: Auditable Multi-Agent RTL Generation, Repair and Optimization with Verifier-Gated Memory*. `arXiv:2611.37679` (`src:2611-37679v1`).
