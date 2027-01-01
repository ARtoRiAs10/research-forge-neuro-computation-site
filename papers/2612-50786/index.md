# Response Fingerprints: Attributing Learned Priors in Inverse Problems

- Paper: [2612.50786](https://arxiv.org/abs/2612.50786v1)
- Authors: Moshe Eliasof, Pietro Liò, Carola-Bibiane Schönlieb
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Because many learned priors for inverse problems reconstruct equally well, the reconstruction alone reveals little about which prior produced it. We ask what the behavior of a solver reveals about its learned prior beyond the reconstruction. We study the response of a solver, namely how its reconstruction changes when the measurement is randomly perturbed. For solvers that combine a least-squares data fit with a learned regularizer, we prove that, for small perturbations and when the operator and the perturbation level are known, the covariance of these changes determines the Jacobian of the solver in closed form and identifies the curvature of the regularization term on the subspace that the solver can reach. Guided by this result, we introduce the response fingerprint, which reads the noise power spectrum of the response through centered energies in frequency bands and applies to any differentiable solver. Across denoising, deblurring, inpainting, super-resolution, MRI, and CT, it separates learned priors that are hard to tell apart from their outputs, transfers without retraining to external priors, and comes with a label-free reliability indicator.

## Summary (pipeline, original wording)

_No summary generated._
