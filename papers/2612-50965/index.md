# Tangra: Adaptive Bidirectional Activation Compression for Attention-FFN Disaggregated MoE Serving

- Paper: [2612.50965](https://arxiv.org/abs/2612.50965v1)
- Authors: Johnson Umeike, Lindsey Song, Shubh Sharma, Bahar Asgari
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #21 · Score: 0.3891
- Topics: Brain-Computer Interfaces, Neural Coding

## Abstract

Attention-FFN disaggregation (AFD) serves mixture-of-experts (MoE) models by partitioning attention and feed-forward network (FFN) execution onto separate GPU pools. In every MoE layer, activations traverse the network to the FFN pool, and expert outputs return. Most prior activation-compression schemes either compress only the forward path or enforce a single static precision. Both approaches forfeit latency savings for two reasons: first, the forward and return directions exhibit asymmetric tolerance to quantization error; second, boundary payload sizes fluctuate by up to 32$\times$ between decode-only steps and mixed steps. We present Tangra, an AFD serving system that dynamically selects boundary precision per direction and per serving step. Tangra comprises Riptide, a bidirectional boundary codec, and an online, step-bucketed rate controller. Riptide independently configures forward and return precisions, fuses attention-side encoding and decoding into existing residual-addition and RMSNorm kernels, and applies a Hadamard rotation whose inverse is folded into the FFN input weights once at load time, enabling per-step precision switching with no measurable overhead. During serving, the rate controller profiles latency per step bucket and selects precision pairs that minimize latency within a user-specified quality budget. Fixed-precision Riptide reduces median time per output token (TPOT) by up to 2.2$\times$ and increases output-token throughput by up to 2.03$\times$ relative to BF16, with no statistically significant degradation in end-to-end accuracy in most settings. Compared to DeepEP's forward-only FP8 codec, Riptide reduces median TPOT by up to 1.42$\times$ at 8 bits and 1.76$\times$ at 6 bits. On a production conversation trace with DS-MoE-16B, the rate controller stays within 4% of the latency of fixed 6-bit transfers while reducing calibrated quality cost by 7.8$\times$.

## Summary (pipeline, original wording)

- **Problem:** Attention-FFN disaggregation (AFD) serves mixture-of-experts (MoE) models by partitioning attention and feed-forward network (FFN) execution onto separate GPU pools.
- **Method:** We present Tangra, an AFD serving system that dynamically selects boundary precision per direction and per serving step.
- **Key result:** Both approaches forfeit latency savings for two reasons: first, the forward and return directions exhibit asymmetric tolerance to quantization error; second, boundary payload sizes fluctuate by up to 32$\times$ between decode-only steps and mixed steps.
- **Claimed novelty:** Both approaches forfeit latency savings for two reasons: first, the forward and return directions exhibit asymmetric tolerance to quantization error; second, boundary payload sizes fluctuate by up to 32$\times$ between decode-only steps and mixed steps.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Fixed-precision Riptide reduces median time per output token (TPOT) by up to 2.2$\times$ and increases output-token throughput by up to 2.03$\times$ relative to BF16, with no statistically significant degradation in end-to-end accuracy in most settings.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $\times$; $\times$; $\times$
- **Source:** https://arxiv.org/abs/2612.50965v1
- **Key numbers:**
  - 32 reported value — Both approaches forfeit latency savings for two reasons: first, the forward and return directions exhibit asymmetric tolerance to quantization error; second, boundary payload sizes fluctuate by up to  (source: https://arxiv.org/abs/2612.50965v1)
  - 2.2 reported value — Fixed-precision Riptide reduces median time per output token (TPOT) by up to 2.2$\times$ and increases output-token throughput by up to 2.03$\times$ relative to BF16, with no statistically significant (source: https://arxiv.org/abs/2612.50965v1)
  - 2.03 reported value — Fixed-precision Riptide reduces median time per output token (TPOT) by up to 2.2$\times$ and increases output-token throughput by up to 2.03$\times$ relative to BF16, with no statistically significant (source: https://arxiv.org/abs/2612.50965v1)
  - 1.42 reported value — Compared to DeepEP's forward-only FP8 codec, Riptide reduces median TPOT by up to 1.42$\times$ at 8 bits and 1.76$\times$ at 6 bits. (source: https://arxiv.org/abs/2612.50965v1)
  - 1.76 reported value — Compared to DeepEP's forward-only FP8 codec, Riptide reduces median TPOT by up to 1.42$\times$ at 8 bits and 1.76$\times$ at 6 bits. (source: https://arxiv.org/abs/2612.50965v1)
  - 16 reported value (B) — On a production conversation trace with DS-MoE-16B, the rate controller stays within 4% of the latency of fixed 6-bit transfers while reducing calibrated quality cost by 7.8$\times$. (source: https://arxiv.org/abs/2612.50965v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Attention-FFN disaggregation (AFD) serves mixture-of-experts (MoE) models by partitioning attention and feed-forward network (FFN) execution onto separate GPU pools.; Both approaches forfeit latency savings for two reasons: first, the forward and return directions exhibit asymmetric tolerance to quantization error; second, boundary payload sizes fluctuate by up to 32$\times$ between d; We present Tangra, an AFD serving system that dynamically selects boundary precision per direction and per serving step.; Tangra comprises Riptide, a bidirectional boundary codec, and an online, step-bucketed rate controller.; Riptide independently configures forward and return precisions, fuses attention-side encoding and decoding into existing residual-addition and RMSNorm kernels, and applies a Hadamard rotation whose inverse is folded into; During serving, the rate controller profiles latency per step bucket and selects precision pairs that minimize latency within a user-specified quality budget.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
