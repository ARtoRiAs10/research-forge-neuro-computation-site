# Beyond Weight Reconstruction: Layer-Wise Compression Sensitivity in Large Language Models

- Paper: [2612.30995](https://arxiv.org/abs/2612.30995v1)
- Authors: Jorge Martínez Martín, Jordi Duch, Alejandro Mata Ali, Miguel Franco Hernando, Sergio Muñiz Subiñas, Javier Sedano, Kevin Monsálvez Pozo
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #13 · Score: 0.3151
- Topics: Connectomics

## Abstract

Post-training compression via low-rank matrix factorizations and tensor networks offers an efficient way to reduce the memory and inference costs of large language models (LLMs) without retraining. However, standard decompositions minimize unweighted reconstruction error in weight space, overlooking the anisotropic nature of input activation distributions. Through layer-wise sensitivity analyses, we show that functional degradation under compression is highly non-uniform across transformer depth, with specific layers exhibiting extreme fragility. Most notably, compressing the layer-2 MLP of Qwen3-1.7B triggers catastrophic functional collapse even at low compression ratios, an anomaly missed by conventional weight-space diagnostics, yet sharply exposed by activation- and Fisher-weighted error metrics. To address this discrepancy within tensor-network compression, we introduce the Activation-Aware Matrix Product Operator (AMPO), a post-training formulation that rescales input channels using empirical activation statistics prior to sequential TT-SVD truncation and compensates for the scaling at inference time without fine-tuning, alongside a gradient-derived, Fisher-like extension (FWMPO). Through controlled, rank-matched comparisons against matrix factorizations (SVD and ASVD) across Qwen3-1.7B and Qwen3-8B, spanning single-layer sweeps and simultaneous multi-layer compression at 10% and 20% global parameter reduction, we demonstrate that AMPO prevents catastrophic collapse in acutely sensitive layers and consistently lowers perplexity over weight-only MPO on WikiText-2 and Penn Treebank. Nevertheless, gains across the broader network remain modest and residual fragility persists in early attention layers, indicating that effective post-training compression requires pairing functional preconditioning with sensitivity-aware rank allocation.

## Summary (pipeline, original wording)

- **Problem:** However, standard decompositions minimize unweighted reconstruction error in weight space, overlooking the anisotropic nature of input activation distributions.
- **Method:** Through layer-wise sensitivity analyses, we show that functional degradation under compression is highly non-uniform across transformer depth, with specific layers exhibiting extreme fragility.
- **Key result:** Post-training compression via low-rank matrix factorizations and tensor networks offers an efficient way to reduce the memory and inference costs of large language models (LLMs) without retraining.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, standard decompositions minimize unweighted reconstruction error in weight space, overlooking the anisotropic nature of input activation distributions.; Nevertheless, gains across the broader network remain modest and residual fragility persists in early attention layers, indicating that effective post-training compression requires pairing functional preconditioning with sensitivity-aware rank allocation.
- **Datasets:** Penn Treebank
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30995v1
- **Key numbers:**
  - 1.7 reported value (B) — Most notably, compressing the layer-2 MLP of Qwen3-1.7B triggers catastrophic functional collapse even at low compression ratios, an anomaly missed by conventional weight-space diagnostics, yet sharpl (source: https://arxiv.org/abs/2612.30995v1)
  - 1.7 reported value (B) — Through controlled, rank-matched comparisons against matrix factorizations (SVD and ASVD) across Qwen3-1.7B and Qwen3-8B, spanning single-layer sweeps and simultaneous multi-layer compression at 10% a (source: https://arxiv.org/abs/2612.30995v1)
  - 8 reported value (B) — Through controlled, rank-matched comparisons against matrix factorizations (SVD and ASVD) across Qwen3-1.7B and Qwen3-8B, spanning single-layer sweeps and simultaneous multi-layer compression at 10% a (source: https://arxiv.org/abs/2612.30995v1)
  - 10 reported value (%) — Through controlled, rank-matched comparisons against matrix factorizations (SVD and ASVD) across Qwen3-1.7B and Qwen3-8B, spanning single-layer sweeps and simultaneous multi-layer compression at 10% a (source: https://arxiv.org/abs/2612.30995v1)
  - 20 reported value (%) — Through controlled, rank-matched comparisons against matrix factorizations (SVD and ASVD) across Qwen3-1.7B and Qwen3-8B, spanning single-layer sweeps and simultaneous multi-layer compression at 10% a (source: https://arxiv.org/abs/2612.30995v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: efficient, control, diagnostic
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Through layer-wise sensitivity analyses, we show that functional degradation under compression is highly non-uniform across transformer depth, with specific layers exhibiting extreme fragility.; Most notably, compressing the layer-2 MLP of Qwen3-1.7B triggers catastrophic functional collapse even at low compression ratios, an anomaly missed by conventional weight-space diagnostics, yet sharply exposed by activat; To address this discrepancy within tensor-network compression, we introduce the Activation-Aware Matrix Product Operator (AMPO), a post-training formulation that rescales input channels using empirical activation statist; Through controlled, rank-matched comparisons against matrix factorizations (SVD and ASVD) across Qwen3-1.7B and Qwen3-8B, spanning single-layer sweeps and simultaneous multi-layer compression at 10% and 20% global parame
- Inputs: paper abstract and metadata; dataset: Penn Treebank
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
