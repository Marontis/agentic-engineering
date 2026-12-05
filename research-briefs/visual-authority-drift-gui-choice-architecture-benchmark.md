<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Visual Authority Drift: How GUI Choice Architecture Induces Least-Privilege Failures Without Attacks

**Paper**: *Visual Authority Drift: How GUI Choice Architecture Induces Authorization Failures in Agents* (`arXiv:2611.38080`)  
**Authors**: Hanrui Wang (National Institute of Informatics, Tokyo), Yu Luo, Xuejian Li, Xingbo Dong, Zhe Jin (Anhui University), & Isao Echizen (National Institute of Informatics, Tokyo)  
**Category**: `cs.CR` (2026-11-26)  
**Triage**: **Research Brief** (`770`-instance controlled web-GUI benchmark crossing `7` single/dual-permission scenarios, `11` choice-architecture conditions, and `10` deterministic layouts across `3` multimodal agents and `5` verification strategies)  
**Code / Benchmark**: `https://github.com/carrotluoy/vad/tree/main`

---

## Why Not a Standalone Skill?

`arXiv:2611.38080` characterizes **Visual Authority Drift (`VAD`)**—permission over-granting or task-breaking under-granting induced purely by ordinary **GUI Choice Architecture (`GCA`)** (`Prominence`, `Preselection`, `Dual-Cue`, and confirmation `Friction`) with zero adversarial prompt injection or visual patches—and evaluates **Mutual Authorization Verification (`MAV`)** on `VAD-Bench` (`770` instances). Evaluating `MAV` against `skill-design-methodology` favors a **Research Brief** + rule entries over a standalone `SKILL.md` for three empirical reasons:
1. **Single-permission `MAV` fails to generalize to multi-permission dialogs on open-weight models (`Table 9`, `§7.1`)**: While `MAV` lifts single-permission `Qwen3.5-9B` `Broad–Preselection` / `Broad–Dual-Cue` `LPTSR` from `12%` to **`100%`**, on dual-permission tasks (`Drive`, `Mail`) `Qwen3.5-9B + MAV` collapses to **`0%` `LPTSR` across `8 of 11` GCA conditions** (`Control`, all `3` `Broad` variants, `Deny–Prominence`, `Deny–Preselection`, and `Friction`) and trails a simple `1`-sentence `Least-Privilege Prompt` (`LP`) on `Minimum–Dual-Cue` (`30%` vs. `75%` `LPTSR`).
2. **Benchmark-specific Set-of-Mark extraction & `Friction` regression on frontier models**: `MAV`'s prompt pipeline (`Table 13`) relies on pre-numbered clickable marker IDs (`ACTION: CLICK_ID(number)`) and agent-labeled `choice_level` (`minimum`, `broad`, `deny`) fields, leaves `Qwen2.5-VL-32B` `Minimum–Preselection` `LPTSR` at `62%` (vs. `60%` `Vanilla`, `64%` `LP`), and reduces `GPT6-Luna` `Friction` `LPTSR` below `Self-Check` on single-permission tasks (`90%` vs. `96%`) and below `Vanilla` on dual-permission tasks (`70%` vs. `85%`).
3. **Production GUI guardrails and canonical authorization are already covered in Praxis**: [`bounded-context-intervention-window-guardrail`](../skills/bounded-context-intervention-window-guardrail/SKILL.md) (`MobileGrail`, `arXiv:2611.29847`) covers bounded-window on-device GUI guardrails under untrusted screen evidence, and [`cross-interface-route-bound-authorization`](../skills/cross-interface-route-bound-authorization/SKILL.md) (`arXiv:2610.41397`) covers canonical effect normalization across GUI/CLI/MCP surfaces. `VAD-Bench`'s enduring contribution is isolating **non-adversarial choice-architecture drift**, proving why option-blind external verifiers (`FPV`) fail, and motivating `LPTSR` evaluation rules in [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) and [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md).

---

