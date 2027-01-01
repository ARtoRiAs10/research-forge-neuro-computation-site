# FocusBranch 2: Fast Few-Pixel Robustness Verification on GPUs

- Paper: [2612.49125](https://arxiv.org/abs/2612.49125v1)
- Authors: Renwei Deng, Yang He, Linyi Li
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #2 · Score: 0.4337
- Topics: EEG/fMRI Analysis

## Abstract

Changing a few pixels can be enough to flip an image classifier's prediction. Proving that no such perturbation exists is a combinatorial problem: even for five pixels, an MNIST image has over $10^{12}$ sets of pixels to rule out. FocusBranch tackles this problem by branch-and-bound over nodes, i.e., sets of perturbed images, and verifies more instances than earlier tools. However, its evaluation took hundreds of GPU-hours and still left 12% of the instances unresolved. We present FocusBranch 2, a re-engineered implementation that accelerates every stage of the verification process. (1) For searching nodes, it vectorizes the generator of covering blocks on the GPUs, and uses an Apriori join for building the next level of concrete nodes, which reduces the complexity from quadratic to almost linear. (2) For bounding nodes, it uses two fused kernels that read the coefficients of affine bounds only once, one for $\ell_0$ concretization and one for ReLU back-substitution. It also adopts existing techniques, namely sparse back-substitution, pruning of stable neurons, and interval bounds. (3) For solving the remaining hard nodes, it splits their input boxes, which considerably reduces the reliance on a mixed-integer programming solver. On the same benchmark and GPU type, FocusBranch 2 verifies all instances that FocusBranch does, 8.2x faster in total running time. Among the 389 instances left unresolved by FocusBranch, FocusBranch 2 verifies 218 and refutes 29.

## Summary (pipeline, original wording)

- **Problem:** Proving that no such perturbation exists is a combinatorial problem: even for five pixels, an MNIST image has over $10^{12}$ sets of pixels to rule out.
- **Method:** We present FocusBranch 2, a re-engineered implementation that accelerates every stage of the verification process.
- **Key result:** Proving that no such perturbation exists is a combinatorial problem: even for five pixels, an MNIST image has over $10^{12}$ sets of pixels to rule out.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, its evaluation took hundreds of GPU-hours and still left 12% of the instances unresolved.; (3) For solving the remaining hard nodes, it splits their input boxes, which considerably reduces the reliance on a mixed-integer programming solver.
- **Datasets:** MNIST
- **Equations (LaTeX):** $10^{12}$; $\ell_0$
- **Source:** https://arxiv.org/abs/2612.49125v1
- **Key numbers:**
  - 10 reported value — Proving that no such perturbation exists is a combinatorial problem: even for five pixels, an MNIST image has over $10^{12}$ sets of pixels to rule out. (source: https://arxiv.org/abs/2612.49125v1)
  - 12 reported value — Proving that no such perturbation exists is a combinatorial problem: even for five pixels, an MNIST image has over $10^{12}$ sets of pixels to rule out. (source: https://arxiv.org/abs/2612.49125v1)
  - 12 reported value (%) — However, its evaluation took hundreds of GPU-hours and still left 12% of the instances unresolved. (source: https://arxiv.org/abs/2612.49125v1)
  - 8.2 reported value (x) — On the same benchmark and GPU type, FocusBranch 2 verifies all instances that FocusBranch does, 8.2x faster in total running time. (source: https://arxiv.org/abs/2612.49125v1)
  - 389 reported value — Among the 389 instances left unresolved by FocusBranch, FocusBranch 2 verifies 218 and refutes 29. (source: https://arxiv.org/abs/2612.49125v1)
  - 218 reported value — Among the 389 instances left unresolved by FocusBranch, FocusBranch 2 verifies 218 and refutes 29. (source: https://arxiv.org/abs/2612.49125v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: efficient, benchmark, fast
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: FocusBranch tackles this problem by branch-and-bound over nodes, i.e., sets of perturbed images, and verifies more instances than earlier tools.; We present FocusBranch 2, a re-engineered implementation that accelerates every stage of the verification process.; (1) For searching nodes, it vectorizes the generator of covering blocks on the GPUs, and uses an Apriori join for building the next level of concrete nodes, which reduces the complexity from quadratic to almost linear.; Among the 389 instances left unresolved by FocusBranch, FocusBranch 2 verifies 218 and refutes 29.
- Inputs: paper abstract and metadata; dataset: MNIST
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
