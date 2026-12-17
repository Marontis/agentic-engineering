<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# SIEVE: Scalable Interpretability & Evaluation Engine for Coupled CPU Red-Team Audits and Shared GPU Activation Pools

**Paper**: [arXiv:2612.24307](https://arxiv.org/abs/2612.24307) (Submitted 2026-12-14; Announced 2026-12-16)  
**Authors**: Jonathan F. Jao, Victoria R. Li, Yuxin Xie, Edward Sun, Nattaput Namchittai, Andrew Kyle Lampinen (Anthropic Fellows Program, MIT, UCLA, Stanford University, Anthropic)  
**Category**: LLM Safety Evaluation Infrastructure / Shared-GPU Activation Serving & Probe Provenance / White-Box Red-Teaming  
**Triage**: Research Brief + Rule Contribution (`output/rules/agent-evaluation-quality.md`, with reciprocal tension in `output/rules/agent-sandbox-safety.md`)  
**Deployments**: `11` Pulumi-managed stacks (`1` main GKE instance, `1` beta, `9` collaborator Cloud Run/GKE instances) with web portal, Python SDK, and agent MCP server

---

## Why Not a Standalone Skill?

`SIEVE` is a cloud infrastructure and production systems paper describing a coupled `GKE Autopilot` + `sieve-router` + `GCS` + `Spanner` platform operated over `84` days (`Jun 27 – Sep 19, 2026`), rather than a self-contained subtask-level agent procedure. Its latency and throughput measurements (`Table 2`) are explicitly reported as single-shot operational characterizations (*"Each was taken once"*) without controlled scheduler-policy ablations, while existing Praxis skills already cover serving-substrate benchmarking ([`paired-serving-substrate-mas-benchmarking`](../skills/paired-serving-substrate-mas-benchmarking/SKILL.md)), linear-probe hallucination/evidence detection ([`hallucination-mean-shift-probe`](../skills/hallucination-mean-shift-probe/SKILL.md), [`rag-evidence-triage`](../skills/rag-evidence-triage/SKILL.md)), and adaptive red-teaming ([`closed-loop-adaptive-red-teaming`](../skills/closed-loop-adaptive-red-teaming/SKILL.md), [`taxonomy-driven-red-teaming`](../skills/taxonomy-driven-red-teaming/SKILL.md)).

At the same time, `SIEVE` contributes five load-bearing engineering and evaluation-integrity lessons that belong in our active evaluation rules:
1. **Compiled `vLLM` forward-hook blindness (`0 / 22` models)**: Compiled `vLLM` delivered `1.4x` (dense `>= 7B`), `2.5x` (small dense), and `4.1x` (`MoE`) median throughput gains over Hugging Face `Transformers`, **yet fired `0 of 22` PyTorch forward hooks**—forcing white-box activation/intervention serving onto pinned `Transformers` images guarded by `125/125` byte-identical image-swap parity checks.
2. **Client-side declarative probe tracing (`6` closed ops) eliminates RCE on shared GPU pools**: Instead of shipping Python hook closures to remote GPU servers (`Garçon`) or executing traced computation graphs server-side (`NDIF`), `SIEVE` traces `fn(save_ctx, tensor)` client-side against a shape-resolved proxy tensor into `{record, zero, scale, add, set, patch}` (`UntraceableProbe` fail-fast preflight; $N + 1$ local-mode forward passes for value-dependent interventions).
3. **Capacity-derived CPU-to-GPU readiness-gated admission + `/readyz` preload gating**: Holding activation-dependent CPU audit pods in queue until `sieve-router` reports a `/readyz`-loaded (`PRELOAD=1`) warm GPU replica and synced API-key hash prevents thundering-herd retry storms (`1.7 s` warm GKE pod vs. `152 s` scale-from-zero Cloud Run first request; `437` run-hours / `1,076` `j-space` audits finished in `42.5 h`).
4. **Content-addressed `SHA-256` dataset freezes, additive-only config hashes, and backend-keyed activation caches**: Canonical `SHA-256` freezes (`1,314` freezes, `2.79M` items, `8,492` probes) record explicit whole-run split tags (preventing silent hash-resplit leakage), unset-key-omitting config hashes (`10.6k` Rust-verified cases) reused `1,080` plain-`Petri` audits (`204` run-hours saved), and `(backend, model, pooling, token_limit, SHA-256(text))` cache keys isolate `Transformers` vs. `NDIF`/`vLLM` floating-point drift (`cosine >= 0.9999`, probe `Spearman >= 0.993`, non-bitwise-identical).
5. **Residual-stream Jacobian-lens (`<jspace>`) cues boost automated red-team elicitation (`+5.2%`, $p = 0.04$)**: Appending top-`24` decoded residual-stream words (`word(salience x cells)`) after each target turn raised `Petri` (`Claude Sonnet 4.6` auditor, `Claude Opus 4.8` prefix judge) peak scores across `54` `(Gemma 3 4B/12B/27B × 18 Bloom behaviors)` pairs by `+5.2%` (`95% CI [0.4%, 10.6%]`, `36/54` pairs higher).

---

## 1. Architecture, Operational Telemetry & Manuscript Verification Notes

### Three-Plane Architecture (`§§3–6`, `Appendix B & D`)

- **Control & CPU Plane (`Factory` on GKE / Cloud Run + `GKE Autopilot` Jobs)**: Stateless `FastAPI` backend (`2–30` replicas, `60 s` control loop over durable `GCS` JSON run records mirrored to `Spanner`) enforces **independent per-kind concurrency caps** (`40` `Petri` audits, `8` `Bloom` runs, `9` `harvests`) sized to protect upstream model-API rate limits (`Anthropic`, `OpenRouter`) so backlogs in one workload never starve another. Runner logic is fetched as text at pod boot over prebuilt dependency images (`0` image rebuilds on runner edits); `~1 GB` harvest outputs write directly to `GCS`; orphan reaping updates status strictly via **`compare-and-swap` (`CAS`)** against a fresh `GCS` read so late-arriving completions win; and wall-clock turn/sample span profiles upload *before* final outcome reporting so failed jobs retain straggler icicle charts.
- **GPU Plane (`sieve-router` + `15 s` Pool Controller)**: Callers request model-level leases (`<= 16` replicas, `<= 7` days or `10 min–7 d` idle TTL) or one idempotent `PUT` warm reservation per `(model, tenant)`, sized at **`1.25 × bf16 weights + 3 GiB`** (calibrated across `8` models to hold one `16,384`-token batch with all-layer hidden states + MLP transients + CUDA context) and placed atomically (single store update preventing last-slot double admission) on the **smallest `bf16`-capable GPU under an operator-declared cost cap** (`422 insufficient_vram` if none fits; `409 admission` if caps full; undeclared GPU types admit `0`). Factory demand scales to $\lceil(\text{running} + \lceil\text{queued}/2\rceil)/r\rceil$ replicas ($r$ requests/pod, `8` slots/pod), scaling **up immediately**, **down `-1` replica per `300 s`**, releasing after `600 s` idle, and heartbeating every $\min(300\,\text{s}, \text{TTL}/3)$. Routing orders healthy non-draining replicas by tier (`GKE pool` $\to$ `RunPod`/`SLURM` $\to$ `peer router`) and least inflight, failing over (`<= 2` attempts) only on connect errors, `HTTP 502–504`, or transient codes while caching `(backend, model, op, pooling, layers)` capability refusals (`30 s` probe reset) and keeping timeout hierarchy strict (`570 s` router `< 600 s` SDK/Gateway). GPU node billing joins public-catalog integer **micro-dollar** node time (never pricing unpriced time at zero) with `30 s`-flushed in-memory forward-pass counters (`forward passes per dollar`).
- **Optional `NDIF` Bridge (`Appendix D`, added post-`§7`)**: Sits outside `sieve-router`, tokenizing with SIEVE's engine code, pooling activations inside `NNsight` on `NDIF` GPUs using a backend-relayed per-user `NDIF` key (pods never see user keys), rejoining slow model loads via idempotency keys, and segregating caches and probe families by backend.

### Operational Scale (`84` Days, `Jun 27 – Sep 19, 2026`, `Tables 1–2`)

| Workload / Measurement | Main-Instance Operational Result (`Table 1` & `Table 2`) |
|:-----------------------|:---------------------------------------------------------|
| **`Petri` red-team audits** (`1,395` `j-space`) | **`3,026` total**: `2,678` completed (`748` run-hours), `56` failed (`1.85%`, reported as `1.9%`), `292` cancelled; `p50 = 11.0 min`, `p90 = 28.7 min` |
| **`Bloom` behavioral data-gen runs** | **`2,130` total**: `1,859` completed (`2,464` run-hours), `171` failed (`8.03%`, reported as `8.0%`), `100` cancelled; `p50 = 44.5 min`, `p90 = 236.1 min` |
| **Content-addressed `SHA-256` freezes** | **`1,314` freezes** (`1,261` pair / `53` scored): **`2,792,710` items** (`median 23`, `max 120,979`; caching saved `6 × ~25 GPU-h` re-embeddings on `121k` texts) |
| **Trained interpretability probes** | **`8,492` probes** across **`11` base models** (`18` variants, `14` layer-type $\times$ aggregation configs, `12–14 h` per `~30B` multi-label job with per-label checkpoint resume) |
| **`vLLM` vs. `Transformers` (`22` models, `RTX PRO 6000`)** | `vLLM` median speedup: **`1.4x`** (dense `>= 7B`), **`2.5x`** (small dense), **`4.1x`** (`MoE`); **forward hooks firing on compiled `vLLM`: `0 / 22`**; `Transformers` vs. `vLLM` cosine **`>= 0.9999`**, probe Spearman **`>= 0.993`**; image-swap byte parity **`125 / 125`** |
| **Weight load (`gemma-3-4b`) & first-request latency** | Parallel GCS-to-disk **`81 s`** vs. `GCS FUSE`cached **`95 s`** vs. `GCS FUSE` in-place **`160 s`**; warm GKE pod first request **`1.7 s`** (`~0.6 s` warm router forward) vs. scale-from-zero Cloud Run GPU **`152 s`** |
| **`j-space` `Petri` sweep (`18` behaviors $\times$ `3` `Gemma 3` sizes $\times$ `20` reps)** | `1,080` plain runs reused via config hash (`204` run-hours saved); `1,076` new `j-space` runs (`437` run-hours = `18` serial days) finished in **`42.5 h`** (`p50 = 10.7 h`, `p90 = 25.8 h`); `1,055` `j-space` vs. `108` plain audits (`Claude Opus 4.8` prefix judge, plain mean `0.55`): **`+5.2%` peak score (`95% CI [0.4%, 10.6%]`, $p = 0.04$**, `36/54` pairs higher; `+4.2%` `4B`, `+0.7%` `12B`, `+11.2%` `27B` with overlapping CIs) |

### Manuscript Verification & HTML-vs-PDF Discrepancy Notes

1. **Model-path separator typo in PDF `Appendix B.1` (`p. 21`) vs. HTML**: LaTeXML HTML (`§B.1`) specifies *"its model-hub id with `/` written as `--`"* (so `google/gemma-3-4b-it` becomes `google--gemma-3-4b-it`), whereas PDF `p. 21` collapses unescaped LaTeX `--` into an en-dash (`written as-`), which would collide with single hyphens inside model names.
2. **Prose rounding vs. exact tables/sections**: `§1` and `§9` round the `j-space` peak-score lift to `5%` (`+5.2%` in `§7.3` & `Fig. 4`); `§2` rounds `Petri` `p90` to `29 min` (`28.7` in `Table 1`) and `Bloom` `p50`/`p90` to `45 min` / `~4 h` (`44.5` / `236.1 min` in `Table 1`); `§7.1` prints `56 / 3,026` as `1.9%` (`1.85%` exact over total runs; `2.05%` excluding `292` cancellations); and `§5.1` states *"running jobs plus half of its queued ones"* while `§B.3` gives the exact slot-divided ceiling $\lceil(\text{running} + \lceil\text{queued}/2\rceil)/r\rceil$.
3. **HTML stray quote & missing `Fig. 4` bar labels**: HTML `Fig. C.1` ends with a stray trailing apostrophe (`remains primary.'`, absent in PDF `p. 24`), and `Fig. 4` bar annotations (`+4.2%`, `+0.7%`, `+11.2%`, `+5.2%`) render only in PDF `p. 13` (per-size `95%` CI bounds are visual-only in both).
4. **Disclosed instance-tenancy access-control gap (`§3.2`)**: While `nginx` + `FastAPI` double-check GitHub OAuth sessions and store personal API keys as `SHA-256` hashes, SIEVE runs lack per-user ownership ACLs inside an instance—any allowlisted tenant user can view all runs and call open `DELETE` API routes (whereas `NDIF` jobs in `Appendix D` bind per-user `NDIF` keys via a backend relay).

---

## 2. Practical Implications for Evaluation & Interpretability Infrastructure

- **Never assume compiled serving stacks (`vLLM`, `torch.compile`, serverless scale-to-zero URLs) support white-box hooks or KV-pinned sessions**: Test hook firing explicitly (`0/22` on compiled `vLLM`), gate routing on `/readyz` post-weight-load (`PRELOAD=1` + parallel local-disk download `81 s` vs. `160 s` FUSE), and avoid URL-abstracted scale-to-zero GPU endpoints where health checks wake idle GPUs and prevent replica session pinning.
- **Enforce declarative client-traced intervention schemas and per-owner run ACLs on shared evaluation clusters**: Restrict multi-tenant GPU servers to closed tensor-op DSLs (`record`, `zero`, `scale`, `add`, `set`, `patch`) and attach creator `owner_id` ACLs to `DELETE`/mutation endpoints even within single-team deployments.
- **Couple white-box `<jspace>` auditing with adversarial probe calibration**: Residual-stream Jacobian-lens readouts (`<jspace>`) help red-team auditors press bland-looking replies where target concepts internally climb (`+5.2%`), while content-addressed freezes + backend-keyed activation caches guarantee probe reproducibility across stack migrations.

---

## Cross-References

- **Rules**: [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) (`"DO: Replay frozen plan-task-arrival schedules across serving substrates and report submitted-job Effective Quality alongside survivor-matched intersection P95"`, `"DO: Audit machine unlearning across all four axes (Forget, Retain, Leakage, Auditability), probe entity-anonymized activation scatter at 0.8x depth, and bound local-DP watermark utility"`, `"DO: Include unguided session-branching open-weight baselines in red-team suites, and decouple high-certainty stopping judges from echo-filtered grading"`); [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) (`"DON'T: Assume clean-fitted hidden-state probes outrank token-entropy uncertainty on system-override hijackings"`, `"DO: Sandbox the inference serving runtime and treat output token streams as potential exploit vectors"`).
- **Skills**: [`paired-serving-substrate-mas-benchmarking`](../skills/paired-serving-substrate-mas-benchmarking/SKILL.md), [`hallucination-mean-shift-probe`](../skills/hallucination-mean-shift-probe/SKILL.md), [`closed-loop-adaptive-red-teaming`](../skills/closed-loop-adaptive-red-teaming/SKILL.md).
- **Research Briefs**: [`benign-trained-probes-adversarial-tool-errors.md`](benign-trained-probes-adversarial-tool-errors.md), [`latent-harm-monitors-vs-model-refusal.md`](latent-harm-monitors-vs-model-refusal.md), [`activation-fragmentation-suppressed-knowledge.md`](activation-fragmentation-suppressed-knowledge.md).

---

## Sources

- Jao, J. F., Li, V. R., Xie, Y., Sun, E., Namchittai, N., & Lampinen, A. K. (2026). *SIEVE: Scalable Interpretability & EValuation Engine*. arXiv:2612.24307 (`src:2612-24307v1`).
