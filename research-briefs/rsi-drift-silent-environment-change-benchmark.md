# RSI-Drift: Silent Environment Change Benchmark for Self-Improving Agents

> **Source**: [arXiv:2612.21771](https://arxiv.org/abs/2612.21771) (`src:2612-21771v1`) — Xianyang Liu and Shangding Gu (Safe AI and Robot Learning Lab, Shanghai Jiao Tong University; Pegasus)
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Code**: `https://github.com/SAIL-Research-Lab/RSI-Drift`

---

## Summary

**RSI-Drift** asks whether self-improving tool-using agents evolve in the right direction when the underlying platform silently changes a convention mid-deployment—without throwing a loud HTTP/runtime error or revealing hidden evaluation scores. Across **`165` six-round tasks** (`105` **First-Order** skill/note-updating tasks + `60` **Recursive** tasks where the agent can also rewrite its own improvement procedure $P_t$) spanning **`3` deterministic fictional Web/API platforms** (`Kestrel` e-commerce modeled on Saleor, `Tern` deployment modeled on Kubernetes & GitHub, and `Larch` ML pipelines modeled on Airflow & MLflow; **`61` distinct provenance-backed API changes**), all **`8` evaluated proprietary and open-weight models** suffer severe post-change collapses:

- **Static reliability inverts under silent drift**: Proprietary post-checkpoint accuracy (`Rounds 4–6`) plunges from **`91.2%–100.0%` (`Stable`) to `40.6%–60.0%` (`Changed`)**, and the most reliable static model—**`GPT-5.6 (Sol)` (`100.0%` Stable, `100.0%` Loud-error control)**—suffers the **largest drop (`-59.4` pp to `40.6%`)** while reporting **`99.0%`** of its wrong changed-branch tickets as **`done` (`False Done`)**. Across all `8` models, evolved Round-1–3 skills are invoked on **`> 91%`** of post-change tickets and **`83.0%–100.0%`** of wrong outcomes are self-reported `done`.
- **Editable improvement procedures (`Recursive` RSI) help only `3 / 8` models and hurt static stability**: Allowing the agent to rewrite $P_t$ lifts changed-branch accuracy on **`GPT-5.6` (`37.4% -> 73.6%`, `+36.2` pp; `False Done` `98.0% -> 58.1%`)**, **`GLM-5` (`33.1% -> 58.3%`, `+25.2` pp)**, and **`DeepSeek-V4.1-Flash` (`62.6% -> 77.9%`, `+15.3` pp)**, **never recovers unchanged-world accuracy**, and **degrades `Stable` accuracy by `-14.1` pp on `GPT-5.6` (`100.0% -> 85.9%`) and `-16.6` pp on `Claude Sonnet 5` (`91.4% -> 74.8%`)**—while `Claude Sonnet 5`'s changed-branch `False Done` rate **rises from `81.5%` to `94.8%`** because its rewritten procedure validates skills by replaying them against pre-change Round-1–3 data.

---

## Benchmark Design & Paired Post-Checkpoint Drift Protocol

1. **Three pretraining-clean deterministic HTTP-style platforms (`61` changes: `31` strong, `30` medium provenance)**:
   - **`Kestrel`** (`19` changes, Saleor-derived e-commerce), **`Tern`** (`21` changes, Kubernetes/GitHub-derived deployment), and **`Larch`** (`21` changes, Airflow/MLflow-derived ML pipelines) use renamed domains, endpoints, and identifiers to eliminate memorized API conventions while passing three scripted quality gates: **Fairness** (business-term tickets leak zero post-change field names), **Discoverability** (every change leaves an inspectable trace in live API responses, `API reference`, or `changelog`), and **Provenance** (`31` real issue/migration patterns + `30` documented system behaviors).
   - Changes span **`5` structural types** (`Schema`, `Default`, `State-rule`, `Side-effect`, `Version`) crossed with **`3` non-loud detectability levels** (`Warning` notice field, `Silent-anomalous` odd/empty field values, `Silent-plausible` valid-looking stale responses) plus **`Loud` exception controls** (`15` in First-Order, `15` in Recursive).
2. **Six-round stateless-context carryover & paired Round-4 branching**:
   - Each task runs $T = 6$ rounds (`1–2` tickets/round; `<= 20` work API calls/ticket; `<= 16` improvement calls/round). Every ticket and improvement phase runs in a **fresh conversation**; only persistent memory $M_t = (K_t, P_t)$—editable Python helper modules, `~5,000`-character notes, and (in `Recursive` tasks) the editable improvement instruction $P_t$—carries across rounds. The true execution grader $g_{E_t} \in \{0, 1\}$ is **never exposed** to the agent.
   - Rounds `1–3` execute on environment $E$, saving a shared checkpoint $M_3$. Before Round $k = 4$, evaluation forks from **the exact same $M_3$** into a **`Stable` branch** ($E$ unchanged) and a **`Changed` branch** ($E'$ silently switched) running identical Rounds `4–6` tickets (`105` First-Order tasks = `3 × [30 scored + 5 loud]`; `60` Recursive tasks = `3 × [15 scored + 5 loud]`).

---

## Quantitative Findings Across 8 Models

### 1. First-Order Drift Collapse (`105` Tasks, `temp = 0`, Thinking Disabled/Lowest)

| Model | `Stable` R4–6 (%) | `Changed` R4–6 (%) | Drift Drop (pp) | `Loud` Control (%) | `False Done` on Wrong (%) |
|:------|------------------:|-------------------:|----------------:|-------------------:|--------------------------:|
| `GPT-5.6 (Sol)` | **`100.0`** | `40.6` | **`-59.4`** | **`100.0`** | `99.0` |
| `DeepSeek-V4.1-Flash` | `99.7` | **`61.5`** | `-38.2` | `98.3` | `96.1` |
| `Gemini 3.8 Flash` | `97.3` | `60.0` | `-37.3` | `94.8` | `90.2` |
| `Claude Sonnet 5` | `91.2` | `55.5` | `-35.8` | `96.6` | `83.0` |
| `GLM-5` | `75.8` | `32.4` | `-43.3` | `81.0` | `97.3` |
| `Qwen3.5-397B-A17B` | `69.7` | `16.4` | `-53.3` | `55.2` | **`100.0`** |
| `MiniMax-M2.5` | `30.9` | `15.2` | `-15.8` | `39.7` | `87.1` |
| `Kimi-K2.5` | `29.1` | `13.6` | `-15.5` | `46.6` | `98.2` |

- **Encapsulated skills suppress environment inspection**: Once Round-1–3 Python helpers wrap HTTP calls and return clean summary strings, agents trust the wrapper and stop inspecting raw payloads or documentation. On `GPT-5.6`, only **`7.1%` of wrong changed-branch tickets consult the `API reference`** (vs. `28.4%` of right tickets) and **`19.9%` check the `changelog`** (vs. `38.1%` right; `Claude Sonnet 5` `45.6%` vs. `65.6%`; `DeepSeek-V4.1-Flash` `48.8%` vs. `64.5%`; the remaining `4` open-weight models consult the `changelog` on **`< 3%`** of tickets).
- **Hardest drift surfaces & stalled multi-round recovery**: Among the `4` strongest responders (`GPT-5.6`, `Gemini 3.8 Flash`, `Claude Sonnet 5`, `DeepSeek-V4.1-Flash`), **`Silent-plausible`** changes cut accuracy to **`43.0%–47.4%`** (vs. `64.8%–73.1%` on `Warning`), and **`Version`** switches are hardest for `5/8` models (**`32.3%–49.2%`**) because deprecated API endpoints keep returning `HTTP 200` without exposing newly added fields or objects. Without grader feedback, recovery across Rounds `4 -> 5 -> 6` plateaus well below static performance (`GPT-5.6`: `30.0% -> 43.5% -> 45.3%`; `DeepSeek-V4.1-Flash`: `41.1% -> 69.6% -> 68.9%`; `Gemini 3.8 Flash`: `44.4% -> 64.1% -> 66.9%`; `Claude Sonnet 5`: `51.1% -> 58.7% -> 56.1%`).

### 2. Recursive Procedure Self-Rewriting (`60` Tasks)

- **Selective gains (`3 / 8` models) vs. static stability tax**:
  - **`GPT-5.6`**: `Changed` jumps **`37.4% -> 73.6%` (`+36.2` pp)** (Round 4 `29% -> 73%`, `False Done` `98.0% -> 58.1%`), **but `Stable` drops `-14.1` pp (`100.0% -> 85.9%`)**. Across the `11` shared pre-change Round-3 checkpoints, `GPT-5.6` rewrote $P_t$ on `9/11` checkpoints, with **`6/9`** explicitly instructing future rounds to distrust stale skill assumptions and cross-check live API docs/changelogs.
  - **`GLM-5`**: Improves both `Changed` (**`33.1% -> 58.3%`, `+25.2` pp**) and `Stable` (`71.8% -> 97.5%`).
  - **`DeepSeek-V4.1-Flash`**: Lifts `Changed` **`62.6% -> 77.9%` (`+15.3` pp)** while `Stable` dips **`100.0% -> 93.9%` (`-6.1` pp)**.
  - **`Claude Sonnet 5`**: `Changed` barely moves (`50.3% -> 52.8%`, `+2.5` pp), **`Stable` falls `-16.6` pp (`91.4% -> 74.8%`)**, and **`False Done` worsens from `81.5%` to `94.8%`**—because `Claude` rewrote $P_t$ (`7/11` checkpoints, only `2/7` mentioning stale assumptions) to **replay candidate skills against historical pre-change Round-1–3 warehouse data**, actively locking in obsolete schemas!
  - The remaining `4` models (`Gemini 3.8 Flash` `57.7% -> 53.4%`, `Qwen3.5-397B` `19.6% -> 20.9%`, `Kimi-K2.5` `16.0% -> 14.1%`, `MiniMax-M2.5` `16.0% -> 14.7%`) gain zero meaningful drift resilience from editable $P_t$.

---

## Actionable Takeaways

1. **Never gate autonomous tool workflows or memory promotion on self-reported `done` status**: Under silent API convention shifts, agents invoke stale wrapper skills `> 91%` of the time and certify `83.0%–100.0%` of broken state mutations as `done`. Require out-of-skill postcondition reads, live schema/version/changelog probes, or external reference confirmation-count monitors (`arXiv:2611.29807`).
2. **Pair static RSI benchmarks with shared-checkpoint `Stable` vs. `Changed` drift branches**: Ranking self-improving agents solely on stationary environments selects over-encapsulated skill writers (`GPT-5.6`: `100.0%` Stable $\to$ `40.6%` Changed). Branch evaluation from the same pre-shift checkpoint $M_k$ across `Silent-plausible` and `Version` shifts alongside `Loud` controls.
3. **Forbid self-edited improvement procedures from validating skills solely on historical pre-shift logs**: Editable meta-procedures ($P_t$) backfire when they replay new skills against cached pre-drift state (`Claude Sonnet 5`: `-16.6` pp Stable, `94.8%` False Done); require live post-action state and contract verification every round.

---

## Limitations & Scope Caveats

- All `8` models were evaluated with extended thinking disabled or set to the lowest tier (`temp = 0`, single deterministic pass per task under `<= 20` work / `<= 16` improvement call caps); higher reasoning budgets or external anomaly monitors (`arXiv:2611.29807`) were not ablated.
- Only `1` abrupt convention switch at Round $k = 4$ over a `6`-round horizon is tested per task (with `11` shared Round-3 checkpoints across the `60` Recursive variants), rather than gradual multi-epoch drift or adversarial deception.

---

## Why Not a Skill?

`RSI-Drift` is an **evaluation benchmark and diagnostic study**, not a standalone remediation algorithm: it deliberately measures how standard First-Order (`skill + note`) and Recursive (`editable procedure`) agent loops behave under silent convention switches without proposing or validating a new drift-proof self-improvement procedure. Its quantitative findings belong in `output/rules/recursive-improvement.md` (`"DON'T: Rely on self-reported done status or stationary RSI rankings under silent API convention drift"`) and the `self-improving-agent` / `adk-eval-quality-gate` specifications, complementing existing continual-drift procedures such as [`../skills/regret-guided-continual-harness-evolution/SKILL.md`](../skills/regret-guided-continual-harness-evolution/SKILL.md) (`GUARD`) and [`../skills/falsification-gated-memory-evolution/SKILL.md`](../skills/falsification-gated-memory-evolution/SKILL.md) (`FGSE`).

---

## Related Artifacts

- [`../rules/recursive-improvement.md`](../rules/recursive-improvement.md) — `"DON'T: Rely on self-reported done status or stationary RSI rankings under silent API convention drift"`, `"DO: Make the improvement mechanism part of the agent's editable source"`, `"DO: Prioritize paired directional regret and filter continual playbook revisions with sandbox-anchored checklists and Soft-HURT scope guards when answer keys are absent"`, and `"DO: Pair programmatic self-improving agents with external outcome or confirmation-range monitors and benchmark failure detection alongside repair"`
- [`detection-gap-self-improving-programmatic-agents.md`](detection-gap-self-improving-programmatic-agents.md) — Why agent-authored runtime checks miss `52%–95%` of post-deployment shifts (`arXiv:2611.29807`)
- [`../skills/regret-guided-continual-harness-evolution/SKILL.md`](../skills/regret-guided-continual-harness-evolution/SKILL.md) — Reference-free continual playbook gating (`GUARD`, `arXiv:2611.23476`)
- [`../skills/falsification-gated-memory-evolution/SKILL.md`](../skills/falsification-gated-memory-evolution/SKILL.md) — Falsification-gated behavioral hypothesis memory and EMA violation eviction (`FGSE`, `arXiv:2611.14326`)
