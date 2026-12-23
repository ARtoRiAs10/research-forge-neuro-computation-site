# UniRL: A Unified Framework for Generative Reinforcement Learning

- Paper: [2612.35213](https://arxiv.org/abs/2612.35213v1)
- Authors: UniRL Team
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #36 · Score: 0.3328
- Topics: Computational Neuroscience Models

## Abstract

We present UniRL, a unified programming model and distributed runtime for reinforcement learning across single-stage and composed multimodal generative workflows. UniRL organizes trajectories into stage layers that record decoded outputs, conditioning inputs, rewards, and modality-specific replay states, while tracking parent--child lineage across stages for reward propagation and group-relative credit assignment; explicit stage contracts decouple model adapters from RL algorithms and training stacks for reuse across compatible architectures. Evaluating UniRL across language reasoning, image generation and editing, audio--video diffusion, and composed autoregressive-to-diffusion pipelines demonstrates three unified capabilities. First, under shared execution roles and stage contracts, UniRL improves autoregressive math reasoning via divergence-regularized RL, raises held-out text-to-image preference and compositional alignment, and reuses a single FlowGRPO stack across high-resolution image and joint audio--video models. Second, in composed prompt-rewrite-to-image RL behind a frozen rewriter, lineage-based root and rewrite credit groupings both substantially improve original-prompt preference over the base model and reproduce the group advantages of an explicit ID join without manual table joins. Finally, in distributed execution, reference transport eliminates coordinator payload serialization and colocated memory duplication with millisecond-scale overhead, while microbatched scoring accelerates image-editing rollouts with remote vision--language judges. On native colocated diffusion benchmarks, UniRL further achieves $1.71\times$ the throughput of VeRL-Omni.

## Summary (pipeline, original wording)

- **Problem:** We present UniRL, a unified programming model and distributed runtime for reinforcement learning across single-stage and composed multimodal generative workflows.
- **Method:** We present UniRL, a unified programming model and distributed runtime for reinforcement learning across single-stage and composed multimodal generative workflows.
- **Key result:** First, under shared execution roles and stage contracts, UniRL improves autoregressive math reasoning via divergence-regularized RL, raises held-out text-to-image preference and compositional alignment, and reuses a single FlowGRPO stack across high-resolution image and joint audio--video models.
- **Claimed novelty:** First, under shared execution roles and stage contracts, UniRL improves autoregressive math reasoning via divergence-regularized RL, raises held-out text-to-image preference and compositional alignment, and reuses a single FlowGRPO stack across high-resolution image and joint audio--video models.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $1.71\times$
- **Source:** https://arxiv.org/abs/2612.35213v1
- **Key numbers:**
  - 1.71 reported value — On native colocated diffusion benchmarks, UniRL further achieves $1.71\times$ the throughput of VeRL-Omni. (source: https://arxiv.org/abs/2612.35213v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: benchmark
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We present UniRL, a unified programming model and distributed runtime for reinforcement learning across single-stage and composed multimodal generative workflows.; First, under shared execution roles and stage contracts, UniRL improves autoregressive math reasoning via divergence-regularized RL, raises held-out text-to-image preference and compositional alignment, and reuses a sing; Finally, in distributed execution, reference transport eliminates coordinator payload serialization and colocated memory duplication with millisecond-scale overhead, while microbatched scoring accelerates image-editing r
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
