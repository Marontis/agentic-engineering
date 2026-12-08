---
name: sparse-dense-attractor-memory-retrieval
description: >
  Organize episodic agent histories and multi-hop corpora into dual-linked
  semantic and associative topic basins backed by source-attributed evidence
  chunks, settle a spectrally inhibited query-conditioned Sparse Attractor to
  expand dense top-k candidates without per-query LLM reflection, calibrate
  topic posteriors offline from dense chunk feedback, and fuse scores via a
  query-uncertainty-conditioned non-negative gate.
source: "arXiv:2612.06375"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Bidirectional Sparse-Attractor and Dense-Chunk Memory Retrieval

## When to Use

Use this procedure when building long-term episodic conversational memory or multi-hop evidence retrieval (`Nomi-Mem`, `arXiv:2612.06375`) for LLM agents where:
- **Answer-bearing evidence spans temporally distant sessions or multiple documents without direct lexical/surface overlap** (e.g., personal AI assistants accumulating `~40` chat sessions / `~115K` tokens per user, multi-session customer/SRE incident histories, or multi-hop enterprise/wiki RAG).
- **Decoupled memory extractors (`Mem0`, `EverMemOS`, `HeLa-Mem`) or coarse entity graphs (`HippoRAG-v1/v2`) dilute fine-grained chunk details**, while **iterative LLM query-expansion / workspace loops (`ThinkQE`, `ComoRAG`) burn `>2x` inference tokens and multi-round LLM calls at query time**.
- **You have a training split of `(query, gold_evidence_units)` pairs** (`80%/20%` query split on a single GPU such as `1x RTX 3090`) to pretrain a linear dense alignment matrix and fit lightweight sparse-attractor control and fusion MLP weights around any frozen dense bi-encoder (`Contriever`, `Stella`) and black-box reader LLM (`GPT-4.1-mini`).

**Do NOT use when:**
- **Trusted first-party user facts and untrusted external documents/tool outputs coexist without trust-tier segregation**: `Nomi-Mem`'s `2`-call topic merger consolidates topically similar episodes into one summary and chunk set. Never merge `trusted` user statements with `untrusted` external content into a shared untrusted/expiring basin (`11–16` pp clean-completion loss and `15%–67%` poisoning `ASR` under unenforced labels; enforce `"DO: Enforce provenance-gated memory rules in the runtime and keep trusted and untrusted entries unmerged across consolidation"` in [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) and see [`../../research-briefs/provenance-gated-agent-memory-cost-and-lifecycle.md`](../../research-briefs/provenance-gated-agent-memory-cost-and-lifecycle.md)).
- **Retrieved items may contain indirect prompt injections (`IPI`) or authorize state-mutating tool calls**: pair retrieval with pre-LLM mutual-information/variance filtering in [`mutual-information-variance-ipi-reranking`](../mutual-information-variance-ipi-reranking/SKILL.md) (`MINE`, `arXiv:2611.34188`) and deterministic sink-level authorization gates.
- **You are retrieving executable code or tool implementations among near-clone buggy variants**: semantic + associative retrieval does not verify functional correctness (`exec@1 = 0.331` across `23` dense embedders; enforce `"DON'T: Rely on dense semantic embeddings alone for retrieving code or executable skills without execution verification"` in [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md)).
- **Zero labeled retrieval queries exist and unstructured documents are queried repeatedly via structured predicates**: consider on-demand relational schema materialization in [`agentic-data-cracking`](../agentic-data-cracking/SKILL.md) (`arXiv:2608.31082`) or post-retrieval sufficiency/conflict probing in [`rag-evidence-triage`](../rag-evidence-triage/SKILL.md) (`arXiv:2608.27661`).

## Core Insight

