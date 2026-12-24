# Renewable sparse tensor-on-tensor regression with modewise subspace correction

- Paper: [2612.39497](https://arxiv.org/abs/2612.39497v1)
- Authors: Wenxing Guo, Linglong Kong, Bei Jiang, Hongsheng Dai
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Low-rank tensor regression reduces coefficient complexity but leaves the quadratic storage cost of historical Gram matrices unresolved. We propose modewise renewable tensor regression with subspace correction (MRT-SC) for sparse tensor-on-tensor regression with streaming data. Combining additive modewise second moments with empirical Gram actions on a fixed multilinear subspace yields a positive semidefinite Gram surrogate that preserves the loss and gradient along retained directions, maintains range compatibility under singular designs and enables matrix-free computation. Estimation accuracy depends on how Gram compression interacts with coefficient structure rather than on global approximation accuracy alone. Finite-sample estimation and prediction bounds separate sampling variability, directional compression error, regularization bias and optimization error. Under separability or coefficient--subspace alignment and suitable regularity, tuning and optimization conditions, we establish consistency and root-sample-size rates in fixed dimensions. We characterize the induced factor penalty, establish solution existence and prove whole-sequence convergence of a cyclic block-proximal algorithm to a stationary point. Independent Gaussian validation provides probabilistic compression error bounds. Using an independent calibration estimator and renewable tangent-space summaries, we develop a separate unpenalized one-step estimator with asymptotic normality, local full-data least-squares equivalence and consistent sandwich covariance estimation under stated conditions. Simulations illustrate the importance of subspace alignment and preservation of estimation, prediction and support recovery accuracy. An application to international portfolio risk forecasting shows predictive accuracy comparable to exact-Gram renewal with substantially reduced computational and storage costs.

## Summary (pipeline, original wording)

_No summary generated._
