# Statistical and numerical precision for scaling classical IQP training on GPUs

- Paper: [2612.35464](https://arxiv.org/abs/2612.35464v1)
- Authors: Oriol Balló-Gimbernat, Marcelo Sánchez, Fernando Vilariño
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #25 · Score: 0.3159
- Topics: EEG/fMRI Analysis, Connectomics

## Abstract

Instantaneous quantum polynomial-time (IQP) circuits can be trained classically with the maximum mean discrepancy (MMD), even when sampling from them is conjectured to be hard. Each training step estimates the loss from two Monte Carlo averages, drawing reference samples for circuit expectations and observables for the kernel, while floating-point precision governs rounding error. In practice, however, counts are chosen heuristically and arithmetic is kept at full precision. Here we derive data-driven sampling counts and relate the required numerical precision to the loss attainable with finite data. Drawing as many reference samples as training points matches the worst-case standard error of the targets, while the effective dimensionality of the data under the kernel sets how many observables are needed. Most published IQP models we study use fewer reference samples and more observables than these scales prescribe. For the arithmetic, we show that training can use the low-precision tensor cores of modern graphics processing units (GPUs). Combining 16-bit (fp16) forward and 4-bit (NVFP4) backward inputs raises final $\mathrm{MMD}^2$ by a median of at most 2.6% relative to fp32 across our benchmarks, while accelerating 1024-qubit training steps by $3.3\times$ to $4.5\times$ on NVIDIA Blackwell GPUs. Because the observable count applies to any sampled-observable MMD objective and mixed precision transfers to other classically trainable models, such as spectral Born machines, these results make large-scale classical training of quantum generative models practical on existing GPUs.

## Summary (pipeline, original wording)

- **Problem:** In practice, however, counts are chosen heuristically and arithmetic is kept at full precision.
- **Method:** For the arithmetic, we show that training can use the low-precision tensor cores of modern graphics processing units (GPUs).
- **Key result:** Combining 16-bit (fp16) forward and 4-bit (NVFP4) backward inputs raises final $\mathrm{MMD}^2$ by a median of at most 2.6% relative to fp32 across our benchmarks, while accelerating 1024-qubit training steps by $3.3\times$ to $4.5\times$ on NVIDIA Blackwell GPUs.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** In practice, however, counts are chosen heuristically and arithmetic is kept at full precision.
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathrm{MMD}^2$; $3.3\times$; $4.5\times$
- **Source:** https://arxiv.org/abs/2612.35464v1
- **Key numbers:**
  - 16 reported value — Combining 16-bit (fp16) forward and 4-bit (NVFP4) backward inputs raises final $\mathrm{MMD}^2$ by a median of at most 2.6% relative to fp32 across our benchmarks, while accelerating 1024-qubit traini (source: https://arxiv.org/abs/2612.35464v1)
  - 2.6 reported value (%) — Combining 16-bit (fp16) forward and 4-bit (NVFP4) backward inputs raises final $\mathrm{MMD}^2$ by a median of at most 2.6% relative to fp32 across our benchmarks, while accelerating 1024-qubit traini (source: https://arxiv.org/abs/2612.35464v1)
  - 1024 reported value — Combining 16-bit (fp16) forward and 4-bit (NVFP4) backward inputs raises final $\mathrm{MMD}^2$ by a median of at most 2.6% relative to fp32 across our benchmarks, while accelerating 1024-qubit traini (source: https://arxiv.org/abs/2612.35464v1)
  - 3.3 reported value — Combining 16-bit (fp16) forward and 4-bit (NVFP4) backward inputs raises final $\mathrm{MMD}^2$ by a median of at most 2.6% relative to fp32 across our benchmarks, while accelerating 1024-qubit traini (source: https://arxiv.org/abs/2612.35464v1)
  - 4.5 reported value — Combining 16-bit (fp16) forward and 4-bit (NVFP4) backward inputs raises final $\mathrm{MMD}^2$ by a median of at most 2.6% relative to fp32 across our benchmarks, while accelerating 1024-qubit traini (source: https://arxiv.org/abs/2612.35464v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: benchmark, practical
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Each training step estimates the loss from two Monte Carlo averages, drawing reference samples for circuit expectations and observables for the kernel, while floating-point precision governs rounding error.; Here we derive data-driven sampling counts and relate the required numerical precision to the loss attainable with finite data.; Most published IQP models we study use fewer reference samples and more observables than these scales prescribe.; For the arithmetic, we show that training can use the low-precision tensor cores of modern graphics processing units (GPUs).; Combining 16-bit (fp16) forward and 4-bit (NVFP4) backward inputs raises final $\mathrm{MMD}^2$ by a median of at most 2.6% relative to fp32 across our benchmarks, while accelerating 1024-qubit training steps by $3.3\tim
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
