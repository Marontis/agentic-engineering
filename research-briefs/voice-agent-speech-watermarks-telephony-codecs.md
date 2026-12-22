<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Speech Watermarks Through Telephony Codecs: Why Clean-Audio Verifiers & Passive Deepfake Detectors Fail for Voice Agents

> **Source**: *Can a Callee Still Detect an AI Caller's Watermark? Speech Watermarks Through Telephony Codecs* — Xuechun Luo, Ray Zhang, Haoyu Zhou, Chenchen Ma, & Weicheng Wang (arXiv:2612.29798) (`src:2612-29798`)  
> **Category**: `cs.CR` / `cs.SD` / `eess.AS` (2026-12-17)  
> **Triage**: **Research Brief** (pre-registered empirical evaluation of `7` released speech-watermark configurations [`6` families] and `5` `ASVspoof` passive deepfake detectors across standards-verified `3GPP` `AMR-NB`/`AMR-WB`/`EVS`, `ITU-T` `G.711`/`G.722`/`G.729`, and `Opus` cellular, SIP-agent, and PSTN tandem channels under negligent, stripping, and forging operators)

---

## Why Not a Skill?

Evaluated under `skill-design-methodology`:
- **Specificity**: `3/3` (`9/10`) — rigorous, hash-chained pre-registered measurement (`Original 7302ecc9` + `4` pre-measurement amendments + separate synthetic-host pre-registration `bc9a868f`, `Table 12`) over `3GPP` byte-verified reference codecs (`344 / 344` `AMR-NB`, `414 / 414` `AMR-WB`, `3,589 / 3,589` `EVS`), `300` marked + `5,567` unmarked calibration utterances, `300` marked + `5,559` unmarked speaker-disjoint appraisal utterances (`73` speakers), `3` open voice-cloning TTS hosts (`Chatterbox`, `CosyVoice 2`, `F5-TTS`), and `3` verifier repairs (channel-matched threshold recalibration, $k \in \{0, 8, \dots, 320\}$ sample offset search, and a `1D-Conv + GRU + attention` frozen-detector decoder).
- **Abstractness / Subtask Granularity**: `1.5/3` (`4/10`) — this is a **negative diagnostic benchmark** proving that **no tested configuration or verifier repair (`0 / 9` human-host cells in `Table 7`; `0 / 21` synthetic-host pairs in `§4.1`) satisfies a realistic detection, false-accept, and speech-quality budget across mobile and PSTN tandem paths**, and that public in-band speech watermarks cannot authenticate a calling agent's provider or freshness even when detected.
- **Utility Score**: `3 × 1.5 = 4.5 / 9 < 6` (`9 × 4 = 36 / 100 < 60`). Rather than packaging partial receiver repairs (`20–27 / 300` detection under speech-enhanced tandem transcoding!) as a standalone procedure, its actionable engineering mandates—testing voice-agent provenance against test-vector-verified cellular/tandem codecs with offset-calibrated channel thresholds, avoiding short `10`-bit uncalibrated payload gates, and pairing any regulatory audio disclosure mark with out-of-band cryptographic call provenance—belong in [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) and this brief.

---

## Core Concept

Production AI voice agents reach PSTN and mobile callees through SIP trunks (`8 kHz` `G.711` $\mu$-law on Twilio/ElevenLabs, `16 kHz` `G.722`) that traverse parametric analysis-by-synthesis cellular codecs (`AMR-NB 12.2 kb/s`, `AMR-WB 12.65 kb/s`, `EVS 13.2 kb/s`) and—whenever networks do not negotiate transcoder-free operation (`3GPP TS 28.062` / `GSMA IR.65`)—decode and re-encode through an intervening `G.711` landline gateway (`P4a`: `AMR-NB -> G.711` $\mu$-law `-> AMR-NB`). Regulatory frameworks (FCC TCPA AI-voice declaratory ruling, EU AI Act Article 50) and contact-center vendors increasingly propose **inaudible speech watermarks** or **passive deepfake detectors** so callees or screening agents can identify AI callers.

