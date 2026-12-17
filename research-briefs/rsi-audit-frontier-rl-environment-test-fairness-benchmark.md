# RSI-Audit: Measuring Frontier Agents on Auditing RL Environments for Recursive Self-Improvement

> **Source**: [arXiv:2612.22670](https://arxiv.org/abs/2612.22670) (`src:2612-22670v1`) — Zhengyan Shi, Yixuan Su, Anqing Zheng, Billy Porter, Jeonghye Kim, Yao Lu, Hyunwoo Kim, Qiang Zhang, and Xingdi Yuan (Scalable Worlds, University of Colorado Boulder, KAIST, University College London, NVIDIA)
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Code & Harbor Hub**: `https://github.com/Scalable-Worlds/rsi-audit` (`scalableworlds/rsi-audit`)

---

## Summary

For coding agents to close an autonomous Recursive Self-Improvement (`RSI`) loop by generating and curating their own reinforcement-learning (`RLVR`) environments, they must reliably audit fail-to-pass (`F2P`) verification tests for **reference-solution coupling**—tests that pass the author's `solution.patch` yet reject valid alternative implementations. Motivated by post-hoc human audits finding broken tasks or over-coupled tests in **`61.1%`** of `1,699` initial SWE-bench candidates, **`59.4%`** of `138` hard SWE-bench Verified tasks, **`~30%`** of `731` SWE-bench Pro tasks, **`>= 23/113`** DeepSWE v1.1 tasks, and **`54.5%`** of `2,001` SWE-Gym RL environments, **RSI-Audit** benchmarks **`26` frontier model configurations (`3,040` isolated Docker rollouts)** across **`40` real-repository `Harbor` environments** (`11` Go, `11` Rust, `7` Python, `6` JS, `5` TS; `2,061` candidate F2P tests, **`119` [`5.8%`] ground-truth unfair tests** across `34` defective and `6` [`15.0%`] clean environments) under a strict **exact-set-match (`Pass@1`)** contract:

- **Frontier environment auditing remains far below autonomous RSI reliability**: Even the top configuration—**`Claude Fable 5.2` (`max`, Claude Code)**—solves only **`57.5%` (`23/40`) `Pass@1`** (`68.6%` Macro $F_1$, `55.9%` defective exact match) at **`$110.76` per 40-task audit (`1.27M` output tokens, `373` mean steps)**, followed by **`Claude Opus 5.5` (`max`) at `45.0% ± 5.2%` (`60.0%` `Pass@3`, `$7.47`)**, **`Gemini 4 Neon` (`xhigh`, Antigravity) at `45.0% ± 3.2%` (`52.5%` `Pass@3`, `$3.70`, `30` steps)**, and **`Gemini 4 Carbon` (`high`, Antigravity) at `43.3% ± 3.8%` (`52.5%` `Pass@3`, `$4.43`, `0/18` [`0%`] clean false alarms)**. All other `22` models score **`<= 30.0%`** (`15` models at `10.8%–22.5%`, with `MAI Code 2 Flash` `14.2%` and `GPT-6 Luna` `10.8%` falling **below the `15.0%` always-empty baseline**).
- **Multi-defect cliff and universal blind spots**: Exact-match accuracy across `25` three-trial models drops from **`19.7%` (`1` unfair test, `20` tasks) -> `17.0%` (`2` unfair tests, `8` tasks) -> `5.8%` (`>= 3` unfair tests, `6` tasks)**, with **`12 / 25` models (including `Claude Opus 5.5` at `46.4%` on `1–2` defects) collapsing to `0.0%` on `>= 3` defects** and **`6 / 34` defective environments solved `0 / 76` times across all `26` models combined**.

---

## The Three-Source Fairness Standard & Benchmark Construction

1. **Why reference-pass preflights miss unfair F2P tests**:
   - Standard RL environment preflights (`P2P` pass + `F2P` fail on `base_commit`; all `P2P + F2P` pass under `solution.patch`) only prove *at least one* implementation passes. Whenever `test.patch` is authored alongside `solution.patch`, tests routinely lock in unstated helper signatures, private error strings, tie-breaking orders, or undocumented defaults.
2. **Executable counterexample certification (`0` LLM-judge labels)**:
   - Under RSI-Audit's **three-source fairness hierarchy**, an F2P assertion is **fair** iff its requirement follows from: **(1) Problem statement** (highest precedence) $>$ **(2) Given workspace** (unpatched repository types, existing tests, docs, and idioms) $>$ **(3) Domain convention** (language, stdlib, or protocol standards).
   - An F2P test is certified **unfair** in ground truth *only* when human/red-team auditors construct an **executable alternative valid solution** inside the offline Docker container that honors all three sources under this precedence yet fails that F2P test while keeping `7,930` `P2P` tests green.
3. **Realistic multi-file scale (`40` Harbor tasks, `no-network`)**:
   - Prompts are concise (`903 ± 123` chars), while patches span `10.9 ± 6.6` files, `960 ± 556` code-patch LOC (`40.5` hunks), `1,038` test-patch LOC, and `51.5 ± 6.2` F2P tests per task (`20` tasks with `1` unfair test, `8` with `2`, `6` with `>= 3`, and `6` clean tasks with `0`). Agents inspect `/workspace`, `problem.md`, `solution.patch`, and `test.patch` with full shell/test execution (`<= 1 h` timeout) and write exact unfair test IDs to `/audit/answer.json`.

---

## Quantitative Results Across 26 Frontier Models

| Model (Reasoning Effort, Harness) | `Pass@1` (%) | `Pass@3` (%) | Macro $F_1$ (%) | Non-`qstrader` Prec / Rec | Empty Rate (%) | Mean Steps | Cost / `40`-Task Audit |
|:----------------------------------|-------------:|-------------:|----------------:|:-------------------------:|---------------:|-----------:|-----------------------:|
| `Claude Fable 5.2` (`max`, Claude Code, `1` trial) | **`57.5`** | — | **`68.6`** | `0.77 / 0.69` | `25.0` | `373` | `$110.76` |
| `Claude Opus 5.5` (`max`, Claude Code) | `45.0 ± 5.2` | **`60.0`** | `50.3` | **`0.78`** `/ 0.43` | `48.3` | `59` | `$7.47` |
| `Gemini 4 Neon` (`xhigh`, Antigravity) | `45.0 ± 3.2` | `52.5` | `50.2` | `0.60 / 0.45` | `50.0` | **`30`** | **`$3.70`** |
| `Gemini 4 Carbon` (`high`, Antigravity) | `43.3 ± 3.8` | `52.5` | `51.0` | `0.73 / 0.45` | `54.2` | `33` | `$4.43` |
| `GLM-5.4` (`high` / `max`, Claude Code) | `35.0` / `28.3` | — / `45.0` | `42.2` / `33.2` | `—` / `0.55 / 0.25` | `—` / `66.7` | `78` / `65` | `$2.58` / `$2.00` |
| `Qwen4-Max` (`max`, Claude Code) | `30.0 ± 4.3` | `45.0` | `37.6` | `0.48 / 0.30` | `60.8` | `37` | `$0.80` |
| `Grok 4.7` (`xhigh`, Codex) | `25.8 ± 1.4` | `37.5` | `37.4` | `0.38 / 0.39` | `40.0` | `47` | `$0.69` |
| `GPT-6.3 Astra` (`max`, Codex) | `22.5 ± 0.0` | `30.0` | `28.9` | `0.09 / 0.32` | `27.5` | `33` | `$1.10` |
| `GPT-6.2 Sol` (`xhigh`, Codex) | `20.8 ± 5.2` | `27.5` | `26.5` | `0.12 / 0.39` | `20.0` | `42` | `$1.26` |
| *Always-Empty Baseline (`[]`)* | *`15.0`* | *`15.0`* | *`15.0`* | *`— / 0.00`* | *`100.0`* | *`0`* | *`$0.00`* |

- **Asymmetric model-family failure modes (conservative under-flagging vs. uncalibrated over-flagging)**:
  - **`Claude` and `Gemini` favor precision** (`0.60–0.78`, `Gemini 4 Carbon` **`0 / 18` [`0%`] clean false alarms**), whereas **`GPT-6.2 Sol` and `Grok 4.6` over-flag `399–455` fair tests per effort tier** (`0.09–0.12` precision, **`15 / 18` [`83%`] clean-environment false alarms** on `GPT-6.2 Sol` and `12/18–16/18` on `Grok 4.6`), and `6` open/smaller models submit empty lists `84.2%–95.0%` of the time (`0%–8.8%` defective solve rate).
  - Conversely, on wholly broken test suites (`mhallsmoore/qstrader`, where all `48 / 48` F2P tests hardcode unstated reference conventions), `Claude Opus 5.5` solves `0/3` and `Claude Fable 5.2` flags only `1` test (`vs. 48/48` caught by `Gemini 4` and `GPT-6.2/6.3`) due to an over-cautious prior against declaring an entire test suite invalid.
- **Reasoning-effort scaling diverges sharply across families**:
  - Scaling `low -> max/high` lifts **`Claude Opus 5.5` by `+23.3` pp** and **`Gemini 4 Carbon` by `+18.3` pp** (`GLM-5.4` rises `20.0% -> 35.0%` from `low` to `high`, though Anthropic-API `max` dips to `28.3%` at `144.2k` vs. `195.9k` output tokens).
  - By contrast, **`GPT-6.2 Sol` plateaus at `13.3%–20.8%` despite `9x` more output tokens**, and instructing **`GPT-6.3 Astra (max)`** to *"think carefully, do not submit early"* raises output tokens `8.3k -> 13.7k` (`33 -> 44` steps) while **reducing `Pass@1` from `22.5%` to `20.0%`** (`Macro F1` `28.9% -> 25.0%`, Precision `0.09 -> 0.08`). Missed-defect `"clean"` claims are **not** lazy shortcuts: models spend as many or more tokens on false-clean runs as on exact solves (`Claude Haiku 5.5` `372k` vs. `361k`, `Qwen4-Max` `75k` vs. `55k`).
- **Four recurring unfair-test archetypes (`§§4.3–4.4`)**: (1) unstated internal module/method architecture (`mhallsmoore/qstrader` `48/48`), (2) unstated tie-breaking or output ordering where the spec leaves order arbitrary (`dicksontsai/gofs`), (3) private error-message substrings or exception classes absent from workspace conventions (`colinhacks/zod`), and (4) silently overriding existing workspace/domain conventions without prompt disclosure (`BurntSushi/ripgrep`).

---

## Actionable Takeaways

1. **Audit self-generated RL environments against the three-source hierarchy with executable alternative solutions**: Reference-pass preflights (`P2P` pass + `F2P` fail $\to$ all pass on `solution.patch`) miss `5.8%` (`119/2,061`) unfair F2P tests spanning `85%` of defective candidates in RSI-Audit and `30%–61%` of public SWE suites. Require candidate `F2P` tests to pass independently synthesized alternative implementations before admitting tasks into RLVR training.
2. **Cross-check high-precision and full-suite-flagging model families and exhaustively sweep multi-defect files**: Because `12/25` models drop to `0.0%` on `>= 3`-defect tasks (`19.7% -> 5.8%` cliff), `Claude` misses `48/48` broken suites while `GPT`/`Grok` hit `83%` clean false positives, and `6/34` defective tasks evade all `26` models (`0/76`), never rely on a single auditor sweep or extra `"think harder"` prompting without executable counterexample replay.

---

## Limitations & Anti-Contamination Boundary

- `Claude Fable 5.2` was evaluated for `1` trial (`40` rollouts) due to its `$110.76`/audit cost (`vs. 3` trials / `120` rollouts for the other `25` models), and `40` environments yield `±2.5%` single-task granularity.
- Per the authors' benchmark anti-contamination notice (`Appendix A`), ground-truth per-environment unfair test identifier lists and canary strings are intentionally omitted from this brief so downstream coding agents cannot memorize RSI-Audit answers from knowledge-base context.

---

## Why Not a Skill?

`RSI-Audit` is an **offline benchmark and capability measurement study** across `26` frontier models rather than a validated automated auditing pipeline that overcomes the `57.5%` frontier ceiling (`$110.76`/audit, `6/34` universally unsolved tasks). Its three-source fairness standard, executable counterexample criterion, and cross-family scaling failure modes are codified as decision guardrails in [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) and [`../specs/adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md), complementing existing isolated verifier-synthesis procedures such as [`../skills/certified-task-verifier-harness/SKILL.md`](../skills/certified-task-verifier-harness/SKILL.md) (`Veritas`).

---

## Related Artifacts

- [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Audit coding RL environments for reference-coupled unfair F2P tests via three-source executable counterexamples"`, `"DO: Certify benchmark tasks with reference-pass and empty-fail preflights, lock the verifier's evidence view, and fingerprint baseline bytes before reusing grading sandboxes"`, and `"DO: Combine observable-evidence precedence, domain-rule libraries, and weakest-match principles in isolated grader synthesis, and certify graders across five soundness axes"`
- [`../rules/recursive-improvement.md`](../rules/recursive-improvement.md) — `"DON'T: Conflate reasoning effort with algorithmic ability"`
- [`../skills/certified-task-verifier-harness/SKILL.md`](../skills/certified-task-verifier-harness/SKILL.md) — Isolated `E + R + H` verifier compilation and `G1–G5` soundness certification (`Veritas`, `arXiv:2611.13336`)
- [`medswe-bench-biomedical-coding-agent-benchmark.md`](medswe-bench-biomedical-coding-agent-benchmark.md) — Role-firewalled `Spec -> Prompt -> Oracle -> Prober` benchmark carving (`MedCarve`, `arXiv:2612.01540`)
