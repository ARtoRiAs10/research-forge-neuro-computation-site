# How Many Bits Does Intelligence Need? A Three-Term First-Principles Law Connecting Bit-Plane Arithmetic, Fisher Water-Filling, and Decision Flips

- Paper: [2612.40897](https://arxiv.org/abs/2612.40897v1)
- Authors: Keyao Zhang
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #22 · Score: 0.3888
- Topics: Neuromorphic Hardware

## Abstract

Low-bit LLM quantization faces two confounded obstacles: non-associative floating-point accumulation drifts across batch sizes, parallel splits, and hardware, while aggregate accuracy masks 5%--15% per-sample decision flips even when |Delta Acc| < 1 pp. We decouple computation drift from representation loss via associative fixed-point integer accumulation (Q32, KL_compute = 0) over columnar, hole-free Radix-16 INT4 bit-planes, deriving a closed-form Three-Term Master Law for the minimum average bit-width b*(M, eps) bounding correctness flips by eps: b*(M, eps) = (1/2) log_2 C_fmt + (1/2) log_2(N \tildeλ(M)) + log_2(κ_corr(M) / eps). This unifies: (i) encoding efficiency C_fmt (FP4_E2M1 leads INT4 by 0.8--3.3 dB on 1-slice Gaussians, whereas hole-free 2-slice INT4 beats 2-slice FP4 by +4.8--12.3 dB and holey symmetric INT4 by +1.1--3.1 dB); (ii) Fisher curvature \tildeλ(M) with KKT water-filling over zero-copy S in {1, 2} planes; and (iii) margin geometry κ_corr(M) (accuracy converges as O(KL) under Lipschitz balance while flips decay as O(KL^{1/2})). With zero fitted parameters: (1) a pre-registered N=80,000 blind test hits 0.486% and 0.483% flips vs. 0.500% target, saving 1.193 bits/param; (2) across 6 open LLMs x full 14,042 MMLU x 7 bit-widths (1.26M arm evals), 6/6 models obey KL^{1/2} (R^2_log = 0.994--0.9997, flip drop 8.77x = sqrt(76.9x)), and exact diagonal Fisher water-filling raises strictly held-out end-to-end R^2_e2e from negative (-1.20 to +0.41) to 0.986--0.9975 on 4/6 models (0.849 on 0.8B; shape 0.964 on Qwen3-8B), cutting KL 4.7x--22.0x at lower bit-width; (3) paired GSM8K (2,638 items) confirms 1-slice degrades accuracy (p < 0.04) while 2-slice removes detectable loss (p > 0.24). A 1-file CPU script reproduces core checks in 6s.

## Summary (pipeline, original wording)

- **Problem:** Low-bit LLM quantization faces two confounded obstacles: non-associative floating-point accumulation drifts across batch sizes, parallel splits, and hardware, while aggregate accuracy masks 5%--15% per-sample decision flips even when |Delta Acc| < 1 pp.
- **Method:** We decouple computation drift from representation loss via associative fixed-point integer accumulation (Q32, KL_compute = 0) over columnar, hole-free Radix-16 INT4 bit-planes, deriving a closed-form Three-Term Master Law for the minimum average bit-width b*(M, eps) bounding correctness flips by eps: b*(M, eps) = (1/2) log_2 C_fmt + (1/2) log_2(N \tildeλ(M)) + log_2(κ_corr(M) / eps).
- **Key result:** Low-bit LLM quantization faces two confounded obstacles: non-associative floating-point accumulation drifts across batch sizes, parallel splits, and hardware, while aggregate accuracy masks 5%--15% per-sample decision flips even when |Delta Acc| < 1 pp.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** GSM8K, MMLU
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.40897v1
- **Key numbers:**
  - 5 reported value (%) — Low-bit LLM quantization faces two confounded obstacles: non-associative floating-point accumulation drifts across batch sizes, parallel splits, and hardware, while aggregate accuracy masks 5%--15% pe (source: https://arxiv.org/abs/2612.40897v1)
  - 15 reported value (%) — Low-bit LLM quantization faces two confounded obstacles: non-associative floating-point accumulation drifts across batch sizes, parallel splits, and hardware, while aggregate accuracy masks 5%--15% pe (source: https://arxiv.org/abs/2612.40897v1)
  - 16 reported value — We decouple computation drift from representation loss via associative fixed-point integer accumulation (Q32, KL_compute = 0) over columnar, hole-free Radix-16 INT4 bit-planes, deriving a closed-form  (source: https://arxiv.org/abs/2612.40897v1)
  - 0.8 reported value — This unifies: (i) encoding efficiency C_fmt (FP4_E2M1 leads INT4 by 0.8--3.3 dB on 1-slice Gaussians, whereas hole-free 2-slice INT4 beats 2-slice FP4 by +4.8--12.3 dB and holey symmetric INT4 by +1.1 (source: https://arxiv.org/abs/2612.40897v1)
  - 3.3 reported value — This unifies: (i) encoding efficiency C_fmt (FP4_E2M1 leads INT4 by 0.8--3.3 dB on 1-slice Gaussians, whereas hole-free 2-slice INT4 beats 2-slice FP4 by +4.8--12.3 dB and holey symmetric INT4 by +1.1 (source: https://arxiv.org/abs/2612.40897v1)
  - 4.8 reported value — This unifies: (i) encoding efficiency C_fmt (FP4_E2M1 leads INT4 by 0.8--3.3 dB on 1-slice Gaussians, whereas hole-free 2-slice INT4 beats 2-slice FP4 by +4.8--12.3 dB and holey symmetric INT4 by +1.1 (source: https://arxiv.org/abs/2612.40897v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We decouple computation drift from representation loss via associative fixed-point integer accumulation (Q32, KL_compute = 0) over columnar, hole-free Radix-16 INT4 bit-planes, deriving a closed-form Three-Term Master La; This unifies: (i) encoding efficiency C_fmt (FP4_E2M1 leads INT4 by 0.8--3.3 dB on 1-slice Gaussians, whereas hole-free 2-slice INT4 beats 2-slice FP4 by +4.8--12.3 dB and holey symmetric INT4 by +1.1--3.1 dB); (ii) Fish
- Inputs: paper abstract and metadata; dataset: GSM8K; dataset: MMLU
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
