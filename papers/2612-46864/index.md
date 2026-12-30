# Before Words: Path Signatures for Pre-Generation Error Prediction in Language Models

- Paper: [2612.46864](https://arxiv.org/abs/2612.46864v1)
- Authors: Muhammad Saif, Saad Bin Ather, Ali Hassan Khan, Maryam Bashir, Hajra Waheed
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Predicting errors before a language model generates an answer could help determine when to retrieve supporting evidence or defer a response. We introduce Before Words, a probe that estimates the risk of an incorrect answer from a single forward pass over the prompt. The way a model's internal representations change across layers may provide early indications of an incorrect answer. We follow the hidden state of the final prompt token through successive transformer layers and represent the sequence of updates as a path. Using path signatures, we capture interactions between changes that occur at different stages of this path. A small classifier then uses these features to predict answer correctness. Across three language models and three closed-book question answering datasets, Before Words achieves higher mean test AUROC than the strongest of four baselines in all nine settings, with an average gain of 0.0124. Our analysis shows that the path through the layers carries predictive information beyond its endpoint, suggesting that the evolution of internal representations is useful for anticipating errors before generation.

## Summary (pipeline, original wording)

_No summary generated._