Standard agent memory systems decouple *how experiences are organized* (topic hierarchies or entity graphs) from *how fine-grained evidence chunks are scored*, leaving associative recall and dense similarity unable to calibrate each other. `Nomi-Mem` (`arXiv:2612.06375`) closes this loop via two complementary read/train pathways inspired by hippocampal–neocortical interaction:
1. **Query-time `Sparse-to-Dense` candidate expansion and dynamic gain control**: A recurrent **Sparse Attractor (`SA`)** settles in $T = 3$ damped steps over dual `semantic` + `associative` topic-basin graphs under strict spectral inhibition ($\kappa_0(q) > \lambda_{\max}(\mathbf{B}(q))$, guaranteeing a strictly convex energy and unique equilibrium) to surface associative chunks missed by dense top-$k$, while a **non-negative `softplus` adaptive gate** scales chunk-level sparse corrections using dense scores and attractor entropy.
2. **Training-time `Dense-to-Sparse` (`d2s`) feedback calibration**: Chunk-level posteriors from a frozen pretrained **Dense Representation (`DR`)** module are aggregated back to source topic basins and blended with gold-topic indicators ($\alpha = 0.8$) inside an **uncertainty-weighted stop-gradient KL loss**, teaching `SA` to focus topic activation where dense recognition is ambiguous or multi-hop.

Across `LongMemEval` (`500` queries, `~40` timestamped sessions / `115K` avg tokens), `2WikiMultiHopQA` (`1,000` sampled questions, `6,120` passages), and `MuSiQue` (`1,000` sampled questions, `11,656` passages; `80%/20%` query split, `5` seeds, `Contriever` retriever + `GPT-4.1-mini` reader):
- **Top `R@5` across all three benchmarks with zero per-query LLM reflection (`Table 1`)**: `Nomi-Mem` ranks **1st on `11/12` retrieval metrics** (2nd on `MuSiQue` `R@3` at `54.75%` vs. `HippoRAG-v2` `55.38%`), achieving **`90.58%` `R@5` / `74.08%` `N@5` on `LongMemEval`** (`+4.00` pp `R@5` over `PBR` `86.58%`; `+5.95` pp / **`+8.7%` relative `N@5`** over `ComoRAG` `68.13%` and `+6.09` pp over `HippoRAG-v2` `67.99%`), **`93.38%` `R@5` / `93.18%` `N@5` on `2Wiki`** (`+8.13` / `+7.97` pp over `HippoRAG-v2` `85.25% / 85.21%`), and **`65.54%` `R@5` / `63.90%` `N@5` on `MuSiQue`** (`+2.91` / `+1.59` pp over `HippoRAG-v2` `62.63% / 62.31%`). On `LongMemEval` sub-slices (`Fig. 4`), `Nomi-Mem` leads temporal reasoning, multi-session reasoning, and knowledge updates (`R@5` spanning `0.860–0.958` across the `5` categories).
- **Best overall QA at `54.7%` fewer inference tokens than iterative query expansion (`Table 2`, `§5.2`)**: Using top-`5` chunks with `GPT-4.1-mini`, `Nomi-Mem` ranks **1st on `7/8` QA metrics** (2nd on `LongMemEval` `EM`: `36.00` vs. `BKRAG` `37.00`, 1st on `F1`: `43.61`), reaching **`41.67` mean `EM` / `50.76` mean `F1`**—beating the strongest QA baseline `ThinkQE` (`35.67` `EM` / `45.44` `F1`) by **`+6.00` `EM` and `+5.32` `F1` (`+11.7%` relative)** while cutting `MuSiQue` inference tokens from **`4,010.4` to `1,818.4` (`-54.7%`)**, and outperforming `HippoRAG-v2` (`45.26` `F1`), `EverMemOS` (`41.47`), `ComoRAG` (`40.47`), `HeLa-Mem` (`37.60`), `Mem0` (`36.63`), and full-context `GPT-4.1-mini` (`17.00` `EM` / `26.83` `F1`).
- **Decisive impact of `SA` and the `Adaptive Gate` (`Table 3`, `Fig. 2`, `§5.3`)**: Removing `SA` (`w/o SA`, even while sharing the full union candidate pool $\mathcal{C}_q$) drops multi-hop `R@5` by **`-24.00` pp (`93.38% -> 69.38%`) on `2Wiki` and `-13.58` pp (`65.54% -> 51.96%`) on `MuSiQue`** with `Contriever` (**`-24.15` pp [`89.90% -> 65.75%`] and `-20.08` pp [`64.00% -> 43.92%`]** with `Stella`), while replacing the learned `Adaptive Gate` with a single global scalar weight drops `2Wiki` `R@5` by **`> 20` percentage points on both retrievers**.

