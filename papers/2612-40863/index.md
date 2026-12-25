# CISE: Time Series Anomaly Detection as Constrained Initial State Estimation

- Paper: [2612.40863](https://arxiv.org/abs/2612.40863v1)
- Authors: Demao Zhao
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A central problem in time series anomaly detection is how to define an anomaly. Existing methods typically define anomalies as deviations from normal behavioral patterns via trajectory distances, prediction errors, or reconstruction errors; however, normal trajectories often differ substantially across runs, whereas anomalous trajectories may still incur small reconstruction errors. We observe that trajectories of the same system under varying initial states and operating regimes differ in waveform yet obey shared dynamical laws. Based on this observation, we propose CISE (Constrained Initial State Estimation), an unsupervised anomaly detection method that tests whether a single initial state satisfying normal state constraints can simultaneously explain an entire observation window under shared dynamics. Geometrically, we orthogonally decompose the trajectory fitting residual into exterior and interior subspace components measuring departures from shared dynamics and violations of normal state constraints. Local affine approximation of the normal state manifold from finite historical observations reduces estimation to closed-form ridge regression on a CPU without model pretraining or gradient iterations. Under a unified trajectory representation, CISE supports both offline anomaly localization and online detection, achieving strong accuracy and cross-entity generalization across 350 univariate and 180 multivariate time series in TSB-AD.

## Summary (pipeline, original wording)

_No summary generated._
