# Causality-Inspired Learning for Synthetic Lethality Prediction in Human Cancers via Functional Perturbation Responses

- Paper: [2612.49010](https://arxiv.org/abs/2612.49010v1)
- Authors: Xuexin Chen, Ruichu Cai, Jie Zheng, Min Wu
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #43 · Score: 0.3688
- Topics: Neural Coding

## Abstract

Synthetic lethality (SL) is a promising strategy for targeted cancer therapy, but experimental screening is costly and SL annotations remain incomplete, making it difficult for existing prediction methods to distinguish hidden SL pairs from non-SL ones. We adopt a causal perspective to derive a valid and distribution-free Boole--Fréchet (BF) lower bound on the SL probability of a gene pair from single- and double-gene perturbation responses, thereby helping distinguish some hidden SL pairs from genuine non-SL pairs. However, this conservative bound can be zero or nearly zero even for true SL pairs, limiting its ability to distinguish them from non-SL pairs. We therefore propose CRP4SL (Causality-inspired Refinement and Propagation for Synthetic Lethality). CRP4SL first refines BF-based scores by combining response supervision, a dual-threshold margin loss, and a regularization term. The margin loss encourages positive scores for known SL pairs and penalizes high scores for sampled unlabeled pairs to limit their influence during propagation. Motivated by the fact that genes sharing SL partners tend to belong to the same compensatory pathway, CRP4SL then propagates the refined scores over the two-hop known SL network to further distinguish hidden SL pairs from non-SL pairs that lack such compensatory relationships. Experiments on human cancer datasets show that CRP4SL outperforms 19 baselines in ranking performance. A case study further shows that propagating the refined scores improves the ranks of experimentally supported but unannotated SL candidates. The source code and preprocessed data are available at https://github.com/DMIRLAB-Group/CRP4SL

## Summary (pipeline, original wording)

- **Problem:** However, this conservative bound can be zero or nearly zero even for true SL pairs, limiting its ability to distinguish them from non-SL pairs.
- **Method:** We adopt a causal perspective to derive a valid and distribution-free Boole--Fréchet (BF) lower bound on the SL probability of a gene pair from single- and double-gene perturbation responses, thereby helping distinguish some hidden SL pairs from genuine non-SL pairs.
- **Key result:** We therefore propose CRP4SL (Causality-inspired Refinement and Propagation for Synthetic Lethality).
- **Claimed novelty:** CRP4SL first refines BF-based scores by combining response supervision, a dual-threshold margin loss, and a regularization term.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Synthetic lethality (SL) is a promising strategy for targeted cancer therapy, but experimental screening is costly and SL annotations remain incomplete, making it difficult for existing prediction methods to distinguish hidden SL pairs from non-SL ones.; However, this conservative bound can be zero or nearly zero even for true SL pairs, limiting its ability to distinguish them from non-SL pairs.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.49010v1
- **Key numbers:**
  - 19 reported value — Experiments on human cancer datasets show that CRP4SL outperforms 19 baselines in ranking performance. (source: https://arxiv.org/abs/2612.49010v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We adopt a causal perspective to derive a valid and distribution-free Boole--Fréchet (BF) lower bound on the SL probability of a gene pair from single- and double-gene perturbation responses, thereby helping distinguish ; We therefore propose CRP4SL (Causality-inspired Refinement and Propagation for Synthetic Lethality).; CRP4SL first refines BF-based scores by combining response supervision, a dual-threshold margin loss, and a regularization term.; Motivated by the fact that genes sharing SL partners tend to belong to the same compensatory pathway, CRP4SL then propagates the refined scores over the two-hop known SL network to further distinguish hidden SL pairs fro
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
