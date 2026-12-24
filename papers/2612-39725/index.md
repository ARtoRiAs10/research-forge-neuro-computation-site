# Axisymmetry-informed Neural Operators

- Paper: [2612.39725](https://arxiv.org/abs/2612.39725v1)
- Authors: Hao Tang, Jianwei Chen, Jiongyu Zhu, Hao Chen, Chao Li
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #18 · Score: 0.3815
- Topics: EEG/fMRI Analysis

## Abstract

Spherical neural operators have advanced operator learning on the sphere by exploiting group symmetries, with equivariance and invariance providing powerful inductive biases. However, such transformation laws are limited in characterizing the diverse physical responses. In this work, we explore a complementary principle: directly constructing neural operators from known physical response structures. We instantiate this principle through axisymmetry, a common physical structure in which system responses are organized around a distinguished axis. Starting from an axisymmetric Green's function, we derive its corresponding operator solution, which admits a structured spectral convolution characterized by a preferred axis and Legendre polynomials while retaining grid-invariance. This leads to the proposed Axisymmetry-informed Neural Operator (AsiNO). Across spherical physical dynamics, geophysical prediction and cortical modeling, AsiNO achieves superior operator learning, cross-scale generalization and spherical modeling with substantially improved parameter efficiency. These results demonstrate that physical response structure, beyond group symmetry, provides an effective principle for constructing neural operators on the sphere. The code is publicly available at: https://github.com/haot2025/AsiNO.

## Summary (pipeline, original wording)

- **Problem:** However, such transformation laws are limited in characterizing the diverse physical responses.
- **Method:** However, such transformation laws are limited in characterizing the diverse physical responses.
- **Key result:** Across spherical physical dynamics, geophysical prediction and cortical modeling, AsiNO achieves superior operator learning, cross-scale generalization and spherical modeling with substantially improved parameter efficiency.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, such transformation laws are limited in characterizing the diverse physical responses.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39725v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Spherical neural operators have advanced operator learning on the sphere by exploiting group symmetries, with equivariance and invariance providing powerful inductive biases.; In this work, we explore a complementary principle: directly constructing neural operators from known physical response structures.; We instantiate this principle through axisymmetry, a common physical structure in which system responses are organized around a distinguished axis.; Starting from an axisymmetric Green's function, we derive its corresponding operator solution, which admits a structured spectral convolution characterized by a preferred axis and Legendre polynomials while retaining gri
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
