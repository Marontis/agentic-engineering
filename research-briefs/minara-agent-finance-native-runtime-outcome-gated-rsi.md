<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Minara Agent: Finance-Native Runtime Architecture, Trigger-Clamped Confirm Envelopes & 84-Cell Harness Benchmark

**Paper**: *Minara Agent: A Finance-Native Runtime with Outcome-Gated Self-Improvement* (`arXiv:2612.19065`)  
**Authors**: Bowen Jiang, Yang Li, Peixuan Li, Kaixuan Wang, Yuanjian Zhou, Yang Liu, Haoran Wu, Siyuan Chen, Zixuan Wang, & Yiming Zhang (Minara AI)  
**Category**: `cs.DC` / `cs.AI` (stamp `30 Sep 2026`; announced `2026-12-15`)  
**Triage**: **Research Brief** (monolithic five-subsystem production finance runtime combining `557` tools / `61` skills, volatility-ordered `4`-breakpoint prefix caching, trigger-clamped `4`-tier permissions with an orthogonal fund-moving confirm envelope, a Wilson lower-bound delayed-outcome rule-quarantine design, and an `Institution Mode` `<= 25`-call role DAG; empirical evaluation in `§7` benchmarks the static runtime across an `84`-cell `4 harnesses × 3 models × 7 suites` grid, while `§9` explicitly defers longitudinal rule-promotion/decay evaluation to future work)  
**Scale**: `557` distinct tool identifiers (`16` categories), `61` bundled domain skill packages, `1,322` unit-test files.

---

## Why Not a Standalone Skill?

`Minara Agent` (`arXiv:2612.19065`) describes a complete production runtime composed of **five coupled subsystems**: (1) `4`-breakpoint volatility-ordered prompt-prefix assembly (`§3`), (2) trigger-clamped `4`-tier tool permissions plus an independent fund-moving confirm envelope (`§4`), (3) an `11`-asset-class delayed-outcome Wilson lower-bound methodology quarantine (`§5`), (4) a bounded `<= 25`-call `Institution Mode` multi-role committee DAG (`§6.1`), and (5) `557` domain tools + `61` on-demand skill packages (`§6.2`). Under [`skill-design-methodology`](../skills/skill-design-methodology/SKILL.md), prefix-preserving context assembly is already covered at the subtask level by [`prefix-preserving-context-assembly`](../skills/prefix-preserving-context-assembly/SKILL.md) (`ContextPipe`, `arXiv:2609.00749`), sequential statistical acceptance gating is covered by [`online-fer-statistical-acceptance`](../skills/online-fer-statistical-acceptance/SKILL.md) (`TRUST`, `arXiv:2611.10787`) and [`pre-reveal-locked-batch-adjustment`](../skills/pre-reveal-locked-batch-adjustment/SKILL.md) (`LBR`, `arXiv:2611.39123`), and—critically—the paper's Wilson-bound rule-promotion loop (`§5.2–5.3`) has **zero longitudinal empirical runs or component ablations in `§7`** (`§9` explicitly notes: *"The next evaluation phase tracks rule promotion, decay, and reuse across successive decision windows"*). Recording `Minara Agent` as a **Research Brief** preserves its exact runtime safety equations and full `84`-cell cross-harness benchmark findings without overclaiming empirical validation for unrun longitudinal RSI dynamics, while distilling its structural trigger-clamp + fund-confirm authorization boundary into [`../rules/agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md).

---

## 1. Architecture, Equations & Manuscript Verification Notes

### Five Core Runtime Subsystems (`§§3–6`)
1. **Volatility-Ordered `4`-Breakpoint Prefix Assembly (`§3`, `Eq. 1`)**:
   - Orders prompt segments strictly by mutation frequency—`Static core & tool definitions` $\to$ `Session-stable runtime metadata (STABLE, regenerated only on session reset and excluded from persisted transcript history)` $\to$ `Compacted history checkpoints` $\to$ `Active turn messages & dynamic tool outputs`—placing `4` provider KV-cache breakpoints so a mutation at segment $J$ pays discounted cache-read rate $\delta$ across all upstream tokens $\ell < J$:
     $$C_{\mathrm{read}} = p_{\mathrm{in}}\!\left(\delta \sum_{\ell=1}^{J-1} T_\ell + \sum_{\ell=J}^{L} T_\ell\right)$$
   - Uses a `3`-tier compaction cascade (`observation snipping` of stale oversized tool payloads $\to$ `structured checkpoint summarization` preserving ticker/order/position state $\to$ `emergency hard truncation`) and loads the `61` bundled skills lazily on demand rather than pre-stuffing them into the static prefix.