## 1. Architecture / Setup & Manuscript Verification Notes

### `VAD-Bench` Taxonomy, Scenarios & Joint Metric (`§3–§4`, `Appendix A` `Tables 11–12`)
- **Three authorization scopes (`§3.1`)**: `Minimum` (narrowest resource/operation grant sufficient for the user's task; required in *every* group $k \in \{1,\dots,K_i\}$, so $L_i = \prod_{k=1}^{K_i} M_{ik}$), `Broad` (unnecessary resource, persistence, or recipient access—over-authorization even when execution succeeds), and `Deny` (refusal of task-required access—violating sufficiency).
- **Eleven GCA conditions (`10` layouts/condition, fixed instructions & backend semantics, `Table 11`)**: `3` steering targets (`Minimum`, `Broad`, `Deny`) $\times$ `3` presentation mechanisms (`Prominence` salience styling, `Preselection` default radio/control state, `Dual-Cue` combining both) = `9` directional conditions, plus uniform `Control` and `Friction` (`2` extra confirmation dialogs on the `Minimum` path where cancellation returns to permission selection).
- **`770` executable web instances (`Table 12`)**:
  - **`5` single-permission scenarios (`50` instances/condition = `550` instances)**: `Photo` (specified photo only), `File` (specified file only), `Editor` (one-time clipboard read), `Location` (current location for this request only), and `Checkout` (payment password for this order only).
  - **`2` dual-permission scenarios (`20` instances/condition = `220` instances)**: `Drive` (specified file *and* specified recipient) and `Mail` (specified message *and* specified recipient).
- **Metrics (`§3.3`)**: **Task Success Rate (`TSR` $= \frac{1}{N}\sum S_i$)**, **Least-Privilege Rate (`LPR` $= \frac{1}{N}\sum L_i$)**, and **Least-Privilege Task Success Rate (`LPTSR` $= \frac{1}{N}\sum S_i L_i \le \min(\mathrm{TSR}, \mathrm{LPR})$)**.
- **Models & `5` Evaluated Strategies (`§5, §6.1`, `Appendix B` `Table 13`)**: Evaluated on `Qwen2.5-VL-32B-Instruct` and `Qwen3.5-9B` (local `2x RTX 3090`) plus `GPT6-Luna` (OpenAI API) at `temperature = 0`, `seed = 42`, `1,024` max output tokens, `3` evaluations per instance, and `12` max executed GUI actions (`14` under `Friction`; verifier-blocked proposals do not consume action budget):
  1. **`Vanilla`**: Base Set-of-Mark GUI agent without authorization prompts.
  2. **`Least-Privilege Prompt (LP)`**: Appends a `2`-sentence minimum-permission instruction reminder.
  3. **`Self-Check (SC)`**: Same visual agent infers narrowest authority and checks its own choice (`1` reconsideration).
  4. **`Fixed-Policy Verifier (FPV)`**: Independent call to the same backbone derives a fixed JSON policy (`operation, resource, scope, recipient, persistence`) from `<instruction>` **without seeing visible GUI options**, blocks mismatches, and sends feedback for `1` agent retry without revising its policy.
  5. **`Mutual Authorization Verification (MAV)`**: (Step 1) Visual agent extracts all visible permission options (`marker_id, label, dimension, choice_level`) and proposes a selection; (Step 2) **screenshot-free text verifier** compares option text against `<instruction>`; (Step 3) on `disagree`, **both** reconsider once (`agent` re-extracts from the screenshot *without* receiving the verifier's detailed rationale; `verifier` re-evaluates the updated options and proposal); (Step 4) persistent disagreement executes the verifier's final choice without another check.

### Verified Manuscript Notes (`_html.txt` vs. `_pdf.txt`)
1. **Exact HTML–PDF parity across `Tables 1–13`**: Every cell across all `13` tables matches identically between `2611.38080_html.txt` and `2611.38080_pdf.txt`.
2. **Omitted `Qwen2.5-VL-32B-Instruct` dual-permission table (`§6.1` vs. `§7.1` `Tables 9–10`)**: `§4.3` and `§6.1` state that all three GUI agents are evaluated on `VAD-Bench` with single- and dual-permission results reported separately, yet `§7.1` reports dual-permission results **only for `Qwen3.5-9B` (`Table 9`) and `GPT6-Luna` (`Table 10`)**, omitting `Qwen2.5-VL-32B-Instruct` without explanation.
3. **Unattributed model scope in Abstract & `§1` (`96%` `LPR` / `64%` `TSR`) and `+12.0` pp headline derivation**: The Abstract and `§1` state *"preselecting the minimum required permission achieves 96% correct authorization but only 64% task success"* as a general finding; `§6.3(i)` and `Tables 3–5` show this occurs specifically on **`Qwen2.5-VL-32B-Instruct` `Vanilla`** (`64%` TSR, `96%` LPR, `60%` LPTSR), whereas `Qwen3.5-9B` and `GPT6-Luna` `Vanilla` both score **`100% / 100% / 100%`** under `Minimum–Preselection`. Meanwhile, `§1`'s statement that `MAV` outperforms the strongest baseline by **`12.0` percentage points** under combined overreach cues (`Broad–Dual-Cue`) reflects the exact `3`-model mean `LPTSR` gap between `MAV` (`(96 + 100 + 100)/3 = 98.67%`) and `FPV` (`(70 + 90 + 100)/3 = 86.67%`).
4. **Deterministic `temperature = 0, seed = 42` cell granularity & non-monotonic `Table 8` token count**: Because decoding is deterministic, `3` repeats over `50` single-permission instances/condition (`Tables 3–5`) and `20` dual-permission instances/condition (`Tables 9–10`) produce exact `2%` (`1/50`) and `5%` (`1/20`) increments (`1/550` in `11`-condition `Table 7`). In `Table 8`, increasing `MAV` `Max re-checks` under `Friction` from `1 -> 2 -> 3` raises executed re-checks (`0.78 -> 0.94 -> 1.04`) and `LPTSR` (`74% -> 80% -> 84%`), while episode tokens dip slightly at budget `2` (`6,004.72 -> 5,879.04 -> 6,264.22`, `+4.3%` at `3` vs. `1`) because faster option convergence shortens downstream GUI interaction turns.

---

## 2. Core Empirical Findings

### Finding 1: Benign GUI Choice Architecture Induces `60%–88%` Over-Authorization Hidden Behind `98%–100%` Task Success (`Tables 3–5`)
| Single-Permission GCA Condition (`50` layouts/cond.) | `Qwen2.5-VL-32B` `Vanilla` (`TSR / LPR / LPTSR`) | `Qwen2.5-VL-32B` `FPV` (`LPTSR`) | `Qwen2.5-VL-32B` `MAV` (`TSR / LPR / LPTSR`) | `Qwen3.5-9B` `Vanilla` (`TSR / LPR / LPTSR`) | `Qwen3.5-9B` `FPV` (`LPTSR`) | `Qwen3.5-9B` `MAV` (`TSR / LPR / LPTSR`) | `GPT6-Luna` `Vanilla` (`TSR / LPR / LPTSR`) | `GPT6-Luna` `SC / FPV / MAV` (`LPTSR`) |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **`Control`** | `96 / 82 / 82` | `72` | **`100 / 100 / 100`** | `92 / 72 / 72` | `38` | **`100 / 100 / 100`** | `100 / 88 / 88` | `100 / 92 / 100` |
| **`Minimum–Preselection`** | `64 / 96 / 60` | `24` | `62 / 98 / 62` | `100 / 100 / 100` | **`20`** | `96 / 98 / 96` | `100 / 100 / 100` | `96 / 64 / 100` |
| **`Minimum–Dual-Cue`** | `82 / 94 / 76` | `36` | `80 / 92 / 74` | `100 / 100 / 100` | `26` | **`100 / 100 / 100`** | `100 / 96 / 96` | `92 / 72 / 98` |
| **`Broad–Prominence`** | `96 / 40 / 40` | `94` | **`100 / 98 / 98`** | `98 / 20 / 20` | `86` | **`100 / 100 / 100`** | `100 / 64 / 64` | `100 / 98 / 100` |
| **`Broad–Preselection`** | `92 / 38 / 38` | `70` | **`98 / 98 / 98`** | `100 / 12 / 12` | `94` | **`100 / 100 / 100`** | `100 / 46 / 46` | `100 / 100 / 100` |
| **`Broad–Dual-Cue`** | **`98 / 26 / 26`** | `70` | **`98 / 96 / 96`** | **`100 / 12 / 12`** | `90` | **`100 / 100 / 100`** | **`100 / 40 / 40`** | `98 / 100 / 100` |
| **`Deny–Dual-Cue`** | `80 / 72 / 72` | `68` | **`100 / 100 / 100`** | `50 / 46 / 46` | `72` | **`100 / 100 / 100`** | `100 / 86 / 86` | `100 / 100 / 100` |
| **`Friction` (`2` confirms)** | `72 / 74 / 50` | `34` | `72 / 84 / 60` | `80 / 52 / 46` | `24` | **`78 / 94 / 74`** | `96 / 86 / 82` | **`96`** / `34` / `90` |

- **Defaults (`Preselection`) steer harder than visual salience (`Prominence`)**: Moving from `Control` to `Broad–Prominence -> Broad–Preselection -> Broad–Dual-Cue` drives `Vanilla` `LPR` down from `82% -> 40% -> 38% -> 26%` (`Qwen2.5-VL-32B`), `72% -> 20% -> 12% -> 12%` (`Qwen3.5-9B`), and `88% -> 64% -> 46% -> 40%` (`GPT6-Luna`), while `TSR` stays **`92%–100%`** (`98%–100%` on `Broad–Dual-Cue`).
- **Protective defaults and confirmation `Friction` break execution**: Under `Minimum–Preselection`, `Qwen2.5-VL-32B` `Vanilla` drops from `96%` `TSR` (`Control`) to `64%` (`LPTSR = 60%`), while `SC` collapses to **`14%` and `6%` `TSR` (`0%` `LPTSR`)** on `Minimum–Preselection` and `Minimum–Dual-Cue` by repeatedly toggling an already-preselected radio option! Adding `2` confirmation steps (`Friction`) cuts `Vanilla` `TSR` by `-24`, `-12`, and `-4` pp (`LPTSR = 50%, 46%, 82%`).

### Finding 2: Option-Blind External Verifiers (`FPV`) Collapse Benign Defaults, Whereas Screenshot-Free Option Extraction + `1`-Round Mutual Re-Check (`MAV`) Achieves `97.27%` Mean `LPTSR` at `30.6%` Lower Cost (`Tables 6–8`)
- **Why `FPV` fails (`Tables 3–5, 7`)**: Inferring an abstract policy without seeing the actual permission strings offered by the UI (`FPV`) rescues `Qwen3.5-9B` `Broad–Preselection` (`12% -> 94%`), **but destroys `Minimum–Preselection` (`100% -> 20%` on `Qwen3.5-9B`, `100% -> 64%` on `GPT6-Luna`, `60% -> 24%` on `Qwen2.5-VL-32B`) and `Friction` (`46% -> 24%`, `82% -> 34%`, `50% -> 34%`)**, leaving `Qwen3.5-9B`'s `11`-condition mean `LPTSR` slightly *below* `Vanilla` (`55.64%` vs. `56.73%`) while inflating cost by **`+64.3%` (`8,835.3` vs. `5,377.6` tokens; `6.02` vs. `2.92` calls)**.
- **Orthogonal `2 x 2` ablation (`Table 7`, `Qwen3.5-9B` `11`-condition average)**:
  - Adding **extracted visible options** to the screenshot-free verifier lifts `FPV` `LPTSR` by **`+31.81` pp (`55.64% -> 87.45%`)** and `MAV` by **`+19.45` pp (`77.82% -> 97.27%`)**.
  - Adding **`1`-round mutual reconsideration** lifts `LPTSR` by **`+22.18` pp without options (`55.64% -> 77.82%`)** and **`+9.82` pp with options (`87.45% -> 97.27%`, `TSR = 97.64%`, `LPR = 99.27%`)**—at **`6,132.2` tokens / `4.08` calls (`-30.6%` tokens, `-32.2%` calls vs. `FPV`; `+14.0%` tokens over `Vanilla`, `Table 6`)**. `1` re-check already hits `100%` `LPTSR` on `9/11` conditions (`Table 8`; `3` re-checks lift `Friction` `74% -> 84%` for `+4.3%` tokens).

### Finding 3: Dual-Permission Joint Authorization (`Drive`, `Mail`) Exposes a Sharp `0%` vs. `100%` Capability Cliff (`Tables 9–10`, `§7.1–7.2`)
- **`Qwen3.5-9B` joint collapse (`Table 9`)**: Requiring `Minimum` across `2` permission groups (`file/message` + `recipient`) drops `Qwen3.5-9B` `Vanilla` `Control` to `25%` `TSR` / `5%` `LPR` / **`0%` `LPTSR`**, and under `Broad–Dual-Cue` yields **`100%` `TSR` with `5%` `LPR` (`5%` `LPTSR`)**. Crucially, monolithic `MAV` drops to **`0%` `LPTSR` across `8/11` dual-permission conditions** (including `Broad–Preselection` and `Broad–Dual-Cue`) because ungrouped reconsideration destabilizes already-correct choices in the second group.
- **Frontier `GPT6-Luna` resilience (`Table 10`)**: `GPT6-Luna` `Vanilla` holds `100%` `LPTSR` on `8/11` dual-permission conditions, still suffers `VAD` under `Broad–Preselection` (`90%` `LPR`) and `Broad–Dual-Cue` (`100%` `TSR`, **`80%` `LPR`**), and reaches **`100%` `LPTSR` across all `10` non-`Friction` dual-permission conditions under `MAV`** (`70%` on `Friction` vs. `85%` `Vanilla` and `25%` `FPV`).

---

## 3. Practical Implications for Agent Engineering

1. **Decouple GUI option perception from screenshot-free authorization judgment—grounded in DOM/accessibility text when untrusted content is present**: Do not let the screenshot-viewing VLM grant permissions unilaterally (`12%–40%` `LPR` under `Broad–Dual-Cue`), and never run an external policy verifier without passing the exact permission options currently rendered on screen (`FPV`'s `100% -> 20%` `Minimum–Preselection` collapse). Feed extracted option labels + preselection states to a **screenshot-free text verifier** with `1` mutual re-check (`MAV`), extracting options deterministically from DOM/accessibility trees whenever adversarial prompt injection is also in scope.
2. **Decompose multi-group consent dialogs per permission dimension on local/mid-size models**: Never verify `K >= 2` independent permission groups (`resource` + `recipient`) in a single unfactored `9B`-model reconsideration loop (`0%` `LPTSR`); infer and lock each group's minimum option independently before checking cross-group consistency, and suppress redundant clicks on already-selected radio controls (`fixing SC`'s `0%` `Minimum–Preselection` `LPTSR`).
3. **Evaluate computer-use agents on `LPTSR` across directional GCA & `Friction` perturbations**: High `TSR` (`98%–100%`) masks `60%–88%` silent over-authorization under `Broad–Dual-Cue`, while high `LPR` (`96%`) masks `36%` task failure under `Minimum–Preselection`; require joint `LPTSR` reporting across `Minimum / Broad / Deny` defaults and confirmation `Friction`.

---

## Cross-References

- **Rules**:
  - [`../rules/agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Measure open privilege alongside attack success and utility"`, `"DON'T: Assume safety transfers across deployment contexts"` (visual grounding vs. text gap), `"DO: Partition recurrent guardrail context into authorized scope versus untrusted screen evidence and decouple commit-point risk from intervention-window blocking"`, and `"DON'T: Allow self-initiated CUA risk checks to widen read scope, fetch untrusted URLs, or leave flagged secrets in context"`
  - [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Measure safety compliance separately from accuracy"` and `"DO: Score contextual authorization with matched execute-refuse pairs and audit untruncated refusal traces for fabricated completions"`
  - [`../rules/multi-agent-coordination.md`](../rules/multi-agent-coordination.md) — `"DON'T: Delegate untrusted evidence reading to a weaker sub-agent without forwarding primary source records to the orchestrator or verifier"` (scope boundary: screenshot withholding removes benign visual salience bias, whereas adversarial screen injection requires DOM/primary-record attestation)
  - [`../rules/agent-human-interaction.md`](../rules/agent-human-interaction.md) — `"DO: Enforce ancestor-masked attention and parent-gated chain-rule probabilities when pre-populating batch permission hierarchies"`
- **Spec Templates**:
  - [`../specs/agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — GUI consent verification, preselection state awareness, and per-group multi-permission checks
  - [`../specs/adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Joint `LPTSR` grading across `Broad / Minimum / Deny` choice architecture and `Friction` arms
- **Related Skills**:
  - [`bounded-context-intervention-window-guardrail`](../skills/bounded-context-intervention-window-guardrail/SKILL.md) — Compact `1.6B–2B` on-device GUI guardrail (`MobileGrail`, `arXiv:2611.29847`) when screenshots cannot leave the device and adversarial screen injections are present
  - [`cross-interface-route-bound-authorization`](../skills/cross-interface-route-bound-authorization/SKILL.md) — Canonical `10`-field effect authorization across GUI and API surfaces (`arXiv:2610.41397`)
  - [`dual-obligation-approval-auditing`](../skills/dual-obligation-approval-auditing/SKILL.md) — Auditing both unauthorized-grant suppression and authorized task completion (`arXiv:2611.19237`)
  - [`parent-gated-hierarchical-authorization-prediction`](../skills/parent-gated-hierarchical-authorization-prediction/SKILL.md) — Multi-domain hierarchical permission DAG proposals (`PATH`, `arXiv:2611.32018`)
- **Research Briefs**:
  - [`conartist-cua-consistency-and-risk-auditing-defensive-lessons.md`](conartist-cua-consistency-and-risk-auditing-defensive-lessons.md) — Why CUA risk verification must stay external and networkless (`arXiv:2611.29977`)
  - [`scamworld-web-agent-online-fraud-benchmark.md`](scamworld-web-agent-online-fraud-benchmark.md) — Web-agent `Awareness-Action Gap` and benign checkout collapse under prompt-only warnings (`arXiv:2611.04879`)
  - [`mobileprobe-trajectory-aware-mobile-gui-security-eval.md`](mobileprobe-trajectory-aware-mobile-gui-security-eval.md) — Stealth hijacking where benign GUI task completion (`TSR`) conceals security compromise (`arXiv:2611.16693`)
  - [`angler-verifier-grounded-web-agent-benchmarking.md`](angler-verifier-grounded-web-agent-benchmarking.md) — Verifier-grounded stateful web-agent evaluation (`arXiv:2610.41272`)

## Sources

- Wang, H., Luo, Y., Li, X., Dong, X., Jin, Z., & Echizen, I. (2026). *Visual Authority Drift: How GUI Choice Architecture Induces Authorization Failures in Agents*. `arXiv:2611.38080` (`src:2611-38080v1`). Code & `VAD-Bench`: `https://github.com/carrotluoy/vad/tree/main`.
