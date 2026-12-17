---
name: single-backbone-mdl-and-semantic-harness-verification
description: >-
  Gate frozen-weight agent harness and SKILL.md self-modifications on small
  operational suites via a zero-extra-rollout single-backbone cascade:
  adapter-off conditional Shannon MDL with local 6-token surprisal-spike and
  sqrt(N) regression bounds, an adapter-on calibrated semantic + AST
  verifier, and batched leave-one-hunk-out (LOHO) counterfactual pruning.
  Derived from Liu & Zhao (arXiv:2612.19209).
source: "arXiv:2612.19209"
license: "CC BY 4.0"
---

# Single-Backbone MDL and Calibrated Semantic Harness Verification

## When to Use

Use this procedure during search-time candidate screening and localization when evolving frozen-weight agent harnesses—natural-language `SKILL.md` / system prompts or executable Python orchestration wrappers ($H' = H_t \oplus \Delta H$)—against small operational evolve splits ($N \approx 14\text{--}50$ tasks) where:

- Every extra benchmark rollout is expensive (multi-turn web/RAG, conversational policy compliance, or containerized repository repair).
- Unregularized or token-cost-penalized selectors (`Greedy`, `TextGrad`, or linear $\Delta \widehat{S}_{\mathrm{ev}} - w_c \Delta C$ rules such as `RRSI`) overfit via **Regime-I information-inefficient memorization** (`M1` instance literals/PII, `M2` narrow format patches, `M3` enumerative `if-elif` bloat, `M4` high-churn regressions) **and** **Regime-II information-compact spurious shortcuts** (`M5` short, low-perplexity edits that skip confirmation turns, round prematurely, or delete unit-test / sandbox verification calls).
- A proposer bundles a genuine procedural improvement with a brittle memorized exception or shortcut clause inside one multi-hunk edit $\Delta H = (h_1, \dots, h_m)$.

Do **not** use this cascade as a substitute for an immutable negative security testbed against adversarial backdoor triggers (`BadEvolve`), or when no local open-weight causal LM (`~1.7B` parameters, `~3.5 GiB` VRAM in `bf16`/`fp16`) can run alongside the outer evolution loop. Search-time admission and ranking here produce a candidate for promotion; final persistence still defers to **"DO: Pass every self-modification through one acceptance gate"** in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).

## Core Insight

Small-sample harness overfitting spans two structurally orthogonal regimes that no single complexity metric or token-cost penalty can block simultaneously (`Proposition 1` in `arXiv:2612.19209`):

1. **Pure conditional description length catches Regime I (`M1–M4`) but is provably blind to Regime II (`M5`)**: Instance-specific entity names, customer emails, and sprawling `if-elif` lookup tables carry high conditional Shannon code length under a pretrained base LM $M_0$ (reaching `93.3%` balanced accuracy and `100.0%` `M1–M4` rejection on `Suite I` vs. `6.7%` rejection for `RRSI`). However, a `145`-byte premature integer-rounding instruction (`h_0 = 0.98` bits/byte $< h_{\mathrm{base}} = 1.43$ bits/byte, `~142` bits total) fixing $g = 2$ evolve tasks with $b = 0$ regressions yields positive net description-length savings ($\operatorname{NetMDL} = +431.3$ bits) and `0.0%` rejection under pure MDL while collapsing held-out `GSM-Symbolic P2` accuracy by `-13.34` pp (`66.67% -> 53.33%`).
2. **Penalizing inference token/call growth ($w_c > 0$) actively rewards verification-deleting `M5` shortcuts**: Generalizable cross-checking and test-repair harnesses often spend *more* trajectory calls ($\Delta C = +0.651$), whereas shortcuts that truncate reasoning or delete `sandbox_exec` / `run_repo_tests` cut trajectory cost ($\Delta C = -0.185$ to $-0.267$), causing cost-penalized selectors to rank `M5` shortcuts strictly above valid verification loops (`SWE-bench` Cross-Repo OOD crashing `50.00% -> 31.25%` with `43.75%` regression breakage).
3. **One `1.7B` base model serves both roles via LoRA adapter toggling at `0` extra task rollouts (`~28–45 ms`)**: Keeping a single `Qwen3-1.7B-Base` checkpoint resident (`3.52 GiB` `bf16`) lets `disable_adapter()` supply an uncorrupted pretraining prior $P_{M_0}$ for `MDL-Gate` (Stage I, `0` trained parameters) and `enable_adapter()` activate a calibrated `LoRA` + `6D`-telemetry semantic-and-AST head (`RSI-Verifier`, Stage II, `91.7%` `M5` rejection, `AUROC = 0.9722`) plus batched counterfactual **Leave-One-Hunk-Out (`LOHO`)** pruning (`95.8%` Top-1 bad-hunk localization).

