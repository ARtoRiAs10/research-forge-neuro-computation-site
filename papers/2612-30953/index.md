# Lagrangian Neural Fields: Mesh-Agnostic Riemannian Learning of Infinite-Dimensional Lagrangian Dynamics

- Paper: [2612.30953](https://arxiv.org/abs/2612.30953v1)
- Authors: Riccardo Morandi, Seungyeon Kim, Noémie Jaquier
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #36 · Score: 0.2773
- Topics: Neural Coding

## Abstract

Modeling the dynamics of continuum systems, such as deformable objects and nonlinear waves, is challenging due to their infinite-dimensional nature. Existing approaches either ignore the variational structure of the dynamics, leading to physically inconsistent predictions, or rely on a fixed spatial discretization, limiting generalization to unseen resolutions and sampling locations. This paper develops a differential-geometric framework for structure-preserving model order reduction directly on infinite-dimensional configuration manifolds, in which the reduced dynamics follow from restricting Hamilton's principle to an embedded finite-dimensional submanifold. Building on it, we introduce Lagrangian neural fields, a neural architecture that learns the embedding as a conditional implicit neural representation from observations at arbitrary spatial locations. The resulting reduced-order models are agnostic to spatial and temporal discretization, retain the variational structure and energy balance of the full-order system, and apply whether its governing equations are known, known up to physical parameters, or unknown. Experiments on a double pendulum embedded in a scalar field, the sine-Gordon equation, and real-world deformable objects demonstrate accurate long-term predictions across seen and unseen spatial discretizations.

## Summary (pipeline, original wording)

- **Problem:** Modeling the dynamics of continuum systems, such as deformable objects and nonlinear waves, is challenging due to their infinite-dimensional nature.
- **Method:** This paper develops a differential-geometric framework for structure-preserving model order reduction directly on infinite-dimensional configuration manifolds, in which the reduced dynamics follow from restricting Hamilton's principle to an embedded finite-dimensional submanifold.
- **Key result:** This paper develops a differential-geometric framework for structure-preserving model order reduction directly on infinite-dimensional configuration manifolds, in which the reduced dynamics follow from restricting Hamilton's principle to an embedded finite-dimensional submanifold.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30953v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Building on it, we introduce Lagrangian neural fields, a neural architecture that learns the embedding as a conditional implicit neural representation from observations at arbitrary spatial locations.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