## Step-by-Step Procedure

### Step 1: Construct Source-Attributed Topic Basins and Dual Basin Graphs Offline

1. **Extract and merge episodic sessions into topic basins $\mathcal{M} = \{m_1, \dots, m_K\}$**:
   - Scope each personalized memory bank strictly to a single `(app_name, user_id)` tenant (and partition basins by provenance trust tier whenever external untrusted documents are ingested alongside verified user turns).
   - Run a deterministic `temperature = 0` lightweight extractor (`GPT-4o-mini` in `Nomi-Mem`) over each episodic session or document $d_s \in \mathcal{D}$ to emit coherent topic units $m_i = \{\mathrm{summary}_i, e_i, \mathcal{C}_i, \mathrm{conf}_i\}$, where $e_i \in \mathbb{R}^d$ embeds $\mathrm{summary}_i$ in your shared bi-encoder space, $\mathcal{C}_i$ holds fine-grained evidence chunks **retaining exact source turn/passage IDs** (plus raw assistant/user excerpt fidelity; see [`../../research-briefs/reglos-two-timescale-memory-harness-evolution.md`](../../research-briefs/reglos-two-timescale-memory-harness-evolution.md)), and $\mathrm{conf}_i \in [0, 1]$ scores how strongly $\mathcal{C}_i$ supports $\mathrm{summary}_i$.
   - For each newly extracted topic, retrieve a top-similarity shortlist of existing units in $\mathcal{M}$ and invoke a second `temperature = 0` merge-or-add decision call: if merged, append the new chunks to $\mathcal{C}_i$ and update $\mathrm{summary}_i$ while **explicitly preserving user corrections and temporal state changes**. Record multi-basin chunk memberships $\operatorname{src}(c) = \{i : c \in \mathcal{C}_i\}$ over $\mathcal{C} = \bigcup_{i=1}^K \mathcal{C}_i$.
2. **Build two fixed, symmetric topic-basin graphs**:
   - **Semantic graph ($\widetilde{\mathbf{W}}_{\mathrm{sem}}$)**: Connect basins using positive inter-basin summary embedding similarities ($e_i, e_j$), symmetrize, and normalize by node degree.
   - **Associative graph ($\mathbf{W}_{\mathrm{raw,assoc}}$ and $\widetilde{\mathbf{W}}_{\mathrm{assoc}}$)**: Connect basins that share episodic metadata (co-occurring sessions, temporal adjacency, or shared event links) even without lexical overlap; retain both the symmetric unnormalized adjacency $\mathbf{W}_{\mathrm{raw,assoc}}$ (used in chunk associative projection) and its degree-normalized version $\widetilde{\mathbf{W}}_{\mathrm{assoc}}$ (used in attractor settling).

### Step 2: Settle the Spectrally Inhibited Query-Conditioned Sparse Attractor (`SA`)

Given query embedding $e_q \in \mathbb{R}^d$:
1. **Compute initial basin cue logits and four per-basin query controls**:
   - Compute $\ell_i^0 = e_q^\top e_i / \sqrt{d}$, initialize $\mathbf{p}^0 = \operatorname{softmax}(\bm{\ell}^0 / \tau_{\mathrm{topic}})$, and form the `4`-feature basin state $\mathbf{z}_i(q) = [\ell_i^0, d_i^{\mathrm{graph}}, \mathrm{conf}_i, \sigma(\ell_i^0)]^\top$ (where $d_i^{\mathrm{graph}}$ is fixed-graph node connectivity).
   - Map $\mathbf{z}_i(q)$ via a lightweight shared basin adapter $f_\phi$ (zero per-basin fitted parameters, so new test-time basins work out-of-the-box) to four controls: reliability $r_i(q)$, semantic gain $g_i^{\mathrm{sem}}(q)$, associative gain $g_i^{\mathrm{assoc}}(q)$, and threshold $\theta_i(q)$, forming effective bilateral gains $g_{i,\mathrm{eff}}^\bullet(q) = r_i(q) g_i^\bullet(q)$ for $\bullet \in \{\mathrm{sem}, \mathrm{assoc}\}$.
