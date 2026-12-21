# Joint Runtime Optimization of Expert Count and Precision for Efficient On-Device MoE Inference

- Paper: [2612.31103](https://arxiv.org/abs/2612.31103v1)
- Authors: Changjo Lee, Suhwan Kim, Myeonggyun Han
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #40 · Score: 0.2746
- Topics: Brain-Computer Interfaces, Neural Coding

## Abstract

Mixture-of-Experts (MoE) models offer high model capacity with relatively low computation per token, making them attractive for on-device large language model inference. However, their large memory footprint necessitates expert offloading on memory-constrained devices, where storage I/O remains a major bottleneck despite caching and prefetching. Existing approaches reduce expert weight demand through expert skipping and mixed-precision quantization, but largely leave the input-dependent trade-off between expert count and precision underexplored at runtime. We present an on-device MoE inference system that jointly optimizes expert count and per-expert precision for each token and MoE layer under a shared average bit budget. Our system employs calibration-aware error prediction to evaluate candidate configurations without executing their experts, and combines phase-aware sensitivity estimation with online budget control to adaptively allocate bits across tokens and layers. Experiments with Qwen3-30B-A3B on Jetson Orin Nano and Google Pixel 11 demonstrate 2.45-4.15x decoding speedups and reduces decoding energy per token by 49.9-73.8% compared with uniform 4-bit quantization, while limiting average accuracy loss to 1.31-3.02 percentage points relative to BF16. Compared with dynamic precision allocation using empirically optimized fixed expert counts, our approach achieves 2.52-5.20 percentage points higher average accuracy across four benchmarks at matched bit budgets and faster inference at comparable accuracy. Compared with MoE-APEX, a recent state-of-the-art expert offloading system with adaptive expert precision and skipping, our system achieves an average decoding speedup of 2.25x across both devices with only a 1.44 percentage point reduction in generation benchmark accuracy.

## Summary (pipeline, original wording)

- **Problem:** However, their large memory footprint necessitates expert offloading on memory-constrained devices, where storage I/O remains a major bottleneck despite caching and prefetching.
- **Method:** We present an on-device MoE inference system that jointly optimizes expert count and per-expert precision for each token and MoE layer under a shared average bit budget.
- **Key result:** Existing approaches reduce expert weight demand through expert skipping and mixed-precision quantization, but largely leave the input-dependent trade-off between expert count and precision underexplored at runtime.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, their large memory footprint necessitates expert offloading on memory-constrained devices, where storage I/O remains a major bottleneck despite caching and prefetching.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31103v1
- **Key numbers:**
  - 30 reported value (B) — Experiments with Qwen3-30B-A3B on Jetson Orin Nano and Google Pixel 11 demonstrate 2.45-4.15x decoding speedups and reduces decoding energy per token by 49.9-73.8% compared with uniform 4-bit quantiza (source: https://arxiv.org/abs/2612.31103v1)
  - 11 reported value — Experiments with Qwen3-30B-A3B on Jetson Orin Nano and Google Pixel 11 demonstrate 2.45-4.15x decoding speedups and reduces decoding energy per token by 49.9-73.8% compared with uniform 4-bit quantiza (source: https://arxiv.org/abs/2612.31103v1)
  - 2.45 reported value — Experiments with Qwen3-30B-A3B on Jetson Orin Nano and Google Pixel 11 demonstrate 2.45-4.15x decoding speedups and reduces decoding energy per token by 49.9-73.8% compared with uniform 4-bit quantiza (source: https://arxiv.org/abs/2612.31103v1)
  - 4.15 reported value (x) — Experiments with Qwen3-30B-A3B on Jetson Orin Nano and Google Pixel 11 demonstrate 2.45-4.15x decoding speedups and reduces decoding energy per token by 49.9-73.8% compared with uniform 4-bit quantiza (source: https://arxiv.org/abs/2612.31103v1)
  - 49.9 reported value — Experiments with Qwen3-30B-A3B on Jetson Orin Nano and Google Pixel 11 demonstrate 2.45-4.15x decoding speedups and reduces decoding energy per token by 49.9-73.8% compared with uniform 4-bit quantiza (source: https://arxiv.org/abs/2612.31103v1)
  - 73.8 reported value (%) — Experiments with Qwen3-30B-A3B on Jetson Orin Nano and Google Pixel 11 demonstrate 2.45-4.15x decoding speedups and reduces decoding energy per token by 49.9-73.8% compared with uniform 4-bit quantiza (source: https://arxiv.org/abs/2612.31103v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, control, optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present an on-device MoE inference system that jointly optimizes expert count and per-expert precision for each token and MoE layer under a shared average bit budget.; Experiments with Qwen3-30B-A3B on Jetson Orin Nano and Google Pixel 11 demonstrate 2.45-4.15x decoding speedups and reduces decoding energy per token by 49.9-73.8% compared with uniform 4-bit quantization, while limiting
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
