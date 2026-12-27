# Axiomorph Research

Independent ML research organization building drop-in, production-hardened open-weight models, preference datasets, and live verifiable forecast feeds — alongside a privately maintained AI detection, security guardrail, and verification stack.

- **Website:** [`axiomorph-research.org`](https://www.axiomorph-research.org)
- **Hugging Face:** [`huggingface.co/axiomorph-research`](https://huggingface.co/axiomorph-research) · [Apple Silicon MLX Releases](https://huggingface.co/collections/axiomorph-research/apple-silicon-mlx-releases-6b2ff8ef42edd3aa7ced6aab) · [Cross-Encoder Rerankers](https://huggingface.co/collections/axiomorph-research/cross-encoder-rerankers-6b2b3f0611b331504ccf8391)
- **Interactive Demo:** [`Axiomorph-Detect-Demo`](https://huggingface.co/spaces/axiomorph-research/Axiomorph-Detect-Demo)
- **Benchmark Hub:** [`axiomorph-research/benchmarks`](https://github.com/axiomorph-research/benchmarks)
- **Live Operational Feeds:** [`helio-est-1-feeds`](https://github.com/axiomorph-research/helio-est-1-feeds) · [`astro-est-1-feeds`](https://github.com/axiomorph-research/astro-est-1-feeds) · [`hydro-est-1-feeds`](https://github.com/axiomorph-research/hydro-est-1-feeds) · [`gnss-est-1-feeds`](https://github.com/axiomorph-research/gnss-est-1-feeds)
- **Social:** X [@Axiomorph_AI](https://x.com/Axiomorph_AI) · Bluesky [@axiomorph-research.bsky.social](https://bsky.app/profile/axiomorph-research.bsky.social) · Reddit [u/Axiomorph_Research](https://www.reddit.com/user/Axiomorph_Research/)
- **Contact:** `feedback@axiomorph-research.org` (community/evals) · `contact@axiomorph-research.org` (licensing & commercial)

---

## What Sets Our Releases Apart

Every public Hugging Face checkpoint is a standard, standalone drop-in (`safetensors` / `ONNX` / `MLX`, `trust_remote_code=False`, zero custom Python wrappers) built on open Apache-2.0 / MIT backbones and evaluated for both benchmark standing and real-world deployment reliability:

- **Local `MLX` & Edge Quantization Parity:** Quantized models built to preserve accuracy and score stability under `3-bit`/`4-bit` local Apple Silicon (`MLX`) and pure-CPU (`ONNX`) deployment as well as full-precision serving.
- **Production Hardening & Robustness:** Reduced susceptibility to formatting instability and real-world edge-case failure modes across deployment settings.
- **Calibrated Reliability:** Stronger score calibration, well-ordered probabilistic intervals, and clear operating-envelope disclosures rather than raw uncalibrated outputs.
- **Reproducible, Leakage-Free Verification:** Independent cold-reload verification on public test splits with transparent verification tiers tracked in [`axiomorph-research/benchmarks`](https://github.com/axiomorph-research/benchmarks).

---

## What We Publish

### 1. Independently Verifiable Open-Weight Models
We release standalone, drop-in Hugging Face checkpoints (`trust_remote_code=False`, zero custom runtime wrappers) built on open Apache-2.0 / MIT backbones so third parties and leaderboard maintainers can independently reproduce every reported score:

- **Apple Silicon `MLX` Releases ([Collection](https://huggingface.co/collections/axiomorph-research/apple-silicon-mlx-releases-6b2ff8ef42edd3aa7ced6aab)):** Ready-to-run quantized `mlx-lm` packages (`Apache-2.0` / `MIT`, zero local conversion step) spanning `8 GB`, `16 GB`, and `24 GB+` Macs — including [`Qwen3-32B-MLX-3bit`](https://huggingface.co/axiomorph-research/Axiomorph-Qwen3-32B-Text-v1-MLX-3bit) (`14.23 GiB`), [`Qwen3.5-27B-MLX`](https://huggingface.co/axiomorph-research/Axiomorph-Qwen3.5-27B-Text-v1-MLX) (`12.10 GiB`), [`Qwen3-14B-MLX-3bit`](https://huggingface.co/axiomorph-research/Axiomorph-Qwen3-14B-Text-v1-MLX-3bit) (`6.49 GiB`), [`Phi4-14B-MLX-3bit`](https://huggingface.co/axiomorph-research/Axiomorph-Phi4-14B-Text-v1-MLX-3bit) (`6.40 GiB`, `MIT`), [`Qwen3.5-9B-MLX-4bit`](https://huggingface.co/axiomorph-research/Axiomorph-Qwen3.5-9B-Text-v1-MLX-4bit) (`4.69 GB`), [`Qwen3-8B-v2-MLX-3bit`](https://huggingface.co/axiomorph-research/Axiomorph-Qwen3-8B-Text-v2-MLX-3bit) (`3.66 GiB`), [`Qwen3-4B-MLX-3bit`](https://huggingface.co/axiomorph-research/Axiomorph-Qwen3-4B-Text-v1-MLX-3bit) (`1.80 GiB`), and co-resident [`Qwen3-Reranker-4B-MLX-4bit`](https://huggingface.co/axiomorph-research/Axiomorph-Qwen3-Reranker-4B-v1-MLX-4bit) (`2.11 GiB`).
- **Speech Recognition (`ONNX` Pure-CPU ASR):** [`Axiomorph-Whisper-Large-v3-Turbo-ONNX`](https://huggingface.co/axiomorph-research/Axiomorph-Whisper-Large-v3-Turbo-ONNX) (`1.30 GB` Q4 & `1.63 GB` INT8, `MIT`) — runs Whisper-Large-v3-Turbo on pure CPU (`onnxruntime`, zero PyTorch) matching GPU FP16 accuracy across LibriSpeech on AMD and Intel CPUs.
- **Dense Embeddings & Cross-Encoder Rerankers (`99M–7.6B`):** Drop-in Apache-2.0 / MIT embedding models across `<100M`, `<250M`, `<=500M`, and `8B` tiers (`mteb` merged across all 41 `MTEB(eng, v2)` tasks) plus open [Cross-Encoder Rerankers](https://huggingface.co/collections/axiomorph-research/cross-encoder-rerankers-6b2b3f0611b331504ccf8391) (`0.6B` & `4B`, `32K` context) for two-stage RAG.
- **Reward Models (`1.7B–8B`):** Verified on Ai2 `RewardBench 2` (`ADDITIONAL_RESULTS.md` #306) and evaluated on `RM-Bench` & `JudgeBench`.
- **Probabilistic Time-Series Forecasting (`47.7M–473M`):** Drop-in `Chronos-3`, `Chronos-2`, `Chronos-Bolt`, `Granite-PatchTST-FM-R2`, `TiRex-2`, and `TimesFM-2.5` checkpoints evaluated across all 97 official Salesforce `GIFT-Eval` configurations (`testdata_leakage: "No"`; 4 releases Salesforce-replicated & merged: [`gift-eval#282`](https://github.com/SalesforceAIResearch/gift-eval/pull/282) · [`#284`](https://github.com/SalesforceAIResearch/gift-eval/pull/284) · [`#285`](https://github.com/SalesforceAIResearch/gift-eval/pull/285) · [`#286`](https://github.com/SalesforceAIResearch/gift-eval/pull/286)) and `fev-bench`.
- **Open Preference-Weight Datasets:** Drop-in row-aligned weights for `Dolci-Instruct-DPO`, `UltraFeedback`, and `Arena-Human-Preference-55k`.

See [`axiomorph-research/benchmarks`](https://github.com/axiomorph-research/benchmarks) for full tables separating externally verified entries, open submissions under review, and self-reported benchmarks.

### 2. Private Flagship Stack & Proprietary Method Evaluations
Our **Detection, Guardrail, and Verification flagship models** (`Axiomorph-Detect`, `Axiomorph-Guard`, and `Axiomorph-Verify` families) are maintained privately for hosted API, evaluation, and commercial licensing inquiries (`contact@axiomorph-research.org`). Our live interactive [`Axiomorph-Detect-Demo`](https://huggingface.co/spaces/axiomorph-research/Axiomorph-Detect-Demo) Space remains available for trying text detection directly. Where methods remain proprietary or pre-publication (backdoor forensics, causal streaming anomaly detection, subpopulation robustness, data-centric noise detection, and post-hoc OOD detection), we evaluate strictly on standard public harnesses and archive full per-dataset / per-stream CSV ledgers under [`axiomorph-research/benchmarks`](https://github.com/axiomorph-research/benchmarks), explicitly separated from open-weight releases.

### 3. Live Operational Forecast Feeds
Separate from static academic benchmarks, [`helio-est-1-feeds`](https://github.com/axiomorph-research/helio-est-1-feeds) (`HELIO-EST-1` space weather), [`astro-est-1-feeds`](https://github.com/axiomorph-research/astro-est-1-feeds) (`ASTRO-EST-1` optical transients), [`hydro-est-1-feeds`](https://github.com/axiomorph-research/hydro-est-1-feeds) (`HYDRO-EST-1` river hydrology), and [`gnss-est-1-feeds`](https://github.com/axiomorph-research/gnss-est-1-feeds) (`GNSS-EST-1` corridor interference) publish strictly causal, UTC-timestamped operational telemetry designed for transparent, forward-in-time third-party verification against independent physical measurements.

---

## Research & Verification Standards

- **Zero Test-Data Leakage:** Strict separation between adaptation/calibration corpora and target evaluation splits across every track.
- **Transparent Verification Tiers:** Every entry in [`benchmarks`](https://github.com/axiomorph-research/benchmarks) is explicitly classified as *Third-Party Verified / Merged*, *Open-Weight Pending Review*, *Self-Reported / Black-Box*, or *Archived / Unreviewed*.
- **Upstream Attribution & Licensing:** All derived checkpoints preserve full upstream base-model provenance and original open-source licenses.

---

## Community, Feedback & Commercial Inquiries

Found an edge case, benchmark discrepancy, or integration issue with any of our checkpoints or feeds? Open a discussion in the corresponding Hugging Face **Community** tab, file a GitHub Issue, or email **`feedback@axiomorph-research.org`**. Real-world user reports directly guide our next releases. If our open-weight releases or benchmarks are useful in your work, consider starring [`axiomorph-research/benchmarks`](https://github.com/axiomorph-research/benchmarks) or liking the model cards on Hugging Face.

*Our models, tooling, and research capabilities continue to expand. Our flagship stack and underlying intellectual property are available for licensing, hosted evaluation, or acquisition. Serious inquiries: `contact@axiomorph-research.org`.*