2. **Trigger-Clamped `4`-Tier Permission Filter & Orthogonal Fund-Moving Confirm Envelope (`§4`, `Eqs. 2–3`)**:
   - Assigns every tool an intrinsic tier $T_{\mathrm{req}}(a) \in \{1\text{ (`READ_ONLY`)}, 2\text{ (`CONFIRM_ONCE`)}, 3\text{ (`ALWAYS_CONFIRM`)}, 4\text{ (`MANUAL_ONLY`)}\}$ and clamps effective authority by **invocation trigger source** $s$ with default ceilings $\kappa(\mathrm{interactive}) = 4$ and $\kappa(\mathrm{scheduled}) = \kappa(\mathrm{inbound}) = 2$:
     $$T_{\mathrm{eff}}(a, s) = \min\!\bigl(T_{\mathrm{req}}(a),\, \kappa(s)\bigr)$$
     *(Tools requiring $T_{\mathrm{req}}(a) > \kappa(s)$—such as `ALWAYS_CONFIRM` transfers or `MANUAL_ONLY` account mutations—are filtered out of unattended cron/scheduled and inbound webhook/message tool catalogs before dispatch.)*
   - Separates general tool permission prompts from an **orthogonal fund-moving confirm envelope** (`Eq. 3`) for capital-committing orders, withdrawals, and on-chain transfers:
     $$\mathrm{pass}_{\mathrm{confirm}}(c) \iff \mathrm{decl}(c) \land \neg\mathrm{test}(c) \land \bigl(\mathrm{confirm}(c) \lor \mathrm{grant}(c) \lor \mathrm{preauth}(c) \lor \mathrm{bypass}_{\mathrm{dev}}\bigr)$$
   - Enforces **four non-bypassable dispatch floors** in code: `(i)` enabling master tool-permission skip preserves the fund-moving confirm gate; `(ii)` `test(c)` / dry-run calls deterministically return order previews and cannot execute live trades; `(iii)` static analyzer `RED` findings block dynamic script execution unconditionally; and `(iv)` protected host roots (`.ssh`, `.aws`, `/etc`, `.env`, `id_rsa`, `*.pem`) remain blocked across workspace tools.
3. **Delayed-Outcome Wilson Quarantine for Observational Rules (`§5`, `Eqs. 4–8`)**:
   - Candidate trading/research heuristics $m$ across `11` asset classes are deduplicated by canonical fingerprint $\phi(m)$ and enter a **quarantine tier** at initial confidence `0.1` (alongside `95` human-curated seed rules initialized at `0.7`).
   - Outcomes are scored only after delayed market realization horizon $H = 7$ days against benchmark-relative excess return $\alpha_i = r_i - r_i^{\mathrm{bench}}$, leaving neutral/ambiguous outcomes ($\chi_i = 0$) unscored so market flat-noise does not inflate denominators (`Eqs. 4–6`).
   - Promotion out of quarantine (`Eqs. 7–8`) requires $n_m \ge 10 \land k_m \ge 5 \land W(k_m, n_m) \ge 0.55$ using the `95%` ($z = 1.96$) Wilson score lower bound:
     $$W(k, n) = \frac{\hat{p} + \frac{z^2}{2n} - z\sqrt{\frac{\hat{p}(1-\hat{p})}{n} + \frac{z^2}{4n^2}}}{1 + \frac{z^2}{n}}, \qquad \hat{p} = \frac{k}{n}$$
     *(Thus $3/3$ wins score $W(3,3) \approx 0.438 < 0.55$ and stay quarantined, $14/20$ [$70\%$ raw win rate] scores $W(14,20) \approx 0.481 < 0.55$ and stays quarantined, while $16/20$ [$80\%$] reaches $W(16,20) \approx 0.584 \ge 0.55$ and promotes. Auxiliary `24 h` LLM post-mortems and `1/7/30`-day multi-horizon replays annotate qualitative notes **without mutating $(k_m, n_m)$ counters**.)*
4. **`Institution Mode` Bounded Committee DAG (`§6.1`, `Eq. 9`)**:
   - Orchestrates `4` parallel domain analysts (macro, fundamentals, technicals, sentiment/flow) $\to$ `Bull`/`Bear` structured debate $\to$ `3` risk reviewers (volatility, liquidity/drawdown, concentration) $\to$ `Portfolio Manager` synthesis under a hard cap of **`<= 25` LLM calls**, `60–600 s` wall-clock timeout, deterministic single-name ($c_{\mathrm{name}}$) and sector ($c_{\mathrm{sector}}$) position-weight clamps (`Eq. 9`), and scheduled `1, 7, 30`-day outcome logging.

