# GraphSim: A Library for GNN-based Rigid-Body Physics Prediction

- Paper: [2612.49119](https://arxiv.org/abs/2612.49119v1)
- Authors: Zongyao Yi, Joachim Hertzberg, Martin Atzmueller
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Graph neural network (GNN) simulators predict the motion of rigid objects in contact by encoding a scene as a graph of interacting mesh or object nodes and processing it with message passing. This encode-process-decode pipeline is shared by several published methods, but only as separate codebases, if publicly available at all, which makes them hard to compare and benchmark. We present GraphSim, a PyTorch library in which these GNN models share one common pipeline with interchangeable graph building methods and decoding specifications. The models can therefore be directly compared and serve as baselines for new methods. Furthermore, the pipeline is designed for batched simulation in practical robotics use cases, such as sampling-based MPC and filtering. GraphSim currently supports two types of scenarios: colliding rigid objects under gravity and robotic contact-rich manipulation. For the rigid-fall scenario, we adapt the Kubric MOVi dataset generator for training and develop a physical plausibility probe suite for evaluation, extending the evaluation metrics beyond trajectory-level accuracy. To demonstrate its application on robotic manipulation, GraphSim integrates the simulation pipeline with an MPC agent and a particle filter for control and state estimation in a peg insertion task. Code and datasets are publicly available as open source.

## Summary (pipeline, original wording)

_No summary generated._
