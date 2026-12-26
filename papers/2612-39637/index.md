# SPAR: Learning VLM Risk from Structured Peer Agreement

- Paper: [2612.39637](https://arxiv.org/abs/2612.39637v1)
- Authors: Yuyang Liu, Meng Cao, Jian Zhang, Haoze Zhao
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #14 · Score: 0.3926
- Topics: Computational Neuroscience Models

## Abstract

Vision--language models can be confidently wrong, and their confidence scales transfer poorly across architectures and tasks. We study fixed-focal selective prediction, where heterogeneous peers help decide whether to accept or abstain on the fixed answer of a designated model (the focal VLM). Common multi-VLM uncertainty scores compress this evidence into scalar agreement, even though the same mean disagreement can arise when peers agree with one another but oppose the focal answer, or when they disagree among themselves. We introduce SPAR, a Structured Peer-Agreement-based Risk estimator for fixed-focal selective prediction. It decomposes focal disagreement into focal isolation and peer ambiguity, and combines this decomposition with relative peer confidence. Percentile-rank alignment makes continuous features comparable across models and datasets, allowing a single risk scorer to be applied unchanged across different settings. Across five focal VLMs and three multimodal benchmarks, SPAR achieves the best aggregate AURC and consistently outperforms the evaluated peer-based and repeated-sampling alternatives. Under simultaneous model-family and dataset shift, it reduces macro-AURC by 7.05% over the strongest baseline (Consensus Entropy), with gains in every setting, while achieving up to a $10.1\times$ generation-time speedup over the strongest repeated-sampling comparison. Structured peer agreement thus provides a transferable signal for selective VLM prediction. We have released the code at https://github.com/Leo-Yuyang/SPAR.

## Summary (pipeline, original wording)

- **Problem:** We study fixed-focal selective prediction, where heterogeneous peers help decide whether to accept or abstain on the fixed answer of a designated model (the focal VLM).
- **Method:** We introduce SPAR, a Structured Peer-Agreement-based Risk estimator for fixed-focal selective prediction.
- **Key result:** Across five focal VLMs and three multimodal benchmarks, SPAR achieves the best aggregate AURC and consistently outperforms the evaluated peer-based and repeated-sampling alternatives.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Percentile-rank alignment makes continuous features comparable across models and datasets, allowing a single risk scorer to be applied unchanged across different settings.; Under simultaneous model-family and dataset shift, it reduces macro-AURC by 7.05% over the strongest baseline (Consensus Entropy), with gains in every setting, while achieving up to a $10.1\times$ generation-time speedup over the strongest repeated-sampling comparison.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $10.1\times$
- **Source:** https://arxiv.org/abs/2612.39637v1
- **Key numbers:**
  - 7.05 reported value (%) — Under simultaneous model-family and dataset shift, it reduces macro-AURC by 7.05% over the strongest baseline (Consensus Entropy), with gains in every setting, while achieving up to a $10.1\times$ gen (source: https://arxiv.org/abs/2612.39637v1)
  - 10.1 reported value — Under simultaneous model-family and dataset shift, it reduces macro-AURC by 7.05% over the strongest baseline (Consensus Entropy), with gains in every setting, while achieving up to a $10.1\times$ gen (source: https://arxiv.org/abs/2612.39637v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: design, benchmark, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We study fixed-focal selective prediction, where heterogeneous peers help decide whether to accept or abstain on the fixed answer of a designated model (the focal VLM).; We introduce SPAR, a Structured Peer-Agreement-based Risk estimator for fixed-focal selective prediction.; Under simultaneous model-family and dataset shift, it reduces macro-AURC by 7.05% over the strongest baseline (Consensus Entropy), with gains in every setting, while achieving up to a $10.1\times$ generation-time speedup; We have released the code at https://github.com/Leo-Yuyang/SPAR.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
