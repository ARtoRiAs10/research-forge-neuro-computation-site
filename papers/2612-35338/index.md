# Anticipating Domain Shifts via Geometry-Guided Functional Probing

- Paper: [2612.35338](https://arxiv.org/abs/2612.35338v1)
- Authors: Meng Cao, Jiexi Liu, Songcan Chen
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Domain generalization (DG) aims to learn a model from multiple source domains that remains reliable on unseen target domains. Recent studies have sought flat minima in the loss landscape to enhance robustness to diverse input variations, thereby mitigating domain shift in classification tasks. However, many existing methods rely on generic parameter-space perturbations that are not explicitly guided by the geometry of class decision boundaries and often incur additional computational costs when searching for perturbations. This motivates us to leverage the learned geometry of the classifier's decision boundary to randomly construct diverse predictive variations in anticipation of unseen domain shifts. To this end, we propose Anticipating Shifts via Functional Probing (ASFP), a framework that promotes local flatness along the explored functional directions by jointly optimizing a family of perturbed predictive functions. Specifically, ASFP constructs perturbation directions that evolve with the classifier by randomly combining pairwise differences between its class-weight vectors, enabling structured functional exploration without costly perturbation search. Theoretically, with the SmoothMax objective, we characterize the induced curvature and sensitivity regularization and establish a local bound on loss increases that depends on how well the functional probes cover shift-induced predictive variations. Empirically, we demonstrate through extensive experiments on five benchmarks that ASFP consistently outperforms strong baselines while maintaining low training overhead.

## Summary (pipeline, original wording)

_No summary generated._
