# Easy Scaling with Batched Transformers

- Paper: [2612.31170](https://arxiv.org/abs/2612.31170v1)
- Authors: Yuhang Zhou, Jianyu Wang, Xiangjun Fan, Chong Wang
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #33 · Score: 0.3027
- Topics: Computational Neuroscience Models

## Abstract

Large language models are usually de-risked by training a ladder of smaller models and extrapolating a scaling law, which is computationally costly and not always reliable. In this paper, we present batched transformers, which run several narrow transformer lanes with separate weights and mix their residual streams after every sublayer with a learned doubly stochastic matrix. Lane count adds a second scaling axis: reducing lanes produces a computationally inexpensive slice with the target's lane shape, measuring loss at the target lane size so only a cross-lane ratio is extrapolated. We show that loss is predictable along both axes, that learning rates transfer across lane counts, and that slices can forecast and monitor a large training run. In a pre-registered test at 4.5B non-embedding parameters, a two-lane slice forecasts the final loss within 1.3 milli-nats (68% band) using 2.4% of target training compute after 14% reusable calibration. At matched non-embedding parameters and tokens, 16-lane models match or beat dense baselines across 76M--4.5B.

## Summary (pipeline, original wording)

- **Problem:** Large language models are usually de-risked by training a ladder of smaller models and extrapolating a scaling law, which is computationally costly and not always reliable.
- **Method:** In this paper, we present batched transformers, which run several narrow transformer lanes with separate weights and mix their residual streams after every sublayer with a learned doubly stochastic matrix.
- **Key result:** In a pre-registered test at 4.5B non-embedding parameters, a two-lane slice forecasts the final loss within 1.3 milli-nats (68% band) using 2.4% of target training compute after 14% reusable calibration.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31170v1
- **Key numbers:**
  - 4.5 reported value (B) — In a pre-registered test at 4.5B non-embedding parameters, a two-lane slice forecasts the final loss within 1.3 milli-nats (68% band) using 2.4% of target training compute after 14% reusable calibrati (source: https://arxiv.org/abs/2612.31170v1)
  - 1.3 reported value — In a pre-registered test at 4.5B non-embedding parameters, a two-lane slice forecasts the final loss within 1.3 milli-nats (68% band) using 2.4% of target training compute after 14% reusable calibrati (source: https://arxiv.org/abs/2612.31170v1)
  - 68 reported value (%) — In a pre-registered test at 4.5B non-embedding parameters, a two-lane slice forecasts the final loss within 1.3 milli-nats (68% band) using 2.4% of target training compute after 14% reusable calibrati (source: https://arxiv.org/abs/2612.31170v1)
  - 2.4 reported value (%) — In a pre-registered test at 4.5B non-embedding parameters, a two-lane slice forecasts the final loss within 1.3 milli-nats (68% band) using 2.4% of target training compute after 14% reusable calibrati (source: https://arxiv.org/abs/2612.31170v1)
  - 14 reported value (%) — In a pre-registered test at 4.5B non-embedding parameters, a two-lane slice forecasts the final loss within 1.3 milli-nats (68% band) using 2.4% of target training compute after 14% reusable calibrati (source: https://arxiv.org/abs/2612.31170v1)
  - 16 reported value — At matched non-embedding parameters and tokens, 16-lane models match or beat dense baselines across 76M--4.5B. (source: https://arxiv.org/abs/2612.31170v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Large language models are usually de-risked by training a ladder of smaller models and extrapolating a scaling law, which is computationally costly and not always reliable.; In this paper, we present batched transformers, which run several narrow transformer lanes with separate weights and mix their residual streams after every sublayer with a learned doubly stochastic matrix.; We show that loss is predictable along both axes, that learning rates transfer across lane counts, and that slices can forecast and monitor a large training run.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