Luo et al. build a deterministic `-26 dBov` (`ITU-T P.56`) offline telephony suite verified byte-for-byte against official standards test vectors—crucially discovering during qualification (`§3`) that **a statically linked `ffmpeg` `AMR-NB` encoder matched `0` frames of the official `3GPP TS 26.074` reference output** and had to be excluded in favor of conformant `3GPP` fixed-point builds (`344 / 344` `AMR-NB`, `414 / 414` `AMR-WB`, `3,589 / 3,589` `EVS`), `ITU-T` `G.711`/`G.722` (`5 / 5`), `bcg729` (`7 / 7` enc, `10 / 10` dec, `6 / 6` CNG), and `RFC 8251` `Opus` (`24 / 24` at `16` and `48 kHz`). Across `7` released watermark configurations (`AudioSeal` base & streaming, `Perth`, `AWARE`, `WavMark`, `Timbre`, `CRAW`; `SilentCipher` failed positive control) and `5` `ASVspoof 2019 LA` passive countermeasures (`SSL-AASIST`, `XLSR-Mamba`, `AASIST`, `AASIST-L`, `RawGAT-ST`; `ASVspoof 5` baseline failed clean positive control at `34.4%` EER), the study separates **verifier bugs** from **fundamental channel and authentication limits**.

---

## Key Findings

### 1. Default-Rule Collapse & Verifier Desynchronization vs. Tandem Stripping (`§§4–6`, `Tables 3–7, 10–11`)

| Watermark / Repair (`300` marked appraisal clips; `5,559` human negatives) | Clean `C0` (`ViSQOL` / `UTMOS`, `NI`) | `P1` `AMR-WB` (`12.65k`) | `P2` `EVS` (`13.2k`) | `P3` `AMR-NB` (`12.2k`) | `P4a` Tandem (`AMR-NB -> G.711 -> AMR-NB`) | `P4a+A` (`WebRTC` NS+VAD + Tandem) | Deliberate Wideband Strip (`ViSQOL 3.34`) |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **`AudioSeal` (default `p > 0.5`)** | `300` (`4.33 / 3.97`, **yes**) | `10` (`-96.7 pp`) | `130` | `12` (`-96.0 pp`) | **`0`** | **`0`** | **`0`** |
| **`AudioSeal (str.)` (default)** | `300` (`3.75 / 3.91`, no; $\alpha=0.5$: **yes**) | `0` | `279` | `0` | **`0`** | **`0`** | **`0`** |
| **`Perth` (default frame mean `> 0.5`)** | `299` (`145` clean FA! `4.40 / 3.94`, **yes**) | `286` | `277` | `250` | **`111` (`-62.7 pp`)** | **`37`** | **`46`** |
| **`AWARE` (default `conf >= 0.5`)** | `300` (`4.33 / 3.80`, no; `tol=9`: **yes**) | `246` | `240` | `225` | **`60` (`-80.0 pp`)** | **`72`** | **`11`** |
| **`WavMark` (`16`-bit exact)** | `300` (`3.81 / 3.91`, no) | `27` | `9` | `3` | **`0`** | **`0`** | **`0`** |
| **`Timbre` (`10`-bit exact)** | `300` (`3.57 / 3.78`, no; `C1a=256, C1b=254`) | `295` | `259` | `108` | **`29`** | **`24`** | **`92`** |
| **`CRAW` (`10`-bit ECC)** | `300` (`2.51 / 3.51`, **no** — lowest quality) | `300` | `300` | `298` | **`294`** (`0/300` calibrated on `P2`/`P3`!) | `297` | **`289`** |
| *Repair*: **`AudioSeal` recalibrated** (`TP / FA`) | — | `100 / 1` | **`292 / 2`** | `132 / 2` | `14 / 1` | `0 / 11` (worst `+A`) | — |
| *Repair*: **`AudioSeal` + offset search** (`k in 0..320`, step `8`) | — | **`297 / 3`** | `290 / 2` | **`296 / 7`** | **`128 / 3`** | — | — |
| *Repair*: **Learned `1D-Conv+GRU+Attn` decoder** (`2` seeds) | — | `300 / 8`, `300 / 10` | `299 / 6`, `295 / 4` | `298 / 4`, `298 / 3` | **`232 / 2`, `209 / 1`** (`+34.7` / `+27.0 pp`) | **`27 / 300`, `20 / 300`** | — |

