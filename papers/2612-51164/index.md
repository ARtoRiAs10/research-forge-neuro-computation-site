# High-dimensional Bayesian Inversion with Black-box Simulators

- Paper: [2612.51164](https://arxiv.org/abs/2612.51164v1)
- Authors: Dhruv V. Patel, Jonghyun Lee, Matthew W. Farthing, Peter K. Kitanidis, Eric F. Darve
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Efficient black-box simulation models are fundamental in hydrology and subsurface characterization due to their accuracy in mimicking complex subsurface processes. However, they do not provide practical ways to compute derivatives, making them incompatible with current state-of-the-art derivative-based Bayesian inference techniques such as advanced MCMC methods, like Hamiltonian Monte Carlo, or methods that parameterize the posterior (Variational Inference). We address this critical issue by introducing a modular approach that combines black-box variational inference (BBVI) with deep generative priors, enabling efficient and accurate high-dimensional Bayesian inversion with a black-box forward map. Our methodology introduces a novel gradient correction term and sampling strategy tailored for BBVI, which collectively diminish gradient errors by several orders of magnitude, even with minimal batch sizes. This results in significant reduction in the number of forward model evaluations required. Furthermore, integrating our method with Generative Adversarial Network (GAN)-based priors enables the solution of high-dimensional inverse problems. We validate our algorithm's effectiveness on multiple physics-based inverse problems using both simulated and experimental data, including a problem of hydraulic tomography. In comparison to Markov Chain Monte Carlo (MCMC) methods, our approach consistently delivers superior accuracy and substantial improvements in both statistical and computational efficiency, often by an order of magnitude.

## Summary (pipeline, original wording)

_No summary generated._
