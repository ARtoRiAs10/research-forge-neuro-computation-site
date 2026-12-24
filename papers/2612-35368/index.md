# Portable In-Context Sets for Tabular Foundation Models via Derivative-Free Evolutionary Prototype Generation

- Paper: [2612.35368](https://arxiv.org/abs/2612.35368v1)
- Authors: Oroel Ipas, Guillermo Gomez-Trenado, Rocío Romero-Zaliz, Isaac Triguero
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #41 · Score: 0.3602
- Topics: Computational Neuroscience Models

## Abstract

Tabular foundation models use labeled examples as context, with the computational cost of standard attention growing quadratically with context size. Smaller contexts can reduce inference costs, and at a fixed size, synthetic examples may preserve predictive performance better than selected training instances. Prior work has relied on predictor gradients or model-specific context representations, leaving open whether class probabilities suffice to learn a compact synthetic context in the original feature space. We introduce PICS (Portable In-Context Sets), a derivative-free dataset distillation method that uses differential evolution to optimize the feature values of synthetic examples. PICS scores each candidate by comparing the frozen predictor's class probabilities under that context with the teacher's out-of-fold probabilities for every training instance, with additional supervision from observed labels. PICS builds a single global context in the original feature space that can be reused unchanged across compatible models. At a 1% context budget, PICS with TabPFN retains an average of 93.3% of the full-context ROC AUC across all 38 classification datasets in TabArena v0.1. This trend holds across models, with transferred contexts retaining an average of 90.1% of the target models' full-context AUC over nine source-target pairs. Our runtime analysis shows that reusing a context for batched inference can offset its construction cost relative to sequential query-specific nearest-neighbor retrieval. Code, configurations, and results are available at https://github.com/oroelipas/PICS.

## Summary (pipeline, original wording)

- **Problem:** Tabular foundation models use labeled examples as context, with the computational cost of standard attention growing quadratically with context size.
- **Method:** We introduce PICS (Portable In-Context Sets), a derivative-free dataset distillation method that uses differential evolution to optimize the feature values of synthetic examples.
- **Key result:** Smaller contexts can reduce inference costs, and at a fixed size, synthetic examples may preserve predictive performance better than selected training instances.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35368v1
- **Key numbers:**
  - 1 reported value (%) — At a 1% context budget, PICS with TabPFN retains an average of 93.3% of the full-context ROC AUC across all 38 classification datasets in TabArena v0.1. (source: https://arxiv.org/abs/2612.35368v1)
  - 93.3 reported value (%) — At a 1% context budget, PICS with TabPFN retains an average of 93.3% of the full-context ROC AUC across all 38 classification datasets in TabArena v0.1. (source: https://arxiv.org/abs/2612.35368v1)
  - 38 reported value — At a 1% context budget, PICS with TabPFN retains an average of 93.3% of the full-context ROC AUC across all 38 classification datasets in TabArena v0.1. (source: https://arxiv.org/abs/2612.35368v1)
  - 90.1 reported value (%) — This trend holds across models, with transferred contexts retaining an average of 90.1% of the target models' full-context AUC over nine source-target pairs. (source: https://arxiv.org/abs/2612.35368v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce PICS (Portable In-Context Sets), a derivative-free dataset distillation method that uses differential evolution to optimize the feature values of synthetic examples.; PICS scores each candidate by comparing the frozen predictor's class probabilities under that context with the teacher's out-of-fold probabilities for every training instance, with additional supervision from observed la
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