- **Two Distinct Failure Mechanisms (`§6`)**:
  1. *Verifier desynchronization & clean-threshold mismatch on single cellular hops*: `AMR-WB`, `AMR-NB`, and `P4a` decoders introduce modal delays of **`95` samples (`5.9 ms`), `79` samples, and `159` samples** (`0` on `EVS`). Even without a codec (`C0`), trimming $k \in \{0, 16, \dots, 304\}$ samples drops `AudioSeal` as low as `10 / 50` (`mean p: 1.0 -> 0.236` at $k = 64$, `0.999` at $k = 320$), whereas `Perth` and `AWARE` stay `50 / 50`. Trimming modal delay restores `AudioSeal` from `2 / 50 -> 43 / 50` (`AMR-WB`), `1 / 50 -> 43 / 50` (`AMR-NB`), and `0 / 50 -> 50 / 50` (`AudioSeal-str` `AMR-WB`). Meanwhile, on `0`-delay `EVS`, lowering `AudioSeal`'s clean `0.5` cutoff to the `6`th-largest of `5,567` channel-matched human negatives (`0.142`) recovers **`130 / 300 -> 292 / 300`** (`2 / 5,559` FA). A `12`th-order linear-prediction (`LPC`) control leaves `>= 196 / 200` (`>= 98%`) detections intact across all marks (`50 / 50` `WavMark`), confirming CELP spectral envelope estimation alone is not the culprit.
  2. *Genuine signal destruction across SIP link formats & PSTN tandem transcoding*: Documented agent SIP paths (`Table 4`) already break default detectors (`\mu`-law `-> G.729`: `0 / 300` `AudioSeal`, `0 / 300` `WavMark`, `22 / 300` `Timbre`, `27 / 300` `AWARE`; even mild `16 kb/s Opus` drops `AudioSeal` to `102 / 300`). Across `P4a` tandem transcoding, `0 / 9` quality-qualified (`NI`: one-sided `95%` bootstrap lower bound $> -0.1$ vs. `AudioSeal` on both `ViSQOL` [`4.33`] and `UTMOS` [`3.97`]) presence/payload configurations pass the pre-registered matched-budget check (`>= 90%` detection and `95%` Clopper–Pearson FA upper bound $\le 10^{-3}$, i.e., `<= 1 / 5,559` FA across all `8` mobile profiles `P1–P4a` and `P1+A–P4a+A`; `Table 7`). Pooling negatives into a realistic **channel-blind threshold** drops `Perth` to **`88 / 300`** on `P4a` and **`22 / 300`** on `P4a+A`. Straight-through codec-in-the-loop fine-tuning ($y + \mathrm{sg}(C(y) - y)$, `1.72` GPU-h) degraded `ViSQOL` by **`-0.185`**, underperformed baseline on `P4a` (`130` vs. `136 / 300` calibration) and collapsed on held-out `EVS` (`74 / 300`).
- **Synthetic TTS Hosts Are Even Harder (`§4.1`, `Table 5`)**: Across `300` `Chatterbox`, `300` `CosyVoice 2`, and `298` `F5-TTS` voice-cloned clips speaking identical transcripts, **`0 / 21` `(configuration, host)` pairs met even the `>= 90%` detection condition** (`AudioSeal` dropped `-34.6 pp` [`95% CI [-41.9, -27.1]`] on `F5-TTS` vs. human speech after `EVS`, `26 / 298` vs. `130 / 300`; `Perth` dropped `-27.3 pp` on `CosyVoice 2` after `P4a`, `29 / 300` vs. `111 / 300`), while calibrated false accepts on unmarked TTS stayed `<= 2` across all `243` cells.

### 2. Short-Payload False-Accept Floor, Deliberate Stripping & Residual Forgery (`§§5, 7, 9`, `Table 8`)

