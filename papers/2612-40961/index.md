# How Much of the Satellite-Poverty Temporal Gap Is Survey Noise? Measuring and Respecting the Label-Noise Ceiling

- Paper: [2612.40961](https://arxiv.org/abs/2612.40961v1)
- Authors: Shammo Biswas, Md. Fahmid-Ul-Alam Juboraj, Md. Golam Rabiul Alam, Md. Ashraful Alam
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #49 · Score: 0.3657
- Topics: Computational Neuroscience Models

## Abstract

Satellite imagery can map local wealth where household surveys are sparse, but predicting wealth change, which program evaluation and monitoring require, is much harder. We show that much of this gap lies in the labels. Each "ground truth" averages the asset index of only about 20 surveyed households, so differencing two rounds compounds their sampling noise while the true signal is far weaker. We introduce SANE (Survey-Anchored Noise Estimation), which estimates the household variance behind this noise from public labels alone and fixes a deep regressor's label-noise variance at each cluster's survey sample size. The estimated variance yields a reliability bound on the $r^2$ any predictor can achieve and a decomposition attributing 30% of the level-to-change gap to sampling noise, and fused survey-satellite estimates have 12.2% lower MSE than the survey's own labels against later surveys at matched locations. Our foundation-model variant, SANE-F, reaches $r^2 = 0.74$ for wealth levels, yet cluster-level change prediction stays near zero across models: ResNet SANE reaches $r^2 = 0.004$ against a reliability bound of 0.678. Aggregated to time-stable districts, where labels are reliable, differenced predictions reach $r^2$ = 0.10-0.20. On SustainBench's five-country LSMS household panel, about half the change-label variance is still sampling noise, and differenced predictions of our DHS-trained models explain essentially none of it. Wealth change should therefore be reported only at scales the survey design supports: detecting a 0.2 SD change requires pooling about 140 clusters per round.

## Summary (pipeline, original wording)

- **Problem:** Satellite imagery can map local wealth where household surveys are sparse, but predicting wealth change, which program evaluation and monitoring require, is much harder.
- **Method:** We show that much of this gap lies in the labels.
- **Key result:** Each "ground truth" averages the asset index of only about 20 surveyed households, so differencing two rounds compounds their sampling noise while the true signal is far weaker.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $r^2$; $r^2 = 0.74$; $r^2 = 0.004$
- **Source:** https://arxiv.org/abs/2612.40961v1
- **Key numbers:**
  - 20 reported value — Each "ground truth" averages the asset index of only about 20 surveyed households, so differencing two rounds compounds their sampling noise while the true signal is far weaker. (source: https://arxiv.org/abs/2612.40961v1)
  - 30 reported value (%) — The estimated variance yields a reliability bound on the $r^2$ any predictor can achieve and a decomposition attributing 30% of the level-to-change gap to sampling noise, and fused survey-satellite es (source: https://arxiv.org/abs/2612.40961v1)
  - 12.2 reported value (%) — The estimated variance yields a reliability bound on the $r^2$ any predictor can achieve and a decomposition attributing 30% of the level-to-change gap to sampling noise, and fused survey-satellite es (source: https://arxiv.org/abs/2612.40961v1)
  - 0.74 reported value — Our foundation-model variant, SANE-F, reaches $r^2 = 0.74$ for wealth levels, yet cluster-level change prediction stays near zero across models: ResNet SANE reaches $r^2 = 0.004$ against a reliability (source: https://arxiv.org/abs/2612.40961v1)
  - 0.004 reported value — Our foundation-model variant, SANE-F, reaches $r^2 = 0.74$ for wealth levels, yet cluster-level change prediction stays near zero across models: ResNet SANE reaches $r^2 = 0.004$ against a reliability (source: https://arxiv.org/abs/2612.40961v1)
  - 0.678 reported value — Our foundation-model variant, SANE-F, reaches $r^2 = 0.74$ for wealth levels, yet cluster-level change prediction stays near zero across models: ResNet SANE reaches $r^2 = 0.004$ against a reliability (source: https://arxiv.org/abs/2612.40961v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: design, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We show that much of this gap lies in the labels.; We introduce SANE (Survey-Anchored Noise Estimation), which estimates the household variance behind this noise from public labels alone and fixes a deep regressor's label-noise variance at each cluster's survey sample si
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
