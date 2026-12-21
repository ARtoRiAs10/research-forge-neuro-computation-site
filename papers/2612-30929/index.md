# Role-GAD: Role-Aware Graph Anomaly Detection via Dual-Codebook Vector Quantization

- Paper: [2612.30929](https://arxiv.org/abs/2612.30929v1)
- Authors: Jianxiang Yu, Bochen Lin, Shaofeng Hu, Lin Qi, Weijun Zeng, Huang Lu, Hailong Li, Jiacheng Ma, Xiang Li
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #23 · Score: 0.2851
- Topics: Learning Rules, Connectomics

## Abstract

Graph anomaly detection (GAD) is fundamental to identifying fraudulent and abnormal behaviors in financial and social networks. Unlike node classification, where classes often form relatively coherent distributions, we empirically show that graph anomalies arise from heterogeneous mechanisms and remain highly fragmented, whereas normal data exhibit fewer recurring semantic and structural patterns. These findings motivate a prototype-based representation principle: recurring normal patterns should be summarized through a compact set of semantic and relational roles, while heterogeneous anomaly mechanisms remain distinguishable through rare role assignments and atypical role interactions. Based on this principle, we propose \model, a role-aware framework that abstracts node semantics and edge interactions into dual discrete role codebooks and performs role-aware message passing over a role-induced graph augmented with global role-triplet statistics. Extensive experiments on five real-world benchmarks demonstrate that Role-GAD achieves the best average performance while converging up to $10\times$ faster than the strongest accuracy-oriented baseline.

## Summary (pipeline, original wording)

- **Problem:** Graph anomaly detection (GAD) is fundamental to identifying fraudulent and abnormal behaviors in financial and social networks.
- **Method:** Based on this principle, we propose \model, a role-aware framework that abstracts node semantics and edge interactions into dual discrete role codebooks and performs role-aware message passing over a role-induced graph augmented with global role-triplet statistics.
- **Key result:** Extensive experiments on five real-world benchmarks demonstrate that Role-GAD achieves the best average performance while converging up to $10\times$ faster than the strongest accuracy-oriented baseline.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Unlike node classification, where classes often form relatively coherent distributions, we empirically show that graph anomalies arise from heterogeneous mechanisms and remain highly fragmented, whereas normal data exhibit fewer recurring semantic and structural patterns.; These findings motivate a prototype-based representation principle: recurring normal patterns should be summarized through a compact set of semantic and relational roles, while heterogeneous anomaly mechanisms remain distinguishable through rare role assignments and atypical role interactions.
- **Datasets:** none
- **Equations (LaTeX):** $10\times$
- **Source:** https://arxiv.org/abs/2612.30929v1
- **Key numbers:**
  - 10 reported value — Extensive experiments on five real-world benchmarks demonstrate that Role-GAD achieves the best average performance while converging up to $10\times$ faster than the strongest accuracy-oriented baseli (source: https://arxiv.org/abs/2612.30929v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: benchmark, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Unlike node classification, where classes often form relatively coherent distributions, we empirically show that graph anomalies arise from heterogeneous mechanisms and remain highly fragmented, whereas normal data exhib; Based on this principle, we propose \model, a role-aware framework that abstracts node semantics and edge interactions into dual discrete role codebooks and performs role-aware message passing over a role-induced graph a
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