- **Why `10`-Bit Payloads Collapse to `0 / 300` Under Strict False-Accept Calibration (`§5`, `§9`)**: Under near-uniform random bit decoding on unmarked human speech, a `10`-bit payload matches a target codeword by chance at $2^{-10} = 1 / 1,024$, producing **`~5.4` exact `10 / 10` matches across `5,567` human calibration negatives** (`7` observed on `EVS`, `6` on `AMR-NB 12.2k`, `6` on `G.729`, `4` on `AMR-WB`, `4` on `P4a`). Whenever `>= 6` calibration negatives hit `1.0`, the `6`th-largest calibration threshold equals `1.0` and strict `score > threshold` rejects **`100%` (`0 / 300`)** of positives! Moreover, because the `6`th-largest of `5,567` calibration scores expects `~5` appraisal false accepts while `Clopper–Pearson <= 10^{-3}` over `5,559` negatives permits `<= 1` (`0.000853` at `1` vs. `0.00113` at `2`), empirical quantile thresholding without much larger calibration sets or longer payloads cannot certify $10^{-3}$ per-utterance false-accept bounds (even before multi-utterance call-level compounding).
- **Deliberate Standard-Codec Stripping & Public-Embedder / Transplant Forgery (`§7`, `Table 8`)**:
  - *Stripping*: A wideband standard-codec tandem selected on `20` calibration clips maintained **higher speech quality than `AMR-NB 12.2 kb/s`** (`median ViSQOL = 3.34` vs. `3.25`, paired median diff `+0.0961`, `95% CI [0.0141, 0.177]`, vs. `2.83` on `P4a`) while cutting default detections to **`0 / 300` (`AudioSeal`, `AudioSeal-str`, `WavMark`), `11 / 300` (`AWARE`), `46 / 300` (`Perth`), and `92 / 300` (`Timbre`)**—leaving only low-quality `CRAW` (`ViSQOL 2.51`, audible degradation) at `289 / 300`.
  - *Forgery & Non-Authentication*: Because released embedders are unkeyed and public, anyone can mark arbitrary speech; even without the embedder, transplanting a speaker's watermark residual onto another human speaker fooled `AudioSeal-str` on **`298 / 300` (`C0`) and `171 / 300` (`EVS`)**, `AudioSeal` on `102 / 300` (`C0`), `Timbre` on **`232 / 300` (`C0`), `108 / 300` (`AMR-WB`), and `65 / 300` (`EVS`)**, and `CRAW` on `63 / 300` (`C0`) (`0 / 300` on `AWARE`; `Perth` `10 / 300` `C0` vs. `6` unmodified false accepts). Conversely, `Perth`'s default rule falsely flagged **`145 / 5,559` (`2.6%`)** clean unmarked human utterances on `C0`!

### 3. Passive Deepfake Countermeasures Degrade & Over-Flag Human Callers (`§8`, `Table 9`, `Figure 4`)

Evaluating `5` `ASVspoof 2019 LA` detectors at fixed thresholds calibrated to flag `90%` (`9 / 10`) of `780` clean `ASVspoof` calibration spoofs:
- **Level-Normalization Sensitivity Before Any Codec**: Simply normalizing clean speech to `-26 dBov` (`C0`) jumped `ASVspoof` `390 + 390` EER from `1.3% -> 4.6%` (`AASIST`), `1.0% -> 5.6%` (`AASIST-L`), and `1.8% -> 2.8%` (`RawGAT-ST`) (`9.0%, 9.7%, 7.2%` after `P4a`).
- **Modern Voice-Cloner Blindness + Massive Human False-Alarm Inflation After Telephony**: Even self-supervised `SSL-AASIST` and `XLSR-Mamba` (`0.3% -> 0.5%` and `0.3% -> 0.8%` in-domain `ASVspoof` EER after `P4a`) suffered **`22.3% -> 32.7%` and `23.7% -> 40.3%` EER** on `300` `LibriSpeech` vs. `300` `Chatterbox` clips (`41.7%–43.3% -> 42.3%–43.7%` for `AASIST`/`AASIST-L`/`RawGAT-ST`), catching only `42 / 300` (`14.0%`, `SSL-AASIST`) and `138 / 300` (`46.0%`, `XLSR-Mamba`) clean `Chatterbox` clones while **human bona-fide false alarms exploded `3.9x–11.1x` after `P4a` tandem transcoding**: **`7 -> 78 / 300` (`26.0%`)** on `SSL-AASIST`, **`22 -> 186 / 300` (`62.0%`)** on `XLSR-Mamba`, **`35 -> 181 / 300` (`60.3%`)** on `AASIST`, **`55 -> 225 / 300` (`75.0%`)** on `AASIST-L`, and **`18 -> 89 / 300` (`29.7%`)** on `RawGAT-ST`!
- **CPU vs. GPU Floating-Point Nondeterminism (`§9`)**: GPU detector probabilities diverged from byte-identical cross-host CPU scores by $> 10^{-4}$ (the pre-registered parity tolerance), requiring all GPU-trained checkpoints to be evaluated strictly on CPU.

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `100%` of the LaTeXML HTML (`1,966` lines) against the `18`-page compiled PDF (`1,655` lines) confirmed `100%` byte-for-byte agreement across all `12` tables (`Tables 1–12`) and numerical claims, with three structural differences:
1. **Bibliography Sorting & Citation Index Shift (`[1]–[88]`)**: LaTeXML HTML orders bibliography items alphabetically by rendered author text (`3GPP AMR [1]`, `3GPP AMR-WB [2]`, `J. Jung [33]`, `Y. Özer [47, 48]`), whereas the compiled PDF (`pp. 12–14`) orders by BibTeX key/full surname (`AMR-WB [1]`, `AMR [2]`, `WEON JUNG [75]`, `ÖZER [87, 88]`), shifting nearly every numeric citation index `[33]–[88]` between HTML and PDF.
2. **PDF Vector Plots (`Figures 2–4`, `pp. 7–9`)**: Supply exact per-offset trim curves (`Figure 2`), `9`-band (`0–0.5` to `7–8 kHz`) codec-response correlation profiles (`Figure 3`), and per-profile (`clean, C0, P1, P2, P3, P4a`) human-flagged vs. `Chatterbox`-detected counts (`Figure 4`).
3. **Minor Verbatim Copy-Edit Artifact**: In `§8` (`HTML line 798` / `PDF p. 9`), the sentence `"on clean audio, SSL-AASIST flags 42 of 300 Chatterbox utterances..."` begins with a lowercase `"on"` in both formats.

