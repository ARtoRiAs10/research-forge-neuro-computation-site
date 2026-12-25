# Distance based feature selection for microRNA-cancer classification

- Paper: [2612.41404](https://arxiv.org/abs/2612.41404v1)
- Authors: Aljosa Marjanovic, Annika Betken, Catharina Gerarda Maria Groothuis-Oudshoorn, Johan de Rooij, Katharina Proksch
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

MicroRNA (miRNA) expression profiles are of interest as potential cancer biomarkers, but the large number of measured miRNAs and the need to consider combinations of features make informative panel selection challenging. We develop a geometry-driven feature selection framework that can be used to find subsets of miRNAs with significant distributional differences between groups in case/control studies. The method maximizes separation in the original feature space by comparing within-class and between-class interpoint distance distributions. We score candidate miRNA subsets using either probability-based comparisons of interpoint distances or the overlap of their distance distributions, combined with greedy bottom-up and top-down searches. We benchmark the approach on 11 independent tissue-derived GEO tumor-control studies spanning multiple tissues and tumor types. Across datasets, the stabilized bottom-up procedure typically returns small panels (often 4-20 miRNAs) while achieving mean AUC comparable to differential expression and standard selectors (ReliefF, mRMR, LASSO, ElasticNet). The comparison of search strategies showed that the top-down variant tends to retain larger panels, while the stabilized bottom-up procedure more consistently preserves competitive classification performance with substantially fewer selected miRNAs. A literature-based inspection of panels from colorectal and lung cancer datasets identifies selected miRNAs previously investigated in cancer-related studies. The study demonstrates that distance-distribution objectives can yield concise, interpretable miRNA signatures with competitive predictive performance across diverse cancer/control datasets.

## Summary (pipeline, original wording)

_No summary generated._
