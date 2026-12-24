# Marginal Optimization Value of Evidence for Constrained Allocation

- Paper: [2612.39396](https://arxiv.org/abs/2612.39396v1)
- Authors: Hengguan Huang, Yixuan Zhang, Yang Song, Jingqi Sun, Samir Bhatt
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Allocating limited resources under incomplete information requires choosing which evidence to acquire before choosing an allocation. Yet reducing uncertainty need not resolve which feasible allocation is preferable. We introduce Marginal Optimization Value of Evidence (MOVE), an acquisition rule that targets uncertainty in utility differences between feasible allocations. MOVE pairs predicted covariance reduction with the sensitivity of an entropy-smoothed allocation value, so that constraints shape which observations are useful. We establish an exact allocation-contrast interpretation and connect the implemented score to reoptimization value through explicit virtual-update and prediction-error terms, without assuming that the learned model is a coherent posterior. A masked-evidence model supplies query estimates, and an exact discrete solver returns the final allocation. In an end-to-end comparison across 96 held-out allocation instances spanning 32 county subsets and three objectives, MOVE achieves higher overall utility than all evaluated baselines with the same query budget.

## Summary (pipeline, original wording)

_No summary generated._
