# DyCauStock: Joint Causal Structure Discovery and Evolution Modeling for Stock Movement Prediction

- Paper: [2612.50828](https://arxiv.org/abs/2612.50828v1)
- Authors: Yong Zhang, Xinxiao Wu, Yunde Jia, Che Sun
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Stock movement prediction remains challenging due to the difficulty of identifying meaningful inter-stock dependencies and their inherently dynamic and non-stationary nature. Existing relation-aware methods commonly construct inter-stock relational structures using predefined relations, pairwise correlations, or higher-order associations. However, these approaches may introduce redundant or spurious connections and inadequately capture the temporal evolution of directional inter-stock dependencies. To address these limitations, we propose DyCauStock, a novel framework for joint causal structure discovery and evolution modeling in stock movement prediction. Specifically, a local joint causal discovery module is developed to identify contemporaneous and lag-dependent causal dependencies among stocks, thereby constructing more informative inter-stock structures while suppressing redundant associations. Furthermore, a text-conditioned causal evolution mechanism is introduced to model the temporal evolution of causal structures, leveraging financial documents as contextual signals to guide structural updates under changing market conditions. Moreover, a prospective causal inference module estimates future causal structures from historical causal states and available market information, providing prediction-horizon-aligned relational representations for stock movement forecasting. Finally, the inferred causal structures are integrated with multimodal stock representations to predict future stock movements. Extensive experiments on three real-world stock datasets demonstrate the effectiveness of the proposed framework, with DyCauStock consistently outperforming state-of-the-art baselines in stock movement prediction.

## Summary (pipeline, original wording)

_No summary generated._
