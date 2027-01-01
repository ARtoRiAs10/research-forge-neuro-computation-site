# Reinforcement Learning for Diffusion LLMs via Energy-Based Gibbs Alignment

- Paper: [2612.45238](https://arxiv.org/abs/2612.45238v1)
- Authors: Yijia Fan, Jing Yang, Mingyu Liu, Kaitong Cai, Jian Wang, Keze Wang, Jusheng Zhang
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #12 · Score: 0.4040
- Topics: Brain-Inspired ML, Brain-Computer Interfaces, Neural Coding

## Abstract

Diffusion Large Language Models (dLLMs) have emerged as a promising non-autoregressive paradigm for text generation, offering parallel decoding and bidirectional context modeling. However, aligning dLLMs with reinforcement learning (RL) remains a significant challenge, as the marginal likelihood of sequences in masked diffusion is typically intractable, rendering standard policy gradient methods unstable or computationally prohibitive. In this work, we propose Diffusion-Gibbs Alignment (DGA), a novel variational framework that reformulates RL for dLLMs as a distribution matching problem. DGA bypasses the explicit computation of sequence log-probabilities by leveraging a learned energy function to model the relative quality of samples. The optimization is decoupled into two stages: (1) contrastive energy ranking to capture global reward structures, and (2) weighted diffusion alignment to update the policy using energy-informed weights. Empirically, DGA achieves the highest empty-cell accuracy on Sudoku and the best Pass@1 among the evaluated dLLM RL methods on Countdown, GSM8K, MATH500 (256 tokens) and MBPP. DGA also achieves shorter wall-clock training time than Diffu-GRPO and d-TreeRPO under the evaluated hardware configurations while using direct sampling at inference. DGA offers a novel variational perspective for dLLM alignment. Our code is available at https://github.com/waltstephen/DGA

## Summary (pipeline, original wording)

- **Problem:** However, aligning dLLMs with reinforcement learning (RL) remains a significant challenge, as the marginal likelihood of sequences in masked diffusion is typically intractable, rendering standard policy gradient methods unstable or computationally prohibitive.
- **Method:** In this work, we propose Diffusion-Gibbs Alignment (DGA), a novel variational framework that reformulates RL for dLLMs as a distribution matching problem.
- **Key result:** The optimization is decoupled into two stages: (1) contrastive energy ranking to capture global reward structures, and (2) weighted diffusion alignment to update the policy using energy-informed weights.
- **Claimed novelty:** In this work, we propose Diffusion-Gibbs Alignment (DGA), a novel variational framework that reformulates RL for dLLMs as a distribution matching problem.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, aligning dLLMs with reinforcement learning (RL) remains a significant challenge, as the marginal likelihood of sequences in masked diffusion is typically intractable, rendering standard policy gradient methods unstable or computationally prohibitive.
- **Datasets:** GSM8K, MATH, MBPP
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.45238v1
- **Key numbers:**
  - 256 reported value — Empirically, DGA achieves the highest empty-cell accuracy on Sudoku and the best Pass@1 among the evaluated dLLM RL methods on Countdown, GSM8K, MATH500 (256 tokens) and MBPP. (source: https://arxiv.org/abs/2612.45238v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In this work, we propose Diffusion-Gibbs Alignment (DGA), a novel variational framework that reformulates RL for dLLMs as a distribution matching problem.; DGA bypasses the explicit computation of sequence log-probabilities by leveraging a learned energy function to model the relative quality of samples.; Our code is available at https://github.com/waltstephen/DGA
- Inputs: paper abstract and metadata; dataset: GSM8K; dataset: MATH; dataset: MBPP
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
