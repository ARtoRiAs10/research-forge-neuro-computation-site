# Optimistic Multiplicative Weights in Zero-Sum Games: Linear Convergence and Sharp Optimism Thresholds

- Paper: [2612.48891](https://arxiv.org/abs/2612.48891v1)
- Authors: Michael Sullins
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Optimistic Multiplicative Weights Update (OMWU) is a fundamental algorithm for learning in two-player zero-sum games. Prior work established linear last-iterate convergence under uniqueness of the Nash equilibrium (Wei et al., 2021) and asymptotic convergence without uniqueness (Orabona, 2026). Resolving the conjecture of Wei et al. (2021), we establish linear last-iterate convergence without uniqueness for simultaneous OMWU in finite two-player zero-sum matrix games and extend this result to alternating updates under explicit sufficient learning-rate conditions. We show that OMWU converges to a strictly complementary equilibrium in the relative interior of the Nash set, ensuring exponential decay of the probabilities of unused actions. We characterize exactly how much optimism is necessary for convergence. Let $λ_X,λ_Y\geq 0$ be the players' prediction strengths, where zero gives ordinary multiplicative weights and one gives standard OMWU. For fixed prediction strengths, convergence in every game with payoffs in $[-1,1]$ from every strictly positive initialization is guaranteed for all sufficiently small positive learning rates if and only if $λ_X+λ_Y>1$ under simultaneous updates or $λ_X+λ_Y>0$ under alternating updates. We give explicit sufficient learning-rate thresholds throughout both regions. For two-player zero-sum extensive-form games with perfect recall, we establish linear last-iterate convergence without uniqueness for Kernelized OMWU (KOMWU), equivalently formulated as optimistic mirror descent with unit-weight dilated entropy. The matrix-game optimism thresholds and sufficient learning-rate conditions extend to both update orders, independently of game-tree size and depth. Beyond realization plans, we establish linear convergence of behavioral strategies at every information set, including those with vanishing own reach probability.

## Summary (pipeline, original wording)

_No summary generated._
