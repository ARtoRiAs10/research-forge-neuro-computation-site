# SpliceVI: joint modeling of alternative splicing and gene expression at single-cell resolution

- Paper: [10-1101-2025-11-26-690853](https://www.biorxiv.org/content/10.1101/2025.11.26.690853v2)
- Authors: Vaidyanathan, S., Isaev, K., Zweig, A., Knowles, D. A.
- Published: 2026-12-25 · Venue: bioRxiv
- Citations: 2 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Motivation: Measuring cell-type-specific alternative splicing remains difficult at single-cell resolution. Full-length protocols such as Smart-seq2 and combinatorial-indexing methods such as EasySci capture splice junction reads alongside gene expression, but coverage per cell is sparse. Which junctions are detected therefore depends largely on which genes a cell expresses, confounding splicing with expression. Sparse coverage leaves pseudobulk tests such as LeafCutter unable to test most alternative splicing events, especially in rare cell types. Results: We present SpliceVI, a multimodal variational autoencoder of gene expression and alternative splicing in single cells. Its partial splicing encoder uses only detected junctions and centers each junction's usage on its population average. To test whether a method separates expression from splicing variation, we propose two evaluations that induce a controlled usage shift or remove splicing signal by resampling. Across 132,706 cells from two mouse atlases, only SpliceVI and LeafletFA of five splicing models passed both. SpliceVI accurately imputed junction usage for events masked from its encoder, including known differences between neuron types. In Smart-seq mouse brain cells downsampled to EasySci depth, SpliceVI recovered three times as many full-depth differentially spliced junctions as LeafCutter at equal precision, and outperformed an unfiltered pseudobulk test at low read support. In the EasySci atlas of over a million nuclei, most junctions SpliceVI found differentially spliced were in events LeafCutter could not test. Of those with enough reads in unseen nuclei, nearly all replicated. These include a known isoform switch in rare Purkinje neurons and a candidate neuron-enriched Slain1 exon.

## Summary (pipeline, original wording)

_No summary generated._
