# Mapping spatial gradients in spatial transcriptomics data with score matching

- Paper: [10-1101-2025-11-24-690257](https://www.biorxiv.org/content/10.1101/2025.11.24.690257v2)
- Authors: Wang, A., Geman, D., Chitra, U., Younes, L.
- Published: 2026-12-24 · Venue: bioRxiv
- Citations: 4 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Spatial transcriptomics (ST) technologies measure the spatial distribution of mRNA transcripts in tissue slices, enabling the systematic study of spatial patterns of gene expression. A central challenge is to infer continuous spatial variation in cell state from ST data. Such variation is naturally described by the spatial gradient of a continuous gene expression function that describes the expected number of mRNA transcripts at each location in a tissue slice. However, existing methods for modeling continuous spatial variation from ST data either do not accurately model discrete transcript observations, or make the highly restrictive assumption that the expression of all genes varies along a single spatial axis. We introduce SLOPER (for Score-based Learning Of Poisson-modeled Expression Rates), a score-based probabilistic framework for accurately and efficiently quantifying continuous spatial variation in gene expression from ST data. SLOPER models transcript locations using an inhomogeneous Poisson point process (IPPP) and uses score matching to learn a spatial gradient for each gene. Further, SLOPER integrates the learned spatial gradients by solving a Poisson equation in order to learn spatial potential functions that describe different axes of continuous spatial variation. SLOPER is applicable to both sequencing- and imaging-based ST data; importantly, by directly modeling transcript locations, SLOPER enables cell segmentation-free analysis of imaging-based ST data. We demonstrate that the spatial gradients and potential functions learned by SLOPER lead to more accurate identification of tissue organization, spatially variable gene modules, and continuous spatial variation in cell state compared to existing methods.

## Summary (pipeline, original wording)

_No summary generated._
