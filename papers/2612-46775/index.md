# Tabular Foundation Models for Regression: A Statistical Analysis of Comparative Prediction Risk

- Paper: [2612.46775](https://arxiv.org/abs/2612.46775v1)
- Authors: Jin Su, Jian Huang
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Tabular foundation models based on in-context learning are pretrained across tasks and take an observed sample as context to predict at new query points without parameter updates. Their competitive performance in recent benchmarks raises the question of when such pretrained predictors achieve smaller prediction risk than conventional regression estimators. Focusing on prior-data fitted networks, we compare their mean squared prediction error, averaged over deployment tasks, with that of both specific estimators and entire competing function classes. This comparison centers on the deployment posterior predictive mean, contrasting a competitor's approximation and estimation errors with the pretrained predictor's implementation error and prior-mismatch error. In Gaussian linear, Gaussian process, and smooth nonparametric regression, we characterize when pretrained predictors outperform specific estimators, establish approximation lower bounds for restricted function classes, and derive finite-pretraining conditions for uniformly smaller risk. Across these three settings, numerical studies show that the relative performance of pretrained models and conventional estimators varies with context size. Experiments with matched and misspecified priors illustrate how implementation error and prior mismatch affect prediction risk.

## Summary (pipeline, original wording)

_No summary generated._
