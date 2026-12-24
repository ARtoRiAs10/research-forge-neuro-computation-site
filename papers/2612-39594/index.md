# Asynchronous RL Done Right: Balance the Nodes Before Bounding Staleness

- Paper: [2612.39594](https://arxiv.org/abs/2612.39594v1)
- Authors: Kazuki Fujii, Hayate Iso, Yueying Li, Pavani Majety, Pantea Zardoshti, Zichao Yue, Shreya Gupta, Rahul Raman, Akash Mehra, Parth Mannan, Terry Kong, Jon Barker, Vitaly Kurin, Jorge Albericio Latorre, Preyesh Dalmia, Jonathan Raiman, Saurabh Mishra, Ashwath Aithal, Mohammad Shoeybi, Bita Darvish Rouhani
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Disaggregated asynchronous RL (Async RL) assigns training and rollout to dedicated GPU nodes to reduce GPU idle time in LLM post-training. How stale data affects stability remains unclear. Prior work focuses on upper bounds such as maximum weight staleness ($W_{\max}$), but staleness depends on how the train:rollout node ratio balances trainer consumption and rollout generation. We formalize how the node ratio shifts execution between train-bound and rollout-bound regimes and determines step time and staleness via a steady-state queueing relation, validating this analysis across 59 reasoning RL runs (Qwen3-4B, Qwen3-30B-A3B) and multi-turn agentic RL. Once rollout regeneration no longer limits batch supply, relaxing $W_{\max}$ yields no throughput gain in either regime and increases staleness in the train-bound regime, while overly tight $W_{\max}$ settings discard completed rollouts. In reasoning RL, balancing the node ratio over a train-bound allocation improves steady-state update throughput by $1.80$--$2.15\times$, reduces 300-step wall-clock time by $1.70$--$2.11\times$, and accelerates time to target AIME accuracy by $1.47$--$2.24\times$ at comparable or higher final accuracy, with staleness near 2--3 on the rollout-bound side of the balance point. Across all 59 runs, all eight collapses occur under train-bound allocations above staleness 15. Sample-level loss maintains stability at higher staleness than token-level loss, and train--rollout log-probability mismatch normalized by each run's early-step mean anticipates all eight observed collapses before training reward declines. Multi-turn agentic RL exhibits the same bottleneck and queueing behavior, where higher in-flight concurrency raises empty-buffer staleness. We recommend balancing the node ratio first, then setting $W_{\max}$ as an upper bound on staleness.

## Summary (pipeline, original wording)

_No summary generated._
