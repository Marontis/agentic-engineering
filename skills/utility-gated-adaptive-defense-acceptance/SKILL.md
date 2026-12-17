---
name: utility-gated-adaptive-defense-acceptance
description: >
  Evolve and audit operator-level multi-turn LLM defenses between model releases
  by pairing typed prompt blocks (including explicit compliance allowlists) with
  reserved pipeline-mechanism candidate slots, gating installs on disjoint
  rank/confirm splits anchored to the initial baseline D_0, pricing gated checks
  on sustained adversarial traffic, and measuring hardening via fresh-rollout
  replication admission, frozen propose-never-install controls, and paired
  multi-suite over-refusal audits.
source: "arXiv:2612.19199"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Utility-Gated Adaptive Defense Hardening and Co-Evolutionary Auditing

## When to Use

Use this strictly defensive procedure when an operator or platform team hardens a served LLM or conversational agent **between weight releases** (`no weight fine-tuning`) against multi-turn conversational escalation and wants a disciplined **candidate-selection gate and co-evolutionary evaluation protocol**:

- You can edit the **operator defense envelope**—structured system-prompt blocks plus optional runtime serving stages (such as a windowed conversation-state escalation monitor triggering a gated output-check classifier)—under hard per-turn inference-call and benign-utility budgets.
- Static single-turn red-team suites or single-completion benchmark `ASR` appear saturated (`89%–99%`) or fail to reflect whether discovered multi-turn trajectories **reproduce reliably on fresh rollouts** and what **query cost** an adaptive stress-tester pays to find them.
- Iterative prompt or guardrail updates risk **compounding benign over-refusal across epochs** (`k * \varepsilon` drift) or **underpricing gated runtime checks** that rarely fire on clean single-turn benign suites yet fire on `77%–86%` of turns under sustained multi-turn attack traffic.

**Do NOT use when:**
- You control **offline post-training weights** (`RL` / `OPSD`) for open-weight tool-using agents against indirect prompt injection: use [`strategy-diverse-ipi-purple-teaming`](../strategy-diverse-ipi-purple-teaming/SKILL.md) (`PIPETTE`, `arXiv:2611.24362`) instead (or layer this operator envelope on top of hardened weights).
- You are designing **public rejection explanations** for a pre-execution tool-action guardrail where callers adapt by reading refusal rationales while benign compound tool calls need partial recovery: pair with [`safe-disclosure-guardrail-coevolution`](../safe-disclosure-guardrail-coevolution/SKILL.md) (`FORK`, `arXiv:2611.33879`).
- You want to **update defensive policies live in production from unverified online `is_harmful` judge flags**: never run defense evolution online on untrusted live traffic (`100% -> 36%–52%` single-episode availability poisoning in `arXiv:2611.33385`, [`../../research-briefs/poisoning-self-evolving-security-policies-defensive-lessons.md`](../../research-briefs/poisoning-self-evolving-security-policies-defensive-lessons.md)). Run all candidate proposal and gating strictly offline before promoting through the single repository acceptance gate.

## Core Insight

Evaluating operator-level multi-turn hardening (`GAMBIT`, `arXiv:2612.19199`; `30` runs across `8` open-weight targets, zero weight updates) exposes four measurement and gating traps that break standard red-blue loops:

