# A Multi-Compartment Pickup and Delivery Problem: Parallel and Reinforcement Learning-Guided ALNS Approach

- Paper: [2612.31324](https://arxiv.org/abs/2612.31324v1)
- Authors: Mikele Gajda, Bissan Ghaddar, Olivier Gallay
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #21 · Score: 0.2932
- Topics: Computational Neuroscience Models

## Abstract

We introduce and investigate the Multi-Compartment Pickup and Delivery Problem with Time Windows and Alternative Destinations (MCPDP-TWAD). Inspired by omnichannel and multi-retail delivery systems, we consider a fleet of vehicles with compartmentalized capacity serving multiple customer orders simultaneously. Each order consists of products, possibly with different pickup locations, and potential delivery points with specific time windows. We formulate the problem as a Mixed Integer Linear Programming (MILP) model, derive valid inequalities and optimality-preserving reductions, and develop a Branch-and-Cut algorithm for exact solutions. To tackle real-world scale instances, we first develop a sequential Adaptive Large Neighborhood Search (sALNS) algorithm. To improve computational efficiency, we explore parallelization techniques, leading to a parallel ALNS variant (pALNS). We also investigate Deep Reinforcement Learning (DRL) to improve solution quality, resulting in a DRL Hyperheuristic (DRLH) tailored to our problem. Finally, combining the strengths of both extensions, we propose a modular metaheuristic framework (DRL-pALNS) that integrates parallelization and reinforcement learning capabilities, performing strongly on the largest and most difficult instances while offering potential for adaptation to other combinatorial optimization problems. We construct an extensive set of instances based on CVRPLIB and evaluate all heuristics under an equal-CPU-time budget (120 s per run) across 250 instances spanning five scale categories (a-e, up to 95 customers). Under equal CPU effort, DRL-pALNS reduces the mean objective relative to sALNS by 2.32% overall and by 4.11% on the largest category e, while delivering a 3.30x wall-clock speedup.

## Summary (pipeline, original wording)

- **Problem:** We introduce and investigate the Multi-Compartment Pickup and Delivery Problem with Time Windows and Alternative Destinations (MCPDP-TWAD).
- **Method:** We introduce and investigate the Multi-Compartment Pickup and Delivery Problem with Time Windows and Alternative Destinations (MCPDP-TWAD).
- **Key result:** To improve computational efficiency, we explore parallelization techniques, leading to a parallel ALNS variant (pALNS).
- **Claimed novelty:** To tackle real-world scale instances, we first develop a sequential Adaptive Large Neighborhood Search (sALNS) algorithm.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Inspired by omnichannel and multi-retail delivery systems, we consider a fleet of vehicles with compartmentalized capacity serving multiple customer orders simultaneously.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31324v1
- **Key numbers:**
  - 120 reported value (s) — We construct an extensive set of instances based on CVRPLIB and evaluate all heuristics under an equal-CPU-time budget (120 s per run) across 250 instances spanning five scale categories (a-e, up to 9 (source: https://arxiv.org/abs/2612.31324v1)
  - 250 reported value — We construct an extensive set of instances based on CVRPLIB and evaluate all heuristics under an equal-CPU-time budget (120 s per run) across 250 instances spanning five scale categories (a-e, up to 9 (source: https://arxiv.org/abs/2612.31324v1)
  - 95 reported value — We construct an extensive set of instances based on CVRPLIB and evaluate all heuristics under an equal-CPU-time budget (120 s per run) across 250 instances spanning five scale categories (a-e, up to 9 (source: https://arxiv.org/abs/2612.31324v1)
  - 2.32 reported value (%) — Under equal CPU effort, DRL-pALNS reduces the mean objective relative to sALNS by 2.32% overall and by 4.11% on the largest category e, while delivering a 3.30x wall-clock speedup. (source: https://arxiv.org/abs/2612.31324v1)
  - 4.11 reported value (%) — Under equal CPU effort, DRL-pALNS reduces the mean objective relative to sALNS by 2.32% overall and by 4.11% on the largest category e, while delivering a 3.30x wall-clock speedup. (source: https://arxiv.org/abs/2612.31324v1)
  - 3.3 reported value (x) — Under equal CPU effort, DRL-pALNS reduces the mean objective relative to sALNS by 2.32% overall and by 4.11% on the largest category e, while delivering a 3.30x wall-clock speedup. (source: https://arxiv.org/abs/2612.31324v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce and investigate the Multi-Compartment Pickup and Delivery Problem with Time Windows and Alternative Destinations (MCPDP-TWAD).; Inspired by omnichannel and multi-retail delivery systems, we consider a fleet of vehicles with compartmentalized capacity serving multiple customer orders simultaneously.; We formulate the problem as a Mixed Integer Linear Programming (MILP) model, derive valid inequalities and optimality-preserving reductions, and develop a Branch-and-Cut algorithm for exact solutions.; To tackle real-world scale instances, we first develop a sequential Adaptive Large Neighborhood Search (sALNS) algorithm.; To improve computational efficiency, we explore parallelization techniques, leading to a parallel ALNS variant (pALNS).; We also investigate Deep Reinforcement Learning (DRL) to improve solution quality, resulting in a DRL Hyperheuristic (DRLH) tailored to our problem.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
