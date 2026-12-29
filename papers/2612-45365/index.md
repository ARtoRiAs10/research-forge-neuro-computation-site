# Accelerated Gauss-Newton Methods: Uniform Optimality with Inexact, Sketched and Stochastic Linearizations

- Paper: [2612.45365](https://arxiv.org/abs/2612.45365v1)
- Authors: Nikita Yudin, Alexander Gasnikov
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Gauss-Newton methods minimize a composition of a convex loss with a smooth map by linearizing the map. The plain method is optimal for stationary points and near nondegenerate solutions, where it converges quadratically, and the accelerated method is optimal when the linearized model lies below the objective. We show that one comparison of two objective values per iteration unites the two: the accelerated step is taken whenever the extrapolated point is at least as good as the current iterate, and a plain step safeguards the iteration otherwise. The resulting method inherits every one-step guarantee of the plain method that is monotone in the objective gap, keeps the accelerated rate, adapts to the Lipschitz constant of the Jacobian, and is within a constant factor of the lower complexity bounds in both regimes at once. With inexact linearizations, residual errors enter the bounds linearly and Jacobian errors through their square or a step length, so a Jacobian of fixed accuracy suffices near a nondegenerate root. For linearizations sampled with heavy-tailed noise, this gives a number of residual samples that matches a lower bound up to a constant factor, with logarithmically many Jacobian batches. The analysis extends to hidden convex problems and sketched linearizations.

## Summary (pipeline, original wording)

_No summary generated._
