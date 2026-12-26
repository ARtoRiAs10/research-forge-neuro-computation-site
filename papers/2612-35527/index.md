# StrideKV: Accelerating Batched Long-Context Decoding via Periodic Reuse of Retrieved KV Cache

- Paper: [2612.35527](https://arxiv.org/abs/2612.35527v1)
- Authors: Bin Xiao, Yuanhao Guo, Li Yuan, Yonghong Tian, Weihao Yu
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #23 · Score: 0.3743
- Topics: Neural Coding, Brain-Computer Interfaces

## Abstract

Query-aware KV cache retrieval enables long-context inference by keeping the full KV cache in CPU memory and maintaining a small GPU-resident working set per query, yet repeated selection and loading can dominate decoding time--up to 77.1% of the critical path at 60K context. We study how often retrieval is needed in synchronous batched decoding. Adaptive reuse reuses a working set and triggers a correction only when the query shifts substantially, but faces two bottlenecks in large batches of distinct requests: (1) unaligned per-request corrections amplify batch-level correction rates sharply with batch size (13.98% to 83.50% from B=1 to B=32 at 15K in a ShadowKV-based adaptive port, and 15.87% to 88.97% at 60K in FreeKV); and (2) in FreeKV, speculative recall overlap with computation collapses from 71.50% (B=1) to 3.60% (B=32), exposing 96.40% of recall on the critical path. Meanwhile, adjacent queries select largely overlapping tokens, and retrieving every other step matches per-step top-1 predictions on 99.4% of decoding steps. We introduce StrideKV, which retrieves KV entries once every s steps on a fixed schedule shared across the batch. Retrieval steps select entries using the current query, while intervening steps reuse the GPU-resident working set across all requests simultaneously, eliminating selection, CPU-to-GPU transfer, and synchronization stalls. Across four models on 128K RULER and LongBench v2, StrideKV (s=2) matches ShadowKV accuracy closely (within 0.60 points on average on RULER and 0.34 points on LongBench v2), while improving A100 decoding throughput by 34.4-66.0% over ShadowKV across 60K-244K contexts and outperforming same-backend adaptations of LServe, TokenSelect, RefreshKV, and FreeKV by 4.5-26.2x at 60K (B=48).

## Summary (pipeline, original wording)

- **Problem:** We study how often retrieval is needed in synchronous batched decoding.
- **Method:** We introduce StrideKV, which retrieves KV entries once every s steps on a fixed schedule shared across the batch.
- **Key result:** Query-aware KV cache retrieval enables long-context inference by keeping the full KV cache in CPU memory and maintaining a small GPU-resident working set per query, yet repeated selection and loading can dominate decoding time--up to 77.1% of the critical path at 60K context.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35527v1
- **Key numbers:**
  - 77.1 reported value (%) — Query-aware KV cache retrieval enables long-context inference by keeping the full KV cache in CPU memory and maintaining a small GPU-resident working set per query, yet repeated selection and loading  (source: https://arxiv.org/abs/2612.35527v1)
  - 60 reported value (K) — Query-aware KV cache retrieval enables long-context inference by keeping the full KV cache in CPU memory and maintaining a small GPU-resident working set per query, yet repeated selection and loading  (source: https://arxiv.org/abs/2612.35527v1)
  - 13.98 reported value (%) — Adaptive reuse reuses a working set and triggers a correction only when the query shifts substantially, but faces two bottlenecks in large batches of distinct requests: (1) unaligned per-request corre (source: https://arxiv.org/abs/2612.35527v1)
  - 83.5 reported value (%) — Adaptive reuse reuses a working set and triggers a correction only when the query shifts substantially, but faces two bottlenecks in large batches of distinct requests: (1) unaligned per-request corre (source: https://arxiv.org/abs/2612.35527v1)
  - 32 reported value — Adaptive reuse reuses a working set and triggers a correction only when the query shifts substantially, but faces two bottlenecks in large batches of distinct requests: (1) unaligned per-request corre (source: https://arxiv.org/abs/2612.35527v1)
  - 15 reported value (K) — Adaptive reuse reuses a working set and triggers a correction only when the query shifts substantially, but faces two bottlenecks in large batches of distinct requests: (1) unaligned per-request corre (source: https://arxiv.org/abs/2612.35527v1)

## Buildability

- Method family: lif_hh_simulator
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: prediction
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Query-aware KV cache retrieval enables long-context inference by keeping the full KV cache in CPU memory and maintaining a small GPU-resident working set per query, yet repeated selection and loading can dominate decodin; We study how often retrieval is needed in synchronous batched decoding.; Meanwhile, adjacent queries select largely overlapping tokens, and retrieving every other step matches per-step top-1 predictions on 99.4% of decoding steps.; We introduce StrideKV, which retrieves KV entries once every s steps on a fixed schedule shared across the batch.; Retrieval steps select entries using the current query, while intervening steps reuse the GPU-resident working set across all requests simultaneously, eliminating selection, CPU-to-GPU transfer, and synchronization stall; Across four models on 128K RULER and LongBench v2, StrideKV (s=2) matches ShadowKV accuracy closely (within 0.60 points on average on RULER and 0.34 points on LongBench v2), while improving A100 decoding throughput by 34
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
