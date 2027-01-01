# OmniPlex-RL: Context Compaction for Native Omni-Modal Agentic Reinforcement Learning

- Paper: [2612.50992](https://arxiv.org/abs/2612.50992v1)
- Authors: Haoran Luo, Shangyang Wu, Ziyue Zhu, Qika Lin, Jiapu Wang, Siqiang Luo, Luu Anh Tuan
- Published: 2026-12-31 · Venue: ICLR 2027
- Citations: 0 (0 influential)
- Rank: #1 · Score: 0.4940
- Topics: Connectomics

## Abstract

Omni-modal agents answer questions from text corpora, knowledge bases, long documents and audio-video streams, reading their evidence natively as pixels, pages, frames and sound. Existing methods improve what such agents look at with active perception and reinforcement learning (RL) and what they keep with context compaction, but still face challenges in window saturation before the call budget, evidence lost to compaction, and credit assignment across folds. To address these challenges, we propose OmniPlex-RL, a native omni-modal agent trained by single-rollout RL. It introduces segments that compact the context before the context window fills, stores each observation in an omni-modal hypergraph memory with the call that re-opens its raw media, and trains each segment as its own sample under a per-modality moving batch baseline. On twelve text, multimodal and omni-modal benchmarks, five of them held out of training, OmniPlex-RL leads on all twelve with 27.0 average F1, outperforming the strongest of eight baselines by 4.5 F1 points. Our software and data are publicly available at https://github.com/LHRLAB/OmniPlex-RL.

## Summary (pipeline, original wording)

- **Problem:** Existing methods improve what such agents look at with active perception and reinforcement learning (RL) and what they keep with context compaction, but still face challenges in window saturation before the call budget, evidence lost to compaction, and credit assignment across folds.
- **Method:** To address these challenges, we propose OmniPlex-RL, a native omni-modal agent trained by single-rollout RL.
- **Key result:** Existing methods improve what such agents look at with active perception and reinforcement learning (RL) and what they keep with context compaction, but still face challenges in window saturation before the call budget, evidence lost to compaction, and credit assignment across folds.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.50992v1
- **Key numbers:**
  - 27.0 reported value — On twelve text, multimodal and omni-modal benchmarks, five of them held out of training, OmniPlex-RL leads on all twelve with 27.0 average F1, outperforming the strongest of eight baselines by 4.5 F1  (source: https://arxiv.org/abs/2612.50992v1)
  - 4.5 reported value — On twelve text, multimodal and omni-modal benchmarks, five of them held out of training, OmniPlex-RL leads on all twelve with 27.0 average F1, outperforming the strongest of eight baselines by 4.5 F1  (source: https://arxiv.org/abs/2612.50992v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: To address these challenges, we propose OmniPlex-RL, a native omni-modal agent trained by single-rollout RL.; On twelve text, multimodal and omni-modal benchmarks, five of them held out of training, OmniPlex-RL leads on all twelve with 27.0 average F1, outperforming the strongest of eight baselines by 4.5 F1 points.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
