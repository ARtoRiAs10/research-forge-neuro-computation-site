# Sparse Quantum Linear Bandits with Polylogarithmic Regret

- Paper: [2612.37509](https://arxiv.org/abs/2612.37509v1)
- Authors: Jiarui Hu, Wenzhi Chen, Lijun Chen
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #44 · Score: 0.3150
- Topics: Neuromorphic Hardware

## Abstract

We study sparse linear bandits with an unknown $s$-sparse parameter $θ\in\mathbb{R}^d$ under quantum reward access, where the learner queries actions through oracles that encode reward distributions. For rewards with variance at most $σ^2$, quantum mean estimation (QME) estimates a reward mean to accuracy $\varepsilon$ using $\widetilde{O}(σ/\varepsilon)$ oracle queries, compared with $\widetilde{O}(σ^2/\varepsilon^2)$ samples for classical estimation. We study how this reduction in query complexity translates into regret bounds for sparse linear bandits. Our algorithms use QME-based group tests to locate nonzero coordinates over successive phases while continually refining the current action to keep regret small. This yields expected regret that grows polylogarithmically in the horizon $T$. On $[-1,1]^d$, the regret is $\widetilde{O}((s^2σ+s\|θ\|_1)\log(2d) \mathrm{polylog} T)$, with polylogarithmic dependence on dimension at fixed sparsity and signal norm. On the Euclidean unit ball, the regret is $\widetilde{O}((s\sqrt{d} σ+s\|θ\|_2\log(2d)) \mathrm{polylog} T)$, sublinear in dimension under the same convention. Our staged-oracle lower bounds establish near-optimal dimension dependence in the regimes considered. Numerical simulations on both action sets show regret trends consistent with our theoretical analysis.

## Summary (pipeline, original wording)

- **Problem:** We study sparse linear bandits with an unknown $s$-sparse parameter $θ\in\mathbb{R}^d$ under quantum reward access, where the learner queries actions through oracles that encode reward distributions.
- **Method:** For rewards with variance at most $σ^2$, quantum mean estimation (QME) estimates a reward mean to accuracy $\varepsilon$ using $\widetilde{O}(σ/\varepsilon)$ oracle queries, compared with $\widetilde{O}(σ^2/\varepsilon^2)$ samples for classical estimation.
- **Key result:** For rewards with variance at most $σ^2$, quantum mean estimation (QME) estimates a reward mean to accuracy $\varepsilon$ using $\widetilde{O}(σ/\varepsilon)$ oracle queries, compared with $\widetilde{O}(σ^2/\varepsilon^2)$ samples for classical estimation.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $-sparse parameter$; $σ^2$; $\varepsilon$
- **Source:** https://arxiv.org/abs/2612.37509v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We study sparse linear bandits with an unknown $s$-sparse parameter $θ\in\mathbb{R}^d$ under quantum reward access, where the learner queries actions through oracles that encode reward distributions.; We study how this reduction in query complexity translates into regret bounds for sparse linear bandits.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
