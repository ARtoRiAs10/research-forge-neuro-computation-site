# Towards Lightweight Federated Distillation via Post-Hoc Out-of-Distribution Detection

- Paper: [2612.37660](https://arxiv.org/abs/2612.37660v1)
- Authors: Ahmed Mujtaba, Gleb Radchenko, March Masana, Radu Prodan
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Federated distillation enables collaborative learning across heterogeneous client models by exchanging soft labels on a shared proxy dataset. Advanced methods employ density-ratio estimators to learn each client's data distribution and filter out-of-distribution (OOD) proxy samples, adding a distribution-learning stage whose cost grows from linear to cubic with the number of samples, overloading resource-constrained edge platforms. We propose Fed-OOD, which applies post-hoc OOD detection to proxy data, removing the distribution-learning stage and reducing the filtering overhead by reusing each client's own outputs. Across model initialization regimes and extreme data and model heterogeneity, Fed-OOD achieves the highest performance in 14 of 20 settings compared to baseline methods, while on-device profiling on an NVIDIA Jetson AGX Orin shows Fed-OOD filtering consumes substantially fewer computational resources than density-ratio estimators. Overall, our results demonstrate that Fed-OOD is a lightweight framework suitable for edge platforms and maintains competitive distillation performance across heterogeneous edge environments.

## Summary (pipeline, original wording)

_No summary generated._
