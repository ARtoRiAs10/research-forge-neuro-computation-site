# Padding-Aware Adaptive Speculative Decoding for Efficient Deterministic LLM Serving

- Paper: [2612.31105](https://arxiv.org/abs/2612.31105v1)
- Authors: Jaeyeong Park, Changjo Lee, Myeonggyun Han
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #49 · Score: 0.2707
- Topics: Brain-Computer Interfaces, Neural Coding

## Abstract

Fixed-shape execution enables reproducible large language model (LLM) serving by maintaining consistent target-model execution conditions across varying batches. However, when the active batch is smaller than the fixed execution capacity, reserved token positions are wasted as padding. We present a deterministic LLM serving system that reuses these positions for speculative verification without changing the target execution shape. Our system predicts candidate acceptance and decoding-round cost to jointly select batch-wide drafting depth and per-request verification lengths, balancing expected token progress against speculation overhead. Fixed-shape verification, position-consistent token selection, and committed-prefix state management support reproducible execution across decoding rounds. On an NVIDIA H200 GPU with Qwen3-32B, our system reduces mean end-to-end latency by 37.9-59.6% and mean time per output token by 25.0-47.2% relative to CoRun across 1-5 QPS. In a representative workload, it improves forward-execution decode efficiency by 1.53x. Tests across varying batching and speculation conditions show identical output token sequences and selected-token log probabilities. These results demonstrate that otherwise padded fixed-shape capacity can improve serving efficiency while preserving reproducibility in the evaluated configurations.

## Summary (pipeline, original wording)

- **Problem:** However, when the active batch is smaller than the fixed execution capacity, reserved token positions are wasted as padding.
- **Method:** We present a deterministic LLM serving system that reuses these positions for speculative verification without changing the target execution shape.
- **Key result:** On an NVIDIA H200 GPU with Qwen3-32B, our system reduces mean end-to-end latency by 37.9-59.6% and mean time per output token by 25.0-47.2% relative to CoRun across 1-5 QPS.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, when the active batch is smaller than the fixed execution capacity, reserved token positions are wasted as padding.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31105v1
- **Key numbers:**
  - 32 reported value (B) — On an NVIDIA H200 GPU with Qwen3-32B, our system reduces mean end-to-end latency by 37.9-59.6% and mean time per output token by 25.0-47.2% relative to CoRun across 1-5 QPS. (source: https://arxiv.org/abs/2612.31105v1)
  - 37.9 reported value — On an NVIDIA H200 GPU with Qwen3-32B, our system reduces mean end-to-end latency by 37.9-59.6% and mean time per output token by 25.0-47.2% relative to CoRun across 1-5 QPS. (source: https://arxiv.org/abs/2612.31105v1)
  - 59.6 reported value (%) — On an NVIDIA H200 GPU with Qwen3-32B, our system reduces mean end-to-end latency by 37.9-59.6% and mean time per output token by 25.0-47.2% relative to CoRun across 1-5 QPS. (source: https://arxiv.org/abs/2612.31105v1)
  - 25.0 reported value — On an NVIDIA H200 GPU with Qwen3-32B, our system reduces mean end-to-end latency by 37.9-59.6% and mean time per output token by 25.0-47.2% relative to CoRun across 1-5 QPS. (source: https://arxiv.org/abs/2612.31105v1)
  - 47.2 reported value (%) — On an NVIDIA H200 GPU with Qwen3-32B, our system reduces mean end-to-end latency by 37.9-59.6% and mean time per output token by 25.0-47.2% relative to CoRun across 1-5 QPS. (source: https://arxiv.org/abs/2612.31105v1)
  - 1.53 reported value (x) — In a representative workload, it improves forward-execution decode efficiency by 1.53x. (source: https://arxiv.org/abs/2612.31105v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Fixed-shape execution enables reproducible large language model (LLM) serving by maintaining consistent target-model execution conditions across varying batches.; We present a deterministic LLM serving system that reuses these positions for speculative verification without changing the target execution shape.; On an NVIDIA H200 GPU with Qwen3-32B, our system reduces mean end-to-end latency by 37.9-59.6% and mean time per output token by 25.0-47.2% relative to CoRun across 1-5 QPS.; In a representative workload, it improves forward-execution decode efficiency by 1.53x.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
