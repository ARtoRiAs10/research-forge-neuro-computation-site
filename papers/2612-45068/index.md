# Fast Joint Graph Laplacian Learning with Nonconvex Sparsity Control

- Paper: [2612.45068](https://arxiv.org/abs/2612.45068v1)
- Authors: Meixia Lin, Qian Zhang, Yangjing Zhang
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Graph Laplacian learning for high-dimensional matrix-variate data is fundamental for discovering complex dependency structures. To capture both row-wise and column-wise dependency structures, the Kronecker-sum (KS) model provides a natural and interpretable framework. While standard $\ell_1$ regularization is widely assumed to induce sparsity, we establish a counterintuitive theoretical result by proving that the $\ell_1$ penalty fails to promote sparsity in the KS-structured Laplacian model and, in fact, drives the solution toward dense factor graphs as the regularization parameter increases. Motivated by this limitation, we propose a KS-structured Laplacian model using nonconvex regularization to promote sparsity, and establish exact edge recovery guarantees under the MCP penalty. The primary computational bottleneck of this model lies in the highly nonlinear log-determinant of the KS term. To overcome this, we design an efficient inexact proximal DC algorithm, supported by an alternating direction method of multipliers with computable inexactness certificates and subsequential convergence guarantees to critical points. Extensive numerical experiments on synthetic and real-world datasets show that the proposed model generally outperforms existing $\ell_1$-based and Gaussian-based approaches in terms of sparsity recovery, estimation accuracy, and interpretability.

## Summary (pipeline, original wording)

_No summary generated._
