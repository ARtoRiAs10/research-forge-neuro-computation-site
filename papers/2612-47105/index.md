# EchoCUA: Accelerating Computer-Use Agents with Lossless Speculation on Tokens and Screenshots

- Paper: [2612.47105](https://arxiv.org/abs/2612.47105v1)
- Authors: Xiangru Jian, Zhiang Wu, Lingwei Gu, Wei Pang, Jimmy Lin, Hong Zhang
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Computer-use agents (CUAs) alternate between multimodal LLM calls and post-action waits for the graphical interface to update. Existing CUAs generate repetitive outputs during decoding and rely on fixed post-action delays, making them inefficient and leaving the GPU underutilized. To address these bottlenecks, we introduce EchoCUA, a lossless acceleration system that reuses earlier responses to accelerate decoding and repurposes post-action waits for speculative early inference. During decoding, EchoCUA merges candidate continuations retrieved from earlier responses with those from a lightweight draft model into a speculation tree verified in a single forward pass. After each action, EchoCUA uses adaptive visual stabilization to release screenshots promptly while concurrently prefilling shared context and launching speculative inference on candidate screenshots. Experiments on OSWorld and MobileWorld show that EchoCUA achieves a 1.55x-3.09x decoding speedup and reduces end-to-end task time by 39.7-53.8% over the autoregressive baseline while preserving task success rate.

## Summary (pipeline, original wording)

_No summary generated._
