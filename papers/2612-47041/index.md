# ZeroLattice: Running a 95B Language Model at 2M Context on a Single 32 GB RTX 5090

- Paper: [2612.47041](https://arxiv.org/abs/2612.47041v1)
- Authors: Chafik Moucharaf, Ashish Gupta, Prayush Adhikari
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #27 · Score: 0.3812
- Topics: EEG/fMRI Analysis

## Abstract

Mistral 5 Nano is a 95.2B-parameter language model that needs 58 GB in native 4-bit precision--nearly twice the 32 GB memory of a consumer RTX 5090. Spilling weights to system RAM collapses speed to 3.3 tok/s. Yet shrinking the routed Mixture-of-Experts weights alone misses the bigger problem: 87.7% of the bytes read per token are non-MoE, while Python overhead, KV-cache growth, and recurrent-state rollback keep the GPU waiting. We present ZeroLattice, a standalone C++20 and CUDA engine that keeps the entire 95B model inside 32 GB of VRAM with zero host weight offload under a locked 420 W power cap. It combines mixed-precision compression with two-stream execution, fast vocabulary screening, 2-bit sparse KV compression backed by Linux hugepage and NVMe tiers, and a compressed speculative drafter with exact recurrent rollback. On stock clocks, ZeroLattice reaches 320-333 tok/s raw decode (1.58-1.64x vs. llama.cpp), 10k tok/s prefill, 1,830 tok/s bit-exact code edits, and 2M-token single-GPU context residency. Across public benchmarks it scores 93.33% on AIME 2025, 89.33% on LiveCodeBench v6, resolves 39/50 first-pass (41/50 post-retry) on SWE-bench Verified faster than llama.cpp, and completes 3,382 zero-error requests in a 25-minute soak. We release the open v1.0.0 engine, kernels, weights, and reproducible benchmarks.

## Summary (pipeline, original wording)

- **Problem:** Yet shrinking the routed Mixture-of-Experts weights alone misses the bigger problem: 87.7% of the bytes read per token are non-MoE, while Python overhead, KV-cache growth, and recurrent-state rollback keep the GPU waiting.
- **Method:** We present ZeroLattice, a standalone C++20 and CUDA engine that keeps the entire 95B model inside 32 GB of VRAM with zero host weight offload under a locked 420 W power cap.
- **Key result:** Mistral 5 Nano is a 95.2B-parameter language model that needs 58 GB in native 4-bit precision--nearly twice the 32 GB memory of a consumer RTX 5090.
- **Claimed novelty:** Across public benchmarks it scores 93.33% on AIME 2025, 89.33% on LiveCodeBench v6, resolves 39/50 first-pass (41/50 post-retry) on SWE-bench Verified faster than llama.cpp, and completes 3,382 zero-error requests in a 25-minute soak.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.47041v1
- **Key numbers:**
  - 95.2 reported value (B) — Mistral 5 Nano is a 95.2B-parameter language model that needs 58 GB in native 4-bit precision--nearly twice the 32 GB memory of a consumer RTX 5090. (source: https://arxiv.org/abs/2612.47041v1)
  - 58 reported value (GB) — Mistral 5 Nano is a 95.2B-parameter language model that needs 58 GB in native 4-bit precision--nearly twice the 32 GB memory of a consumer RTX 5090. (source: https://arxiv.org/abs/2612.47041v1)
  - 32 reported value (GB) — Mistral 5 Nano is a 95.2B-parameter language model that needs 58 GB in native 4-bit precision--nearly twice the 32 GB memory of a consumer RTX 5090. (source: https://arxiv.org/abs/2612.47041v1)
  - 5090 reported value — Mistral 5 Nano is a 95.2B-parameter language model that needs 58 GB in native 4-bit precision--nearly twice the 32 GB memory of a consumer RTX 5090. (source: https://arxiv.org/abs/2612.47041v1)
  - 3.3 reported value — Spilling weights to system RAM collapses speed to 3.3 tok/s. (source: https://arxiv.org/abs/2612.47041v1)
  - 87.7 reported value (%) — Yet shrinking the routed Mixture-of-Experts weights alone misses the bigger problem: 87.7% of the bytes read per token are non-MoE, while Python overhead, KV-cache growth, and recurrent-state rollback (source: https://arxiv.org/abs/2612.47041v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: benchmark, fast
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We present ZeroLattice, a standalone C++20 and CUDA engine that keeps the entire 95B model inside 32 GB of VRAM with zero host weight offload under a locked 420 W power cap.; It combines mixed-precision compression with two-stream execution, fast vocabulary screening, 2-bit sparse KV compression backed by Linux hugepage and NVMe tiers, and a compressed speculative drafter with exact recurrent; Across public benchmarks it scores 93.33% on AIME 2025, 89.33% on LiveCodeBench v6, resolves 39/50 first-pass (41/50 post-retry) on SWE-bench Verified faster than llama.cpp, and completes 3,382 zero-error requests in a 2; We release the open v1.0.0 engine, kernels, weights, and reproducible benchmarks.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