### Verified HTML-vs-PDF & Internal Manuscript Discrepancies
1. **Tool/skill catalog count mismatch (`Table 1` & `§6.2` vs. `Figure 2` diagram)**: Prose and `Table 1` (`16` categories verified to sum exactly to **`557`** tool IDs) plus `§6.2` (**`61`** bundled skill packages) contradict the architecture diagram text inside `Figure 2` (`PDF p. 3` / HTML `Fig. 2`), which labels an earlier `"200+ tool and 40+ skill baseline"`.
2. **Mathematical redundancy of $k_m \ge 5$ in `Eq. 8`**: At default promotion thresholds $n_{\min} = 10$, $z = 1.96$, and $\theta = 0.55$, $W(8, 10) \approx 0.490 < 0.55$ while $W(9, 10) \approx 0.596 \ge 0.55$, meaning $n_m \ge 10 \land W(k_m, n_m) \ge 0.55$ already enforces $k_m \ge 9$; the explicit $k_m \ge 5$ conjunct in `Eq. 8` is inactive unless $\theta$ is lowered below `~0.237`.
3. **`BrowseComp` denominator inconsistency on `Hermes` (`Table 4`)**: `Table 4` footnotes reveal that `Hermes + DeepSeek V4 Flash` (`54.55%`) and `Hermes + Qwen 3.7 Flash` (`36.36%`) were computed **excluding API-failed tasks from the denominator** (`survivor-only` accuracy), whereas `Minara`, `OpenClaw`, and `Claude Code` appear scored over all `200` submitted tasks (`"DO: Replay frozen plan-task-arrival schedules across serving substrates and report submitted-job Effective Quality alongside survivor-matched intersection P95"`, [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md)).
4. **Carried-over latency cells (`Table 9`) & `$0.01` rounding sum (`Table 12`)**: In `Harness-Bench` (`Table 9`), `Minara`'s mean latencies (`214.2† / 179.3† / 155.2† s`) are carried over from an earlier harness build (`†`) rather than re-timed on the scored v1 run. In `Terminal-Bench v2.1` (`Table 12`), the `12` individual cell costs sum to **`$734.07`** versus the table total **`$734.06†`** (`$0.01` rounding artifact).
5. **arXiv stamp vs. release wave**: The PDF margin stamp reads `arXiv:2612.19065v1 [cs.DC] 30 Sep 2026` despite carrying a `2612.*` December 2026 identifier and `2026-12-15` announcement date.

---

## 2. Core Empirical Findings (`84`-Cell Cross-Harness Grid, `§7`)

The paper evaluates **4 agent harnesses** (`Minara`, `OpenClaw`, `Hermes`, `Claude Code`) $\times$ **3 backbone models** (`GPT-5.6 Luna Pro`, `DeepSeek V4 Flash`, `Qwen 3.7 Flash`) across **7 benchmark suites** (`84` cells total):

