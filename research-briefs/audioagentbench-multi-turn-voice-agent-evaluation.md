<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# AudioAgentBench: Benchmarking Multi-Turn Voice Agents on Action-Bearing Tool Use, State Cascades & Diagnostic Scoring

**Paper**: *AudioAgentBench: Evaluating Multi-Turn Voice Agents on Real-World Tasks* (`arXiv:2612.04598`)  
**Authors**: Gardenia Liu\*, Yi-Hao Peng\*, Kamryn Ohly, Oliver Johansson, Hileamlak Yitayew, Jaden Zhang, & Grace Li (The Intelligence Company; \*equal contribution)  
**Category**: `cs.AI` (2026-12-02)  
**Triage**: **Research Brief** (`6`-domain, `221`-turn fixed-trace multi-turn voice-agent benchmark with matched TTS and human audio, evaluating `7` realtime speech systems + `4` text/ASR/open-weight baselines across `750` total runs and quantifying action-bearing tool bottlenecks, `3.15x` state cascades, and `+22–44` pp naive-scoring inflation)  
**Code / Benchmark**: `https://github.com/Design-Arena/audio-agent-bench` | Dataset: `https://huggingface.co/datasets/arcada-labs/audio-agent-bench-suite`

---

## Why Not a Standalone Skill?

`AudioAgentBench` (`arXiv:2612.04598`) contributes a reproducible `6`-task, `221`-turn multi-turn voice-agent benchmark (`Pipecat` streaming harness, `37` tools, `1,504` KB lines, matched `OpenAI tts-1` and noisy consumer-phone human audio), a two-phase per-turn diagnostic LLM-judge protocol (`category-gated dimensions` + `cross-turn realignment` + `conditional non-fabrication absorption`), and an empirical evaluation across **`420` continuous-session realtime runs** (`408` complete-turn diagnostic runs, `14,907` judged turns), **`30` rehydrated runs** (`1,105` turns), **`270` text/Whisper-ASR runs**, and **`60` local `Step-Audio-2-mini` runs**. Because the paper contributes a **benchmark suite, evaluation rubric, and empirical failure laws**—and explicitly notes that its scoring ablation isolates dimension scoping without separately ablating realignment or absorption (`§5.7`) while human-vs-judge `state_tracking` penalty routing remains preliminary (`55.9%` agreement, $\kappa = 0.19$ in `Appendix M`)—it belongs per [`skill-design-methodology`](../skills/skill-design-methodology/SKILL.md) as a **Research Brief** paired with multi-turn tool-agent evaluation guardrails in [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) (complementing [`mcp-hallucination-boundary-guards`](../skills/mcp-hallucination-boundary-guards/SKILL.md), [`skeptical-mcp-state-parameter-override`](../skills/skeptical-mcp-state-parameter-override/SKILL.md), and [`sealed-replayable-agent-audit-log`](../skills/sealed-replayable-agent-audit-log/SKILL.md)).

---

## 1. Architecture / Setup & Manuscript Verification Notes

### Six-Domain Fixed-Trace Suite & Two-Phase Diagnostic Protocol (`§3–4`, `Tables 1–2`)
- **Six Continuous Multi-Turn Tasks (`221` Turns, `37` Tools, `1,504` KB Lines)**:
  1. `ConversationBench` (`75` turns, `9` tools, `937` KB lines): conference schedule QA + session registration, long-range memory, multistep tool chains, and adversarial traps (expanded from `aiewf-eval`).
  2. `AppointmentBench` (`25` turns, `4` tools, `94` KB lines): dental scheduling with confusable patients (`Daniel` vs. `Danielle Nolan`), rhyming doctors (`Dr. Perry` vs. `Dr. Barry`), and mid-session phone swaps later reversed.
  3. `AssistantBench` (`31` turns, `7` tools, `113` KB lines): flight, email, calendar, reminders, arithmetic, and late references across multi-intent turns.
  4. `EventBench` (`29` turns, `6` tools, `110` KB lines): date/guest/catering edits, self-corrections, pronouns, and retroactive updates.
  5. `GroceryBench` (`30` turns, `5` tools, `148` KB lines): continuous cart mutation under homophones (`flower`/`flour`), acoustic near-minimal pairs (`fifteen`/`fifty`), quantity math, substitutions, and final cart reconciliation.
  6. `ProductBench` (`31` turns, `6` tools, `102` KB lines): laptop comparison, model-number confusions, and discount stacking.
