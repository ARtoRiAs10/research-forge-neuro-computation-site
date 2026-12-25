# Improving Plasticity in Continual Reinforcement Learning via Orthogonal Equivalence Transformation

- Paper: [2612.41191](https://arxiv.org/abs/2612.41191v1)
- Authors: Guodong Zheng, Qiyang Zhou, Enneng Yang, Sijie Yang, Yihan Chen, Yan Sun, Peng Wang, Xiaochun Cao, Li Shen
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

In continual reinforcement learning (CRL), an agent's ability to learn new tasks can gradually decline as training progresses, a phenomenon known as loss of plasticity. Recent studies have explored orthogonal regularization to mitigate this decline. However, our analysis of several such methods reveals a trade-off between enforcing orthogonality in the weight matrices and adapting to new tasks. We also find that (1) regularization can preserve plasticity even when the target singular values come from a randomly initialized matrix and (2) keeping update magnitudes consistent across hidden layers can improve performance. Motivated by these observations, we propose COET, a framework for CRL based on orthogonal equivalence transformations. Concretely, COET applies orthogonal transformations to both sides of each hidden weight matrix, preserving its initial singular values without adding a spectral penalty to the task loss. We construct these transformations using the exponential map, the Cayley transform, or the polar retraction. To reduce computational cost, we present efficient approximations to all three maps and derive their local error bounds under a common budget of matrix multiplications. We also incorporate a consistent update rule that to keep weight updates comparable in magnitude. Finally, we conduct experiments on MetaWorld, the DeepMind Control Suite, and Procgen to evaluate COET's ability to preserve plasticity.

## Summary (pipeline, original wording)

_No summary generated._
