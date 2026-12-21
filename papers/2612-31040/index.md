# Convergence-theory-aligned learning for multigrid smoothers: generalization from minimal data

- Paper: [2612.31040](https://arxiv.org/abs/2612.31040v1)
- Authors: Cuong T. Nguyen, Suvranu De
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #46 · Score: 0.2723
- Topics: EEG/fMRI Analysis, Connectomics

## Abstract

Machine learning for partial differential equations has largely sought to replace numerical solvers with learned approximations. Physics-informed neural networks require problem-specific optimization; neural operators learn solution maps over problem families but need substantial offline solution data; neither inherits the convergence and error-control properties of classical methods. A complementary strategy keeps the discretization and solver, learning only components that are hard to design or tune. Existing approaches, however, do not consistently train them in the algorithmic context governing their convergence contribution, risking a mismatch between training objective and numerical role. We formulate Convergence-Theory-Aligned Learning (CTAL), where convergence analysis sets both the optimized quantity and the algorithmic context of its evaluation. We realize CTAL for multigrid, where smoothing and coarse-grid correction are complementary. We train a nonlinear graph neural network smoother inside a full two-grid cycle, not in isolation, by minimizing energy contraction over high-pass-filtered random errors, so coarse-grid correction enters training directly. Training uses one small two-grid problem and no PDE solution data or precomputed smoother targets. Yet it transfers without retraining to multilevel Flexible GMRES preconditioners on problems nearly five orders of magnitude larger, across tested changes in mesh resolution, geometry, boundary conditions, forcing, and hierarchy depth. For 2D and 3D Poisson, Krylov iterations stay essentially mesh independent over tested refinements. Versus the same network trained to imitate classical smoothers, CTAL gives lower empirical contraction and fewer Krylov iterations. For 2D plane-strain elasticity, a separately trained network of identical architecture likewise stays essentially mesh independent up to 2.09 million unknowns.

## Summary (pipeline, original wording)

- **Problem:** Physics-informed neural networks require problem-specific optimization; neural operators learn solution maps over problem families but need substantial offline solution data; neither inherits the convergence and error-control properties of classical methods.
- **Method:** We train a nonlinear graph neural network smoother inside a full two-grid cycle, not in isolation, by minimizing energy contraction over high-pass-filtered random errors, so coarse-grid correction enters training directly.
- **Key result:** For 2D and 3D Poisson, Krylov iterations stay essentially mesh independent over tested refinements.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Existing approaches, however, do not consistently train them in the algorithmic context governing their convergence contribution, risking a mismatch between training objective and numerical role.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31040v1
- **Key numbers:**
  - 2.09 reported value — For 2D plane-strain elasticity, a separately trained network of identical architecture likewise stays essentially mesh independent up to 2.09 million unknowns. (source: https://arxiv.org/abs/2612.31040v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: design, control, optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We formulate Convergence-Theory-Aligned Learning (CTAL), where convergence analysis sets both the optimized quantity and the algorithmic context of its evaluation.; We realize CTAL for multigrid, where smoothing and coarse-grid correction are complementary.; We train a nonlinear graph neural network smoother inside a full two-grid cycle, not in isolation, by minimizing energy contraction over high-pass-filtered random errors, so coarse-grid correction enters training directl
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