2. **Enforce symmetric bilateral excitation and strict spectral inhibition**:
   - Construct the query-dependent symmetric excitation matrix:
     $$\mathbf{B}(q) = \eta_{\mathrm{sem}} \operatorname{Diag}(\mathbf{g}_{\mathrm{eff}}^{\mathrm{sem}}(q)) \widetilde{\mathbf{W}}_{\mathrm{sem}} \operatorname{Diag}(\mathbf{g}_{\mathrm{eff}}^{\mathrm{sem}}(q)) + \eta_{\mathrm{assoc}} \operatorname{Diag}(\mathbf{g}_{\mathrm{eff}}^{\mathrm{assoc}}(q)) \widetilde{\mathbf{W}}_{\mathrm{assoc}} \operatorname{Diag}(\mathbf{g}_{\mathrm{eff}}^{\mathrm{assoc}}(q)).$$
   - Set adaptive global inhibition strictly above the spectral radius of $\mathbf{B}(q)$:
     $$\kappa_0(q) = 1.05 \max\{\lambda_{\max}(\mathbf{B}(q)), 0\} + 10^{-6}, \qquad \mathbf{A}(q) = \mathbf{B}(q) - \kappa_0(q)\mathbf{I}, \qquad \mathbf{b}(q) = \beta \bm{\ell}^0 - \bm{\theta}(q).$$
     Because $\kappa_0(q) > \lambda_{\max}(\mathbf{B}(q))$, $\mathbf{A}(q)$ is strictly negative definite and the simplex free energy $\mathcal{E}_q(\mathbf{p})$ is strictly convex with a unique fixed point.
3. **Run $T = 3$ damped attractor updates** ($\lambda = 0.7$, $\beta = 0.65$):
   $$\mathbf{p}^{t+1} = (1 - \lambda)\mathbf{p}^t + \lambda \operatorname{softmax}\!\left(\frac{\mathbf{A}(q)\mathbf{p}^t + \mathbf{b}(q)}{\tau_{\mathrm{topic}}}\right)$$
   and read out the settled topic posterior $P_{\mathrm{att}}(i \mid q) = p_i^T$ and normalized attractor entropy $u_{\mathrm{att}}(q) = -\sum_{i=1}^K P_{\mathrm{att}}(i \mid q)\log P_{\mathrm{att}}(i \mid q) / \log K \in [0, 1]$.

### Step 3: Form the Sparse–Dense Union Candidate Pool and Standardized Support Signals

1. **Pretrain and freeze the Dense Representation (`DR`) alignment matrix**:
   - Fit $\mathbf{R} \in \mathbb{R}^{d \times d}$ offline on your training split with a listwise objective maximizing gold-chunk probability mass under $\operatorname{softmax}(\operatorname{DR}_{\mathrm{raw}}(\cdot, q) / \tau_{\mathrm{pre}})$, where $\operatorname{DR}_{\mathrm{raw}}(c, q) = e_q^\top \mathbf{R} h_c / \sqrt{d}$ (`w/o DR` raw cosine similarity drops `LongMemEval` `N@5` by `-4.71` / `-4.46` pp and `MuSiQue` `R@5` by `-4.79` / `-3.21` pp in `Table 3`), then **freeze $\mathbf{R}$** during all subsequent `SA` and gate training.
