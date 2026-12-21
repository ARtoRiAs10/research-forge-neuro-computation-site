# Beyond DeepLOB: Novel Deep Learning Architectures for Mid-Price Prediction of Limit Order Book

- Paper: [2612.31148](https://arxiv.org/abs/2612.31148v1)
- Authors: Sreraman Muralidharan
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #18 · Score: 0.3040
- Topics: Learning Rules

## Abstract

The prediction of short-term mid-price movements from the limit order book (LOB) data is a central problem in market microstructure. DeepLOB, a widely used reference architecture, processes LOB features through a shared convolutional pathway, without separate normalization of price and volume information, explicit conditioning on the instantaneous market state, or attention-based temporal aggregation. This paper investigates three novel architectures, each targeting one of these characteristics. Price volume separated LOB (PVSLOB) separates price, volume and derived features into independent streams with stream-specific normalization. Volatility gated LOB (VGLOB) conditions the learned representation on bid--ask spread and order book imbalance through feature-wise linear modulation. Sparse attention LOB (SAL) introduces sparse self-attention between the DeepLOB backbone and its recurrent layer. All models are evaluated on the FI-2010 dataset under a common protocol using seven training days, a three-day test set, prediction horizons of 10, 50 and 100 events, and three random seeds. We identify the models that perform the best across the three horizons. PVSLOB achieves the highest Macro-F1 of $92.41 \pm 0.12$ at the 100-event horizon, compared with $89.18 \pm 0.94$ for the baseline, while VGLOB achieves the largest improvement at the 10-event horizon.

## Summary (pipeline, original wording)

- **Problem:** The prediction of short-term mid-price movements from the limit order book (LOB) data is a central problem in market microstructure.
- **Method:** This paper investigates three novel architectures, each targeting one of these characteristics.
- **Key result:** All models are evaluated on the FI-2010 dataset under a common protocol using seven training days, a three-day test set, prediction horizons of 10, 50 and 100 events, and three random seeds.
- **Claimed novelty:** This paper investigates three novel architectures, each targeting one of these characteristics.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** FI-2010
- **Equations (LaTeX):** $92.41 \pm 0.12$; $89.18 \pm 0.94$
- **Source:** https://arxiv.org/abs/2612.31148v1
- **Key numbers:**
  - 2010 reported value — All models are evaluated on the FI-2010 dataset under a common protocol using seven training days, a three-day test set, prediction horizons of 10, 50 and 100 events, and three random seeds. (source: https://arxiv.org/abs/2612.31148v1)
  - 10 reported value — All models are evaluated on the FI-2010 dataset under a common protocol using seven training days, a three-day test set, prediction horizons of 10, 50 and 100 events, and three random seeds. (source: https://arxiv.org/abs/2612.31148v1)
  - 50 reported value — All models are evaluated on the FI-2010 dataset under a common protocol using seven training days, a three-day test set, prediction horizons of 10, 50 and 100 events, and three random seeds. (source: https://arxiv.org/abs/2612.31148v1)
  - 100 reported value — All models are evaluated on the FI-2010 dataset under a common protocol using seven training days, a three-day test set, prediction horizons of 10, 50 and 100 events, and three random seeds. (source: https://arxiv.org/abs/2612.31148v1)
  - 92.41 reported value — PVSLOB achieves the highest Macro-F1 of $92.41 \pm 0.12$ at the 100-event horizon, compared with $89.18 \pm 0.94$ for the baseline, while VGLOB achieves the largest improvement at the 10-event horizon (source: https://arxiv.org/abs/2612.31148v1)
  - 0.12 reported value — PVSLOB achieves the highest Macro-F1 of $92.41 \pm 0.12$ at the 100-event horizon, compared with $89.18 \pm 0.94$ for the baseline, while VGLOB achieves the largest improvement at the 10-event horizon (source: https://arxiv.org/abs/2612.31148v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We identify the models that perform the best across the three horizons.
- Inputs: paper abstract and metadata; dataset: FI-2010
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