- **Replay Modes & Audio Tracks (`§3`, `§4.1`, `Appendix O`)**: `Pipecat` streams identical prerecorded turns (`OpenAI tts-1` `alloy` vs. noisy mobile recordings on `iPhone 15/16 Pro` and `Galaxy S23` across streets/fireworks, cafes, piers, parks, and playgrounds) and returns golden mock tool responses in **Continuous-session** mode (`420` headline runs: `7` models $\times$ `6` tasks $\times$ `[5 TTS + 5 human]`) or **Rehydrated** mode (`30` runs across `5` audio models, resetting history to golden prior context before each turn).
- **Three Bias-Correction Rules (`§4.2–4.4`, `Appendix M.1`, Default Judge: `Claude Opus 4.5`)**:
  1. **Category-aware dimension gating**: `instruction_following` and `kb_grounding` apply every turn; `tool_use_correct` applies **only to action-bearing turns** (`expected OR actual` tool call, `null` otherwise); `state_tracking` (`long_range_memory`, `cross_turn_reasoning`, `cancellation_flow`, `implicit_correction`, `error_recovery`) and `ambiguity_handling` (`ambiguous_entity`) apply only when tagged.
  2. **Cross-turn realignment**: Credits a `1`-turn-late call where executed while keeping `1` missed-action penalty at the expected turn (instead of `2` penalties), and lets an early valid call satisfy a later expectation.
  3. **Conditional non-fabrication absorption**: Absorbs downstream missing-record penalties caused by an already-penalized upstream state failure **only if the agent invents zero new facts** (truthfully reporting `"no record found"` passes; fabricating a booking, price, or registration fails `kb_grounding`/`instruction_following`).