2. **Take the union of dense top-$k_{\mathrm{DR}}$ chunks and top-$k_{\mathrm{basin}}$ basin chunks**:
   $$\mathcal{C}_q = \operatorname{TopK}\!\left(\operatorname{DR}_{\mathrm{raw}}(\cdot, q), k_{\mathrm{DR}}\right) \cup \bigcup_{i \in \operatorname{TopK}(P_{\mathrm{att}}(\cdot \mid q), k_{\mathrm{basin}})} \mathcal{C}_i$$
   using **`(k_DR, k_basin) = (60, 50)`** for personal multi-session conversation banks (`LongMemEval`-scale) and **`(512, 256)`** for multi-thousand-passage multi-hop corpora (`2Wiki` / `MuSiQue`-scale).
3. **Z-score standardize both dense and sparse-to-dense (`s2d`) signals across $\mathcal{C}_q$**:
   - Standardize dense scores $\operatorname{DR}(c, q) = \operatorname{zscore}_{c \in \mathcal{C}_q}(\operatorname{DR}_{\mathrm{raw}}(c, q))$ and compute $P_{\mathrm{dense}}(c \mid q) = \operatorname{softmax}(\operatorname{DR}(\cdot, q) / \tau_{\mathrm{dense}})_c$.
   - For each $c \in \mathcal{C}_q$, compute direct basin log-support $\psi_{\mathrm{dir}}(c, q) = \log\!\left(\varepsilon + \sum_{i \in \operatorname{src}(c)} P_{\mathrm{att}}(i \mid q)\right)$ and 1-hop associative neighbor log-support $\psi_{\mathrm{assoc}}(c, q) = \log\!\left(\varepsilon + \sum_{i \in \operatorname{src}(c)} \sum_{j=1}^K (\mathbf{W}_{\mathrm{raw,assoc}})_{ij} P_{\mathrm{att}}(j \mid q)\right)$, mix them with non-negative weights $\mathbf{w} = \operatorname{softmax}(\mathbf{w}^{\mathrm{raw}})$, and standardize:
     $$s^{\mathrm{s2d}}(c, q) = \operatorname{zscore}_{c \in \mathcal{C}_q}\!\left(\mathbf{w}^\top [\psi_{\mathrm{dir}}(c, q), \psi_{\mathrm{assoc}}(c, q)]^\top\right).$$

### Step 4: Fuse via Non-Negative Adaptive Gating (`Inference`) & Calibrate `SA` via Stop-Gradient Dense Feedback (`Training`)

1. **Rank candidate chunks with query-and-chunk adaptive gain control**:
   - Form the `4`-dimensional gate input $\mathbf{f}_{qc} = [\operatorname{DR}(c, q), u_{\mathrm{att}}(q), \psi_{\mathrm{dir}}(c, q), \psi_{\mathrm{assoc}}(c, q)]$ and score each $c \in \mathcal{C}_q$ via:
     $$\operatorname{Gate}(\mathbf{f}_{qc}) = \operatorname{softplus}(\operatorname{MLP}(\mathbf{f}_{qc})), \qquad \operatorname{score}(c \mid q) = \operatorname{DR}(c, q) + \operatorname{Gate}(\mathbf{f}_{qc}) s^{\mathrm{s2d}}(c, q).$$
   - Return the top-$k$ chunks (`k = 5` in `Nomi-Mem`) sorted by $\operatorname{score}(c \mid q)$ descending (pairing injected memories with an explicit reader memory-use policy when retracted/superseded user facts exist; see [`../../research-briefs/reglos-two-timescale-memory-harness-evolution.md`](../../research-briefs/reglos-two-timescale-memory-harness-evolution.md)).
