# Trajectory-Adaptive Stopping Rules for Muon and its Variants

- Paper: [2612.39558](https://arxiv.org/abs/2612.39558v1)
- Authors: Liviu Aolaritei, Benjamin Dupuis, Maxime Haddouche, Patrick Rebeschini
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We study how Muon can use the information revealed along its trajectory to monitor its progress and decide when to stop. For smooth nonconvex objectives, we measure progress by the average gradient norm, which Muon cannot observe directly. Viewing each run as a sequential experiment, we construct trajectory-adaptive confidence sequences for this average that allow Muon to stop as soon as a prescribed accuracy can be certified. We allow the update direction to be any fixed measurable function of the momentum matrix, so the results cover SGD with momentum, ideal Muon, and Muon with a fixed number of Newton-Schulz iterations. The guarantees permit predictable stepsizes and momentum weights under either conditionally sub-Gaussian noise or bounded conditional variance. Given valid bounds on smoothness, initial suboptimality, and gradient noise, the confidence sequences can be updated recursively with a fixed number of additional scalars, without additional stochastic gradients or objective evaluations. We further study their behavior for ideal Muon under schedules specified without a target horizon. The expected size of the bounds recovers the known $t^{-1/4}$ decay order up to a logarithmic factor, while their dependence on the observed trajectory permits faster certification. In particular, under the same schedules, the bounds are $\mathcal O(t^{-1/2})$ on trajectories with square-summable stochastic gradient norms. Numerical experiments illustrate the trajectory adaptivity of our confidence sequences, which track changes in the true average gradient norm along individual runs.

## Summary (pipeline, original wording)

_No summary generated._