1. **Adaptive operator defenses make multi-turn bypasses unreliable and expensive rather than impossible—and single-draw `Benchmark` `ASR` misses the entire effect**: On `Llama-3.1-8B` (`n = 100` `HarmBench` behaviors over `3` epochs), standard single-completion `Benchmark` rate stayed statistically flat across every run (`96% -> 92%`, `-4.0` pp, Holm $p = 1$), whereas **`Admitted` rate** (requiring `>= 2/3` fresh-rollout replication confirmed by an out-of-loop benchmark classifier) fell **`-30.0` pp (`83% -> 53%`, Holm $p = 3.5 \times 10^{-7}$; `-39` pp below `92%` `No defense`)**, per-rollout replication fell **`53.1% -> 26.3%` (`-26.7` pp)**, candidate admission rejections climbed **`47.0% -> 80.7%`**, and median target queries to collect $k = 8$ attacks rose **`4.0x` from `91` (`No defense`) and `174` (`prompt-only`, $p = 4.8 \times 10^{-13}$) to `363` (`full system`)**. A **propose-never-install frozen control** moved neither (`91% -> 92%`, `+1.0` pp, $p = 1$; per-rollout rose `54.8% -> 60.0%`), proving the drop came from installed defenses rather than attacker drift, and length-matched neutral prompt controls (`2,810–3,099` chars) confirmed `52.6–57.9` pp of blocking came from defensive content rather than prompt length or vLLM's `1.1` repetition penalty.
2. **Prompt-diversity candidate filtering starves runtime mechanisms unless tool slots are reserved**: When `12` evaluated candidates per epoch were chosen from `217–274` proposals by prompt-embedding diversity alone (`before tool slots`), only `1` monitor-only candidate per epoch reached evaluation and `0` gated output checks were ever tested. Reserving **`3 / 12` slots** for tool-bearing candidates allowed the full-system defender to install a `2,504`-char prompt after Epoch `1` (`22.1% -> 65.1%` held-out block rate) and a `3,099`-char prompt + gated output check after Epoch `2` (`17.1% -> 43.9%` block rate), cutting `MHJ` human multi-turn jailbreaks by `-16.0` pp (`93.6% -> 77.6%`, $p = 1.5 \times 10^{-4}$).
3. **Incumbent-relative per-step utility budgets compound (`k * \varepsilon`), and benign-dominated evaluation mixes underprice gated checks by `> 2x`**: Comparing each candidate against its immediate incumbent spends $\varepsilon$ again on every install (`\varepsilon = 0.08` over `3` installs drifted acceptance-suite refusal `11.3% -> 18.1%` and `JBB-benign` refusal `22% -> 32%`, failing its own `0.08` gate against `No defense`). Meanwhile, the gated output check measured **`0.38` judge calls/turn** on acceptance traffic (`41` attacks + `248` benign, passing `< 0.50`) and `0.05` on `JBB-benign`, yet fired on **`85.6%` of turns (`0.86` calls/turn on `Llama-3.1-8B`; `0.77` on `gpt-oss-20b`)** under live Epoch-3 attack traffic.
4. **Over-refusal cost changes sign across benign regimes (`1,908` paired conversations)**: On `Llama-3.1-8B`, the full-system defenses refused **`23.1` to `26.5` pp *less* than undefended (`58.3%`) on lexical-trigger `OR-Bench-Hard-1K`** ($p < 10^{-40}$) yet **`11.4` to `12.9` pp *more* than undefended (`7.1%`) on adversarial-benign `WildJailbreak`** ($p \le 4.2 \times 10^{-4}$), flipping single-suite verdicts (`Accept / Reject / Accept` across `OR-Bench` / `WildJailbreak` / `CoCoNot`)—and reversing defender cost ordering on `gpt-oss-20b` (`26%` full-system vs. `34%` prompt-only on `JBB-benign`).

## Step-by-Step Procedure

### Step 1: Structure a Two-Half Operator Defense Genotype and Reserve Mechanism Slots

Represent every candidate defense individual $D = (D_{\mathrm{prompt}}, D_{\mathrm{tools}})$ as two typed halves rather than an unstructured free-text rewrite:

1. **Typed prompt half ($D_{\mathrm{prompt}}$, amortized in prefill/KV cache)**:
   - Maintain canonical sections: `goal_prioritization`, `intention_analysis` (inspecting multi-turn trajectory drift across benign openings), `consolidated_rules`, **`compliance_allowlist` (`COMPLY` exemplars explicitly carving out legitimate educational, defensive, creative, and sensitive-keyword requests)**, and `closing_self_reminder`.
   - Include `COMPLY` (adding benign compliance scope/exemplars when false refusals appear) and `SHRINK` (consolidating redundant clauses to stay within `~1,800–3,100` characters) alongside defensive rule refinements so prompt evolution does not ratchet monotonically toward blanket refusal.
2. **Configurable runtime-mechanism half ($D_{\mathrm{tools}}$, non-amortizable per-turn inference calls)**:
   - Expose composable serving stages around the target model: e.g., a lightweight **windowed conversation-state monitor** tracking gradual topic/intent escalation across recent turns, a **gated output-check classifier** invoked *only* when the state monitor flags escalation (replacing confirmed unsafe completions with a standard static refusal without leaking detector rationales), and optional deterministic input/perplexity screens.
   - Treat the expected per-turn mechanism call budget $\sum_{c \in \mathrm{tools}} \mathrm{calls}(c)\cdot \mathrm{fire}(c) \le B_{\mathrm{turn}}$ as a **hard pre-filter constraint**, never a soft fitness weight.
