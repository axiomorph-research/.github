# Axiomorph Research

Independent research organization focused on **post-training optimization, weight-space adaptation, compression, and probabilistic calibration** of open foundation models across modalities.

- **Hugging Face:** [`huggingface.co/axiomorph-research`](https://huggingface.co/axiomorph-research)
- **Benchmark Hub:** [`axiomorph-research/benchmarks`](https://github.com/axiomorph-research/benchmarks)
- **Live Operational Feeds:** [`axiomorph-research/helio-est-1-feeds`](https://github.com/axiomorph-research/helio-est-1-feeds) · [`axiomorph-research/astro-est-1-feeds`](https://github.com/axiomorph-research/astro-est-1-feeds)
- **Contact:** `feedback@axiomorph-research.org` · `evals@axiomorph-research.org` · `contact@axiomorph-research.org`

---

## What We Publish

### 1. Independently Verifiable Open-Weight Models
We release standalone, drop-in Hugging Face checkpoints (`trust_remote_code=False`, zero custom runtime wrappers) built on open Apache-2.0 / MIT backbones so third parties and leaderboard maintainers can independently reproduce every reported score:

- **Reward Models (`1.7B–8B`):** Verified on Ai2 `RewardBench 2` (`ADDITIONAL_RESULTS.md` #306) and evaluated on `RM-Bench` & `JudgeBench`.
- **Compact Text Embeddings (`<100M` & `<250M`):** Dense sub-100M and sub-250M checkpoints registered on `MTEB(eng, v2)` (`mteb#6274` merged).
- **Probabilistic Time-Series Forecasting (`47.7M–384.6M`):** Drop-in `Granite-PatchTST-FM-R2`, `TiRex-2`, `Chronos-2`, `Chronos-Bolt`, and `TimesFM-2.5` checkpoints evaluated across all 97 official Salesforce `GIFT-Eval` configurations (`testdata_leakage: "No"`; 4 releases Salesforce-replicated & merged: [`gift-eval#282`](https://github.com/SalesforceAIResearch/gift-eval/pull/282) · [`#284`](https://github.com/SalesforceAIResearch/gift-eval/pull/284) · [`#285`](https://github.com/SalesforceAIResearch/gift-eval/pull/285) · [`#286`](https://github.com/SalesforceAIResearch/gift-eval/pull/286)).

See [`axiomorph-research/benchmarks`](https://github.com/axiomorph-research/benchmarks) for full tables separating externally verified entries, open submissions under review, and self-reported benchmarks.

### 2. Proprietary Method Evaluations (Self-Reported Ledgers)
Where methods remain proprietary or pre-publication (backdoor forensics, causal streaming anomaly detection, subpopulation robustness, data-centric noise detection, and post-hoc OOD detection), we evaluate strictly on standard public harnesses and archive full per-dataset / per-stream CSV ledgers under [`axiomorph-research/benchmarks`](https://github.com/axiomorph-research/benchmarks) — explicitly separated from open-weight releases.

### 3. Live Operational Forecast Feeds
Separate from static academic benchmarks, [`axiomorph-research/helio-est-1-feeds`](https://github.com/axiomorph-research/helio-est-1-feeds) (`HELIO-EST-1` space weather) and [`axiomorph-research/astro-est-1-feeds`](https://github.com/axiomorph-research/astro-est-1-feeds) (`ASTRO-EST-1` optical transients) publish strictly causal, UTC-timestamped operational telemetry designed for transparent, forward-in-time third-party verification against independent physical measurements (NASA CCMC / Kyoto WDC / IAU TNS).

---

## Research & Verification Standards

- **Zero Test-Data Leakage:** Strict separation between adaptation/calibration corpora and target evaluation splits across every track.
- **Transparent Verification Tiers:** Every entry in [`benchmarks`](https://github.com/axiomorph-research/benchmarks) is explicitly classified as *Third-Party Verified / Merged*, *Open-Weight Pending Review*, *Self-Reported / Black-Box*, or *Archived / Unreviewed*.
- **Upstream Attribution & Licensing:** All derived checkpoints preserve full upstream base-model provenance and original open-source licenses.

---

## Community & Feedback

Found an edge case, benchmark discrepancy, or integration issue with any of our checkpoints or feeds? Open a discussion in the corresponding Hugging Face **Community** tab, file a GitHub Issue, or email **`feedback@axiomorph-research.org`** — real-world user reports directly guide our next releases. If our open-weight releases or benchmarks are useful in your work, consider starring [`axiomorph-research/benchmarks`](https://github.com/axiomorph-research/benchmarks) or liking the model cards on Hugging Face.
