# TickSSM 4: Bounded-Drive Oscillatory State Space Models for Full Limit Order Book Microstructure Forecasting

- Paper: [2612.47039](https://arxiv.org/abs/2612.47039v1)
- Authors: Anubhav Pandey
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #42 · Score: 0.3699
- Topics: Computational Neuroscience Models

## Abstract

Trade-only continuous-time state space models (SSMs) offer O(1) streaming memory on irregular financial streams but miss multi-level limit order book (LOB) liquidity, oscillatory order-flow dynamics, bounded unseen-asset stability, and spread-crossing execution realism. We introduce TickSSM 4, a compact L2+trade model family (Nano 178.6K, Micro 389.0K, and Base 1.43M requiring 11.4 to 72.0 KB of O(1) FP32 state), built around four components: a scale-invariant 10-level L2 + book-delta (ΔB_t) spatial encoder; a Bounded-Drive Oscillatory ZOH block pairing real exponential and 2x2 damped rotary complex modes under a convex tanh drive that provably guarantees |s_t^{(r)}| <= 1 and ||z_t^{(c)}||_2 <= \sqrt{2} (cutting unseen-asset peak state norm 10.1x from 9.63 to 0.96); a residual hybrid GRU with exact Log-HAR anchoring; and an execution-aware multi-horizon head accelerated by fused FP32 Triton kernels (21x to 52x faster than PyTorch loops, 0.00 carry error). On 3.53M Near-OOT events (Jun 2025, unseen DOGE/XRP), all three tiers beat HAR-L2, 74-feature LightGBM-L2 (+670.8 bps), Ridge-L2, frozen 3.54M TickSSM 3 (-554.7 bps), and matched DeepLOB-GRU (+782.0 bps) on 60s net-of-spread PnL, reaching +1,015.0 bps (Base) and +992.1 bps (Nano INT8). Under 4 to 6 month Far-OOT stress (8.37M events, unseen SUI/AVAX), every baseline turns negative (-398 to -813 bps) while TickSSM 4 Base INT8 stays profitable (+344.4 bps, QLIKE 0.210). On 21-month OOT 60-day SUIUSDT, Base achieves +0.816 pooled VolIC and 0.346 QLIKE (3.42x lower than TickSSM 3).

## Summary (pipeline, original wording)

- **Problem:** Trade-only continuous-time state space models (SSMs) offer O(1) streaming memory on irregular financial streams but miss multi-level limit order book (LOB) liquidity, oscillatory order-flow dynamics, bounded unseen-asset stability, and spread-crossing execution realism.
- **Method:** We introduce TickSSM 4, a compact L2+trade model family (Nano 178.6K, Micro 389.0K, and Base 1.43M requiring 11.4 to 72.0 KB of O(1) FP32 state), built around four components: a scale-invariant 10-level L2 + book-delta (ΔB_t) spatial encoder; a Bounded-Drive Oscillatory ZOH block pairing real exponential and 2x2 damped rotary complex modes under a convex tanh drive that provably guarantees |s_t^{(r)}| <= 1 and ||z_t^{(c)}||_2 <= \sqrt{2} (cutting unseen-asset peak state norm 10.1x from 9.63 to 0.96); a residual hybrid GRU with exact Log-HAR anchoring; and an execution-aware multi-horizon head 
- **Key result:** Trade-only continuous-time state space models (SSMs) offer O(1) streaming memory on irregular financial streams but miss multi-level limit order book (LOB) liquidity, oscillatory order-flow dynamics, bounded unseen-asset stability, and spread-crossing execution realism.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.47039v1
- **Key numbers:**
  - 178.6 reported value (K) — We introduce TickSSM 4, a compact L2+trade model family (Nano 178.6K, Micro 389.0K, and Base 1.43M requiring 11.4 to 72.0 KB of O(1) FP32 state), built around four components: a scale-invariant 10-lev (source: https://arxiv.org/abs/2612.47039v1)
  - 389.0 reported value (K) — We introduce TickSSM 4, a compact L2+trade model family (Nano 178.6K, Micro 389.0K, and Base 1.43M requiring 11.4 to 72.0 KB of O(1) FP32 state), built around four components: a scale-invariant 10-lev (source: https://arxiv.org/abs/2612.47039v1)
  - 1.43 reported value (M) — We introduce TickSSM 4, a compact L2+trade model family (Nano 178.6K, Micro 389.0K, and Base 1.43M requiring 11.4 to 72.0 KB of O(1) FP32 state), built around four components: a scale-invariant 10-lev (source: https://arxiv.org/abs/2612.47039v1)
  - 11.4 reported value — We introduce TickSSM 4, a compact L2+trade model family (Nano 178.6K, Micro 389.0K, and Base 1.43M requiring 11.4 to 72.0 KB of O(1) FP32 state), built around four components: a scale-invariant 10-lev (source: https://arxiv.org/abs/2612.47039v1)
  - 72.0 reported value — We introduce TickSSM 4, a compact L2+trade model family (Nano 178.6K, Micro 389.0K, and Base 1.43M requiring 11.4 to 72.0 KB of O(1) FP32 state), built around four components: a scale-invariant 10-lev (source: https://arxiv.org/abs/2612.47039v1)
  - 10 reported value — We introduce TickSSM 4, a compact L2+trade model family (Nano 178.6K, Micro 389.0K, and Base 1.43M requiring 11.4 to 72.0 KB of O(1) FP32 state), built around four components: a scale-invariant 10-lev (source: https://arxiv.org/abs/2612.47039v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce TickSSM 4, a compact L2+trade model family (Nano 178.6K, Micro 389.0K, and Base 1.43M requiring 11.4 to 72.0 KB of O(1) FP32 state), built around four components: a scale-invariant 10-level L2 + book-delta (
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
