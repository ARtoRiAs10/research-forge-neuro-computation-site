# Duality-Based Neural Warm Starts for TV-Minimization

- Paper: [2612.37449](https://arxiv.org/abs/2612.37449v1)
- Authors: Alex Kaltenbach, Tatjana Schreiber
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

In this paper, we construct primal-dual neural warm starts for the nonsmooth total variation (TV) minimization problem. An edge-based primal-dual graph neural network predicts admissible primal-dual pairs in the Crouzeix--Raviart/Raviart--Thomas finite element spaces, where a feasibility map preserves normal continuity of the dual flux while ensuring that its element-wise averages have norm at most one. Using discrete strong duality, we show that the unregularized discrete primal-dual gap equals the sum of the primal and dual energy errors, both pointwise and in expectation. We train the edge-based primal-dual graph neural network without reference solutions by minimizing the empirical mean of the normalized gaps. For the Huber-regularized problem, we bound the squared $L^2$-norm of the initial residual of a prox-based semi-smooth Newton (SSN) method by the unregularized primal-dual gap and the Huber parameter, with a mesh-independent constant for fixed proximity parameters. A two-triangle counterexample gives admissible primal-dual warm starts with arbitrarily small primal-dual gap and SSN residual for which the first SSN update direction does not exist. In our experiments, the learned primal-dual warm starts accelerate the Armijo-SSN method primarily by shortening its globalization phase. With network inference time included, median paired speedups over a constant initialization range from 2.19 to 3.78 on instances for which both initializations yield convergence. For the Chambolle--Pock method, however, the same warm starts increase the median iteration count at all three tested resolutions.

## Summary (pipeline, original wording)

_No summary generated._