---

## Relevance to Praxis

- **Voice-Agent Provenance & Codec-Channel Evaluation Guardrail (`agent-evaluation-quality.md`)**: Establishes that voice-agent screening gates and audio-watermark benchmarks must (1) verify codec builds against official `3GPP`/`ITU-T`/`RFC` test vectors (rejecting non-conformant `ffmpeg` wrappers), (2) evaluate single-hop, SIP-link, PSTN tandem (`AMR-NB -> G.711 -> AMR-NB`), and speech-enhancement (`+A`) channels separately on synthetic TTS hosts with offset search applied identically to channel-matched calibration negatives and test clips, (3) size payload bit-lengths against chance negative collision floors ($2^{-B}$), and (4) never treat in-band watermark presence/absence or passive deepfake scores as caller identity authentication, requiring out-of-audio cryptographic call provenance.

---

## Cross-References

- **Rules**:
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Gate voice-session and conversational action suites on action-bearing denominators, realignment, and non-fabrication cascade absorption"` and `"DO: Audit machine unlearning across all four axes (Forget, Retain, Leakage, Auditability), probe entity-anonymized activation scatter at 0.8x depth, and bound local-DP watermark utility"`
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DON'T: Let agents self-declare their identity"` and `"DON'T: Permit dialogue-driven identity authentication or self-issued credentials"`
  - [`agent-human-interaction.md`](../rules/agent-human-interaction.md) — `"DON'T: Let users authenticate to agents via conversation"` and `"DO: Pair full-duplex voice frontends with verbatim interleaved-text backend delegation, host-native plugins, and null-state writing barge-in heads"`
- **Spec Templates**:
  - [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Standards-verified telephony codec channel matrices and channel-matched false-accept calibration
  - [`agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Out-of-band cryptographic caller authentication over unauthenticated voice/media streams
- **Related Skills**:
  - [`assurance-grade-llm-judge-calibration-reporting`](../skills/assurance-grade-llm-judge-calibration-reporting/SKILL.md) — Calibration-sample uncertainty propagation when certifying strict false-alarm ceilings (`arXiv:2612.25066`)
  - [`multi-hop-delegation-auth-propagation`](../skills/multi-hop-delegation-auth-propagation/SKILL.md) — Cryptographic origin-signed caller identity binding (`arXiv:2611.07050`)
- **Research Briefs**:
  - [`audioagentbench-multi-turn-voice-agent-evaluation.md`](audioagentbench-multi-turn-voice-agent-evaluation.md) — Multi-turn realtime voice-agent tool-use benchmarking (`AudioAgentBench`, `arXiv:2612.04598`)
  - [`vehicle-voice-command-authorization.md`](vehicle-voice-command-authorization.md) — Safety-critical voice-command authorization boundaries
  - [`watermarks-without-verification.md`](watermarks-without-verification.md) — Governance and verification gaps in AI watermarking under EU AI Act Article 50
  - [`bell-budgeted-watermark-localization.md`](bell-budgeted-watermark-localization.md) — Strict FWER/FDR control in watermark detection (`BELL`)
  - [`local-dp-sequence-watermarking.md`](local-dp-sequence-watermarking.md) — Utility-vs-detectability trade-offs in sequence watermarking

## Sources

- Luo, X., Zhang, R., Zhou, H., Ma, C., & Wang, W. (2026). *Can a Callee Still Detect an AI Caller's Watermark? Speech Watermarks Through Telephony Codecs*. `arXiv:2612.29798` (`src:2612-29798`).
