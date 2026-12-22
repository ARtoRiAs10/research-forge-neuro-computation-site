# Data-Driven Reachability with Closed-Loop PAC Guarantees

- Paper: [2612.35190](https://arxiv.org/abs/2612.35190v1)
- Authors: Mahdi Nazeri, Sadegh Soudjani, Alessandro Abate
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

This paper addresses the computation of forward reachable sets for discrete-time stochastic dynamical systems with unknown nonlinear dynamics and additive disturbances. While data-driven methods often use sampling techniques to derive probably approximately correct (PAC) guarantees, they typically assume identical design-time and deployment-time distributions. However, any feedback controller induces a distribution over visited states that generally differs from the open-loop distribution. This distribution shift can invalidate standard correctness guarantees, presenting a major limitation in data-driven controller synthesis. We propose a novel framework that leverages the smoothing induced by additive disturbances with bounded densities to derive closed-loop PAC guarantees. Crucially, our guarantees hold simultaneously for all admissible feedback controllers, thereby enabling synthesis. To demonstrate the effectiveness of our approach, we synthesize controllers with closed-loop PAC guarantees for nonlinear stochastic systems without requiring Lipschitz continuity of the dynamics or closed-loop trajectories.

## Summary (pipeline, original wording)

_No summary generated._
