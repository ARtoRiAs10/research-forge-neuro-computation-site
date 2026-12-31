# Optimizing Differentially Private Inference for Heterogeneous Data Partitions

- Paper: [2612.49124](https://arxiv.org/abs/2612.49124v1)
- Authors: M. Amin Rahimian, Marios Papachristou, Yuxin Liu
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #28 · Score: 0.3839
- Topics: Computational Neuroscience Models

## Abstract

We study hypothesis testing and mean estimation from $N$ observations partitioned across $m$ centers that cannot pool records. Center $i$ privatizes a statistic of its $n_i$ observations under $\varepsilon_i$-differential privacy. For Gaussian mean testing, each center sums bounded transformations of individual observations and adds Laplace noise calibrated to the transformation's range. As the number of independent centers grows with fixed proportions of each $(n_i,\varepsilon_i)$ pair, we maximize local asymptotic power over the transformations and the weights in a weighted-sum test. The optimum clips observations at center-specific thresholds and weights the privatized statistics equally. Each threshold solves Huber's robust-location equation and increases strictly with $n_i\varepsilon_i^2$. For fixed clipping thresholds and two specified Gaussian means, the likelihood-ratio test based on the full vector of releases maximizes finite-sample power. Compressing the vector to a positive-weight sum can strictly reduce power. For a common Bernoulli mean, we derive the minimum worst-case mean-squared error among fixed linear unbiased combinations of Laplace-privatized center means. For fixed $N$, $m$, and a common privacy budget, allocating observations as evenly as possible maximizes this error under record-level adjacency and minimizes it under center-level adjacency. Under record-level adjacency, we establish the minimax mean-squared error rate $(1+\sum_{i=1}^m\min\{n_i,n_i^2\varepsilon_i^2\})^{-1}$ over all estimators and all mechanisms that operate independently across centers and satisfy each center's privacy budget.

## Summary (pipeline, original wording)

- **Problem:** We study hypothesis testing and mean estimation from $N$ observations partitioned across $m$ centers that cannot pool records.
- **Method:** Center $i$ privatizes a statistic of its $n_i$ observations under $\varepsilon_i$-differential privacy.
- **Key result:** Each threshold solves Huber's robust-location equation and increases strictly with $n_i\varepsilon_i^2$.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $observations partitioned across$; $centers that cannot pool records. Center$; $privatizes a statistic of its$
- **Source:** https://arxiv.org/abs/2612.49124v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We study hypothesis testing and mean estimation from $N$ observations partitioned across $m$ centers that cannot pool records.; As the number of independent centers grows with fixed proportions of each $(n_i,\varepsilon_i)$ pair, we maximize local asymptotic power over the transformations and the weights in a weighted-sum test.; For a common Bernoulli mean, we derive the minimum worst-case mean-squared error among fixed linear unbiased combinations of Laplace-privatized center means.; Under record-level adjacency, we establish the minimax mean-squared error rate $(1+\sum_{i=1}^m\min\{n_i,n_i^2\varepsilon_i^2\})^{-1}$ over all estimators and all mechanisms that operate independently across centers and 
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
