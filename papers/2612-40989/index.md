# Correcting Stochastic Sampling in Coupled Flow Matching

- Paper: [2612.40989](https://arxiv.org/abs/2612.40989v1)
- Authors: Yingzhen Zhang
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Coupling noise and data can straighten flow matching paths, yet the same operation changes the drift required for stochastic sampling. For linear interpolation from Gaussian noise, we characterize exactly when the standard velocity-to-score conversion preserves the flow marginals. Any strict reduction in mean squared pairing cost relative to independence violates this criterion. We derive a training-free correction from scale-wise moments of the flow and introduce PAIRADD, which estimates the correction with one extra velocity evaluation per sample. On two coupled Swiss roll models, PAIRADD recovers 72-77% of the reduction in squared maximum mean discrepancy achieved by numerical score transport. On a public 512 \times 512 text-to-image reflow model, PAIRADD reduces FID from 54.86 to 26.49 on 4,329 jointly visible COCO examples using 257 velocity evaluations.

## Summary (pipeline, original wording)

_No summary generated._
