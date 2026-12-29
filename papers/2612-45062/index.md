# ReAscent: Recursive Self-Improvement Beyond Reinforcement Learning Plateaus

- Paper: [2612.45062](https://arxiv.org/abs/2612.45062v1)
- Authors: Guanyu Wang, Xu Chu
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Recursive self-improvement (RSI) methods based on iterative weight updates typically construct training signals from the previous generation's problem-solving experience and rely primarily on reinforcement learning (RL) to update the language model's weights. During RL, however, gradient interference across problems causes the model to forget some solutions as it learns others. Performance plateaus when forgetting offsets the gains from learning new solutions. We introduce ReAscent, an RSI method that uses distillation to reduce forgetting during subsequent RL. In each round, we initialize the student with the weights of the original model. Through on-policy distillation (OPD), the student inherits its predecessor's strategies and closely matches its performance while returning to a learning state in which the acquisition rate exceeds the forgetting rate. The student then explores new solutions independently using Group Relative Policy Optimization (GRPO) and becomes the teacher for the next round. Experiments on mathematical reasoning, code generation, and question answering show that ReAscent surpasses the performance plateau of a single RL run and yields further gains over multiple rounds without additional training data or a larger model.

## Summary (pipeline, original wording)

_No summary generated._