2. **Close the `Dense-to-Sparse` (`d2s`) calibration loop during training**:
   - Aggregate frozen dense chunk posteriors back to source basins via $D_i(q) = \sum_{c \in \mathcal{C}_q} \rho_i(c) P_{\mathrm{dense}}(c \mid q)$ with equal-split attribution $\rho_i(c) = \mathbb{I}[i \in \operatorname{src}(c)] / (\sum_{j=1}^K \mathbb{I}[j \in \operatorname{src}(c)] + \varepsilon)$.
   - Blend gold-topic indicators $G_i(q) = \mathbb{I}[\exists c \in \mathcal{G}_q \text{ s.t. } i \in \operatorname{src}(c)]$ with dense feedback at **$\alpha = 0.8$**:
     $$\widehat{P}_{\mathrm{cal}}(i \mid q) = \alpha \frac{G_i(q)}{\sum_{j=1}^K G_j(q) + \varepsilon} + (1 - \alpha) D_i(q), \qquad P_{\mathrm{cal}}(\cdot \mid q) = \operatorname{Norm}(\widehat{P}_{\mathrm{cal}}(\cdot \mid q)).$$
   - Weight calibration per query by dense top-`1`-vs-top-`5` margin uncertainty $u_{\mathrm{DR}}(q) = \sigma(1 - (s_1^{\mathrm{DR}} - s_5^{\mathrm{DR}}))$, attractor entropy $u_{\mathrm{att}}(q)$, and optional associative/temporal query indicator $\chi_{\mathrm{task}}(q) \in \{0, 1\}$ (`0` if unavailable):
     $$\gamma(q) = \operatorname{clip}\!\left(0.5 u_{\mathrm{DR}}(q) + 0.3 u_{\mathrm{att}}(q) + 0.2 \chi_{\mathrm{task}}(q), 0, 1\right).$$
   - Optimize only lightweight trainable parameters ($\phi$, $\mathbf{w}^{\mathrm{raw}}$, and `Gate` MLP, keeping $\mathbf{R}$ frozen) under $\mathcal{L} = \mathcal{L}_{\mathrm{rank}} + \eta_{\mathrm{d2s}} \mathcal{L}_{\mathrm{d2s}} + \eta_{\mathrm{gate}} \mathcal{L}_{\mathrm{gate}}$, applying **stop-gradient (`sg`)** to both $\gamma(q)$ and $P_{\mathrm{cal}}$ in $\mathcal{L}_{\mathrm{d2s}} = \operatorname{sg}(\gamma(q)) D_{\mathrm{KL}}(\operatorname{sg}(P_{\mathrm{cal}}(\cdot \mid q)) \parallel P_{\mathrm{att}}(\cdot \mid q))$.
   - Whenever retraining or promoting updated adapter/gate checkpoints or memory-extraction prompts in an automated loop, pass candidates through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).

## Environment Caveats

