# MV-JEPA: A World Model for Planning across Observation Conditions

- Paper: [2612.39254](https://arxiv.org/abs/2612.39254v1)
- Authors: Kaibo Xiang, Qingfeng Liu
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #21 · Score: 0.3782
- Topics: Computational Neuroscience Models

## Abstract

Goal-conditioned planning can fail when the current observation and the goal image differ in camera pose or background, even if the world model has encountered both observation conditions during training. We propose the Multi-View Joint-Embedding Predictive Architecture (MV-JEPA), a latent world model for planning across observation conditions. The key idea is cross-view prediction. Given synchronized views of a trajectory, MV-JEPA makes a single action-conditioned prediction per view at each time step and matches it to the latent representations of the next world state across all views. We show that the resulting prediction loss decomposes exactly into a consensus prediction term and a pairwise alignment term, explaining how cross-view prediction encourages invariance to observation conditions. At planning time, MV-JEPA requires only a single current view and one goal image. Across three simulated environments, mean planning success under mismatched observation conditions is 1.2% for the original LeWorldModel and 0.6% for a baseline trained on both views without cross-view prediction. With the same paired training data, MV-JEPA outperforms this baseline under mismatched conditions in all 18 combinations of environment, model capacity and training seed. Its mean success rate reaches 28.6% under mismatched conditions, close to its 27.4% under matched conditions.

## Summary (pipeline, original wording)

- **Problem:** Goal-conditioned planning can fail when the current observation and the goal image differ in camera pose or background, even if the world model has encountered both observation conditions during training.
- **Method:** We propose the Multi-View Joint-Embedding Predictive Architecture (MV-JEPA), a latent world model for planning across observation conditions.
- **Key result:** Across three simulated environments, mean planning success under mismatched observation conditions is 1.2% for the original LeWorldModel and 0.6% for a baseline trained on both views without cross-view prediction.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Goal-conditioned planning can fail when the current observation and the goal image differ in camera pose or background, even if the world model has encountered both observation conditions during training.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39254v1
- **Key numbers:**
  - 1.2 reported value (%) — Across three simulated environments, mean planning success under mismatched observation conditions is 1.2% for the original LeWorldModel and 0.6% for a baseline trained on both views without cross-vie (source: https://arxiv.org/abs/2612.39254v1)
  - 0.6 reported value (%) — Across three simulated environments, mean planning success under mismatched observation conditions is 1.2% for the original LeWorldModel and 0.6% for a baseline trained on both views without cross-vie (source: https://arxiv.org/abs/2612.39254v1)
  - 18 reported value — With the same paired training data, MV-JEPA outperforms this baseline under mismatched conditions in all 18 combinations of environment, model capacity and training seed. (source: https://arxiv.org/abs/2612.39254v1)
  - 28.6 reported value (%) — Its mean success rate reaches 28.6% under mismatched conditions, close to its 27.4% under matched conditions. (source: https://arxiv.org/abs/2612.39254v1)
  - 27.4 reported value (%) — Its mean success rate reaches 28.6% under mismatched conditions, close to its 27.4% under matched conditions. (source: https://arxiv.org/abs/2612.39254v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We propose the Multi-View Joint-Embedding Predictive Architecture (MV-JEPA), a latent world model for planning across observation conditions.; Given synchronized views of a trajectory, MV-JEPA makes a single action-conditioned prediction per view at each time step and matches it to the latent representations of the next world state across all views.; We show that the resulting prediction loss decomposes exactly into a consensus prediction term and a pairwise alignment term, explaining how cross-view prediction encourages invariance to observation conditions.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