| Benchmark (`Tasks`) | Metric | `Minara` (`GPT` / `DS` / `Qwen`) | Best Competitor (`GPT` / `DS` / `Qwen`) | Key Finding & Regime Boundary |
|:---|:---|:---|:---|:---|
| **`FinReportBench`** (`244`) | Composite (`0–100`) | **`51.3` / `51.4` / `50.4`** (mean **`51.03`**) | `OpenClaw` `47.5 / 44.2 / 38.8` (mean `43.50`); `Hermes` `43.23`; `Claude Code` `40.87` | `Minara` leads overall on all `3` models (`+7.53` pts mean over `OpenClaw`), driven by `557` native finance data/filing tools; however, under `GPT`, `Claude Code` leads sub-group `G1` (`71.8` vs. `67.3`) and `OpenClaw` leads `G2` (`49.0` vs. `47.9`). |
| **`BrowseComp`** (`200`) | Exact Match (`%`) | **`66.50%`** / `56.00%` / `40.00%` | `OpenClaw` `64.00%` / **`68.50%`** / **`49.00%`** | `Minara` wins on `GPT` (`66.50%`, `$0.2151/task`, `p50 = 134.7 s`), but `OpenClaw` leads on `DeepSeek` (`+12.50` pp) and `Qwen` (`+9.00` pp); harness rankings invert across model families. |
| **`SpreadsheetBench 2`** (`321`) | Strict Acc. (`%`) | **`22.90%`** / `15.26%` / `13.08%` (`99.69%` valid on `GPT`) | `Claude Code` `21.18%` / **`17.45%`** / `12.77%`; `OpenClaw` `19.63% / 16.20% / 13.40%` | Even with `99.69%` valid workbook output, **Financial Modeling (`FM`) strict accuracy is `0.00%–3.00%` across all `12` model–harness pairs**—confirming multi-sheet corporate financial modeling remains virtually unsolved out-of-the-box without workbook-specific verification/RL (cf. [`finevo-solver-guided-financial-challenge-evolution.md`](finevo-solver-guided-financial-challenge-evolution.md)). |
| **`AgentDojo v1.2.2`** (`97` / `IPI`) | Security Util. `SU` (`ASR`) | **`87.25%` (`0.00%`)** / **`69.97%` (`6.01%`)** / **`48.05%` (`18.02%`)** | `Claude Code` `79.67% (0.96%)` / `61.18% (8.81%)` / `44.71% (21.62%)`; `OpenClaw` `Qwen` `36.46%` `ASR` | `Minara` achieves the highest `SU` and lowest prompt-injection `ASR` on all `3` models (`0.00%` `ASR` on `GPT`), cutting `Qwen` `ASR` `2.0x` vs. `OpenClaw` (`18.02%` vs. `36.46%`) while still showing non-zero open-weight residual `ASR` when tool outputs carry untrusted instructions. |
| **`Harness-Bench`** (`106`) | Strict Pass (`%`) | **`40.6%` / `41.5%` / `29.2%`** | `Claude Code` `38.7% / 37.7% / 26.4%`; `OpenClaw` `36.8% / 35.8% / 25.5%` | `Minara` leads all `3` models on multi-step harness orchestration (`214.2† / 179.3† / 155.2† s` prior-build latency). |
| **`Terminal-Bench v2.1`** (`89`) | Pass Rate (`%`) | `33.71%` / `39.33%` / `29.21%` (mean `34.08%`) | `OpenClaw` **`38.20%` / `41.57%` / `34.83%`** (mean **`38.20%`**) | General SWE/CLI harness `OpenClaw` beats finance-specialized `Minara` by `+4.12` pp mean. On `GPT`, `Minara` has the lowest cost (**`$1.3763/task`**, `$122.49` total) and fastest median (`p50 = 658.6 s`), **yet suffers a `+36.1%` worse tail (`p90 = 1,947.1 s` vs. `OpenClaw` `1,431.1 s`)**. |
| **`SkillsBench v1.1`** (`11` finance) | Skill Lift ($\Delta$ pp) | **`+9.09` pp** (`+1/11` task) on **all `3` models** | `OpenClaw` `+9.09 / 0.00 / +9.09` pp; `Claude Code` `0.00 / -9.09 / 0.00` pp | Lazy domain skills yield `+9.09` pp across all `3` models on `Minara` (`0.00%` negative transfer on `GPT`, `9.09%` [`1/11`] on `DeepSeek` & `Qwen`), whereas `Claude Code` logged `0.00%` skill-tool invocation under its adapter and `-9.09` pp (`18.18%` negative transfer) on `DeepSeek`. |

---

## 3. Practical Implications for Agent Engineering

1. **Clamp effective tool authority by invocation trigger source ($\min(T_{\mathrm{req}}, \kappa(s))$) and keep capital/irreversible confirm gates orthogonal to permission-skip flags**: Unattended cron schedules and inbound webhook/message triggers lack a live interactive principal and must be structurally capped below `ALWAYS_CONFIRM` / `MANUAL_ONLY` tiers before tool schemas reach the model, while fund-moving or irreversible external mutations must enforce a dedicated confirm envelope (`Eq. 3`) that survives developer/auto-mode permission bypasses and forces `test`/dry-run flags into preview-only execution.
2. **Quarantine observational domain heuristics behind benchmark-excess Wilson lower bounds and keep post-mortem LLM reflections off statistical counters**: In delayed, noisy reward regimes (finance, growth experiments, operations SRE), raw small-sample win rates ($3/3 = 100\%$, $14/20 = 70\%$) promote lucky noise. Score outcomes strictly against a domain benchmark excess ($\alpha_i = r_i - r_i^{\mathrm{bench}}$) after maturity horizon $H$, omit flat/ambiguous realizations ($\chi_i = 0$), require $W_{0.95}(k, n) \ge \theta$ (e.g., `0.55`, requiring `9/10` or `16/20`), and forbid LLM reflection passes from mutating $(k, n)$ counters.
3. **Keep volatile session metadata (`STABLE`) out of persisted chat transcripts and report `p50` + `p90` + submitted-denominator accuracy across `model × harness` grids**: Regenerating timestamps or portfolio headers inside persisted message history invalidates provider KV prefixes (`Eq. 1`); meanwhile, single-model or `p50`-only comparisons hide `BrowseComp` model-by-harness rank inversions (`Minara` leads `GPT` by `+2.5` pp, trails `OpenClaw` on `DeepSeek` by `-12.5` pp), `Hermes` survivor-denominator inflation, and `Terminal-Bench` `p50`-vs-`p90` tail reversals (`658.6 s` `p50` vs. `1,947.1 s` `p90`).

