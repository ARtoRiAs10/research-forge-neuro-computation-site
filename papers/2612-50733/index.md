# The Sample Cost of Long Gradient Steps

- Paper: [2612.50733](https://arxiv.org/abs/2612.50733v1)
- Authors: Biswa Sengupta
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

How many gradient samples preserve the gain from long steps? On convex quadratics with fixed per-sample covariance, any allocation of $B$ samples incurs worst-case terminal noise of order at least $σ^2 S/B$, where $S\ge1$ is the step sum. Under a residual bound, sorting the steps, appending a unit step and batching by length attain this order in exact arithmetic for $B\ge2(T+1)$. Redesigning $T$ steps at fixed sum gives a sharp constant. For $S\ge1.257$, $S=o(T^2)$ and $B/T\to\infty$, the optimal normalized noise $B\mathcal{V}/S$ tends to $0.203632\ldots$. When $B/T\toκ\in(1,\infty)$ and $S/T\to\infty$ with $S=o(T^2)$, the limit increases by a factor $κ/(κ-1)$. On a rotated quadratic, sorting can corrupt even double-precision updates while preserving the exact terminal product.

## Summary (pipeline, original wording)

_No summary generated._
