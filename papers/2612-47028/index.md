# Towards Efficient Consistency Models via Variance-Reduced Distillation

- Paper: [2612.47028](https://arxiv.org/abs/2612.47028v1)
- Authors: Useok Choi, Seungjoon Lee, MyeongAh Cho
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #39 · Score: 0.3712
- Topics: Computational Neuroscience Models

## Abstract

Diffusion models have demonstrated remarkable performance across a wide range of generative tasks; however, their high sampling cost remains a critical bottleneck. To address this, Consistency Distillation was proposed, offering a reduction in sampling cost by distilling a pretrained diffusion model. However, achieving generative quality comparable to diffusion models requires extensive training for distillation process, posing a substantial computational challenge. In this paper, we introduce Variance-Reduced Consistency Learning (vrCL), a novel distillation technique that enables stable and efficient training of consistency models without relying on teacher model evaluations. By leveraging student-guided sample pair, vrCL ensures training stability while significantly reducing computational costs. This design eliminates the need for repeated teacher model evaluations during training, resulting in high computational efficiency and significantly reduced training time. Empirical results demonstrate that vrCL achieves competitive generative performance with high training efficiency, reaching strong results within just 100k training iterations.

## Summary (pipeline, original wording)

- **Problem:** Diffusion models have demonstrated remarkable performance across a wide range of generative tasks; however, their high sampling cost remains a critical bottleneck.
- **Method:** In this paper, we introduce Variance-Reduced Consistency Learning (vrCL), a novel distillation technique that enables stable and efficient training of consistency models without relying on teacher model evaluations.
- **Key result:** However, achieving generative quality comparable to diffusion models requires extensive training for distillation process, posing a substantial computational challenge.
- **Claimed novelty:** In this paper, we introduce Variance-Reduced Consistency Learning (vrCL), a novel distillation technique that enables stable and efficient training of consistency models without relying on teacher model evaluations.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Diffusion models have demonstrated remarkable performance across a wide range of generative tasks; however, their high sampling cost remains a critical bottleneck.; However, achieving generative quality comparable to diffusion models requires extensive training for distillation process, posing a substantial computational challenge.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.47028v1
- **Key numbers:**
  - 100 reported value — Empirical results demonstrate that vrCL achieves competitive generative performance with high training efficiency, reaching strong results within just 100k training iterations. (source: https://arxiv.org/abs/2612.47028v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: efficient, design
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: To address this, Consistency Distillation was proposed, offering a reduction in sampling cost by distilling a pretrained diffusion model.; In this paper, we introduce Variance-Reduced Consistency Learning (vrCL), a novel distillation technique that enables stable and efficient training of consistency models without relying on teacher model evaluations.; By leveraging student-guided sample pair, vrCL ensures training stability while significantly reducing computational costs.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
