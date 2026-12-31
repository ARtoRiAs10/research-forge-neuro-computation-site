# Modeling Unseen Data with Structural Curvature Decomposition Generates Accurate Predictions of Gene Expression in Diverse Contexts

- Paper: [2612.31348](https://arxiv.org/abs/2612.31348v1)
- Authors: Jason Z. Kim, Nicolas Perrin-Gilbert, Erkan Narmanli, Alexandre Lanau, Philippe Martin, Christopher R. Myers, Itai Cohen, Joshua J. Waterfall, James P. Sethna
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #20 · Score: 0.3898
- Topics: Neural Coding

## Abstract

Natural systems with emergent behaviors often organize along low-dimensional and nonlinear manifolds of high-dimensional spaces. For example, despite the tens of thousands of genes in the human genome, the principled study of genomics is fruitful because cells rely on coordinated gene programs that result in lower dimensional phenotypes. To uncover this organization from data, many nonlinear dimensionality reduction techniques construct models by preserving structure in the measured high-dimensional data along low-dimensional spaces. However, the nonlinearities can produce excess distortions that lead to model parameters that are difficult to interpret, and to inaccurate predictions for new out-of-distribution (OOD) data from previously unseen conditions. We address these limitations through a process we term Structural Curvature Decomposition (SCD). SCD produces a mathematically complete decomposition of all distortions in dimensionality reduction, and selectively regularizes them to model and extrapolate the structure of not only the data, but also of the underlying physical processes that generate the data for accurate OOD prediction. To demonstrate its utility, we apply SCD on single-cell RNA sequencing (scRNA-seq) and bulk RNA-seq datasets for development, cell differentiation, and cancer gene expression, and find that SCD outperforms other methods in predicting gene expression profiles in unseen conditions and time points, and more importantly it provides consistent latent embeddings that preserving both local and global structure, and recovers known single-gene and gene program drivers. Broadly, we anticipate that applying SCD to data-driven models will enable more robust, predictive, and generalizable models in any high-dimensional system with emergent low-dimensional behavior.

## Summary (pipeline, original wording)

- **Problem:** However, the nonlinearities can produce excess distortions that lead to model parameters that are difficult to interpret, and to inaccurate predictions for new out-of-distribution (OOD) data from previously unseen conditions.
- **Method:** For example, despite the tens of thousands of genes in the human genome, the principled study of genomics is fruitful because cells rely on coordinated gene programs that result in lower dimensional phenotypes.
- **Key result:** To demonstrate its utility, we apply SCD on single-cell RNA sequencing (scRNA-seq) and bulk RNA-seq datasets for development, cell differentiation, and cancer gene expression, and find that SCD outperforms other methods in predicting gene expression profiles in unseen conditions and time points, and more importantly it provides consistent latent embeddings that preserving both local and global structure, and recovers known single-gene and gene program drivers.
- **Claimed novelty:** However, the nonlinearities can produce excess distortions that lead to model parameters that are difficult to interpret, and to inaccurate predictions for new out-of-distribution (OOD) data from previously unseen conditions.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, the nonlinearities can produce excess distortions that lead to model parameters that are difficult to interpret, and to inaccurate predictions for new out-of-distribution (OOD) data from previously unseen conditions.; We address these limitations through a process we term Structural Curvature Decomposition (SCD).
- **Datasets:** MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31348v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: To uncover this organization from data, many nonlinear dimensionality reduction techniques construct models by preserving structure in the measured high-dimensional data along low-dimensional spaces.; We address these limitations through a process we term Structural Curvature Decomposition (SCD).; To demonstrate its utility, we apply SCD on single-cell RNA sequencing (scRNA-seq) and bulk RNA-seq datasets for development, cell differentiation, and cancer gene expression, and find that SCD outperforms other methods ; Broadly, we anticipate that applying SCD to data-driven models will enable more robust, predictive, and generalizable models in any high-dimensional system with emergent low-dimensional behavior.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
