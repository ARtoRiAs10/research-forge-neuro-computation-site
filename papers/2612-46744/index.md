# Lower Bounds for Memorization, Privacy and Replicability from Not-So-Strong Data Processing Inequalities

- Paper: [2612.46744](https://arxiv.org/abs/2612.46744v1)
- Authors: Vitaly Feldman, Xin Lyu, Kunal Talwar
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Machine learning models are known to memorize significant amounts of information about their training data, including sensitive information that is irrelevant to the learning task. A natural approach to understand the amount of irrelevant memorization that is necessary for accurate learning is to lower bound the information that an accurate output must contain about its sample beyond the population parameters (or excess memorization, Brown et al. 2021). Such lower bounds are known for several classification problems (Feldman, Kornowski, and Lyu 2025), and Livni (2023) gives a lower bound of $\widetildeΩ(d/(nα^2)^5)$ on excess memorization for $d$-dimensional Boolean mean estimation with error $α$. We introduce a simple approach for proving lower bounds on excess memorization in estimation problems based on the strong data processing inequality (SDPI) framework in Feldman, Kornowski, and Lyu (2025). In contrast to the two SDPIs used there, we use a single SDPI between the population parameter and the sample. The contraction coefficient of this SDPI tends to one as the sample size grows, but we observe that this weak contraction suffices when the prior's uncertainty about the parameter is high. Using this approach we derive simple proofs of lower bounds for mean estimation, top-$k$ selection and principal component analysis (PCA). For example, estimating the means of $d$ independent Boolean coordinates with average error $α$ from $n$ samples requires excess memorization $Ω(d/(nα^2))$. As an application, we obtain simple lower bounds for private and replicable algorithms. We also give new lower bounds for replicable selection and PCA. In particular, for a constant replicability parameter, selecting $k$ out of $m$ coordinates with accuracy $α$ requires $Ω(k\log^2(m/k)/α^2)$ samples.

## Summary (pipeline, original wording)

_No summary generated._