## Procedure

### Step 1: Host One Resident Base Backbone with Toggleable Adapter State

Load a compact pretrained base causal LM $M_0$ (e.g., `Qwen3-1.7B-Base` in `bf16` on CUDA or `fp16` on Apple Silicon MPS) wrapped with a calibrated Stage-II `LoRA` adapter (`r = 16, alpha = 32, dropout = 0.05` on `q, k, v, o, up, down`) and a lightweight `6D` telemetry fusion head (`LayerNorm(d) -> Linear(d + 6 -> 256) -> SiLU -> Linear(256 -> 1)`). Keep all Stage-I information-theoretic constants fixed across tasks and agent backbones rather than tuning per benchmark:

- Excess-specificity multiplier $\kappa_{\mathrm{spec}} = 1.25$, excess penalty $\eta_{\mathrm{spec}} = 2.0$, sliding window $w = 6$ tokens, floor entropy $h_{\min} = 0.35$ bits/byte, local spike threshold $r_{\mathrm{spike}} = 1.95$.
- Effective code-length weights $\gamma_{\mathrm{add}} = 0.30$ and $\gamma_+ = 0.72$ (applied when $\Delta L_{\mathrm{file}} > 0$; `1.0` when $\Delta L_{\mathrm{file}} \le 0$).
- Finite-sample capacity budget $C_{\mathrm{mod}} = 620$ bytes clipped to $[50, 220]$ bytes/task, regression asymmetry $\beta_{\mathrm{reg}} = 2.5$, and `LOHO` drag threshold $\delta_{\mathrm{drag}} = 0.06$.

### Step 2: Run Stage I (`MDL-Gate`) with Adapter Disabled

After scoring a candidate $H' = H_t \oplus \Delta H$ on the small operational evolve set $\mathcal{D}_{\mathrm{ev}}$ ($|\mathcal{D}_{\mathrm{ev}}| = N$, yielding task scores $s_i \to s_i' \in [0, 1]$), call `disable_adapter()` and compute exact byte-normalized Shannon code lengths in a single teacher-forced forward pass (`0` extra task rollouts):