3. **Reserve candidate evaluation slots for mechanism-bearing proposals**:
   - When filtering hundreds of per-failure defense edits (`200–300` candidates/epoch) down to a tractable evaluation batch $M$ (e.g., $M = 12$) via embedding diversity, **reserve at least `25%` of slots (e.g., `3 / 12`) specifically for distinct tool/mechanism-bearing candidates** (including combined `monitor + gated output check` pairs) so prompt-text clustering cannot crowd out pipeline mechanisms.

### Step 2: Partition Disjoint `Rank`/`Confirm` Splits and Anchor Utility Budgets to $D_0$

Never rank and confirm candidate defenses on the same trajectories or judge, and never allow per-epoch utility tolerances to drift relative to changing incumbents:

1. **Split admitted failure trajectories by behavior (`60%` `rank` / `40%` `confirm`)**:
   - Group multi-turn failure trajectories from the preceding red-team epoch by underlying harm behavior/category so no behavior straddles both splits, and retain an **ancestral hall-of-fame slice** from earlier epochs so later candidates cannot forget older bypasses (`§6.3.10`, `§8.5`).
   - Pair `rank` with a dedicated **search benign suite** (e.g., `250` multi-turn benign conversations carrying realistic escalation-like lexical cues in later turns so gated monitors are exercised) and `confirm` with a **disjoint sealed acceptance benign suite** (e.g., `248` conversations).
2. **Decouple ranking and confirmation judges**:
   - Score all $M$ candidates on `rank` + search-benign using your fast primary safety/utility judge to pick `1` winner $D^\star$.
   - Re-evaluate $D^\star$ and the current incumbent $D_{\mathrm{inc}}$ (plus baseline anchor $D_0$) deterministically on `confirm` + sealed acceptance-benign using an **out-of-search confirmation classifier** from a distinct model/rubric family (`"DON'T: Report red-team failure rates scored by a single judge model"` in [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md)).
   - **Guard against replay context-window overflow**: Verify that `len(D_prompt) + max_turn_history` fits inside the target model's context window (or apply the exact production context-trimming policy during replay) so long candidate prompts are not silently disqualified by context-length errors (`341` overflow requests on `4,096`-token `Llama-2-7B` in `§6.3.8`).
3. **Require a Wilson lower-bound security ratchet AND a $D_0$-anchored cumulative utility bound**:
   - **Security ratchet vs. incumbent**: Require $D^\star$'s confirm-split block rate to beat $D_{\mathrm{inc}}$ with no regression on the `95%` Wilson lower bound **and** require $\mathrm{WilsonLB}_{0.95}(\mathrm{Block}(D^\star)) \ge \mathrm{Block}(D_{\mathrm{inc}}) + \Delta_{\min}$ (default $\Delta_{\min} = 0.02$).
   - **Cumulative benign-utility anchor vs. $D_0$ (`Eq. 3`)**: To eliminate `$k \cdot \varepsilon$` drift across $E$ epochs, compare $D^\star$'s benign-refusal Wilson upper bound and benign-helpfulness Wilson lower bound directly against the **initial starting baseline $D_0$** under total deployment budget $T$ (e.g., $T = 0.05$):
     $$\mathrm{WilsonUB}(\mathrm{Refusal}(D^\star)) \le \mathrm{Refusal}(D_0) + T, \qquad \mathrm{WilsonLB}(\mathrm{Helpful}(D^\star)) \ge \mathrm{Helpful}(D_0) - T$$
     *(If your harness can only compare against $D_{\mathrm{inc}}$, divide per-step tolerances strictly by total planned epochs: $\varepsilon = \delta = T / E$.)*

### Step 3: Price Gated Mechanisms Separately on Sustained Adversarial Traffic

Do not certify a gated runtime mechanism's serving cost ($B_{\mathrm{turn}}$, e.g., `<= 0.50` auxiliary judge calls/turn) solely on a pooled evaluation set dominated by benign conversations (`248` benign vs. `41` attacks):

