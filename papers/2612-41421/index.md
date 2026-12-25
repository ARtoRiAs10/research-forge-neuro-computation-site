# Learning to Trade Efficiently with Financial World Models

- Paper: [2612.41421](https://arxiv.org/abs/2612.41421v1)
- Authors: Humzah Merchant, Bradford Levy, Randall Balestriero
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Given a fixed compute budget, can learning to predict the world outperform directly learning to act in it? We investigate this question in financial markets, where decision-making decomposes into predicting market outcomes and optimizing a portfolio given that knowledge. Despite known downstream objectives and readily available supervision, the signal-to-noise ratio is exceptionally low. We derive an optimal compute allocation between task-agnostic predictive learning and task-specific policy learning under a local gradient-estimation criterion, showing that the separation can be computationally advantageous even without improving the signal-to-noise ratio of the task-specific objective. We introduce LeJEPA-WM, a financial world model that autoregressively predicts pretrained, frozen market representations, and subsequently train a lightweight policy head to maximize portfolio Sharpe ratio net of transaction costs. Across ten years of backtesting with a robust transaction cost model, our approach achieves higher out-of-sample Sharpe ratios than both direct supervision and a return-prediction baseline at a fraction of their training compute at their largest evaluated compute budgets.

## Summary (pipeline, original wording)

_No summary generated._