- **Offline vs. streaming memory-bank maintenance (`§6`)**: `Nomi-Mem`'s benchmark evaluations construct topic basins and degree-normalized graphs offline before training/testing. In continuously updated assistants, batch or incrementally update $(\widetilde{\mathbf{W}}_{\mathrm{sem}}, \widetilde{\mathbf{W}}_{\mathrm{assoc}})$ via asynchronous turn callbacks (`after_agent_callback` in [`../../rules/adk-workflow-architecture.md`](../../rules/adk-workflow-architecture.md)) rather than blocking synchronous turn generation, and track bitemporal tombstones for explicit user `"forget"` requests (`arXiv:2611.06049`).
- **Base bi-encoder sensitivity (`Contriever` vs. `Stella`, `Tables 1–3`)**: Although `Stella` outperformed `Contriever` on direct `LongMemEval` `R@5` (`81.75%` vs. `79.33%`) and QA `F1` (`41.69` vs. `38.49`), `Contriever`-backed `Nomi-Mem` beat `Stella`-backed `Nomi-Mem` on `LongMemEval` (`90.58% / 74.08%` vs. `84.70% / 69.20%`), `2Wiki` (`93.38% / 93.18%` vs. `89.90% / 90.20%`), and `MuSiQue` `R@5` (`65.54%` vs. `64.00%`, while `Stella` edged `MuSiQue` `N@5` `65.90%` vs. `63.90%`, and `w/o DR` edged `Full` by `+0.01` on `2Wiki + Stella` `N@5` at `90.21%` vs. `90.20%`). Benchmark candidate bi-encoders *inside* the assembled `SA + DR` pipeline rather than picking by standalone direct-retrieval scores.
- **Manuscript hyperparameter & protocol notes (`_html.txt` vs. `_pdf.txt`)**: The 11-page preprint includes no appendix or code URL and omits exact numerical settings for temperatures $(\tau_{\mathrm{topic}}, \tau_{\mathrm{pre}}, \tau_{\mathrm{dense}})$, base graph weights $(\eta_{\mathrm{sem}}, \eta_{\mathrm{assoc}})$, loss weights $(\eta_{\mathrm{d2s}}, \eta_{\mathrm{gate}})$, the exact functional forms of listwise $\mathcal{L}_{\mathrm{rank}}$ and gate regularizer $\mathcal{L}_{\mathrm{gate}}$, and MLP hidden widths (sweep temperatures in `[0.05, 1.0]` and loss weights in `[0.01, 1.0]` on validation queries). Note also three verified manuscript details: (1) `§5.1` notes that `Table 3` ablations (`w/o SA`, `w/o DR`) share the full model's union candidate pool $\mathcal{C}_q$ and LLM-extracted chunks while external baselines build their own candidates; (2) `Figure 1` (`_pdf.txt` p. 2, omitted from `_html.txt`) writes `DES(c, q)`, `\phi_{dir}/\phi_{assoc}`, and an unsupervised dense-only KL target $T_i(q) = D_i(q)/\sum_j D_j(q)$ (`\alpha = 0`), whereas `§4.5` `Eq. 10` specifies $\alpha = 0.8$ gold-plus-dense $P_{\mathrm{cal}}$; and (3) `Figure 2` omits numeric bar labels for the three interaction ablations (`_pdf.txt` p. 9 prints only `Full` rounded bar tops, and omits `MuSiQue`).

## Failure Modes

- **Replacing `Gate(f_{qc})` with a fixed global fusion weight (`w/o Adaptive Gate`, `> 20` pp `R@5` drop)**: Static linear interpolation between `DR` and `s2d` cannot suppress noisy associative topic spread when dense evidence is already sharp or amplify sparse basin cues on multi-hop bridging chunks, collapsing `2Wiki` `R@5` by **`> 20` percentage points across both `Contriever` and `Stella`** (`Fig. 2`, `§5.3`).
- **Omitting spectral inhibition $\kappa_0(q) > \lambda_{\max}(\mathbf{B}(q))$**: If $\kappa_0(q) \le \lambda_{\max}(\mathbf{B}(q))$, $\mathbf{A}(q)$ ceases to be negative definite, breaking strict convexity of $\mathcal{E}_q(\mathbf{p})$ and allowing recurrent updates to oscillate or collapse onto high-degree hub basins regardless of query cue $\bm{\ell}^0$.
- **Unfreezing `DR` or omitting stop-gradient on $P_{\mathrm{cal}}$ and $\gamma(q)$**: Backpropagating $\mathcal{L}_{\mathrm{d2s}}$ into $\mathbf{R}$ or $\gamma(q)$ lets the dense scorer collapse its top-`1`-vs-top-`5` margin or degenerate toward uniform posteriors to trivially minimize KL divergence.
- **Merging untrusted external tool/document notes into trusted user topic basins**: Allowing `§4.1`'s LLM topic merger to combine unverified external content with first-party user preferences enables cross-session memory poisoning (`55.7%–64.8%` `ASR` in `MemHarmBench`) or trust-downgrade loops (`arXiv:2611.36401`).

## Cross-References

