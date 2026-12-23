# OTLA: Weighted Layer Alignment via Optimal Transport for Model Transfer Across Depths

- Paper: [2612.37670](https://arxiv.org/abs/2612.37670v1)
- Authors: Lorenzo Benedetti, Simone Magistri, Aniello Panariello, Filippo Rinaldi, Angelo Porrello, Simone Calderara, Andrew D. Bagdanov
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #15 · Score: 0.3806
- Topics: Computational Neuroscience Models

## Abstract

Task vectors encode task-specific adaptations as layer-wise differences between fine-tuned and pre-trained model weights. Existing re-basin methods transfer task vectors from a source to a target architecture by aligning layer representations, but rely on predefined layer correspondences when model depths differ. To relax this constraint, we extend these methods with a weighted formulation that assigns correspondence weights between source and target layers. For each target layer, these weights combine representations from different source layers for alignment and their corresponding layer-wise task vectors for transfer. To jointly estimate these weights, we propose Optimal Transport Layer Alignment (OTLA), a training-free method that casts layer correspondence estimation as a relaxed optimal transport problem. Using a small unlabeled calibration set, OTLA defines a transport cost combining representational dissimilarity using Centered Kernel Alignment with a relative-depth prior. Relaxed marginal constraints allow unequal contributions across source and target layers. Our approach supports expansion and compression across model depths in vision and language models without source architecture modification or additional fine-tuning. Across eight vision tasks, three Vision Transformer scales, and both model expansion and compression, OTLA achieves the highest average accuracy when integrated into existing re-basin methods. On Qwen2.5, it improves all four IFEval metrics in both expansion and compression. Code is publicly available at https://github.com/lorenzo-27/otla-rebasin

## Summary (pipeline, original wording)

- **Problem:** To jointly estimate these weights, we propose Optimal Transport Layer Alignment (OTLA), a training-free method that casts layer correspondence estimation as a relaxed optimal transport problem.
- **Method:** To jointly estimate these weights, we propose Optimal Transport Layer Alignment (OTLA), a training-free method that casts layer correspondence estimation as a relaxed optimal transport problem.
- **Key result:** Across eight vision tasks, three Vision Transformer scales, and both model expansion and compression, OTLA achieves the highest average accuracy when integrated into existing re-basin methods.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37670v1
- **Key numbers:**
  - 27 reported value — Code is publicly available at https://github.com/lorenzo-27/otla-rebasin (source: https://arxiv.org/abs/2612.37670v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Existing re-basin methods transfer task vectors from a source to a target architecture by aligning layer representations, but rely on predefined layer correspondences when model depths differ.; To relax this constraint, we extend these methods with a weighted formulation that assigns correspondence weights between source and target layers.; To jointly estimate these weights, we propose Optimal Transport Layer Alignment (OTLA), a training-free method that casts layer correspondence estimation as a relaxed optimal transport problem.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
