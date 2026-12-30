# Axiomorph Research

Independent ML research organization building drop-in, production-hardened open-weight models, preference datasets, and live verifiable forecast feeds, alongside a privately maintained AI detection, security guardrail, and verification stack.

- **Website:** [`axiomorph-research.org`](https://www.axiomorph-research.org)
- **Hugging Face:** [`huggingface.co/axiomorph-research`](https://huggingface.co/axiomorph-research) · [Featured Releases](https://huggingface.co/collections/axiomorph-research/featured-releases-start-here-6b28ce488bb41edf8ce5ddf1) · [Apple Silicon MLX Releases](https://huggingface.co/collections/axiomorph-research/apple-silicon-mlx-releases-6b2ff8ef42edd3aa7ced6aab)
- **Interactive Demo:** [`Axiomorph-Detect-Demo`](https://huggingface.co/spaces/axiomorph-research/Axiomorph-Detect-Demo)
- **Benchmark Hub:** [`axiomorph-research/benchmarks`](https://github.com/axiomorph-research/benchmarks)
- **Live Operational Feeds:** [`helio-est-1-feeds`](https://github.com/axiomorph-research/helio-est-1-feeds) · [`astro-est-1-feeds`](https://github.com/axiomorph-research/astro-est-1-feeds) · [`hydro-est-1-feeds`](https://github.com/axiomorph-research/hydro-est-1-feeds) · [`gnss-est-1-feeds`](https://github.com/axiomorph-research/gnss-est-1-feeds)
- **Social:** X [@Axiomorph_AI](https://x.com/Axiomorph_AI) · Bluesky [@axiomorph-research.bsky.social](https://bsky.app/profile/axiomorph-research.bsky.social) · Reddit [u/Axiomorph_Research](https://www.reddit.com/user/Axiomorph_Research/)
- **Contact:** `feedback@axiomorph-research.org` (community/evals) · `contact@axiomorph-research.org` (licensing & commercial)

---

## Core Specializations

Every public release is a standalone drop-in (`safetensors`, `ONNX`, or `MLX`, `trust_remote_code=False`, zero custom runtime wrappers) built on open Apache-2.0 / MIT backbones and backed by independent cold-reload verification in [`axiomorph-research/benchmarks`](https://github.com/axiomorph-research/benchmarks):

- **Model, Tokenizer & Safety Auditing:** Independent black-box behavioral QA, silent tokenizer and Unicode edge-case auditing across domain models, surface-invariance and decision-equity testing, and a privately maintained detection, prompt/agent guardrail, groundedness verification, and drift-monitoring stack.
- **Apple Silicon `MLX` & Pure-CPU Edge Compression:** Native `mlx-lm` builds achieving ~4.2x to 4.4x compression while retaining up to 98.9% of `BF16` accuracy and delivering up to +6.9 pp over standard uniform 3-bit MLX across Qwen, Mistral, and Phi families, alongside pure-CPU `ONNX` speech recognition matching GPU `FP16` accuracy across all 5,559 LibriSpeech utterances at 6x to 11.5x realtime with zero PyTorch dependency.
- **Compact Retrieval, Reranking & Preference Modeling:** Compact `<=500M` and `<100M` active embeddings merged across all 41 `MTEB(eng, v2)` tasks, long-context cross-encoder rerankers with 50% to 57% lower 4-bit quantization drift, open reward models verified on `RewardBench 2` and `RM-Bench`, and row-aligned preference weights.
- **Zero-Shot Time-Series Forecasting & Operational Telemetry:** Compact `<1B` probabilistic forecasters evaluated across all 97 official Salesforce `GIFT-Eval` configurations (including checkpoints up to 49% smaller matching or outperforming larger reference baselines), and continuous strictly causal `CC0` scientific monitoring feeds (including IAU TNS discovery `AT 2026asnd`).

*Custom model builds, independent model audits, hosted evaluation, and commercial licensing inquiries: `contact@axiomorph-research.org` · [www.axiomorph-research.org](https://www.axiomorph-research.org)*

---

## What We Publish

### 1. Independently Verifiable Open-Weight Models
We release standalone, drop-in Hugging Face checkpoints (`trust_remote_code=False`, zero custom runtime wrappers) built on open Apache-2.0 / MIT backbones organized into curated collections so third parties and leaderboard maintainers can independently reproduce every reported score:

- **[Apple Silicon `MLX` Releases](https://huggingface.co/collections/axiomorph-research/apple-silicon-mlx-releases-6b2ff8ef42edd3aa7ced6aab):** Ready-to-run quantized `mlx-lm` packages (`Apache-2.0` / `MIT`, zero local conversion step) spanning `8 GB`, `16 GB`, and `24 GB+` Apple Silicon Macs (custom MLX builds available upon request at `contact@axiomorph-research.org`).
- **[Compact & Edge Models](https://huggingface.co/collections/axiomorph-research/compact-and-compressed-models-6b28ce49f4db6fa5d5b65a3f):** Hardware-efficient and pure-CPU (`ONNX`) checkpoints, including speech recognition (`ASR`) and compact text/retrieval models designed for laptops, desktops, and edge servers.
- **[Dense Embeddings](https://huggingface.co/collections/axiomorph-research/dense-and-multimodal-embeddings-6b28ce49f4db6fa5d5b65a34) & [Cross-Encoder Rerankers](https://huggingface.co/collections/axiomorph-research/cross-encoder-rerankers-6b2b3f0611b331504ccf8391):** Drop-in Apache-2.0 / MIT embedding models across `<100M` to `8B` tiers (`mteb` merged across all 41 `MTEB(eng, v2)` tasks) and long-context rerankers for two-stage RAG.
- **[Reward Models & Decision Equity](https://huggingface.co/collections/axiomorph-research/reward-models-and-decision-equity-6b28ce4af4db6fa5d5b65a4f):** Drop-in open reward models verified on Ai2 `RewardBench 2` (`ADDITIONAL_RESULTS.md` #306) and evaluated on `RM-Bench` & `JudgeBench`.
- **[Zero-Shot Time-Series Forecasters](https://huggingface.co/collections/axiomorph-research/zero-shot-time-series-forecasters-6b28ce4a814d3f2c25ccc192):** Drop-in probabilistic forecasters evaluated across all 97 official Salesforce `GIFT-Eval` configurations (`testdata_leakage: "No"`, Salesforce-replicated & merged) and `fev-bench`.
- **[Open Preference-Weight Datasets](https://huggingface.co/collections/axiomorph-research/open-preference-weight-datasets-6b28ce4b4f9a7dc43e585486):** Drop-in row-aligned preference weights for DPO and reward-model training.

See [`axiomorph-research/benchmarks`](https://github.com/axiomorph-research/benchmarks) for full tables separating externally verified entries, open submissions under review, and self-reported benchmarks.

### 2. Private Flagship Stack & Proprietary Method Evaluations
Our **Detection, Guardrail, and Verification flagship models** (`Axiomorph-Detect`, `Axiomorph-Guard`, and `Axiomorph-Verify` families) are maintained privately for hosted API, evaluation, and commercial licensing inquiries (`contact@axiomorph-research.org`). Our live interactive [`Axiomorph-Detect-Demo`](https://huggingface.co/spaces/axiomorph-research/Axiomorph-Detect-Demo) Space remains available for trying text detection directly. Where methods remain proprietary or pre-publication (backdoor forensics, causal streaming anomaly detection, subpopulation robustness, data-centric noise detection, and post-hoc OOD detection), we evaluate strictly on standard public harnesses and archive full per-dataset / per-stream CSV ledgers under [`axiomorph-research/benchmarks`](https://github.com/axiomorph-research/benchmarks), explicitly separated from open-weight releases.

### 3. Live Operational Forecast Feeds & IAU TNS Discoveries
Separate from static academic benchmarks, we operate continuous, strictly causal, UTC-timestamped public `CC0` scientific telemetry feeds across astrophysics, space weather, river hydrology, and GNSS integrity designed for transparent, forward-in-time third-party verification against independent physical measurements:

- **Optical Transients & IAU TNS Discovery Feed ([`astro-est-1-feeds`](https://github.com/axiomorph-research/astro-est-1-feeds)):** Automated multi-survey transient monitoring (ZTF, ATLAS forced photometry, IAU TNS cross-matching, and multi-messenger GraceDB/GCN coincidence tracking), registered as IAU TNS Group `230` (`Axiomorph_Bot`).
  - **First Official IAU TNS Discovery:** [**`AT 2026asnd`**](https://www.wis-tns.org/object/2026asnd) (`ZTF26acordlq`, logged pre-TNS in commit [`173a140`](https://github.com/axiomorph-research/astro-est-1-feeds/commit/173a140), independently confirmed at `5.96σ` in ATLAS forced photometry with `0/430` 1-year baseline detections).
  - **Verified Pre-TNS Detections (`3` logged prior to IAU TNS publication):** [`AT 2026anyx`](https://www.wis-tns.org/object/2026anyx) ([`b8205b4`](https://github.com/axiomorph-research/astro-est-1-feeds/commit/b8205b4)), [`AT 2026aoxp`](https://www.wis-tns.org/object/2026aoxp) ([`35d6d73`](https://github.com/axiomorph-research/astro-est-1-feeds/commit/35d6d73)), and [**`AT 2026asnd`**](https://www.wis-tns.org/object/2026asnd) ([`173a140`](https://github.com/axiomorph-research/astro-est-1-feeds/commit/173a140)).
- **Space Weather ([`helio-est-1-feeds`](https://github.com/axiomorph-research/helio-est-1-feeds)) · River Hydrology ([`hydro-est-1-feeds`](https://github.com/axiomorph-research/hydro-est-1-feeds)) · GNSS Integrity ([`gnss-est-1-feeds`](https://github.com/axiomorph-research/gnss-est-1-feeds)):** Continuous public `CC0` forecast streams with immutable Git commit histories.

---

## Research & Verification Standards

- **Zero Test-Data Leakage:** Strict separation between adaptation/calibration corpora and target evaluation splits across every track.
- **Transparent Verification Tiers:** Every entry in [`benchmarks`](https://github.com/axiomorph-research/benchmarks) is explicitly classified as *Third-Party Verified / Merged*, *Open-Weight Pending Review*, *Self-Reported / Black-Box*, or *Archived / Unreviewed*.
- **Upstream Attribution & Licensing:** All derived checkpoints preserve full upstream base-model provenance and original open-source licenses.

---

## Community, Feedback & Commercial Inquiries

Found an edge case, benchmark discrepancy, or integration issue with any of our checkpoints or feeds? Open a discussion in the corresponding Hugging Face **Community** tab, file a GitHub Issue, or email **`feedback@axiomorph-research.org`**. Real-world user reports directly guide our next releases. If our open-weight releases or benchmarks are useful in your work, consider starring [`axiomorph-research/benchmarks`](https://github.com/axiomorph-research/benchmarks) or liking the model cards on Hugging Face.

*Our models, tooling, and research capabilities continue to expand. Our flagship stack and underlying intellectual property are available for licensing, hosted evaluation, or acquisition. Serious inquiries: `contact@axiomorph-research.org`.*
