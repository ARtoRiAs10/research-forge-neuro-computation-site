# QMimic: Simple and Fast Humanoid Motion Tracking with Model-Free Off-Policy Reinforcement Learning

- Paper: [2612.49114](https://arxiv.org/abs/2612.49114v1)
- Authors: Thomas Bi, Carmelo Sferrazza, Raffaello D'Andrea
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A single policy that tracks more than 100,000 humanoid motions can now be trained within minutes on a single GPU. Most existing methods do so by backpropagating through a learned world model or a differentiable simulator. In this report, we show that model-free off-policy reinforcement learning can do the same without a world model or simulator gradients. We present QMimic, which scales up HE-FastSAC, a recent off-policy method, and uses a simplified motion sampler. On the 129,514 motions of BONES-SEED, QMimic learns to track every motion with a simulated Unitree G1 in 10 minutes on one RTX 5090 GPU. Its accuracy is on par with that of MimicNow, a recent world-model-based method.

## Summary (pipeline, original wording)

_No summary generated._