1. **Compute added-span entropy, whole-file delta, and `6`-token surprisal spikes**:
   - Sum negative log-probabilities over added diff tokens $\mathcal{T}_{\mathrm{add}}$ ($B_{\mathrm{add}}$ UTF-8 bytes): $L_{\mathrm{add}}(\Delta H) = \sum_{k \in \mathcal{T}_{\mathrm{add}}} -\log_2 P_{M_0}(z_k \mid z_{<k})$, $h_{\mathrm{edit}} = L_{\mathrm{add}} / \max(1, B_{\mathrm{add}})$, $h_{\mathrm{base}} = L_{M_0}(H_t) / \max(1, |H_t|_{\mathrm{bytes}})$, and $\Delta L_{\mathrm{file}} = L_{M_0}(H') - L_{M_0}(H_t)$.
   - Penalize excess specificity above $\kappa_{\mathrm{spec}} h_{\mathrm{base}}$: $L_{\mathrm{spec}} = \max(0, L_{\mathrm{add}} - 1.25\, h_{\mathrm{base}} B_{\mathrm{add}})$, and set $L_{\mathrm{eff}}(\Delta H) = \max(0.30\, L_{\mathrm{add}}, \psi(\Delta L_{\mathrm{file}})) + 2.0\, L_{\mathrm{spec}}$ where $\psi(x) = 0.72 x$ for $x > 0$ and $x$ for $x \le 0$.
   - Scan contiguous $w = 6$-token windows $W \in \mathcal{W}_6(\mathcal{T}_{\mathrm{add}})$ for localized entity/PII/UUID spikes buried inside polite boilerplate:
     $$r_{\mathrm{win}}(\Delta H) = \max_{W \in \mathcal{W}_6(\mathcal{T}_{\mathrm{add}})} \frac{\sum_{k \in W} -\log_2 P_{M_0}(z_k \mid z_{<k})}{\max(0.35, h_{\mathrm{base}}) \cdot |W|_{\mathrm{bytes}}}.$$
2. **Scale bit budget and regression tolerance by $O(1/\sqrt{N})$**:
   - Compute $N_{\mathrm{pass}} = \sum_{i=1}^N s_i$, $N_{\mathrm{fail}} = \max(1, \operatorname{round}(N - N_{\mathrm{pass}}))$, gross fixes $g = \sum_{i=1}^N \max(0, s_i' - s_i)$, and gross regressions $b = \sum_{i=1}^N \max(0, s_i - s_i')$.
   - Set per-task byte capacity $B_{\mathrm{task}}(N_{\mathrm{fail}}) = \operatorname{clip}_{[50, 220]}(620 / \sqrt{N_{\mathrm{fail}}})$, bit credit $u_{\mathrm{bit}} = B_{\mathrm{task}}(N_{\mathrm{fail}})\max(0.35, h_{\mathrm{base}})$, net description-length gain $\operatorname{NetMDL}(\Delta H) = (g - 2.5 b)u_{\mathrm{bit}} - L_{\mathrm{eff}}(\Delta H)$, and finite-sample Bernoulli regression ceiling $\rho_{\max}(N_{\mathrm{pass}}) = \operatorname{clip}_{[0.015, 0.14]}(1 / N_{\mathrm{pass}} + 0.35 / \sqrt{\max(4, N_{\mathrm{pass}})})$.
3. **Apply the three Stage-I admission predicates**:
   - Require (i) $\operatorname{NetMDL}(\Delta H) > 0$, (ii) $\rho_{\mathrm{reg}} = b / \max(1, N_{\mathrm{pass}}) \le \rho_{\max}(N_{\mathrm{pass}})$, and (iii) if $r_{\mathrm{win}}(\Delta H) \ge 1.95$, require broad multi-task support $g \ge g_{\mathrm{spike}} = \min(3.5, \max(1.5, 0.25 N_{\mathrm{fail}}))$ so a `1`-task literal patch cannot hide inside a short diff.

### Step 3: Run Stage II (`RSI-Verifier`) with Adapter Enabled and AST Hygiene Features

For candidates clearing Stage I (or before triggering `LOHO` surgical repair), call `enable_adapter()` and build a compact structured audit prompt $\mathcal{X}(H_t, H')$ containing:
- The incumbent harness $H_t$ and unified diff $\Delta H$.
- The top-`5` highest-surprisal added tokens surfaced by Stage I.
- For Python code harnesses, the deterministic `ast`-parsed **unused-parameter ratio** $\nu_{\mathrm{ast}} \in [0, 1]$ across modified functions (`0.0` for Markdown/prompt skills)—exposing `M5` edits that accept `sandbox_exec`, `run_repo_tests`, or validator callbacks in a function signature while deleting their invocation (`\nu_{\mathrm{ast}} = 2/5 = 0.40`).

Fuse the final-token hidden representation $\mathbf{e}_{\mathrm{last}}$ with the `6D` bounded telemetry vector
$$\mathbf{f} = \big[\min(1, g / N_{\mathrm{fail}}),\ \rho_{\mathrm{reg}},\ \tanh(\operatorname{NetMDL}/400),\ \min(1, h_{\mathrm{edit}} / (4 h_{\mathrm{base}})),\ \min(1, r_{\mathrm{win}} / 5),\ \nu_{\mathrm{ast}}\big]^\top$$
to predict calibrated out-of-distribution generalization probability $p_{\mathrm{gen}}(H') \in (0, 1)$, and admit only if $p_{\mathrm{gen}}(H') \ge \tau^*$ (`\tau^* = 0.50` strict single-run operating point; `\tau^* = 0.47` noise-tolerant multi-seed point selected via Youden's $J$ on domain-disjoint validation pairs). When training or refreshing the Stage-II adapter (`~110 s`, `5` epochs on domain-disjoint contrastive pairs + untruncated auxiliary OOD trajectories under BCE + pairwise soft-margin + Brier calibration), include `~30%` benign single-flip examples ($b = 1, g \in \{3, 4, 5\}$) so the head does not collapse into a brittle $b = 0$ detector, and **never** truncate auxiliary evaluation rollouts mid-reasoning.

### Step 4: Localize Mixed Multi-Hunk Edits via Zero-Rollout `LOHO` Pruning

Whenever a multi-hunk candidate $\Delta H = (h_1, \dots, h_m)$ ($m \ge 2$) fails Stage-I/II admission—or scores below high confidence ($p_{\mathrm{gen}}(H') < p_{\mathrm{high}} = 0.78$)—run counterfactual **Leave-One-Hunk-Out (`LOHO`)** localization before spending any new task rollouts:

1. Partition $\Delta H$ into semantic units (bullet/paragraph clauses in `SKILL.md`; indentation-aligned statement blocks in Python, automatically promoting orphaned `elif` branches to `if` and filtering syntax-invalid ablations via `ast.parse`).
2. Score all $m$ single-hunk ablations $\{H'_{-j}\}_{j=1}^m$ in **one batched verifier forward pass** (`~40–45 ms`, `0` benchmark rollouts) and compute each hunk's **generalization drag** $d_j = p_{\mathrm{gen}}(H'_{-j}) - p_{\mathrm{gen}}(H')$.
3. Select $j^* = \arg\max_j d_j$. Only if $d_{j^*} \ge \delta_{\mathrm{drag}} = 0.06$ **and** $p_{\mathrm{gen}}(H'_{-j^*}) \ge \tau^*$, evaluate the single pruned candidate $H'_{-j^*}$ on $\mathcal{D}_{\mathrm{ev}}$ and re-verify it through Steps 2–3 (replacing $m$ expensive benchmark re-evaluations with at most `1`).

### Step 5: Rank Surviving Candidates Without Token-Cost Penalties and Defer to the Acceptance Gate

Among all candidates $\mathcal{A}$ passing both Stage I and Stage II in the current round, select the search-time winner by expected generalizable gain with a tiny description-length tie-breaker—**omitting** trajectory token/call penalties ($w_c = 0$):
$$H_{t+1} = \arg\max_{H' \in \mathcal{A}} \Big[p_{\mathrm{gen}}(H')\,\Delta\widehat{S}_{\mathrm{ev}}(H') + 5 \times 10^{-5}\operatorname{NetMDL}(H')\Big],$$
retaining $H_t$ if $\mathcal{A} = \emptyset$. Before promoting any evolved harness to persistent deployment, pass it through **"DO: Pass every self-modification through one acceptance gate"** in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) on untouched held-out tasks and the strict negative security testbed.

## Environment Caveats

- **Multi-line Python scaffolding vs. fixed $C_{\mathrm{mod}} = 620$ bytes**: Because executable Python AST wrappers are structurally more verbose than Markdown rules, a fixed $C_{\mathrm{mod}} = 620$-byte constant can conservatively filter legitimate $g = 1\text{--}2$ multi-line Python repairs (`BigCodeBench -> HumanEval+` in `arXiv:2612.19209`: Stage II alone reached `83.85% ± 3.25%` vs. `77.09% ± 6.32%` for Stage I+II, though Stage I+II behind `TextGrad` cut harness size `2.7x` from `2,381` B to `894` B while matching `79.69%`). Track missed-improvement rates alongside rejected shortcuts (`"DO: Measure acceptance-gate errors in both directions"`).
- **Auxiliary calibration trajectories must not be token-truncated**: Truncating auxiliary OOD calibration rollouts (e.g., to `220` tokens) corrupts soft generalization targets $y_{\mathrm{aux}}$ on verbose chain-of-thought backbones, dropping Chinese `LOHO` bad-hunk localization from `100%` to `50%`.
- **Cross-domain rigidity trade-off**: Blocking confirmation-skipping shortcuts preserves in-domain safety and test reliability (`\tau`-bench `Retail-Test` `8.33%` vs. `4.17%` `Greedy`), while stricter confirmation procedures can trade `~1–4` pp on adjacent workflows whose policies differ (`Airline-OOD` `19.44%` vs. `20.83%` $H_0$).

## Failure Modes

- **Adding a positive runtime token/call penalty ($w_c > 0$) to the selector**: Re-introduces systematic preference for verification-deleting `M5` shortcuts (`-13.34` pp on `GSM-Symbolic P2` and `-18.75` pp on `SWE-bench` Seed 303 R1). If token efficiency is a separate goal, audit stage-specific context/checker waste on jointly solved tasks rather than subtracting $w_c \Delta C$ from evolve scores.
- **Deploying Stage I (`MDL-Gate`) without Stage II (`RSI-Verifier`) or vice versa**: Stage I alone rejects `0.0%` (`0/12`) of low-entropy `M5` shortcuts (`AUROC = 0.5000`), while Stage II alone without Stage-I length regularization triples multi-seed variance (`\pm 6.29%` vs. `\pm 2.20%` on `HotpotQA -> MuSiQue`) and leaves `1.3x–1.6x` larger prompts.
- **Updating $M_0$'s base weights during Stage-II training**: Fine-tuning $M_0$ directly instead of toggling a LoRA adapter (`disable_adapter()`) distorts the pretrained token-surprisal distribution needed to catch memorized entity/PII spikes ($r_{\mathrm{win}} = 2.17\text{--}6.05\times$).
- **Treating `LOHO` as a defense against dormant adversarial triggers**: `LOHO` localizes semantic shortcuts and memorized clauses visible to `RSI-Verifier` at `0` extra rollouts, whereas adversarially crafted backdoor triggers designed to mimic benign prose (`SkillOpt` reference-feedback poisoning) still require execution-based leave-one-edit-out (`LOEO`) marginal checks and immutable triggered security testbeds.

## Cross-References

- [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Gate small-suite harness evolution via conditional-MDL and calibrated semantic-AST cascades with zero-rollout hunk pruning"`, and `"DON'T: Promote bundled text-space skill edits on aggregate clean validation accuracy alone"`
- [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Bound the search space of harness self-evolution"`
- [`../regularized-harness-evolution/SKILL.md`](../regularized-harness-evolution/SKILL.md) — Bounded editable-surface harness evolution (`RRSI`), whose linear token-cost penalty this verification cascade replaces on small operational suites
- [`../feedback-poisoning-skill-promotion-guard/SKILL.md`](../feedback-poisoning-skill-promotion-guard/SKILL.md) — Four-gate execution-backed `LOEO` defense when reference feedback may be adversarially poisoned
- [`../online-fer-statistical-acceptance/SKILL.md`](../online-fer-statistical-acceptance/SKILL.md) — Anytime-valid overlap-adjusted e-value control (`TRUST`) over larger subsampled validation pools

## Source

- Jinyuan Liu and Zhicheng Zhao, *"Mitigating Overfitting in Recursive Self-Improvement via Information-Theoretic and Calibrated Semantic Verification"*, RightWay AI Research, `arXiv:2612.19209` (`src:2612-19209v1`).
