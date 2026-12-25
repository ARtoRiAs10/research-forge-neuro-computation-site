# Deriving communication, navigation, and surveillance requirements from a loss-of-separation target: mixed-variable level-set estimation for decentralised UAV separation assurance

- Paper: [2612.39707](https://arxiv.org/abs/2612.39707v1)
- Authors: Muhammad Fazlur Rahman, Kemas Zakaria, Joost Ellerbroek, Jacco Hoekstra
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #18 · Score: 0.3818
- Topics: EEG/fMRI Analysis

## Abstract

Decentralised separation assurance for uncrewed aerial vehicles (UAVs) relies on communication, navigation, and surveillance (CNS) systems to provide the state information used by conflict detection and resolution (CDR). Deriving CNS requirements therefore requires identifying combinations of performance that allow a given CDR system to meet a safety target. This paper formulates the requirement as the set of CNS configurations for which the loss-of-separation (LoS) probability does not exceed $10^{-3}$ across a specified encounter domain. Its boundary is estimated using level-set estimation with a mixed-variable Gaussian process. Analytical benchmarks demonstrate the benefit of correlating discrete categories and support the selection of dimension-wise hypersphere correlations. A campaign of 500 simulated configurations over six variables then evaluates a CDR system using Modified Voltage Potential resolution and probabilistic recovery. Velocity accuracy is the principal constraint, while shallow encounters constrain reception probability and fast head-on encounters constrain surveillance range. A practical specification is selected with a reception probability of at least 0.8, a surveillance range of at least 1.25 km, and position and velocity accuracy bounds of 30 m and 3 m/s or better. Independent simulations support this specification at the tested configurations, although uncertainty remains elsewhere in the estimated set. The framework provides a system-design tool for deriving joint CNS requirements conditional on the CDR system, uncertainty models, and encounter domain.

## Summary (pipeline, original wording)

- **Problem:** Decentralised separation assurance for uncrewed aerial vehicles (UAVs) relies on communication, navigation, and surveillance (CNS) systems to provide the state information used by conflict detection and resolution (CDR).
- **Method:** This paper formulates the requirement as the set of CNS configurations for which the loss-of-separation (LoS) probability does not exceed $10^{-3}$ across a specified encounter domain.
- **Key result:** This paper formulates the requirement as the set of CNS configurations for which the loss-of-separation (LoS) probability does not exceed $10^{-3}$ across a specified encounter domain.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Independent simulations support this specification at the tested configurations, although uncertainty remains elsewhere in the estimated set.
- **Datasets:** none
- **Equations (LaTeX):** $10^{-3}$
- **Source:** https://arxiv.org/abs/2612.39707v1
- **Key numbers:**
  - 10 reported value — This paper formulates the requirement as the set of CNS configurations for which the loss-of-separation (LoS) probability does not exceed $10^{-3}$ across a specified encounter domain. (source: https://arxiv.org/abs/2612.39707v1)
  - 500 reported value — A campaign of 500 simulated configurations over six variables then evaluates a CDR system using Modified Voltage Potential resolution and probabilistic recovery. (source: https://arxiv.org/abs/2612.39707v1)
  - 0.8 reported value — A practical specification is selected with a reception probability of at least 0.8, a surveillance range of at least 1.25 km, and position and velocity accuracy bounds of 30 m and 3 m/s or better. (source: https://arxiv.org/abs/2612.39707v1)
  - 1.25 reported value — A practical specification is selected with a reception probability of at least 0.8, a surveillance range of at least 1.25 km, and position and velocity accuracy bounds of 30 m and 3 m/s or better. (source: https://arxiv.org/abs/2612.39707v1)
  - 30 reported value — A practical specification is selected with a reception probability of at least 0.8, a surveillance range of at least 1.25 km, and position and velocity accuracy bounds of 30 m and 3 m/s or better. (source: https://arxiv.org/abs/2612.39707v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: design, benchmark, practical
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Decentralised separation assurance for uncrewed aerial vehicles (UAVs) relies on communication, navigation, and surveillance (CNS) systems to provide the state information used by conflict detection and resolution (CDR).; A campaign of 500 simulated configurations over six variables then evaluates a CDR system using Modified Voltage Potential resolution and probabilistic recovery.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
