# ORGANIC-BO: Learning a Non-Additive Coupling-Graph Representation of the Search Space for Chemical Reaction Planning

- Paper: [2612.37281](https://arxiv.org/abs/2612.37281v1)
- Authors: Yuhanqiu He, Xianwei Wu, Yuexiao Wang, Haowen Wang, Longhan Zhang, Yao Yang, Jing Jiang
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Incorporating semantic priors and predictive pseudo-labels into Bayesian optimization (BO), as in ChemBOMAS, helps accelerate chemical reaction planning under limited budgets. Although its tree partition implicitly captures non-additive dependencies, it lacks an explicit, revisable representation of pairing-level interactions, where specific variable combinations exhibit synergy or antagonism beyond individual effects. To learn a structured search-space representation that captures these dependencies, we propose Online Representation Graph of Adaptive Non-additive Inter-variable Couplings for BO (ORGANIC-BO), which organizes yield signals scattered across pseudo-labeled and measured conditions into a coupling graph (variables as nodes, signed interactions as edges) to guide search. ORGANIC-BO estimates active couplings via weighted cross-validation to distinguish synergistic and antagonistic pairings, unites favored pairings across intersecting edges into an overlapping candidate union with a decaying prior, and updates this representation each round alongside a real-data Gaussian process. Across four catalytic benchmarks sharing initial observations $D_0$, ORGANIC-BO reduces the rounds to reach peak yield by 53% on average (down from 10.55 rounds for ChemBOMAS). Reducing iterations at low computational cost, ORGANIC-BO offers a practical, sample-efficient method for automated reaction optimization and data-driven exploration.

## Summary (pipeline, original wording)

_No summary generated._
