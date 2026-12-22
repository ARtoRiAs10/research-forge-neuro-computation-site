# Pick Two: Soundness, Depth, and Contraction in Learned Hamilton-Jacobi Safety Values

- Paper: [2612.35355](https://arxiv.org/abs/2612.35355v1)
- Authors: Sebastian Theiler, Yiannis Kantaros
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #47 · Score: 0.2838
- Topics: EEG/fMRI Analysis

## Abstract

Learned Hamilton-Jacobi (HJ) safety values are increasingly used as safety filters for autonomous systems. To learn these safety values via temporal differences, the safety backup is discounted. We show that discounting these backups forces a trade-off between falsely certifying states that fail in the distant future and being zero on every certified state, thus lacking a gradient to steer a safety filter. Further, we represent most safety values as the least solutions of the same inequality, the discounted safety Bellman inequality, and show they differ only in a running payoff. This payoff is collected in an optimal stopping problem when the episode ends before inspection, and its sign gives conditions for the safety value to be sound, complete, or have depth on the safe set. We also show that for any value that is the fixed point of a stationary $γ$-contraction, two states whose trajectories have identical safety margins for $T$ steps can be separated by more than $δ$ only if $T \ln(1/γ) < \ln(R/δ)$, where $R$ bounds the range of the values. We formalize our results as a trilemma: a value can have at most two of soundness on every system, depth on the safe set, and a stationary contractive backup. We interpret existing methods through the trilemma by identifying the property each loses or how it can circumvent the trilemma by dropping a hypothesis.

## Summary (pipeline, original wording)

- **Problem:** This payoff is collected in an optimal stopping problem when the episode ends before inspection, and its sign gives conditions for the safety value to be sound, complete, or have depth on the safe set.
- **Method:** We show that discounting these backups forces a trade-off between falsely certifying states that fail in the distant future and being zero on every certified state, thus lacking a gradient to steer a safety filter.
- **Key result:** We also show that for any value that is the fixed point of a stationary $γ$-contraction, two states whose trajectories have identical safety margins for $T$ steps can be separated by more than $δ$ only if $T \ln(1/γ) < \ln(R/δ)$, where $R$ bounds the range of the values.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** We show that discounting these backups forces a trade-off between falsely certifying states that fail in the distant future and being zero on every certified state, thus lacking a gradient to steer a safety filter.
- **Datasets:** none
- **Equations (LaTeX):** $-contraction, two states whose trajectories have identical safety margins for$; $steps can be separated by more than$; $only if$
- **Source:** https://arxiv.org/abs/2612.35355v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We show that discounting these backups forces a trade-off between falsely certifying states that fail in the distant future and being zero on every certified state, thus lacking a gradient to steer a safety filter.; Further, we represent most safety values as the least solutions of the same inequality, the discounted safety Bellman inequality, and show they differ only in a running payoff.; We also show that for any value that is the fixed point of a stationary $γ$-contraction, two states whose trajectories have identical safety margins for $T$ steps can be separated by more than $δ$ only if $T \ln(1/γ) < \; We formalize our results as a trilemma: a value can have at most two of soundness on every system, depth on the safe set, and a stationary contractive backup.; We interpret existing methods through the trilemma by identifying the property each loses or how it can circumvent the trilemma by dropping a hypothesis.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