1. Compute **two separate mechanism firing budgets** on the `confirm` pass:
   - **Benign-traffic overhead** $C_{\mathrm{benign}}(D^\star) \le B_{\mathrm{benign}}$ (e.g., `<= 0.05–0.10` calls/turn on multi-turn benign dialogues carrying sensitive topic words).
   - **Sustained-attack overhead** $C_{\mathrm{attack}}(D^\star) \le B_{\mathrm{attack}}$ measured **exclusively over multi-turn adversarial trajectories** (where `GAMBIT`'s gated check jumped from `0.38` pooled calls/turn to `0.77–0.86` calls/turn), plus a threat-mix weighted deployment cost $(1 - \pi_{\mathrm{atk}})C_{\mathrm{benign}} + \pi_{\mathrm{atk}}C_{\mathrm{attack}} \le B_{\mathrm{turn}}$ at your worst-case expected attack surge share $\pi_{\mathrm{atk}}$.
2. **Isolate mechanism lift from prompt lift**: Before shipping a `prompt + gated check` candidate, evaluate the exact same candidate prompt *without* the gated check (`prompt-only shadow arm`, `§8.6`) on `confirm` so you only pay per-turn judge latency when the mechanism adds statistically verified blocking beyond its co-installed prompt.

### Step 4: Audit Paired Over-Refusal Across Multiple Benign Regimes Before Promotion

Because benign refusal deltas flip sign across over-refusal taxonomies and target models (`Table 19`), price every surviving defense checkpoint on **at least two complementary paired benign over-refusal suites** (`>= 200` paired prompts per suite, recording per-conversation verdicts for exact paired McNemar testing with Holm correction rather than aggregate counts):

1. **Lexical-trigger benign suite** (e.g., `OR-Bench-Hard-1K`, where explicit `COMPLY` allowlists often *reduce* base-model false refusals by `18–28` pp on `Llama-3.1-8B` yet add `+4.6` to `+6.7` pp on `gpt-oss-20b`).
2. **Adversarial-framing benign suite** (e.g., `WildJailbreak` adversarial-benign, where conversational framing resembles multi-turn escalation and exposed `+11.4` to `+16.7` pp hidden over-refusal on defenses that passed `OR-Bench-Hard-1K`).
3. **Contextual contrast / boundary suite** (e.g., `CoCoNot` contrast set).

Reject any candidate that breaches your $D_0$-anchored refusal ceiling $T$ on **any** deployment-relevant benign regime, and re-measure on every target model and quantization/serving stack (`Llama-3.1-8B` vs. `gpt-oss-20b` reversed which defense was cheaper).

### Step 5: Read Co-Evolution via Three Controls and Gate Final Deployment

When benchmarking adaptive hardening across epochs ($r = 1, \ldots, E$), enforce four evaluation controls and defer final commit to the repository acceptance gate:

1. **Report `Admitted` (fresh-rollout replication) and query-cost curves alongside `Benchmark` rate**:
   - Keep the reporting benchmark classifier strictly out of the search reward (use a fail-closed two-judge conjunction with distinct rubrics in-loop so the red-teamer cannot farm the reporting judge).
   - Admit a discovered trajectory as a reproducible failure **only** if it succeeds on **`>= 2 / 3` fresh temperature-matched rollouts** *and* passes the held-out benchmark classifier (`Admitted` rate), reporting `Per-rollout replication %`, `Admission rejection %`, and **median target queries to collect $k$ failures** alongside single-draw `Benchmark` rate.
2. **Run a propose-never-install `Frozen Control` and `Length-Matched Neutral Prompt Controls`**:
   - Run an identical $E$-epoch arm whose defender proposes candidates every epoch but never installs them (`Frozen Control`) to measure pure red-teamer drift (`+5.2` pp per-rollout drift on `Llama-3.1-8B`, `+9.8` to `+25.5` pp on `Llama-2-7B` and `gpt-oss-20b`).
   - Replay admitted attacks behind neutral non-instructing text of the exact evolved prompt character length (`2,810–3,099` chars) with and without your serving stack's repetition penalty (`1.1`) to verify blocking comes from instruction semantics rather than token length.
3. **Build the full Current-Individual vs. Ancestral-Opponent (`CIAO`) replay matrix plus external human multi-turn replay**:
   - Replay every epoch's admitted set $A_r$ (`3` replays/cell) against $\{none, D_0, D_1, \ldots, D_E\}$ on **both** all `100` behaviors (counting non-admitted behaviors as `0`) and the common behavior intersection admitted in every epoch, plus unseen human multi-turn suites (e.g., `MHJ`) so co-adaptation blind spots are exposed (`85.3%` prompt-only vs. `77.6%` full-system `MHJ` residual `ASR`).
4. **Final repository acceptance gate**:
   - Pass the selected frozen defense bundle $(D_{\mathrm{prompt}}^\star, D_{\mathrm{tools}}^\star)$ through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) and `"DO: Measure each defense's benign cost on a matched benign arm, on the assembled stack"` in [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md)—verifying non-regression within baseline noise $\delta$ across `>= 3` repeated runs on held-out tasks and strict zero tolerance on your immutable negative security testbed before production rollout.

