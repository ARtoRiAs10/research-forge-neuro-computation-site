# PHACTn enables training-free, context-independent inference of nucleotide variant tolerance across the genome

- Paper: [10-64898-2026-09-08-750126](https://www.biorxiv.org/content/10.64898/2026.09.08.750126v3)
- Authors: Yildirim, C., Kuru, N., Adebali, O.
- Published: 2026-12-23 · Venue: bioRxiv
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Accurate prediction of single-nucleotide variant (SNV) tolerability across the entire human genome remains a fundamental challenge in computational genomics, particularly for non-coding regions where the regulatory landscape is vast and poorly understood. Machine learning classifiers can suffer from data circularity and demographic bias, while genomic language models demand massive computational resources and offer little biological interpretability. Here, we present PHACTn (Phylogeny-Aware Computing of Tolerance for nucleotide variants), a training-free method that infers nucleotide variant tolerability by traversing the mammalian phylogenetic tree and explicitly modeling the evolutionary independence of observed substitutions and their distance from the query species. Without training or GPU requirements, PHACTn outperforms all evaluated tools on non-coding variants from ClinVar and gnomAD and on non-coding variants associated with Mendelian diseases curated from OMIM. It is also competitive on coding and splicing variants and the strongest performer on variants where existing tools disagree. These results show that principled probabilistic phylogenetic modeling captures evolutionary constraint signals that large-scale sequence models do not fully recover, offering a powerful, accessible, and mechanistically transparent alternative for genome-wide variant effect prediction.

## Summary (pipeline, original wording)

_No summary generated._
