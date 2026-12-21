# Likelihood Learning via Measurement Plug-and-Play for Inverse Problems

- Paper: [2612.30943](https://arxiv.org/abs/2612.30943v1)
- Authors: Thai Duong Nguyen, Oleh Melnyk, Gabriele Steidl
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Modern data-driven reconstruction mainly focuses on learning regularization. However, high-quality data for training such models is unavailable for many inverse problems. Yet, we often have access to measurements, which we can use to train measurement denoisers instead. We incorporate such a measurement denoiser into the alternating direction method of multipliers, replacing the data-fidelity update akin to Plug-and-Play methods. By parameterizing this measurement denoiser as a gradient step of a learned scalar potential, this approach yields an implicit, noise-adaptive data fidelity term, removing the need to hand-select an optimization scheme for each noise distribution. The resulting reconstruction algorithm is supported by a theoretical convergence analysis for linear and non-linear forward operators. Our experiments show that this approach improves reconstruction performance, in terms of both PSNR and SSIM, over fixed data-fidelity terms in most tested settings when combined with a simple total variation prior, across a range of linear and nonlinear inverse problems including deblurring, computed tomography and coded diffraction imaging. Keywords: Data-driven Inverse Problems , Plug-and-Play, Measurement Denoising, Alternating Direction Method of Multipliers.

## Summary (pipeline, original wording)

_No summary generated._