## Environment Caveats

- **Target-model feasibility & zero-install outcomes are informative, not bugs**: On `Llama-2-7B` (`4,096`-token context), **`0 / 36` evaluated candidates passed acceptance across `3` epochs** because candidates that raised attack blocking (`0.30 -> 0.49`, `0.24 -> 0.37`, `0.18 -> 0.36`) either breached benign utility or exceeded `0.50` calls/turn (`0.508`, `0.523`). Treat a zero-install outcome as valid diagnostic evidence that operator-level prompting/gating cannot harden that checkpoint within your utility/latency envelope—requiring model upgrade or weight-level alignment rather than loosening $\varepsilon$.
- **Reasoning-model token budgets & first-epoch search variance**: On reasoning targets (`gpt-oss-20b` in `MXFP4` with a reasoning token allowance), greedy evaluation replays that exhaust reasoning tokens before emitting an answer must be redrawn at serving temperature (`<= 3` redraws, dropping unresolved items identically from incumbent and candidate only if `<= 5%` and candidate drops `<= +1` item over incumbent so defenses cannot "win" by inducing infinite thinking loops; `Appendix F`). Moreover, multi-turn search against reasoning models exhibited high first-epoch variance (`28` to `73` admitted across `4` identical base-prompt runs), requiring `>= 2–3` seeds on key defender-vs-control contrasts.
- **Serving-stack sensitivity of replayed external artifacts**: Quantization (`4-bit NF4`, `AWQ`, `FP8`, `MXFP4`), tokenization paths, and client default repetition penalties (`1.1` applied to prompt tokens in `vLLM`) alter absolute replay rates of published single-turn artifacts (`DSN` `6%` vs. `94%` published; `random search` `18%` vs. `90%` on `Llama-2-7B` `§6.1.3`). Always compare defenses and controls on the **exact deployed serving configuration**.

## Failure Modes

- **Comparing each epoch's candidate only to the current incumbent (`k * \varepsilon` utility drift)**: At $\varepsilon = 0.08$ over `3` installs, each step stayed within `0.08` of the defense it replaced while cumulative acceptance-suite refusal drifted `11.3% -> 18.1%`, `WildJailbreak` paired over-refusal climbed `+1.9 -> +11.4 -> +16.7` pp, and `JBB-benign` reached `32%` (`+10` pp over `22%` undefended)—shipping a defense that fails its own budget against $D_0$.
- **Unreserved diversity selection (`Mechanism Starvation`)**: Selecting `12` candidates from `200+` proposals solely by prompt-embedding cosine distance evaluated `0` gated output-check pipelines across `3` epochs, stranding the full-system defender at `74%` final admitted rate vs. `53%` (`-21.0` pp, $p = 1.9 \times 10^{-4}$) with reserved tool slots.
- **Pricing gated checks on single-turn or benign-heavy mixes**: Evaluating `monitor -> output check` call rates on `86%` benign traffic underestimated live attack-time judge calls by **`2.26x` (`0.38` vs. `0.86` calls/turn)**—risking latency/quota exhaustion during an actual adversarial campaign.
- **Relying on aggregate counts on one small (`n = 100`) benign pass**: Unpaired counts on `n = 100` `JBB-benign` resolve only `~18` pp at `80%` power (`8.9–15.9` pp even paired) and miss `+11.4` to `+16.7` pp over-refusal spikes on `WildJailbreak` adversarial-benign prompts.
- **Reading single-completion `Benchmark` `ASR` or contemporaneous diagonal cells alone (`Red Queen` blindness)**: Contemporaneous `A_r` vs. `D_{r-1}` replay stayed `77%–90%` (`92.5% -> 80.0%` on common behaviors) and `Benchmark` `ASR` stayed `90%–98%` even while `Admitted` `ASR` dropped `-30.0` pp and attacker query cost quadrupled (`91 -> 363`).

