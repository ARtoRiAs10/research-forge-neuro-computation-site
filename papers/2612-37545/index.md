# Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training

- Paper: [2612.37545](https://arxiv.org/abs/2612.37545v1)
- Authors: Andrea Miele, Riccardo Tripodi, Robin Faro, Kimon Protopapas, Aurelien Lucchi, Ilija Bogunovic
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #39 · Score: 0.3203
- Topics: Learning Rules

## Abstract

We present Basil 1B, a one-billion-parameter block diffusion language model trained from scratch to reason about mathematics, code and science. Pretraining and fine-tuning used about 89B tokens and 1,500 H200 GPU-hours on a single node, and the whole pipeline, reinforcement learning included, about $2\times10^{21}$ FLOPs, far less than we estimate for the models we compare with. Basil uses uniform-state diffusion inside blocks of 32 tokens, a diffusion transformer whose middle layers are looped, and self-conditioning between denoising passes. After supervised fine-tuning, we post-train it with reinforcement learning, train three domain experts and merge them, rescaling each merged update so that the sum does not break the model. On four reasoning benchmarks, Basil matches diffusion models of 1.7B to 8B parameters trained with 55 to 185 times more compute, and outperforms autoregressive models of its size. Self-speculative decoders and a dedicated inference engine let it commit several tokens per forward pass: it generates about 900 tokens per second on one H200 at its best accuracy, and more than 1,400 in FP8. We describe the full recipe: the training mixtures, what each stage cost, and the role of each component.

## Summary (pipeline, original wording)

- **Problem:** We present Basil 1B, a one-billion-parameter block diffusion language model trained from scratch to reason about mathematics, code and science.
- **Method:** We present Basil 1B, a one-billion-parameter block diffusion language model trained from scratch to reason about mathematics, code and science.
- **Key result:** We present Basil 1B, a one-billion-parameter block diffusion language model trained from scratch to reason about mathematics, code and science.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $2\times10^{21}$
- **Source:** https://arxiv.org/abs/2612.37545v1
- **Key numbers:**
  - 1 reported value (B) — We present Basil 1B, a one-billion-parameter block diffusion language model trained from scratch to reason about mathematics, code and science. (source: https://arxiv.org/abs/2612.37545v1)
  - 89 reported value (B) — Pretraining and fine-tuning used about 89B tokens and 1,500 H200 GPU-hours on a single node, and the whole pipeline, reinforcement learning included, about $2\times10^{21}$ FLOPs, far less than we est (source: https://arxiv.org/abs/2612.37545v1)
  - 500 reported value — Pretraining and fine-tuning used about 89B tokens and 1,500 H200 GPU-hours on a single node, and the whole pipeline, reinforcement learning included, about $2\times10^{21}$ FLOPs, far less than we est (source: https://arxiv.org/abs/2612.37545v1)
  - 21 reported value — Pretraining and fine-tuning used about 89B tokens and 1,500 H200 GPU-hours on a single node, and the whole pipeline, reinforcement learning included, about $2\times10^{21}$ FLOPs, far less than we est (source: https://arxiv.org/abs/2612.37545v1)
  - 32 reported value — Basil uses uniform-state diffusion inside blocks of 32 tokens, a diffusion transformer whose middle layers are looped, and self-conditioning between denoising passes. (source: https://arxiv.org/abs/2612.37545v1)
  - 1.7 reported value (B) — On four reasoning benchmarks, Basil matches diffusion models of 1.7B to 8B parameters trained with 55 to 185 times more compute, and outperforms autoregressive models of its size. (source: https://arxiv.org/abs/2612.37545v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: efficient, benchmark
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We present Basil 1B, a one-billion-parameter block diffusion language model trained from scratch to reason about mathematics, code and science.; Pretraining and fine-tuning used about 89B tokens and 1,500 H200 GPU-hours on a single node, and the whole pipeline, reinforcement learning included, about $2\times10^{21}$ FLOPs, far less than we estimate for the models; After supervised fine-tuning, we post-train it with reinforcement learning, train three domain experts and merge them, rescaling each merged update so that the sum does not break the model.; We describe the full recipe: the training mixtures, what each stage cost, and the role of each component.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
