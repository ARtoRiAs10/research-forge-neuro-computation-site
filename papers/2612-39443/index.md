# Learning Theory of Mini-Batch SGD for Two-Layer Kolmogorov-Arnold Networks

- Paper: [2612.39443](https://arxiv.org/abs/2612.39443v1)
- Authors: Puyu Wang, Junyu Zhou, Philipp Liznerski, Yunwen Lei, Marius Kloft
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #47 · Score: 0.3466
- Topics: Neural Coding

## Abstract

In this paper, we develop a unified learning theory for mini-batch stochastic gradient descent with two-layer Kolmogorov-Arnold Networks, covering the entire range of batch sizes, including standard stochastic gradient descent and full-batch gradient descent as special cases. We establish general reference-point bounds for both optimization and population risk. The analysis combines refined control of stochastic gradient fluctuations, which ensures trajectory localization, with localized on-average argument stability for the population risk. Under neural tangent kernel separability with margin $γ$, we obtain a high-probability optimization bound of order $\widetilde{\mathcal O}(1/(γ^2ηT))$, where $η$ is the step size and $T$ is the number of iterations, and a population risk bound of order $\widetilde{\mathcal O}(1/(γ^2n))$ when $ηT\gtrsim n$, where $n$ is the sample size. Both guarantees hold for every batch size with a network width that is polylogarithmic in $n$. We further investigate how the batch size affects the admissible step size, the iteration complexity, and the sample-gradient complexity, identifying a critical batch-size scale $B^*$ that grows logarithmically with $T$. Below this scale, increasing the batch size reduces the iteration complexity bound without changing the order of the sample-gradient complexity bound. Beyond this scale, the iteration complexity bound saturates, while the sample-gradient complexity bound increases with the batch size. Experiments on synthetic data and MNIST show trends consistent with our theoretical findings.

## Summary (pipeline, original wording)

- **Problem:** In this paper, we develop a unified learning theory for mini-batch stochastic gradient descent with two-layer Kolmogorov-Arnold Networks, covering the entire range of batch sizes, including standard stochastic gradient descent and full-batch gradient descent as special cases.
- **Method:** In this paper, we develop a unified learning theory for mini-batch stochastic gradient descent with two-layer Kolmogorov-Arnold Networks, covering the entire range of batch sizes, including standard stochastic gradient descent and full-batch gradient descent as special cases.
- **Key result:** Under neural tangent kernel separability with margin $γ$, we obtain a high-probability optimization bound of order $\widetilde{\mathcal O}(1/(γ^2ηT))$, where $η$ is the step size and $T$ is the number of iterations, and a population risk bound of order $\widetilde{\mathcal O}(1/(γ^2n))$ when $ηT\gtrsim n$, where $n$ is the sample size.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH, MNIST
- **Equations (LaTeX):** $, we obtain a high-probability optimization bound of order$; $, where$; $is the step size and$
- **Source:** https://arxiv.org/abs/2612.39443v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: control, optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In this paper, we develop a unified learning theory for mini-batch stochastic gradient descent with two-layer Kolmogorov-Arnold Networks, covering the entire range of batch sizes, including standard stochastic gradient d; We establish general reference-point bounds for both optimization and population risk.; Under neural tangent kernel separability with margin $γ$, we obtain a high-probability optimization bound of order $\widetilde{\mathcal O}(1/(γ^2ηT))$, where $η$ is the step size and $T$ is the number of iterations, and ; We further investigate how the batch size affects the admissible step size, the iteration complexity, and the sample-gradient complexity, identifying a critical batch-size scale $B^*$ that grows logarithmically with $T$.
- Inputs: paper abstract and metadata; dataset: MATH; dataset: MNIST
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