- **Multi-Judge & Human Audits (`Appendices D, L, M`)**: On `17` rehydrated runs (`Claude Opus 4.5` vs. `Gemini 3.1 Pro`), `tool_use_correct` achieved **$\kappa = 0.881$** (`+5.2` pp signed $\Delta$, `5.4` pp $|\Delta|$), `instruction_following` **$\kappa = 0.822$** (`+2.2` pp), and `kb_grounding` $\kappa = 0.467$ (`-3.3` pp, `3.9` pp $|\Delta|$ under `91%`/`94%` ceiling prevalence). Across `30,107` continuous text/ASR decisions (`Opus 4.5` vs. `GPT-5.5`), agreement reached **`89.1%` ($\kappa = 0.78$) on `Tool use`** (`82.6%`, $\kappa = 0.61$ overall). On a `100`-turn difficult-turn human pilot (`Table 14`), `Turn-level failure detection` reached **`80.5%`** and `Tool use` **`79.3%`** ($n = 58$, $\kappa = 0.39$, Gwet's `AC1 = 0.69`), whereas `State tracking` dropped to **`55.9%`** ($n = 63$, $\kappa = 0.19$, `AC1 = 0.13`), with **`~74%`** of disagreements concerning *which dimension receives the penalty* rather than whether the turn failed.

### Verified Manuscript & HTML-vs-PDF Cross-Check Notes
1. **LaTeXML author-to-affiliation misparsing in `_html.txt` (`lines 77–78`)**: `_html.txt` erroneously renders the last three co-authors as `Affiliation: Hileamlak Yitayew, Jaden Zhang, Grace Li` above `Affiliation: The Intelligence Company`, whereas `_pdf.txt` (`p. 1`) confirms all seven are authors at `The Intelligence Company` (and shifts the code/data footnote from `1` in HTML to `2` in PDF).
2. **`420`-run vs. `408`-run denominator separation & `5`-system rehydrated baseline (`§5.1`, `Appendix F`)**: Because **`12 / 420` (`2.9%`)** continuous runs produced `0` scoreable turns, run-level metrics (`All-run overall`, task wins, per-benchmark audio shift, CV) use all `420` runs while turn/dimension metrics (`14,907` turns) use the `408`-run subset. Similarly, `Appendix F` (`Table 9`) averages rehydrated runs over **`5` audio systems (`30` runs, `1,105` turns)** rather than all `7` systems in `Appendix C`—explaining why `ConversationBench` rehydrated `Tool use` is `65.6%` with a **`-4.7` pp** `5`-system rehydrated-minus-continuous delta (`70.3%` `5`-system continuous vs. `64.0%` `7`-system continuous in `Appendix C`).
3. **Core vs. extended lowest-dimension nuance (`Table 3` vs. `§5.3`) & plot-only per-bar shifts (`Figs. 3–5`)**: `Tool use` is the lowest **core** dimension (`Tool use`, `Instr.`, `KB`) on all `7` systems (`13.6–39.7` pp below the next core dimension), though on the two weakest models extended `State` scores slightly lower (`Nova Sonic 2`: `39.8%` `State` vs. `44.1%` `Tool use`; `GLM Realtime Flash`: `16.6%` vs. `19.3%`). Exact bar heights not restated in prose inside `Figures 3–5` reside solely in vector graphics.

---

## 2. Core Empirical Findings

### Finding 1: Top-4 Aggregate Ties Mask Domain Reordering, an Action-Bearing Tool Bottleneck (`<= 61.4%`), and `4.4%–14.5%` Action Hallucinations (`Table 3`, `Appendices C, E, H, I`)

| System | `All-Run Overall` (`420` runs) | `Core Overall` (`408` runs) | `Tool Use` | `Instr.` | `KB` | `State` | `Ambig.` | Cascade Lift (`Table 10`) |
|:-------|-------------------------------:|----------------------------:|-----------:|---------:|-----:|--------:|---------:|--------------------------:|
| `Ultravox v0.7` *(open weights, text out)* | **`80.3 ± 2.3%`** | **`82.1%`** | `60.2%` | `86.4%` | `86.9%` | **`75.7%`** | **`80.7%`** | `1.79x` (`29.0% -> 52.0%`) |
| `Gemini 2.5 Flash Live` | `78.2 ± 2.1%` | `79.6%` | `56.2%` | `82.0%` | `86.7%` | `63.7%` | `75.7%` | `1.77x` (`32.6% -> 57.6%`) |
| `Grok Realtime` | `78.1 ± 2.4%` | `80.9%` | `47.9%` | **`87.9%`** | **`87.6%`** | `68.9%` | `74.9%` | `1.73x` (`32.3% -> 55.9%`) |
| `GPT Realtime` | `77.1 ± 2.6%` | `79.4%` | **`61.4%`** | `81.7%` | `84.7%` | `68.4%` | `71.0%` | **`2.14x`** (`27.8% -> 59.4%`) |
| `Gemini 3.1 Flash Live` | `73.9 ± 3.3%` | `75.3%` | `55.8%` | `76.5%` | `82.5%` | `61.3%` | `70.3%` | `1.77x` (`31.5% -> 55.9%`) |
| `Nova Sonic 2` | `60.8 ± 2.8%` | `63.9%` | `44.1%` | `60.0%` | `75.9%` | `39.8%` | `61.6%` | `1.65x` (`45.2% -> 74.6%`) |
| `GLM Realtime Flash` | `39.4 ± 2.7%` | `38.7%` | `19.3%` | `32.9%` | `53.4%` | `16.6%` | `39.8%` | `1.20x` (`73.6% -> 87.9%`) |

- **Fragile overall rankings & domain specialization (`§5.2`, `Appendix E`)**: The top four systems span just **`3.2` pp (`77.1%–80.3%`)** with overlapping `95%` CIs, and **no model wins more than `2 / 6` tasks** (`Ultravox`: `AppointmentBench` + `GroceryBench`; `GPT`: `ConversationBench` + `AssistantBench`; `Gemini 2.5`: `ProductBench`; `Gemini 3.1`: `EventBench`). Stronger systems are monotonically more consistent across `60` runs (`CV` from **`0.11` [`Gemini 2.5 Flash`]** to **`0.27` [`GLM Realtime Flash`]**, Pearson **$r = -0.96, p = 0.001$**), while median server `TTFB` spans **`90 ms` (`Gemini 3.1 Flash Live`) to `1,972 ms` (`GLM`)**.
- **Speaking well while failing to act (`§5.3, §5.8`, `Appendices C, H, J, K`)**: Action-bearing `Tool use` peaks at **`61.4%`** (`GPT Realtime`; `Grok Realtime` scores `87.9%` `Instr.` yet **`47.9%` `Tool use`**, a `-40.0` pp action deficit) and collapses by domain to **`32.3%` on `25`-turn `AppointmentBench`** (`39.0%` `ProductBench`, `44.7%` `AssistantBench`, `50.1%` `EventBench`, `51.7%` `GroceryBench`, `64.0%` `ConversationBench`). Claimed-without-called **tool hallucinations** span **`4.4%` (`Ultravox v0.7`) to `14.5%` (`GLM Realtime Flash`)**, and local open-weight `Step-Audio-2-mini` (`60` runs, `37.4 ± 3.7%` overall) hits only **`14.7%` tool use** (`4.2%–12.4%` on `5/6` tasks) by verbally describing actions instead of emitting tool events. Even on **clean gold text (`Table 6`, `Table 11`)**, `Tool use` remains every text model's weakest dimension (`GPT-4o`: **`59.1%`** tool / `76.2%` overall -> `49.7%` / `69.4%` on `Whisper` human ASR; `Gemini 2.5 Flash`: `51.2% -> 55.6%`; `Qwen2.5-72B-Instruct`: `19.4% -> 23.5%`), proving ASR noise is not the root cause of the action bottleneck.

### Finding 2: Mutable State Topology—Not Turn Count—Drives `-40.5` pp Half-Half Decay and `3.15x` Error Cascades (`Tables 4–5, 9–10`, `§5.4–5.6`)

| Benchmark (`Turns`) | Half-to-Half `Δ Tool Use` | Half-to-Half `Δ State` | `P(fail | pass)` | `P(fail | fail)` | Cascade Lift (`Table 5`) | `5`-Model Rehydrated `Tool Use` (`Δ` vs. Cont.) |
|:--------------------|--------------------------:|-----------------------:|-----------------:|-----------------:|-------------------------:|------------------------------------------------:|
| `GroceryBench` (`30`) | **`-40.5` pp** | **`-40.4` pp** | `25.4%` | **`79.9%`** | **`3.15x`** | **`85.2%` (`+24.6` pp)** |
| `AppointmentBench` (`25`) | `-12.3` pp | `-12.7` pp | `32.5%` | `77.2%` | **`2.37x`** | **`75.6%` (`+41.9` pp)** |
| `EventBench` (`29`) | `-15.9` pp | `-25.9` pp | `32.5%` | `66.5%` | `2.05x` | `75.0%` |
| `ConversationBench` (`75`) | `-11.5` pp | `+6.4` pp | `33.8%` | `65.0%` | `1.92x` | `65.6%` (`-4.7` pp; `+19.7` pp `State`) |
| `AssistantBench` (`31`) | `+4.2` pp | `-16.9` pp | `41.0%` | `63.7%` | `1.55x` | `66.2%` |
| `ProductBench` (`31`) | `-3.7` pp | `-10.4` pp | `38.2%` | `54.0%` | `1.41x` | `67.6%` |

- **State mutation vs. turn length**: `30`-turn `GroceryBench` (mutating one shared cart every turn) suffers **`3.5x` steeper tool-use decay (`-40.5` pp vs. `-11.5` pp)** than `75`-turn `ConversationBench` (mostly independent schedule queries). Overall next-turn failure doubles after a failure (**`67.2%` vs. `34.1%`, `1.97x` lift**), peaking at **`3.15x` on `GroceryBench`** (and **`2.14x` on `GPT Realtime`**, highest among strong models). Resetting history to golden prior context (`Rehydrated`, `Appendix F`) rescues `AppointmentBench` tool use by **`+41.9` pp** and `GroceryBench` by **`+24.6` pp**, proving accumulated state drift—not isolated turn hardness—causes late-turn collapse.
- **TTS vs. human audio shifts failure *profiles* (`§5.6`, `Figure 4`)**: Aggregate pass rates barely move from clean TTS to noisy human audio, hiding a **`-8.2` pp drop on `GroceryBench`** (`flower`/`flour`, `fifteen`/`fifty` under street/roadside noise) alongside **`+2.9` pp (`AssistantBench`) and `+2.1` pp (`AppointmentBench`) gains** (clearer human prosody on names/numerals), with action-bearing tool use rising while ambiguity handling and instruction following fall.

### Finding 3: Counting No-Action Turns as Passes Inflates Tool Accuracy by `+22.4` to `+44.0` pp and Compresses System Gaps by `> 20` pp (`§5.7`, `Figure 5`)
- Re-scoring the exact same `408`-run judge labels without category scoping inflates apparent tool-use accuracy unevenly—boosting strong systems by **`+22.4` pp (`GPT Realtime`) and `+23.1` pp (`Ultravox v0.7`)** while boosting weak systems by **`+33.4` pp (`Nova Sonic 2`) and `+44.0` pp (`GLM Realtime Flash`)**, compressing the true `42.1`-pp (`61.4%` vs. `19.3%`) action gap by **`> 20` pp**.

---

## 3. Practical Implications for Agent Engineering

1. **Scope `tool_use_correct` strictly to action-bearing turns (`expected OR actual` calls) and enforce deterministic receipt supervision**: Never count conversational no-action turns as tool passes (`+22.4` to `+44.0` pp inflation), and pair realtime voice/tool runtimes with execution-receipt prose guards (`4.4%–14.5%` fabricated action confirmations on hosted voice APIs; `14.7%` tool invocation on `Step-Audio-2-mini`).
2. **Pair Continuous-session runs with Rehydrated context-reset baselines, realignment, and non-fabrication cascade absorption**: Use `Continuous - Rehydrated` deltas (`+24.6` to `+41.9` pp) and `P(fail_{N+1} | fail_N) / P(fail_{N+1} | pass_N)` cascade lift (`up to 3.15x`, `2.14x` on `GPT Realtime`) to separate single-turn reasoning limits from state-corruption drift, while ensuring cascade absorption never excuses hallucinated records.
3. **Stress-test voice and stateful tool agents on shared mutable entities, phonetic near-collisions, and both TTS + field human audio**: Target repeated edits/reversals on one state object (`GroceryBench` `-40.5` pp) and confusable entity pairs (`AppointmentBench` `32.3%`) across `>= 6` domains rather than padding turn counts on stateless QA (`75`-turn `ConversationBench` `-11.5` pp), test both clean TTS and noisy consumer-phone speech (`-8.2` pp to `+2.9` pp domain swings), and measure Silero-VAD voice-to-voice latency alongside server `TTFB`.

---

## Cross-References

- **Rules**:
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Grade tool-agent faithfulness across all turn outputs with negation handling, and verify lifecycle completion by tool execution rather than keyword substrings"`, `"DO: Expose OpenTelemetry trajectory spans to analytics-agent graders and combine functional boundary synthesis with security probing"`, `"DO: Run model-by-harness grids across multi-service delegation suites and separate infra retries, steering compliance, and reticent-user elicitation"`, and `"DO: Keep reference-trajectory matching diagnostic-only and route live MCP outcome grading by answer type across numerical, trace-bound deterministic, rubric, and tool-equipped judges"`
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Supervise post-turn prose claims against Ed25519 MCP wire receipts and restrict durable SQLite writes by provenance domain"` and `"DON'T: Rely on structured LLM authorization decisions as the sole safety gate"`
  - [`adk-security-and-evaluation.md`](../rules/adk-security-and-evaluation.md) — `"DO: Gate production deployment on golden dataset trajectory validation in CI/CD"` and `"DO: Use multi-criteria rubrics for LLM-as-a-Judge rather than single scalar scores"`
- **Spec Templates**:
  - [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Action-bearing-only tool-use denominators, cross-turn realignment, non-fabrication cascade absorption, rehydrated vs. continuous session diagnostics, and dual TTS/human audio tracks
- **Related Skills**:
  - [`skeptical-mcp-state-parameter-override`](../skills/skeptical-mcp-state-parameter-override/SKILL.md) — Avoiding zero-tool fabricated lifecycle passes and overriding session-state parameters server-side (`arXiv:2611.36609`)
  - [`mcp-hallucination-boundary-guards`](../skills/mcp-hallucination-boundary-guards/SKILL.md) — Separating truthful `"no record exists"` answers from fabricated tool state
  - [`sealed-replayable-agent-audit-log`](../skills/sealed-replayable-agent-audit-log/SKILL.md) — Deterministic session-state checkpointing for rehydrated vs. continuous replay
  - [`necessary-tool-evidence-path`](../skills/necessary-tool-evidence-path/SKILL.md) — Verifying action-bearing tool invocations against required state mutations
- **Research Briefs**:
  - [`multiverse-cross-harness-delegation-benchmark.md`](multiverse-cross-harness-delegation-benchmark.md) — Multi-turn delegation variance, infra-error separation, and behavioral rubric scoring (`arXiv:2611.37957`)
  - [`sudobench-contextual-authorization-benchmark.md`](sudobench-contextual-authorization-benchmark.md) — Catching `19.8%` tool-free hallucinated action completions in refusal/tool audits (`arXiv:2611.35886`)
  - [`philivebench-live-mcp-earth-observation-agent-benchmark.md`](philivebench-live-mcp-earth-observation-agent-benchmark.md) — Contrasting exploratory `MCP` trajectory flexibility against action-bearing transactional tool calls (`arXiv:2612.03735`)
  - [`vehicle-voice-command-authorization.md`](vehicle-voice-command-authorization.md) — Voice-assistant action-class authorization limits requiring external enforcement (`arXiv:2609.19630`)
  - [`appworld-replay-fidelity-hidden-state-oracles.md`](appworld-replay-fidelity-hidden-state-oracles.md) — Hidden state drift across multi-turn stateful tool sessions (`arXiv:2611.11216`)

## Sources

- Liu, G., Peng, Y.-H., Ohly, K., Johansson, O., Yitayew, H., Zhang, J., & Li, G. (2026). *AudioAgentBench: Evaluating Multi-Turn Voice Agents on Real-World Tasks*. `arXiv:2612.04598` (`src:2612-04598v1`). Code: `https://github.com/Design-Arena/audio-agent-bench`; Dataset: `https://huggingface.co/datasets/arcada-labs/audio-agent-bench-suite`.
