# Simultaneous Estimation and Uncertainty Quantification for Physics-Constrained Machine Learning using Variational Inference

- Paper: [2612.35431](https://arxiv.org/abs/2612.35431v1)
- Authors: Angan Mukherjee, Victor M. Zavala
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #45 · Score: 0.2846
- Topics: EEG/fMRI Analysis

## Abstract

Physics-constrained machine learning (PCML) models embed physical knowledge into machine learning models to improve data efficiency, generalizability, and consistency. Quantifying the uncertainty of these models is critical for control, experimental design, and process design, but is challenging because such models embed neural networks (NNs) within complex physical structures. We propose a variational inference (VI) framework for PCML models (VI-PCML) that simultaneously estimates parameters and quantifies their uncertainty through a single optimization problem (a stochastic programming problem) that enforces the physics exactly for different parameter realizations. We also present a second-order method that solves a sequence of sample average approximations of the VI problem using a trust-region algorithm. We demonstrate the framework on a microkinetic model for CO oxidation, a continuous stirred-tank reactor, a membrane filtration process, and a vapor-liquid equilibrium model; here, the NNs learn unknown kinetic, fouling, and thermodynamic relations. We show that the second-order method converges in all case studies and requires about 27 times less computing time than the first-order Adam method on the same sample sets. We also find that VI-PCML recovers the physical parameters in the presence of NN closures, whereas incorrect physics lead to biased and overconfident posteriors, and that quantifying the uncertainty of the NN components remains challenging.

## Summary (pipeline, original wording)

- **Problem:** We propose a variational inference (VI) framework for PCML models (VI-PCML) that simultaneously estimates parameters and quantifies their uncertainty through a single optimization problem (a stochastic programming problem) that enforces the physics exactly for different parameter realizations.
- **Method:** We propose a variational inference (VI) framework for PCML models (VI-PCML) that simultaneously estimates parameters and quantifies their uncertainty through a single optimization problem (a stochastic programming problem) that enforces the physics exactly for different parameter realizations.
- **Key result:** Physics-constrained machine learning (PCML) models embed physical knowledge into machine learning models to improve data efficiency, generalizability, and consistency.
- **Claimed novelty:** We show that the second-order method converges in all case studies and requires about 27 times less computing time than the first-order Adam method on the same sample sets.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** We also find that VI-PCML recovers the physical parameters in the presence of NN closures, whereas incorrect physics lead to biased and overconfident posteriors, and that quantifying the uncertainty of the NN components remains challenging.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35431v1
- **Key numbers:**
  - 27 reported value — We show that the second-order method converges in all case studies and requires about 27 times less computing time than the first-order Adam method on the same sample sets. (source: https://arxiv.org/abs/2612.35431v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: design, control, optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We propose a variational inference (VI) framework for PCML models (VI-PCML) that simultaneously estimates parameters and quantifies their uncertainty through a single optimization problem (a stochastic programming proble; We also present a second-order method that solves a sequence of sample average approximations of the VI problem using a trust-region algorithm.; We demonstrate the framework on a microkinetic model for CO oxidation, a continuous stirred-tank reactor, a membrane filtration process, and a vapor-liquid equilibrium model; here, the NNs learn unknown kinetic, fouling,; We show that the second-order method converges in all case studies and requires about 27 times less computing time than the first-order Adam method on the same sample sets.; We also find that VI-PCML recovers the physical parameters in the presence of NN closures, whereas incorrect physics lead to biased and overconfident posteriors, and that quantifying the uncertainty of the NN components 
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