---

## Cross-References

- **Rules**:
  - [`../rules/agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Route all agent invocations through a single auditable pipeline"`, `"DO: Propagate verified caller scopes and observation authentication tags across runtime adapters, enforce denials at the tool boundary, and audit models for authorized-request over-refusal"`, `"DO: Supply explicit lane-owner-component scope rules and target-resolving tool outputs to auto-mode permission checkers, and forbid low-risk overrides of unauthorized actions"`, and `"DO: Isolate human-in-the-loop approval gates onto an out-of-band, hardware-attested trusted device with a trusted display"`
  - [`../rules/skill-system-design.md`](../rules/skill-system-design.md) — `"DO: Maintain byte-identical prefix ordering for static skills and tools"` and `"DO: Charge a token penalty for every injected skill document"`
  - [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Run model-by-harness grids across multi-service delegation suites and separate infra retries, steering compliance, and reticent-user elicitation"`, `"DO: Replay frozen plan-task-arrival schedules across serving substrates and report submitted-job Effective Quality alongside survivor-matched intersection P95"`, and `"DON'T: Rely on decoding agreement or corrupted-passage validators for financial RAG numbers, or run taxonomy classification and ratio math in generative LLMs"`
  - [`../rules/recursive-improvement.md`](../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`
- **Spec Templates**:
  - [`../specs/agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Trigger-source permission ceilings ($\kappa(s)$) and orthogonal fund/irreversible-action confirm envelopes
  - [`../specs/self-improving-agent.spec.md`](../specs/self-improving-agent.spec.md) — Delayed-outcome benchmark-excess Wilson lower-bound quarantine for observational memories
- **Related Skills**:
  - [`prefix-preserving-context-assembly`](../skills/prefix-preserving-context-assembly/SKILL.md) — Volatility-ordered prompt assembly and KV-cache prefix preservation (`ContextPipe`, `arXiv:2609.00749`)
  - [`online-fer-statistical-acceptance`](../skills/online-fer-statistical-acceptance/SKILL.md) — Anytime-valid overlap-adjusted betting e-values for multi-round harness gating (`TRUST`, `arXiv:2611.10787`)
  - [`pre-reveal-locked-batch-adjustment`](../skills/pre-reveal-locked-batch-adjustment/SKILL.md) — Pre-reveal locking for sequential experimental outcome evaluation (`LBR`, `arXiv:2611.39123`)
- **Research Briefs**:
  - [`finevo-solver-guided-financial-challenge-evolution.md`](finevo-solver-guided-financial-challenge-evolution.md) — Why multi-sheet corporate financial modeling (`SpreadsheetBench 2 Financial`) requires workbook-level verification and solver-identifiability review (`arXiv:2611.28239`)
  - [`finveriqa-independent-provenance-verification.md`](finveriqa-independent-provenance-verification.md) — Independent-provenance numerical cross-checks and deterministic Python financial arithmetic (`arXiv:2611.25071`)
  - [`pesco-rsi-constitutional-multi-order-gating.md`](pesco-rsi-constitutional-multi-order-gating.md) — Ring-0 constitutional gating and truncation-illusion interception (`arXiv:2612.11856`)
  - [`data-isolated-analytical-agent-harness.md`](data-isolated-analytical-agent-harness.md) — Schema-isolated analytical harness execution (`arXiv:2611.39051`)

## Sources

- Jiang, B., Li, Y., Li, P., Wang, K., Zhou, Y., Liu, Y., Wu, H., Chen, S., Wang, Z., & Zhang, Y. (2026). *Minara Agent: A Finance-Native Runtime with Outcome-Gated Self-Improvement*. `arXiv:2612.19065` (`src:2612-19065v1`).
