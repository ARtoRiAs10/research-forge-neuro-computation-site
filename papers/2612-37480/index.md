# Non-parametric diffusion models for proteins

- Paper: [2612.37480](https://arxiv.org/abs/2612.37480v1)
- Authors: Wujie Wang, Junhao Xiong, Liam Bai, Rian Kormos, John Ingraham, Gevorg Grigoryan
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Most modern generative protein design methods rely on neural networks. Can new proteins instead be generated directly from data? Diffusion models offer a natural setting for non-parametric generation: recurring local geometry in proteins can guide denoising across scales without copying training structures. We introduce OracleDiff, a family of protein diffusion models that constructs an approximate denoiser from known structures. At each step, OracleDiff retrieves and averages fragments across unrelated proteins to assemble new structures. Without training, OracleDiff generates designable, novel, and diverse backbones competitive with trained models, while sampling a chain takes seconds on a CPU. The same framework extends without retraining to motif scaffolding, unseen topologies from sketches, and all-atom sequence and side-chain design. Explicit retrieval also yields approximate likelihoods and energies for ranking structures and sequences. Generating directly from data also provides an interpretable probe of protein space, showing where retrieval memorizes training structures and where it generalizes.

## Summary (pipeline, original wording)

_No summary generated._
