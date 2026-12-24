# Beyond Annotator Agreement: A Calibrated Three-Family Ensemble with Crop Refinement for Solar Filaments

- Paper: [2612.39455](https://arxiv.org/abs/2612.39455v1)
- Authors: Vedran Hrabar
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #38 · Score: 0.3672
- Topics: Neural Coding

## Abstract

This report describes the third-place solution to the Solar Filament Segmentation Challenge 2026, an IEEE BigData Cup competition on automatic segmentation of solar filaments in GONG H-alpha observations. On the training labels, one annotator scored against another reaches a Panoptic Quality (PQ) of only 0.34. Post-processing is calibrated on pooled out-of-fold maps, apart from one cut set by leaderboard probes, and each change is compared against a matching control. In the $\texttt{final}$ variant, four networks from three encoder families (ResNet34, MiT-B2 and HRNet-W32, the last also at twice the input resolution) produce a probability map. A crop refiner then redraws and scores every proposal, and barbs are grown from the observation without labels. The variant reaches an out-of-fold PQ of 0.4668 over 1154 annotation records and 0.40 on the public leaderboard. Four released variants span 0.4508 to 0.4668 PQ at 1.2 to 10.8s per observation.

## Summary (pipeline, original wording)

- **Problem:** This report describes the third-place solution to the Solar Filament Segmentation Challenge 2026, an IEEE BigData Cup competition on automatic segmentation of solar filaments in GONG H-alpha observations.
- **Method:** On the training labels, one annotator scored against another reaches a Panoptic Quality (PQ) of only 0.34.
- **Key result:** This report describes the third-place solution to the Solar Filament Segmentation Challenge 2026, an IEEE BigData Cup competition on automatic segmentation of solar filaments in GONG H-alpha observations.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $\texttt{final}$
- **Source:** https://arxiv.org/abs/2612.39455v1
- **Key numbers:**
  - 2026 reported value — This report describes the third-place solution to the Solar Filament Segmentation Challenge 2026, an IEEE BigData Cup competition on automatic segmentation of solar filaments in GONG H-alpha observati (source: https://arxiv.org/abs/2612.39455v1)
  - 0.34 reported value — On the training labels, one annotator scored against another reaches a Panoptic Quality (PQ) of only 0.34. (source: https://arxiv.org/abs/2612.39455v1)
  - 0.4668 reported value — The variant reaches an out-of-fold PQ of 0.4668 over 1154 annotation records and 0.40 on the public leaderboard. (source: https://arxiv.org/abs/2612.39455v1)
  - 1154 reported value — The variant reaches an out-of-fold PQ of 0.4668 over 1154 annotation records and 0.40 on the public leaderboard. (source: https://arxiv.org/abs/2612.39455v1)
  - 0.4 reported value — The variant reaches an out-of-fold PQ of 0.4668 over 1154 annotation records and 0.40 on the public leaderboard. (source: https://arxiv.org/abs/2612.39455v1)
  - 0.4508 reported value — Four released variants span 0.4508 to 0.4668 PQ at 1.2 to 10.8s per observation. (source: https://arxiv.org/abs/2612.39455v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Post-processing is calibrated on pooled out-of-fold maps, apart from one cut set by leaderboard probes, and each change is compared against a matching control.; A crop refiner then redraws and scores every proposal, and barbs are grown from the observation without labels.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
