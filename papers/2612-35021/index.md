# Decentralized Free-Support Wasserstein Barycenter

- Paper: [2612.35021](https://arxiv.org/abs/2612.35021v1)
- Authors: Xinbao Qiao, Bokai Hou, Peihua Mai, Wenqian Li, Wenjing Yan, Ying-Jun Angela Zhang
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #46 · Score: 0.2846
- Topics: Connectomics

## Abstract

We study the decentralized computation of free-support Wasserstein barycenters (WBs) over arbitrary connected undirected graphs. Existing decentralized WB methods typically prescribe a shared support and optimize only its associated weights. Although this formulation leads to a tractable convex consensus problem, it prevents the WB support from adapting to the geometry of the input measures. We instead propose a decentralized free-support WB solver that learns continuously movable locations. We establish theoretical guarantees under two distinct aggregation schemes: under fully connected aggregation, we prove monotone MM descent and a best-iterate Clarke-stationarity guarantee; under gossip-based aggregation, we characterize two regimes: using a fixed gossip depth yields topology-dependent bounds on disagreement and the network-average update, whereas increasing gossip sufficiently over rounds ensures that disagreement vanishes and every accumulation point of the exact-transport iterates is Clarke stationary. To our knowledge, this is the first fully decentralized framework for $p$-WB computation for arbitrary finite $p \geq 1$ with continuously movable support locations. Experiments on synthetic measures, image distributions, and 3D point clouds show that learning movable supports improves both barycenter quality and resource efficiency. Compared with representative fixed-support decentralized solvers, our method achieves lower WB objectives and better geometric fidelity while reducing computation and communication by up to three orders of magnitude. The resulting WBs also provide effective nominal distributions for cooperative data-driven distributionally robust optimization (DRO), achieving the lowest validation loss among the decentralized-DRO baselines.

## Summary (pipeline, original wording)

- **Problem:** We study the decentralized computation of free-support Wasserstein barycenters (WBs) over arbitrary connected undirected graphs.
- **Method:** Existing decentralized WB methods typically prescribe a shared support and optimize only its associated weights.
- **Key result:** To our knowledge, this is the first fully decentralized framework for $p$-WB computation for arbitrary finite $p \geq 1$ with continuously movable support locations.
- **Claimed novelty:** To our knowledge, this is the first fully decentralized framework for $p$-WB computation for arbitrary finite $p \geq 1$ with continuously movable support locations.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $-WB computation for arbitrary finite$
- **Source:** https://arxiv.org/abs/2612.35021v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We study the decentralized computation of free-support Wasserstein barycenters (WBs) over arbitrary connected undirected graphs.; We instead propose a decentralized free-support WB solver that learns continuously movable locations.; We establish theoretical guarantees under two distinct aggregation schemes: under fully connected aggregation, we prove monotone MM descent and a best-iterate Clarke-stationarity guarantee; under gossip-based aggregation; To our knowledge, this is the first fully decentralized framework for $p$-WB computation for arbitrary finite $p \geq 1$ with continuously movable support locations.; Compared with representative fixed-support decentralized solvers, our method achieves lower WB objectives and better geometric fidelity while reducing computation and communication by up to three orders of magnitude.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
