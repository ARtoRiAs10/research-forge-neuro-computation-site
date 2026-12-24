# Two-pass Trajectory Calibration for Post-training Quantization

- Paper: [2612.37417](https://arxiv.org/abs/2612.37417v1)
- Authors: Josep Peiró Ramos, Ola Karlstad, Adrian Duric, Christina Runkel, Ali Ramezani-Kebrya
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #32 · Score: 0.3731
- Topics: Computational Neuroscience Models

## Abstract

In post-training quantization (PTQ), learned per-row codebooks are typically fitted once on the weights where an error compensation engine such as GPTQ or LDLQ starts from. The engine, however, does not round those weights: after each column is rounded, the remaining columns are updated to compensate for its rounding error. By the time a later column is rounded, its values have therefore already been shifted by the compensation from every column rounded before it. We call this sequence of shifted values the layer's trajectory. We propose 2-Pass Trajectory Calibration (2PTC), a drop-in correction for the mismatch between the static weights a codebook is fit on and the shifted trajectory the engine actually rounds: run the engine once to record the trajectory, refit the codebook on it, and rerun the same engine on the same starting weights with the refitted grid. 2PTC stores a single codebook of the same memory size and leaves inference unchanged; it only costs one additional offline pass. A per-layer decision rule keeps the refitted codebook only if it lowers the layer's output error. Across six open LLMs and two compensation engines, on top of QEP inter-layer correction, per-channel 2PTC lowers perplexity at every bit-width with GPTQ and at 2 and 3 bits with LDLQ. The gains are largest at 2 bits: WikiText-2 perplexity decreases in 36 of 36 paired runs, by 15.5% on average with GPTQ and 5.7% with LDLQ, and average zero-shot accuracy improves by up to 9.4 points. The code is available at https://github.com/JosepPeiro/2PTC.

## Summary (pipeline, original wording)

- **Problem:** The engine, however, does not round those weights: after each column is rounded, the remaining columns are updated to compensate for its rounding error.
- **Method:** We propose 2-Pass Trajectory Calibration (2PTC), a drop-in correction for the mismatch between the static weights a codebook is fit on and the shifted trajectory the engine actually rounds: run the engine once to record the trajectory, refit the codebook on it, and rerun the same engine on the same starting weights with the refitted grid.
- **Key result:** We propose 2-Pass Trajectory Calibration (2PTC), a drop-in correction for the mismatch between the static weights a codebook is fit on and the shifted trajectory the engine actually rounds: run the engine once to record the trajectory, refit the codebook on it, and rerun the same engine on the same starting weights with the refitted grid.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** The engine, however, does not round those weights: after each column is rounded, the remaining columns are updated to compensate for its rounding error.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37417v1
- **Key numbers:**
  - 36 reported value — The gains are largest at 2 bits: WikiText-2 perplexity decreases in 36 of 36 paired runs, by 15.5% on average with GPTQ and 5.7% with LDLQ, and average zero-shot accuracy improves by up to 9.4 points. (source: https://arxiv.org/abs/2612.37417v1)
  - 36 reported value — The gains are largest at 2 bits: WikiText-2 perplexity decreases in 36 of 36 paired runs, by 15.5% on average with GPTQ and 5.7% with LDLQ, and average zero-shot accuracy improves by up to 9.4 points. (source: https://arxiv.org/abs/2612.37417v1)
  - 15.5 reported value (%) — The gains are largest at 2 bits: WikiText-2 perplexity decreases in 36 of 36 paired runs, by 15.5% on average with GPTQ and 5.7% with LDLQ, and average zero-shot accuracy improves by up to 9.4 points. (source: https://arxiv.org/abs/2612.37417v1)
  - 5.7 reported value (%) — The gains are largest at 2 bits: WikiText-2 perplexity decreases in 36 of 36 paired runs, by 15.5% on average with GPTQ and 5.7% with LDLQ, and average zero-shot accuracy improves by up to 9.4 points. (source: https://arxiv.org/abs/2612.37417v1)
  - 9.4 reported value — The gains are largest at 2 bits: WikiText-2 perplexity decreases in 36 of 36 paired runs, by 15.5% on average with GPTQ and 5.7% with LDLQ, and average zero-shot accuracy improves by up to 9.4 points. (source: https://arxiv.org/abs/2612.37417v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: By the time a later column is rounded, its values have therefore already been shifted by the compensation from every column rounded before it.; We call this sequence of shifted values the layer's trajectory.; We propose 2-Pass Trajectory Calibration (2PTC), a drop-in correction for the mismatch between the static weights a codebook is fit on and the shifted trajectory the engine actually rounds: run the engine once to record ; The gains are largest at 2 bits: WikiText-2 perplexity decreases in 36 of 36 paired runs, by 15.5% on average with GPTQ and 5.7% with LDLQ, and average zero-shot accuracy improves by up to 9.4 points.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
