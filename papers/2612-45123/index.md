# Sampling from the antiferromagnetic Potts model via masked diffusions and belief propagation

- Paper: [2612.45123](https://arxiv.org/abs/2612.45123v1)
- Authors: Brice Huang, Rupert Li, Andrea Montanari
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Masked diffusions provide a general scheme for sampling high-dimensional discrete distributions, using an oracle that approximates the conditional distribution of each coordinate given previously sampled coordinates. We apply this approach to the problem of sampling low-temperature configurations of the $q$-state antiferromagnetic Potts model on the sparse random graph $G\sim \mathcal{G}(N,γ/N)$. We use a finite-window oracle to approximate the conditional marginals, implemented via $O(1)$ iterations of belief propagation. This results in an algorithm with complexity $O(N)$. We prove that the algorithm succeeds with high probability if $γ\le q(\log q -c_1)$, and fails for $γ\ge q(\log q +c_2)$, for suitable ($q$-independent) constants $c_1,c_2$. Our proofs make use of general theorems from our companion paper (arXiv:2612.06473). These theorems establish that failure/success of masked diffusions (for a general class of Gibbs measures on random graphs) are asymptotically equivalent to reconstruction/non-reconstruction in an associated tree model, in which a fraction of the vertices is unmasked (`pinned'). This reconstruction phase transition can also be interpreted as divergence of a `point-to-set' correlation length. In particular, we establish that the threshold for masked diffusion is close to, but separated from, the tree `reconstruction/dynamical threshold' $γ_{r}(q)=q(\log q+\log\log q+O(1))$, which is believed to coincide with the threshold for polynomial-time sampling.

## Summary (pipeline, original wording)

_No summary generated._
