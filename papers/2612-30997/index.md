# iPFN: Prior-Fitted Networks for Individualized and Average Causal Effect Estimation under Network Interference

- Paper: [2612.30997](https://arxiv.org/abs/2612.30997v1)
- Authors: Chengdong Xu, Zhiyi Huang, Suo Li, Jiayi Xiang, Fang Kong, Yiyan Huang, Chengchun Shi, Zhiheng Zhang, Ting Li
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #26 · Score: 0.2836
- Topics: Computational Neuroscience Models

## Abstract

Accurate estimates of individual treatment effects help decision makers identify who benefits from an intervention and allocate limited resources. Under network interference, however, an individual's outcome can depend on treatments assigned to others. Modeling these dependencies and individual responses often requires substantial domain knowledge and statistical expertise. We introduce iPFN, a prior-fitted network for estimating individual and average causal effects under network interference. Combining Bayesian causal inference with pretraining on simulated network experiments, iPFN learns to map experimental data directly to causal effects. A single posterior update estimates direct, spillover and total effects for every individual and their corresponding population averages, without retraining or tuning on the target network. We analyze prediction risk and characterize when individual predictions improve on a common estimate. Extensive experiments show that iPFN accurately estimates individual causal effects across diverse network structures and interference mechanisms, demonstrating the ability of prior-fitted networks to generalize across complex network experiments.

## Summary (pipeline, original wording)

- **Problem:** Under network interference, however, an individual's outcome can depend on treatments assigned to others.
- **Method:** We introduce iPFN, a prior-fitted network for estimating individual and average causal effects under network interference.
- **Key result:** We analyze prediction risk and characterize when individual predictions improve on a common estimate.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Under network interference, however, an individual's outcome can depend on treatments assigned to others.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30997v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: prediction
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We introduce iPFN, a prior-fitted network for estimating individual and average causal effects under network interference.; We analyze prediction risk and characterize when individual predictions improve on a common estimate.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
