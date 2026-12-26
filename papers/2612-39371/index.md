# M2E: Lightweight Motion-to-Emotion Inference for Edge-Oriented Micro-Expression Recognition

- Paper: [2612.39371](https://arxiv.org/abs/2612.39371v1)
- Authors: Jing He, Minghui Zhang, Tingting Li, Ruiyao Lu, Junyi Lin, Shaowen Yao, Renyang Liu
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #37 · Score: 0.3684
- Topics: EEG/fMRI Analysis

## Abstract

Micro-expression recognition (MER) requires capturing subtle facial movements with low computational cost and providing interpretable decision evidence for edge deployment, yet existing deep models typically learn latent representations from facial images, incurring substantial resource overhead and offering limited process-level interpretability. In this paper, we propose M2E, a lightweight MER framework that encodes compensated facial dynamics as a compact, semantically explicit 12-dimensional regional representation. M2E suppresses head-motion interference, transforms compensated onset-apex optical flow into FACS-guided regional features, and employs an RBF-SVM with class weighting for efficient and interpretable classification. Under the MEGC2019 Composite Database Evaluation protocol, the lightweight anchor-based configuration achieves 76.94% UF1 and 79.99% UAR on the 3DB dataset, outperforming LAENet, the most lightweight existing baseline, by 1.26 and 5.94 percentage points, respectively, with lower computational overhead. When equipped with MEFlowNet, a more computationally intensive learning-based optical-flow compensation network executed on a GPU, M2E further achieves 79.80% UF1 and 83.20% UAR on the 3DB dataset and matches or surpasses high-capacity expert models on several benchmark metrics. Raspberry Pi experiments, ablation studies, and SHAP analyses further demonstrate its edge applicability, component effectiveness, and process-level interpretability, while evaluations on MMEW and CK+ show its cross-dataset and cross-domain generalization. Code and data are available at https://github.com/zhangminghui2004/M2E.

## Summary (pipeline, original wording)

- **Problem:** Micro-expression recognition (MER) requires capturing subtle facial movements with low computational cost and providing interpretable decision evidence for edge deployment, yet existing deep models typically learn latent representations from facial images, incurring substantial resource overhead and offering limited process-level interpretability.
- **Method:** In this paper, we propose M2E, a lightweight MER framework that encodes compensated facial dynamics as a compact, semantically explicit 12-dimensional regional representation.
- **Key result:** In this paper, we propose M2E, a lightweight MER framework that encodes compensated facial dynamics as a compact, semantically explicit 12-dimensional regional representation.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39371v1
- **Key numbers:**
  - 12 reported value — In this paper, we propose M2E, a lightweight MER framework that encodes compensated facial dynamics as a compact, semantically explicit 12-dimensional regional representation. (source: https://arxiv.org/abs/2612.39371v1)
  - 76.94 reported value (%) — Under the MEGC2019 Composite Database Evaluation protocol, the lightweight anchor-based configuration achieves 76.94% UF1 and 79.99% UAR on the 3DB dataset, outperforming LAENet, the most lightweight  (source: https://arxiv.org/abs/2612.39371v1)
  - 79.99 reported value (%) — Under the MEGC2019 Composite Database Evaluation protocol, the lightweight anchor-based configuration achieves 76.94% UF1 and 79.99% UAR on the 3DB dataset, outperforming LAENet, the most lightweight  (source: https://arxiv.org/abs/2612.39371v1)
  - 1.26 reported value — Under the MEGC2019 Composite Database Evaluation protocol, the lightweight anchor-based configuration achieves 76.94% UF1 and 79.99% UAR on the 3DB dataset, outperforming LAENet, the most lightweight  (source: https://arxiv.org/abs/2612.39371v1)
  - 5.94 reported value (percent) — Under the MEGC2019 Composite Database Evaluation protocol, the lightweight anchor-based configuration achieves 76.94% UF1 and 79.99% UAR on the 3DB dataset, outperforming LAENet, the most lightweight  (source: https://arxiv.org/abs/2612.39371v1)
  - 79.8 reported value (%) — When equipped with MEFlowNet, a more computationally intensive learning-based optical-flow compensation network executed on a GPU, M2E further achieves 79.80% UF1 and 83.20% UAR on the 3DB dataset and (source: https://arxiv.org/abs/2612.39371v1)

## Buildability

- Method family: eeg_decoding
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (eeg_decoding)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (eeg_decoding); +1: practical cues: efficient, benchmark, deploy
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: In this paper, we propose M2E, a lightweight MER framework that encodes compensated facial dynamics as a compact, semantically explicit 12-dimensional regional representation.; Under the MEGC2019 Composite Database Evaluation protocol, the lightweight anchor-based configuration achieves 76.94% UF1 and 79.99% UAR on the 3DB dataset, outperforming LAENet, the most lightweight existing baseline, b
- Inputs: paper abstract and metadata; toy/synthetic inputs per template eeg_decoding
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
