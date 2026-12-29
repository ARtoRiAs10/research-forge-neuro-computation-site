# Generalization through Bayesian Prediction in Diffusion Models

- Paper: [2612.45077](https://arxiv.org/abs/2612.45077v1)
- Authors: Tomoei Takahashi
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Why diffusion models generalize from limited data is an intriguing and fundamental question in machine learning and in the statistical mechanical analysis of generative models. Recent analyses have identified conditions that favor generalization, including early stopping and low model complexity. Yet the underlying mechanism remains unclear. We propose that by implicitly learning the Bayesian predictive distribution, diffusion models can approach the true distribution even with relatively few training examples. We recast diffusion models in a Bayesian framework and use the replica method to derive the Bayes generalization loss analytically. Our calculation accounts for correlations between all pairs of time steps in the reverse diffusion process. We compare the model distribution, the Bayesian predictive distribution at the temperature that minimizes this loss, and the true distribution. We measure their pairwise distances using the root mean square of one-dimensional 2-Wasserstein distances along the principal axes of the training data. This measure satisfies the triangle inequality. During training, the model distribution approaches the Bayesian predictive distribution more rapidly than it approaches the true distribution. By closely approximating the predictive distribution, the model ultimately approaches the true distribution as well and thus generalizes. These findings suggest that learning the score field of the training data at multiple noise levels in a single run implicitly captures information about fluctuations across repeated training runs and thereby contributes to generalization.

## Summary (pipeline, original wording)

_No summary generated._
