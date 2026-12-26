# Predicting Anomaly Scores, Not Signals: Anomaly Future Score for Multivariate Time Series Anomaly Prediction

- Paper: [2612.40842](https://arxiv.org/abs/2612.40842v1)
- Authors: Julián Luengo, Alberto D. Cencillo, Leonardo Concepción, Isaac Triguero
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #19 · Score: 0.3768
- Topics: EEG/fMRI Analysis

## Abstract

Time series anomaly prediction estimates, from the recent history of a multivariate signal, how likely each future step is to be anomalous. Most unsupervised methods forecast the future values of the signal and derive the risk from them, without measuring whether the system is already behaving abnormally. However, in the benchmarks used to compare them, most anomalous steps belong to an anomaly that has already started, and no method has been compared with holding the current score of a detector. In this work, we present the Anomaly Future Score (AFS), which predicts the future anomaly score directly. AFS adds the forecast scores of two state detectors fitted to the training data and the score expected from a forecasting detector, without labels or synthetic anomalies. On fifteen datasets, AFS obtains the best average rank among twelve methods in VUS-ROC and point-wise AUC-ROC. Adding the expected forecasting score to the standardised held score of five other detectors brings them to the level of AFS. We also find that held-score baselines outperform earlier predictors on average but degrade faster than AFS as the horizon grows, and that anomalies starting after a normal history are predicted close to chance by every method.

## Summary (pipeline, original wording)

- **Problem:** However, in the benchmarks used to compare them, most anomalous steps belong to an anomaly that has already started, and no method has been compared with holding the current score of a detector.
- **Method:** In this work, we present the Anomaly Future Score (AFS), which predicts the future anomaly score directly.
- **Key result:** We also find that held-score baselines outperform earlier predictors on average but degrade faster than AFS as the horizon grows, and that anomalies starting after a normal history are predicted close to chance by every method.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, in the benchmarks used to compare them, most anomalous steps belong to an anomaly that has already started, and no method has been compared with holding the current score of a detector.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.40842v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: benchmark, fast, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Time series anomaly prediction estimates, from the recent history of a multivariate signal, how likely each future step is to be anomalous.; However, in the benchmarks used to compare them, most anomalous steps belong to an anomaly that has already started, and no method has been compared with holding the current score of a detector.; In this work, we present the Anomaly Future Score (AFS), which predicts the future anomaly score directly.; We also find that held-score baselines outperform earlier predictors on average but degrade faster than AFS as the horizon grows, and that anomalies starting after a normal history are predicted close to chance by every 
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