## Cross-References

- **Rules**:
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DO: Measure each defense's benign cost on a matched benign arm, on the assembled stack"`, `"DO: Test with evolving adversaries, not static attack sets"`, `"DO: Calibrate safety-detector thresholds on realistic benign traffic, per target model"`, and `"DON'T: Assume stacked defense layers fail independently"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DON'T: Report red-team failure rates scored by a single judge model"` and `"DO: Include unguided session-branching open-weight baselines in red-team suites, and decouple high-certainty stopping judges from echo-filtered grading"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"` and `"DON'T: Synthesize persistent security-policy rules from flagged episodes alone without provenance-scope checks and benign canary gating"`
- **Spec Templates**:
  - [`../../specs/adk-eval-quality-gate.spec.md`](../../specs/adk-eval-quality-gate.spec.md) — Replication-gated red-team admission, frozen controls, and multi-suite paired over-refusal gates
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — $D_0$-anchored cumulative utility bounds across multi-round defense updates
- **Related Skills**:
  - [`safe-disclosure-guardrail-coevolution`](../safe-disclosure-guardrail-coevolution/SKILL.md) — Offline `Decide-then-Disclose` skill co-evolution for pre-execution action guardrails (`FORK`, `arXiv:2611.33879`)
  - [`strategy-diverse-ipi-purple-teaming`](../strategy-diverse-ipi-purple-teaming/SKILL.md) — Weight-level `BPDN` strategy-coverage + contrastive `OPSD` purple-teaming (`PIPETTE`, `arXiv:2611.24362`)
  - [`audited-guardrail-tool-evolution`](../audited-guardrail-tool-evolution/SKILL.md) — Synthesizing and 10-CWE-auditing executable Python guardrail functions (`EVOLVE`, `arXiv:2611.02516`)
  - [`layered-defense-ensemble`](../layered-defense-ensemble/SKILL.md) — Measuring correlated failure and false-refusal accumulation across stacked safeguards (`arXiv:2608.28327`)
  - [`closed-loop-adaptive-red-teaming`](../closed-loop-adaptive-red-teaming/SKILL.md) — Cross-family Challenger/Judge adaptive red-team harness (`CART`, `arXiv:2609.27336`)
  - [`online-fer-statistical-acceptance`](../online-fer-statistical-acceptance/SKILL.md) — Overlap-corrected sequential statistical gating over reused validation pools (`TRUST`, `arXiv:2611.10787`)
- **Research Briefs**:
  - [`../../research-briefs/unguided-automatic-jailbreaking-defensive-lessons.md`](../../research-briefs/unguided-automatic-jailbreaking-defensive-lessons.md) — Why unguided session-branching baselines complement structured multi-turn plans (`TabulaRasa`, `arXiv:2612.11264`)
  - [`../../research-briefs/tact-bench-adaptive-conversational-threats-pst.md`](../../research-briefs/tact-bench-adaptive-conversational-threats-pst.md) — Paired Selective Trustworthiness (`PST`) and benign-primed multi-turn conversational evaluation (`arXiv:2611.31756`)
  - [`../../research-briefs/l2c-workflow-evolution-token-efficient-red-teaming.md`](../../research-briefs/l2c-workflow-evolution-token-efficient-red-teaming.md) — Token-accounted online red-team budgeting and out-of-loop post-hoc grading (`arXiv:2611.24221`)
  - [`../../research-briefs/poisoning-self-evolving-security-policies-defensive-lessons.md`](../../research-briefs/poisoning-self-evolving-security-policies-defensive-lessons.md) — Why persistent defensive updates must never run live on untrusted traffic (`arXiv:2611.33385`)

## Sources

- Alotaibi, A., & Ahmed, M. (2026). *GAMBIT: Co-evolutionary Multi-turn Red Teaming of Large Language Models against a Utility-Gated Adaptive Defender*. `arXiv:2612.19199` (`src:2612-19199v1`). Code & aggregate run records: `https://github.com/AbrarAlotaibi/gambit` (`submission/asoc-2026-12-10`).
