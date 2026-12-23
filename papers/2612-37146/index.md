# Scalable Supervised Optimal Transport of Gaussian Mixture Models

- Paper: [2612.37146](https://arxiv.org/abs/2612.37146v1)
- Authors: Damin Kühn, Michael T. Schaub
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #19 · Score: 0.3779
- Topics: Computational Neuroscience Models

## Abstract

Optimal Transport (OT) distances between probability distributions depend critically on the ground metric, which defines the cost of moving mass between observations. In high-dimensional settings, fixed ground metrics like the Euclidean distance can make OT distances reflect task-irrelevant variation rather than low-dimensional class structure, limiting OT in tasks such as classification and clustering. Supervised OT addresses this by learning a parameterized ground metric such that the induced OT distance reflects class structure. However, existing approaches for point clouds scale quadratically to cubically with the number of observations. We propose a scalable supervised OT framework for Gaussian Mixture Models (GMMs) that lifts ground metric learning from observations to mixture components, replacing large point-cloud OT problems with smaller component-level problems whose transport costs admit closed forms. We define a learnable Wasserstein-type distance between GMMs whose ground metric is the Generalized Bures-Wasserstein (GBW) distance between Gaussian components, parameterized as a projection of the components into a low-dimensional latent space. For additional scalability, we introduce a diagonal approximation of the GBW metric that reduces the cost of comparing component covariances from cubic to linear in the latent dimension. We bound the resulting approximation error by the latent mutual information and the Frobenius norm of the learned map. Regularizing both terms controls this error, and the mutual information term reduces the rotational ambiguity of the latent axes, which supports interpretability. Across synthetic and scRNA-seq benchmarks, our method with the diagonal approximation significantly improves classification and clustering over fixed-metric GMM-based OT and performs competitively with point-cloud baselines at substantially lower OT computation time.

## Summary (pipeline, original wording)

- **Problem:** However, existing approaches for point clouds scale quadratically to cubically with the number of observations.
- **Method:** We propose a scalable supervised OT framework for Gaussian Mixture Models (GMMs) that lifts ground metric learning from observations to mixture components, replacing large point-cloud OT problems with smaller component-level problems whose transport costs admit closed forms.
- **Key result:** For additional scalability, we introduce a diagonal approximation of the GBW metric that reduces the cost of comparing component covariances from cubic to linear in the latent dimension.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** In high-dimensional settings, fixed ground metrics like the Euclidean distance can make OT distances reflect task-irrelevant variation rather than low-dimensional class structure, limiting OT in tasks such as classification and clustering.
- **Limitations:** However, existing approaches for point clouds scale quadratically to cubically with the number of observations.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37146v1

## Buildability

- Method family: lif_hh_simulator
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Supervised OT addresses this by learning a parameterized ground metric such that the induced OT distance reflects class structure.; We propose a scalable supervised OT framework for Gaussian Mixture Models (GMMs) that lifts ground metric learning from observations to mixture components, replacing large point-cloud OT problems with smaller component-l; We define a learnable Wasserstein-type distance between GMMs whose ground metric is the Generalized Bures-Wasserstein (GBW) distance between Gaussian components, parameterized as a projection of the components into a low; For additional scalability, we introduce a diagonal approximation of the GBW metric that reduces the cost of comparing component covariances from cubic to linear in the latent dimension.; We bound the resulting approximation error by the latent mutual information and the Frobenius norm of the learned map.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
