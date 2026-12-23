# Error analysis of PINNs for HJB equations via forward-backward splitting

- Paper: [2612.37292](https://arxiv.org/abs/2612.37292v1)
- Authors: Samuele Cipriani, Philipp Schmocker
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We combine physics-informed neural networks (PINNs) with forward-backward (FB) splitting to solve Hamilton--Jacobi--Bellman (HJB) equations in stochastic optimal control. We establish consistency using universal approximation in weighted Sobolev spaces and derive quantitative rates assuming spectral Barron regularity. Under suitable ellipticity and regularity conditions, we obtain $L^2$-stability estimates bounding the approximation error by the PDE residual, terminal mismatch, and Hamiltonian minimization error. We extend consistency and stability to viscosity solutions via suitable recovery sequences. By analyzing stochastic gradient descent with inexact Hamiltonian minimization, we derive a total error bound accounting for network approximation, optimization, gradient bias, and generalization. Numerical experiments illustrate the accuracy of the method on three stochastic control problems.

## Summary (pipeline, original wording)

_No summary generated._
