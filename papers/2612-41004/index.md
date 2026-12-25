# Efficient Filtering and Selection of Text-to-Image Diffusion Outputs with Conformal Guarantees

- Paper: [2612.41004](https://arxiv.org/abs/2612.41004v1)
- Authors: Yahav Cohen, Tom Tirer
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Text-to-image (T2I) diffusion and flow models spend substantial computation completing generations that may subsequently be rejected based on their quality. Early quality prediction can reduce this waste, but prediction accuracy alone provides no statistical guarantees on the quality of the retained outputs. In this paper, we propose an approach for efficient filtering and seed selection with statistical guarantees. We learn to predict a final-image quality metric from an early estimate of the clean image, using a single predictor per generative model and evaluation metric that can be reused across different tasks and user-specified reliability levels. Specifically, we develop two complementary calibration procedures: (i) a learn-then-test approach for filtering generations across prompts with 'bad-among-kept' rate control, and (ii) a conformal risk control approach for selecting seeds per prompt with guaranteed coverage of a top-scoring seed. We evaluate our approach on four different T2I models and three different quality metrics. For filtering, our approach substantially reduces the time required to obtain a large set of top-quartile images compared to conventional post-generation evaluation. For seed selection, our simple metric-prediction approach outperforms dedicated early-selection methods, while conformal calibration additionally provides statistical guarantees. Our results demonstrate that early quality prediction combined with statistical calibration enables reliable, flexible, and computationally efficient T2I generation.

## Summary (pipeline, original wording)

_No summary generated._
