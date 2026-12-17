# Evaluating Recursive Self-Improvement for Agent Token Efficiency

> **Source**: [arXiv:2612.22689](https://arxiv.org/abs/2612.22689) (`src:2612-22689v1`) — Junle Li, Weijian Deng, and Hehe Fan (Zhejiang University, Tsinghua University)
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Code**: `https://github.com/junle-li/RSI-Efficiency`

---

## Summary

Most Recursive Self-Improvement (`RSI`) harness studies optimize task accuracy while letting context length, few-shot demonstrations, reflection calls, and search overhead grow unchecked. Li, Deng, and Fan adapt **`5` representative harness-RSI methods** (`GEPA-P`, `ACE`, `RRSI`, `AFlow`, and `HarnessMM`) to optimize **whole-trajectory inference token cost** under an explicit quality-preservation floor across **`5` agent benchmarks** (`IFBench`, `ALFWorld`, `HotpotQA` fullwiki, `\tau^2-Bench`, and `AppWorld`; **`2` independent seeds `S01`/`S02`**, **`60` runs** = `40` RSI searches + `20` static `H0`/`Caveman` controls, **`20,543` executed + `3,925` reused baseline episodes** with fixed executor `qwen3.8-27b` at `medium` effort and improver `gpt-6.1-sol` at `high` effort). Four empirical findings reshape token-efficiency engineering:

1. **Global brevity prompts (`Caveman`) backfire catastrophically (`+104.55%` tokens on `ALFWorld`)**: Telling an interactive agent to *"be concise"* cuts output tokens per call by **`-11.66%` (`910.54 -> 804.37` on `ALFWorld S01`)**, yet increases calls per task by **`+20.65%` (`4.49 -> 5.42`)**, explodes repeated history **input tokens per task by `+201.64%` (`4,124.48 -> 12,440.94`, `96.87%` of extra tokens)**, **more than doubles whole-trajectory cost (`+104.55%`, `8,211.96 -> 16,797.47`; `-101.81%` 2-seed saving)**, and drops accuracy (`-1.64` pp `ALFWorld`, `-6.67` pp `IFBench`, `-3.42` pp `AppWorld`).
2. **Only `3 / 15` method–benchmark pairs save test tokens without mean quality loss—and only `2` are substantial**:
   - **`AFlow` on `HotpotQA`**: **`-79.70%` tokens** (`95%` CI `[79.22, 80.17]%`, `30,218.02 -> 6,133.66` tok/task; **`99.99%` from input tokens `29,227.79 -> 5,146.30`**) with **`+0.90` pp Exact Match (`53.90% -> 54.80%`)**, achieved by omitting/capping repeated few-shot demonstrations on later `IRCoT` turns while keeping all retrieved evidence paragraphs—requiring **Depth `2–3` refinement** after **every Depth-`1` proposal failed the quality floor** (`-5.0` and `-3.0` pp).
   - **`RRSI` on `ALFWorld`**: **`-22.68%` tokens** (`95%` CI `[18.12, 27.10]%`, `8,298.03 -> 6,415.95` tok/task; **`86.25%` from output tokens `4,110.70 -> 2,487.40`**) with **`+0.91` pp success (`95.44% -> 96.35%`)** at evolution depths `24` and `26`, achieved by adding a deterministic local Python syntax preflight and instructing the LLM code checker to emit `[Decision] No` directly without prose explanations when syntax passed (`S02` checker output/call **`1,213.12 -> 84.47` tokens**).
   - **`GEPA-P` on `\tau^2-Bench`**: marginal `-1.48%` (`95%` CI `[-6.64, 9.58]%`, noisy `-6.67` / `+6.67` pp across seeds).
3. **`95x` search-cost amortization gap (`841–915` vs. `79,542–87,461` tasks)**: Counting search + selection episodes, `AFlow` on `HotpotQA` (`20.09M` / `22.20M` search tokens saving `23,904` / `24,265` tok/task) **breaks even after `841` and `915` deployed tasks** (`~220M` net tokens saved at `10,000` tasks), whereas `RRSI` on `ALFWorld` (`161.75M` / `151.36M` search tokens saving `2,034` / `1,731` tok/task) **requires `79,542` and `87,461` tasks to break even** (remaining `-134M` to `-141M` net tokens in deficit at `10,000` tasks).
4. **Action-bank routing inactivity & cheap-failure illusions**: `HarnessMM`'s learned ridge router routed **`0` Test tasks** (`100%` native fallback) in `3` qualifying policies (`ALFWorld S01`, `\tau^2-Bench S01/S02`), authored `274`–`386` unused/nearly unused action banks (`+0.51%` to `+1.19%` overhead), and crashed `\tau^2-Bench` quality (`87.93% -> 51.72%`, `86.67% -> 55.00%`) when fixed-policy reuse was forced. Meanwhile, `RRSI` on `AppWorld S01` (`Diag`) posted an apparent `15.97%` token saving (`-10.43` pp quality) where **`81.7%` (`13.05 / 15.97` pp) came from `230` cheaper joint failures** vs. only `5.56%` (`1.18` pp) on `214` jointly solved tasks.

---

## Evaluation Protocol & Whole-Trajectory Token Accounting

- **Whole-trajectory cost $C(h, x; s) = \sum_{t=1}^T (P_t + O_t)$**: Sums prompt ($P_t$) and completion ($O_t$) tokens across **every** LLM invocation inside an episode—including repeated system prompts, few-shot demonstrations, accumulated chat/action history, `HarnessMM` action-bank authoring calls, and (`\tau^2-Bench`) user-simulator/evaluator turns.
- **Three-split screened search (`<= 70` proposals/run, early stop at `k = 6` unpromoted rounds)**:
  1. *Screen* on $n = 10$ `Evolve` tasks: require $Q(c) \ge Q(p) - 2$ and $C(c) \le 1.03\, C(p)$.
  2. *Expand* on $n + m$ `Evolve` tasks (`10+70` `IFBench`, `10+90` `ALFWorld` & `HotpotQA`, `10+30` `\tau^2-Bench`, `10+50` `AppWorld`): require $Q(c) \ge Q(H_0) - 2$ and $C(c) \le 1.03\, C(p)$.
  3. *Select* on a disjoint `Selection` split (`54 / 128 / 100 / 30 / 57` tasks): pick the **minimum-token** archived finalist clearing $Q(c) \ge Q(H_0) - 2$ and $C(c) \le C(H_0)$, then freeze for held-out `Test` (`120 / 274 / 1,000 / 60 / 585` tasks).

---

## Quantitative Findings (`5` Methods × `5` Benchmarks × `2` Seeds)

| Method / Control | `IFBench` ($\Delta Q$ / Save%) | `ALFWorld` ($\Delta Q$ / Save%) | `HotpotQA` ($\Delta Q$ / Save%) | `\tau^2-Bench` ($\Delta Q$ / Save%) | `AppWorld` ($\Delta Q$ / Save%) |
|:-----------------|:------------------------------:|:-------------------------------:|:-------------------------------:|:-----------------------------------:|:-------------------------------:|
| `H0` Baseline (Quality / Tok) | `62.50%` / `2,994` | `95.44%` / `8,298` | `53.90%` / `30,218` | `80.00%` / `20,035` | `50.26%` / `45,863` |
| `Caveman` (Global Brevity) | `-6.67` pp / `+6.16%` | `-1.64` pp / **`-101.81%`** | `-0.85` pp / `-10.66%` | `+1.67` pp / `-0.74%` | `-3.42` pp / `+8.16%` |
| `GEPA-P` (Prompt Pareto) | `-2.50` pp / `+5.74%` | `-0.55` pp / `+5.65%` | `-0.45` pp / `+3.18%` | **`0.00` pp / `+1.48%`** | *`-1.71` pp / `+1.74%` (1/2 Q)* |
| `ACE` (Playbook Curation) | `+1.25` pp / `-0.54%` | *`-0.55` pp / `+1.53%` (1/2 Q)* | `-0.40` pp / `+0.60%` | `-8.33` pp / `+5.29%` | *`0.00` pp / `-1.20%` (0/2 Q)* |
| `RRSI` (Code + Prompt) | `-2.08` pp / `+6.54%` | **`+0.91` pp / `+22.68%`** | *`-0.20` pp / `+16.21%` (0/2 Q)* | *`-5.00` pp / `-2.23%` (1/2 Q)* | *`-7.26` pp / `+8.55%` (1/2 Q)* |
| `AFlow` (`IFB`, `HQA`) | `-0.42` pp / `+4.74%` | — | **`+0.90` pp / `+79.70%`** | — | — |
| `HarnessMM` (`ALF`, `TAU`, `APP`) | — | `+0.18` pp / `-0.27%` | — | `-2.50` pp / `-0.68%` | *`-0.34` pp / `-0.48%` (1/2 Q)* |

*(Note: Positive `Save%` indicates fewer total tokens per task than `H0`; italicized cells include `1/2` or `0/2` Selection-qualifying seeds evaluated diagnostically.)*

- **Why `2`-point absolute tolerances leak regressions on small Selection splits**: Because the Selection rule used a fixed `2`-task slack ($Q(c) \ge Q(H_0) - 2$) regardless of split size, `2` tasks equaled `1.56` pp on `ALFWorld` (`128` tasks) and `2.00` pp on `HotpotQA` (`100` tasks), **but `6.67` pp on `\tau^2-Bench` (`30` tasks) and `3.70` pp on `IFBench` (`54` tasks)**—admitting `ACE S01` and `RRSI S01` finalists that dropped **`-13.33` pp** on `\tau^2-Bench` Test (`85.00% -> 71.67%`).
- **Late-search waste after winner nomination**: Even in `AFlow`'s `HotpotQA` success, **`39.4%` (`S01`) and `41.6%` (`S02`)** of `Evolve` evaluation tokens were spent *after* Rounds `7` and `8` had already nominated the winning workflows.

---

## Actionable Takeaways

1. **Ban global `"be concise"` prompts on multi-turn tool/interactive harnesses**: Shortening per-call completions (`-11.66%`) triggers extra corrective turns (`+20.65%` calls) whose re-sent prompt prefixes inflate input tokens by `+201.64%` (`+104.55%` total tokens). Target **stage-specific structural redundancies** instead: cap/omit repeated few-shot demonstrations after Turn 1 (`-79.70%` tokens on `IRCoT`) and short-circuit verbose LLM checker rationales behind deterministic syntax preflights (`1,213 -> 84` checker output tokens/call, `-22.68%` total).
2. **Audit token-saving candidates on jointly solved tasks, percentage-point Selection floors, router invocation rates, and break-even volume $N_{\mathrm{break\text{-}even}}$**: Reject candidates whose savings concentrate on joint failures (`81.7%` on `AppWorld S01`), scale quality tolerances as percentage points or paired lower bounds rather than fixed `2`-count slacks, verify non-zero router substitution rates (`0` routed tasks in `3` `HarnessMM` runs), and verify expected deployment volume exceeds $C_{\mathrm{search}} / \Delta C_{\mathrm{task}}$ (`841–915` vs. `79,542–87,461` tasks).

---

## Limitations & Accounting Caveats

- All `60` runs used a single executor (`qwen3.8-27b`, `medium` effort) and improver (`gpt-6.1-sol`, `high` effort) with `2` seeds per cell; provider prompt-prefix KV caching discounts were not priced into raw $P_t + O_t$ token sums (which would narrow raw input-token dollar savings on `HotpotQA` while leaving `ALFWorld` output-token savings intact).
- One `70`-proposal search cap was enforced retrospectively (`Appendix A.5`, excluding `16.700M` post-cap tokens across `15` runs, which raises `RRSI` `ALFWorld` break-even slightly from `79,542 / 87,461` to `79,896 / 87,534` tasks), and `HarnessMM` reused the $n = 10$ screening tasks during ridge-router fitting (`Appendix B.6`).

---

## Why Not a Skill?

`arXiv:2612.22689` is a **comparative benchmark audit of `5` existing RSI algorithms** (`GEPA-P`, `ACE`, `RRSI`, `AFlow`, `HarnessMM`) showing that `12 / 15` method–benchmark pairs fail to deliver quality-preserving token reductions and that `1` of the `2` meaningful winners (`RRSI` on `ALFWorld`) requires `~80k–87k` tasks to amortize its search cost. Rather than introducing one new general-purpose token-optimization procedure, it establishes sharp negative guardrails and evaluation accounting rules that belong in [`../rules/recursive-improvement.md`](../rules/recursive-improvement.md) and [`../specs/self-improving-agent.spec.md`](../specs/self-improving-agent.spec.md).

---

## Related Artifacts

- [`../rules/recursive-improvement.md`](../rules/recursive-improvement.md) — `"DON'T: Rely on global brevity directives or unamortized evolution for episode token efficiency"` and `"DO: Truncate SFT exploration trajectories at forced-answer sufficiency plateaus and upweight halting rationales"`
- [`../rules/skill-system-design.md`](../rules/skill-system-design.md) — `"DO: Bound the search space of harness self-evolution"` and `"DO: Keep document-reconstruction anchoring active during amortized KV-cache compaction for procedural skills and pair with verbatim schemas"`
- [`../skills/regularized-harness-evolution/SKILL.md`](../skills/regularized-harness-evolution/SKILL.md) — Bounded editable-surface harness evolution (`RRSI`, `arXiv:2609.24972`)
- [`../skills/agent-working-memory-eval/SKILL.md`](../skills/agent-working-memory-eval/SKILL.md) — Object-type working-memory accounting (`Measure Before You Manage`, `arXiv:2608.31057`)
- [`../skills/prefix-preserving-context-assembly/SKILL.md`](../skills/prefix-preserving-context-assembly/SKILL.md) — Prefix-preserving context assembly (`ContextPipe`, `arXiv:2609.00749`)
