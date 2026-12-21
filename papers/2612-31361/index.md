# CaRP: Confidence and Reliability in Parsing

- Paper: [2612.31361](https://arxiv.org/abs/2612.31361v1)
- Authors: Morgan Fung, Mohammed Wazir Adain, Ritvik Pandey
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #39 · Score: 0.2746
- Topics: Computational Neuroscience Models

## Abstract

Document parsers can achieve high overall accuracy while still making errors in individual words and blocks. Confidence scores are intended to indicate the reliability of these predictions. Despite this, well-calibrated scores can still provide little information about which predictions are wrong. We introduce CaRP (Confidence and Reliability in Parsing), a benchmark for evaluating calibration, error discrimination, and high-confidence errors at the word and block levels. We define the correctness target used to evaluate each confidence score and specify which parsed outputs are included in our analysis. We evaluate three specialized parsing providers and two prompted vision-language models on 300 PDFs spanning 644 pages. We assess words by agreement with aligned ground-truth text. For blocks, we use normalized character similarity for calibration and apply a similarity threshold to identify errors. Reviewing words with confidence below 0.95 would have flagged 36.17% of scored words and missed 16.82% of observed word errors for one parser. For another, the same cutoff would have flagged 0.19% of scored words and missed 96.05% of errors.

## Summary (pipeline, original wording)

- **Problem:** Document parsers can achieve high overall accuracy while still making errors in individual words and blocks.
- **Method:** We introduce CaRP (Confidence and Reliability in Parsing), a benchmark for evaluating calibration, error discrimination, and high-confidence errors at the word and block levels.
- **Key result:** Document parsers can achieve high overall accuracy while still making errors in individual words and blocks.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31361v1
- **Key numbers:**
  - 300 reported value — We evaluate three specialized parsing providers and two prompted vision-language models on 300 PDFs spanning 644 pages. (source: https://arxiv.org/abs/2612.31361v1)
  - 644 reported value — We evaluate three specialized parsing providers and two prompted vision-language models on 300 PDFs spanning 644 pages. (source: https://arxiv.org/abs/2612.31361v1)
  - 0.95 reported value — Reviewing words with confidence below 0.95 would have flagged 36.17% of scored words and missed 16.82% of observed word errors for one parser. (source: https://arxiv.org/abs/2612.31361v1)
  - 36.17 reported value (%) — Reviewing words with confidence below 0.95 would have flagged 36.17% of scored words and missed 16.82% of observed word errors for one parser. (source: https://arxiv.org/abs/2612.31361v1)
  - 16.82 reported value (%) — Reviewing words with confidence below 0.95 would have flagged 36.17% of scored words and missed 16.82% of observed word errors for one parser. (source: https://arxiv.org/abs/2612.31361v1)
  - 0.19 reported value (%) — For another, the same cutoff would have flagged 0.19% of scored words and missed 96.05% of errors. (source: https://arxiv.org/abs/2612.31361v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: benchmark, prediction
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We introduce CaRP (Confidence and Reliability in Parsing), a benchmark for evaluating calibration, error discrimination, and high-confidence errors at the word and block levels.; We define the correctness target used to evaluate each confidence score and specify which parsed outputs are included in our analysis.; We evaluate three specialized parsing providers and two prompted vision-language models on 300 PDFs spanning 644 pages.; We assess words by agreement with aligned ground-truth text.; For blocks, we use normalized character similarity for calibration and apply a similarity threshold to identify errors.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
