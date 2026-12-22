# Learning Hierarchical Matrix Operators for Spatially-Varying Deconvolution

- Paper: [2612.35469](https://arxiv.org/abs/2612.35469v1)
- Authors: Nebiyou Yismaw, M. Salman Asif
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #50 · Score: 0.2826
- Topics: Connectomics

## Abstract

Spatially-varying imaging operators arise naturally in many computational imaging systems, including miniaturized microscopes, metalenses, and atmospheric turbulence, where the point spread function (PSF) varies across the field of view. Accurately modeling such operators is critical for high-quality image reconstruction, yet the full operator is prohibitively expensive to store and apply explicitly. Existing approaches approximate operators using a large number of masked convolutions or (nonlinear) deep networks. We propose learning a compressed hierarchical matrix (H-matrix) representation of the spatially-varying operator directly from paired measurement and ground-truth image data, without requiring explicit per-pixel PSF measurement or analytical operator knowledge. The H-matrix partitions the operator by spatial separation between input and output regions, where numerous well-separated interactions are approximated by low-rank blocks and nearby interactions carry dense, high-rank local kernels without compromising overall model expressivity. This spatial partitioning of interactions is the core source of compression in H-matrix representations. The learned operator is a linear function that is solver-agnostic and can be used with classical solvers, learned denoising priors, and diffusion-based approaches without retraining. Our operator achieves reconstruction quality competitive with or better than end-to-end trained baselines, across a range of simulated spatially-varying systems and real lens captures, while using one to two orders of magnitude fewer parameters. The forward pass through the operator is also substantially faster than several previously proposed application-specific alternatives.

## Summary (pipeline, original wording)

- **Problem:** Spatially-varying imaging operators arise naturally in many computational imaging systems, including miniaturized microscopes, metalenses, and atmospheric turbulence, where the point spread function (PSF) varies across the field of view.
- **Method:** We propose learning a compressed hierarchical matrix (H-matrix) representation of the spatially-varying operator directly from paired measurement and ground-truth image data, without requiring explicit per-pixel PSF measurement or analytical operator knowledge.
- **Key result:** Our operator achieves reconstruction quality competitive with or better than end-to-end trained baselines, across a range of simulated spatially-varying systems and real lens captures, while using one to two orders of magnitude fewer parameters.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35469v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: application, fast
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We propose learning a compressed hierarchical matrix (H-matrix) representation of the spatially-varying operator directly from paired measurement and ground-truth image data, without requiring explicit per-pixel PSF meas; The H-matrix partitions the operator by spatial separation between input and output regions, where numerous well-separated interactions are approximated by low-rank blocks and nearby interactions carry dense, high-rank l
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
