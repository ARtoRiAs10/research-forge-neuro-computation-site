# One Calibration, Many Requests: Amortized Black-Box Multimodal Jailbreaking via Cross-Model Refusal Coordinates

- Paper: [2612.30987](https://arxiv.org/abs/2612.30987v1)
- Authors: Mengqi He, Xin Shen, Xinyu Tian, Shu Zou, Jinhong Ni, Linwei Zhang, Zhaoyuan Yang, Xuesong Li, Jing Zhang
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #37 · Score: 0.2969
- Topics: Computational Neuroscience Models

## Abstract

Multimodal foundation models couple visual and textual information, which can make jailbreak behavior transferable across architectures. Many universal attacks rely on surrogate-side optimization without target-specific adaptation, whereas query-based black-box methods often require fresh target queries for every request. We study whether open models can provide a reusable low-dimensional interface for a stricter setting: one calibration on a closed target, followed by reuse of the same multimodal carrier on unseen requests. We propose UniCal, which first aligns refusal and compliance structure from heterogeneous surrogates into a shared coordinate space and tests whether the learned coordinates predict refusal and compliance behavior under leave-one-model-out registration. A coordinate-conditioned generator then maps a fixed benign seed and a low-dimensional coordinate to a request-independent image and text carrier. For a new target, the pretrained generator is frozen and only a sparse coordinate offset is selected through an evaluator-mediated three-way decision-label interface. The selected carrier is then reused without per-request updates. Across the five coordinate-pool models, UniCal attains 89.6% mean strict success under one-time decision-label adaptation. Without any target-side calibration, the same surrogate-prepared carrier transfers to the two external unseen architectures with 80.1% strict success on Molmo and 77.9% on Phi-Vision. On closed targets, independently calibrating each dated API evaluation yields 81.7% mean strict success, retains 93.5% benign utility, and amortizes the 192-query calibration after eight reused requests against label-only Random Search.

## Summary (pipeline, original wording)

- **Problem:** We study whether open models can provide a reusable low-dimensional interface for a stricter setting: one calibration on a closed target, followed by reuse of the same multimodal carrier on unseen requests.
- **Method:** We propose UniCal, which first aligns refusal and compliance structure from heterogeneous surrogates into a shared coordinate space and tests whether the learned coordinates predict refusal and compliance behavior under leave-one-model-out registration.
- **Key result:** Across the five coordinate-pool models, UniCal attains 89.6% mean strict success under one-time decision-label adaptation.
- **Claimed novelty:** We propose UniCal, which first aligns refusal and compliance structure from heterogeneous surrogates into a shared coordinate space and tests whether the learned coordinates predict refusal and compliance behavior under leave-one-model-out registration.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** We study whether open models can provide a reusable low-dimensional interface for a stricter setting: one calibration on a closed target, followed by reuse of the same multimodal carrier on unseen requests.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30987v1
- **Key numbers:**
  - 89.6 reported value (%) — Across the five coordinate-pool models, UniCal attains 89.6% mean strict success under one-time decision-label adaptation. (source: https://arxiv.org/abs/2612.30987v1)
  - 80.1 reported value (%) — Without any target-side calibration, the same surrogate-prepared carrier transfers to the two external unseen architectures with 80.1% strict success on Molmo and 77.9% on Phi-Vision. (source: https://arxiv.org/abs/2612.30987v1)
  - 77.9 reported value (%) — Without any target-side calibration, the same surrogate-prepared carrier transfers to the two external unseen architectures with 80.1% strict success on Molmo and 77.9% on Phi-Vision. (source: https://arxiv.org/abs/2612.30987v1)
  - 81.7 reported value (%) — On closed targets, independently calibrating each dated API evaluation yields 81.7% mean strict success, retains 93.5% benign utility, and amortizes the 192-query calibration after eight reused reques (source: https://arxiv.org/abs/2612.30987v1)
  - 93.5 reported value (%) — On closed targets, independently calibrating each dated API evaluation yields 81.7% mean strict success, retains 93.5% benign utility, and amortizes the 192-query calibration after eight reused reques (source: https://arxiv.org/abs/2612.30987v1)
  - 192 reported value — On closed targets, independently calibrating each dated API evaluation yields 81.7% mean strict success, retains 93.5% benign utility, and amortizes the 192-query calibration after eight reused reques (source: https://arxiv.org/abs/2612.30987v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: optimization, surrogate
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We study whether open models can provide a reusable low-dimensional interface for a stricter setting: one calibration on a closed target, followed by reuse of the same multimodal carrier on unseen requests.; We propose UniCal, which first aligns refusal and compliance structure from heterogeneous surrogates into a shared coordinate space and tests whether the learned coordinates predict refusal and compliance behavior under ; A coordinate-conditioned generator then maps a fixed benign seed and a low-dimensional coordinate to a request-independent image and text carrier.; The selected carrier is then reused without per-request updates.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
