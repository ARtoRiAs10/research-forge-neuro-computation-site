# Unified Adversarial Discovery of Discrete and Continuous Symmetries

- Paper: [2612.37641](https://arxiv.org/abs/2612.37641v1)
- Authors: Nikhil Khatri, Jules Desai, Vincent Wang-Maścianica, Stefan Zohren
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #35 · Score: 0.3331
- Topics: EEG/fMRI Analysis

## Abstract

Knowing the symmetries of data enables the creation of machine learning models with stronger inductive biases, better sample efficiency, and improved generalisation. But often, little is known about them a priori (their group structure and whether they are continuous or discrete). Such symmetries must, therefore, be discovered from data directly. Existing discovery methods, adversarial or generative, require the symmetry regime to be specified in advance, or require some user-provided hypothesis group. We introduce a single adversarial framework that discovers the Lie algebra generators of both discrete and continuous symmetries without any priors on the regime. Our method parameterises generator coefficients with a learned soft quantiser, where step size and sharpness can adapt smoothly between the discrete and continuous cases. We show that a purely adversarial objective cannot distinguish the true symmetry group from any of its subgroups. We resolve this with a discriminator-gated push term that moves training away from the identity, switching off once a symmetry is accepted. Our method recovers cyclic and continuous rotation groups and the Lorentz group, on point clouds, particle physics data and rotated images, and produces invariant classifiers on rotated MNIST that outperform existing symmetry discovery methods.

## Summary (pipeline, original wording)

- **Problem:** Knowing the symmetries of data enables the creation of machine learning models with stronger inductive biases, better sample efficiency, and improved generalisation.
- **Method:** We introduce a single adversarial framework that discovers the Lie algebra generators of both discrete and continuous symmetries without any priors on the regime.
- **Key result:** Knowing the symmetries of data enables the creation of machine learning models with stronger inductive biases, better sample efficiency, and improved generalisation.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MNIST
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37641v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce a single adversarial framework that discovers the Lie algebra generators of both discrete and continuous symmetries without any priors on the regime.; Our method parameterises generator coefficients with a learned soft quantiser, where step size and sharpness can adapt smoothly between the discrete and continuous cases.; We show that a purely adversarial objective cannot distinguish the true symmetry group from any of its subgroups.; We resolve this with a discriminator-gated push term that moves training away from the identity, switching off once a symmetry is accepted.
- Inputs: paper abstract and metadata; dataset: MNIST
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
