# TreeChunk: Memory-Efficient Prefix-Tree Training via Chunked Backpropagation

- Paper: [2612.35191](https://arxiv.org/abs/2612.35191v1)
- Authors: Jiarui Zhang
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Agentic reinforcement learning (RL) and multi-turn rollout workloads generate batches of trajectories that share long prefixes, naturally forming prefix trees. While recent tree-attention kernels already achieve FlashAttention-level hardware utilization in both forward and backward passes, training directly on a full prefix tree still exceeds GPU memory because activations scale with the total unique tokens in the tree. To address this memory bottleneck with small, controllable overhead, we introduce TreeChunk, which generalizes chunked backpropagation to prefix trees and pairs it with a memory-aware dynamic programming (DP) planner. TreeChunk schedules variable-length DFS-ordered spans in reverse order, building shared ancestor KV caches once and releasing each branch's activations immediately after its gradients finish. Across real agentic RL rollout trees and four Qwen3 model scales (0.6B to 8B) under a unified GPU memory budget, TreeChunk achieves 7.76x-9.19x training speedup over dense sequence packing, 1.06x-1.24x over SplitTree, and 1.12x-1.35x over AReaL-DTA (Adaptive B), while incurring only 0.7%-1.9% extra prefix-forward time overhead.

## Summary (pipeline, original wording)

_No summary generated._