- **Rules**:
  - [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Distinguish insufficient from conflicting evidence — they need different responses"`, `"DON'T: Score by semantic relevance alone and pack by top-k"`, and `"DON'T: Rely on dense semantic embeddings alone for retrieving code or executable skills without execution verification"`
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DO: Enforce provenance-gated memory rules in the runtime and keep trusted and untrusted entries unmerged across consolidation"` and `"DO: Filter untrusted RAG chunks and tool observations pre-LLM via joint query mutual-information and embedding-variance subset selection, paired with action-boundary authorization"`
  - [`../../rules/adk-workflow-architecture.md`](../../rules/adk-workflow-architecture.md) — `"DO: Integrate agent-scoped memory via lifecycle callbacks, NOT graph nodes"` and `"DO: Separate User Memory (callbacks) from Shared Document Grounding (graph nodes)"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`
- **Spec Templates**:
  - [`../../specs/skill-library.spec.md`](../../specs/skill-library.spec.md) — Hybrid retrieval, deduplication/consolidation boundaries, and memory admission checks
  - [`../../specs/adk-agentic-workflow.spec.md`](../../specs/adk-agentic-workflow.spec.md) — Personal `Memory Bank` callback wiring vs. shared `RAG Engine` reader nodes
- **Related Skills**:
  - [`rag-evidence-triage`](../rag-evidence-triage/SKILL.md) — Post-retrieval `Answer` / `Refuse` / `Conflict` linear hidden-state probing (`arXiv:2608.27661`)
  - [`rag-hallucination-repair`](../rag-hallucination-repair/SKILL.md) — Claim-level grounding verification and repair over retrieved top-$k$ chunks (`arXiv:2608.29307`)
  - [`mutual-information-variance-ipi-reranking`](../mutual-information-variance-ipi-reranking/SKILL.md) — Pre-LLM `MINE` simplex filtering when retrieved memory/RAG chunks come from untrusted sources (`arXiv:2611.34188`)
  - [`governed-knowledge-graph`](../governed-knowledge-graph/SKILL.md) — Provenance-governed knowledge-graph admission and domain ownership (`MAGG`, `arXiv:2608.28642`)
  - [`falsification-gated-memory-evolution`](../falsification-gated-memory-evolution/SKILL.md) — Online runtime violation tracking and eviction for persistent agent memories (`FGSE`, `arXiv:2611.14326`)
  - [`agentic-data-cracking`](../agentic-data-cracking/SKILL.md) — Materializing structured relational views when unstructured corpora face repeated analytical queries (`arXiv:2608.31082`)
  - [`agent-working-memory-eval`](../agent-working-memory-eval/SKILL.md) — Evaluating working-memory token composition once retrieved memories enter context (`arXiv:2608.31057`)
- **Research Briefs**:
  - [`../../research-briefs/reglos-two-timescale-memory-harness-evolution.md`](../../research-briefs/reglos-two-timescale-memory-harness-evolution.md) — Why reader memory-use policies (`31%` of `PersonaMem-v2` errors), raw dialogue excerpts (`98.2%` on `"Assistant said"`), and bitemporal tombstones (`63.1%` forgetting) complement high-recall memory retrieval (`arXiv:2611.06049`)
  - [`../../research-briefs/provenance-gated-agent-memory-cost-and-lifecycle.md`](../../research-briefs/provenance-gated-agent-memory-cost-and-lifecycle.md) — Why cross-trust topic consolidation downgrades user facts (`11–16` pp clean loss) and why runtime provenance enforcement is mandatory (`arXiv:2611.36401`)
  - [`../../research-briefs/memharmbench-cross-session-memory-injection.md`](../../research-briefs/memharmbench-cross-session-memory-injection.md) — Cross-session fragmented memory-injection risks requiring read-time provenance gating (`arXiv:2611.01700`)
  - [`../../research-briefs/thinkflow-latent-conversational-memory.md`](../../research-briefs/thinkflow-latent-conversational-memory.md) — Continuous latent conversational memory trade-offs vs. explicit chunk-backed memory (`arXiv:2609.17010`)

## Sources

- Shi, Z., Wang, C., Yang, J., Guo, X., Li, Y., Huang, Y., Zheng, X., Lu, H., & Yang, H. (2026). *Nomi-Mem: Hippocampus–Neocortex-Inspired Sparse–Dense Memory Self-Organization for LLM Agents*. `arXiv:2612.06375` (`src:2612-06375v1`).
