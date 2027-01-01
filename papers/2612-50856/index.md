# Multi-Turn Hierarchical Policies with Consensus Distillation for Dense Video Captioning

- Paper: [2612.50856](https://arxiv.org/abs/2612.50856v1)
- Authors: Vivienne Huiling Wang, Tinghuai Wang, Joni Pajarinen
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Dense video captioning requires deciding which events to describe, when they occur, and how to describe them. A sequence-level reward gives little guidance on which decisions to reinforce. We present HiCoD, a hierarchy in which a planner specifies each step as a language subgoal and an executor locates and describes it. To train both policies, we develop a multi-turn hierarchical reinforcement learning algorithm that estimates how each subgoal, interval, and caption changes the expected final score. Even a high-scoring rollout can miss steps that others capture. We propose cross-level consensus distillation, in which agreement among the executor's predictions across rollouts guides which steps enter the plan. The resulting sequence of subgoals and timestamped captions trains both policies. On YouCook2 and ViTT, HiCoD surpasses existing methods in captioning and localization with two backbones.

## Summary (pipeline, original wording)

_No summary generated._
