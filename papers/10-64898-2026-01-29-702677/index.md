# ARUNA: Slice-based self-supervised imputation for upscaling DNA methylation sequencing assays

- Paper: [10-64898-2026-01-29-702677](https://www.biorxiv.org/content/10.64898/2026.01.29.702677v2)
- Authors: Singh, J., Lee, W.-h., Yu, G., Yao, V.
- Published: 2026-12-26 · Venue: bioRxiv
- Citations: 1 (1 influential)
- Rank: #24 · Score: 0.3773
- Topics: EEG/fMRI Analysis

## Abstract

\textbf{Motivation:} Reduced representation bisulfite sequencing (RRBS) offers a cost-effective alternative to whole-genome bisulfite sequencing (WGBS), but profiles only a small fraction of the genome biased towards CpG islands, limiting cross-platform integration. \\ \textbf{Results:} We introduce ARUNA, a self-supervised framework that reconstructs genome-wide methylomes from sparse RRBS without paired data or retraining. ARUNA learns local co-methylation and cross-sample covariation from public WGBS and outperforms state-of-the-art methods across held-out donors, tissues, and independent datasets. Applied to Down syndrome placenta samples, upscaling recovers candidate differentially methylated regions in CpG-poor loci not assayed by RRBS. In general, ARUNA opens existing RRBS cohorts to whole-genome analysis. \\ \textbf{Availability and Implementation:} Source code for ARUNA can be found at \href{https://github.com/ylaboratory/ARUNA}{https://github.com/ylaboratory/ARUNA}. \\ \textbf{Contact:} \href{vy@rice.edu}{vy@rice.edu}

## Summary (pipeline, original wording)

- **Problem:** \textbf{Motivation:} Reduced representation bisulfite sequencing (RRBS) offers a cost-effective alternative to whole-genome bisulfite sequencing (WGBS), but profiles only a small fraction of the genome biased towards CpG islands, limiting cross-platform integration.
- **Method:** \\ \textbf{Results:} We introduce ARUNA, a self-supervised framework that reconstructs genome-wide methylomes from sparse RRBS without paired data or retraining.
- **Key result:** \textbf{Motivation:} Reduced representation bisulfite sequencing (RRBS) offers a cost-effective alternative to whole-genome bisulfite sequencing (WGBS), but profiles only a small fraction of the genome biased towards CpG islands, limiting cross-platform integration.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://www.biorxiv.org/content/10.64898/2026.01.29.702677v2

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: \\ \textbf{Results:} We introduce ARUNA, a self-supervised framework that reconstructs genome-wide methylomes from sparse RRBS without paired data or retraining.; Applied to Down syndrome placenta samples, upscaling recovers candidate differentially methylated regions in CpG-poor loci not assayed by RRBS.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
