# From DMPs to DMRs: CMEnt, Characterization of Methylation through positional ENTanglement

- Paper: [10-64898-2026-12-17-774797](https://www.biorxiv.org/content/10.64898/2026.12.17.774797v1)
- Authors: Lemonidis, V., Op de Beeck, K., Vandamme, T., Vermeesch, J. R., Van Camp, G., Ibrahim, J.
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #10 · Score: 0.4025
- Topics: EEG/fMRI Analysis

## Abstract

Motivation: DNA methylation changes often affect neighboring CpGs. Regional analysis requires methods that can assemble independently selected differentially methylated positions (DMPs) while retaining links to their supporting evidence. Results: We present CMEnt (Characterization of Methylation through positional Entanglement), an R/Bioconductor package that assembles differentially methylated regions (DMRs) from user-defined seeds using within-group methylation correlations. CMEnt supports methylation arrays and sequencing data, including disk-backed Oxford Nanopore Technologies (ONT) datasets. Simulations showed competitive recovery of injected DMRs, with the highest mean base-pair F1-score and intersection over union in the ONT benchmark. Applications to acute myeloid leukemia and pancreatic ductal adenocarcinoma demonstrated regional summarization and functional annotation of differential methylation. In a whole-genome ONT dataset, CMEnt assembled 61,187 DMRs from 6.57 million retained seeds in approximately three hours. Availability and implementation: https://github.com/CMG-UA/CMEnt.

## Summary (pipeline, original wording)

- **Problem:** Motivation: DNA methylation changes often affect neighboring CpGs.
- **Method:** Results: We present CMEnt (Characterization of Methylation through positional Entanglement), an R/Bioconductor package that assembles differentially methylated regions (DMRs) from user-defined seeds using within-group methylation correlations.
- **Key result:** Simulations showed competitive recovery of injected DMRs, with the highest mean base-pair F1-score and intersection over union in the ONT benchmark.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** ONT
- **Equations (LaTeX):** none
- **Source:** https://www.biorxiv.org/content/10.64898/2026.12.17.774797v1
- **Key numbers:**
  - 61 reported value — In a whole-genome ONT dataset, CMEnt assembled 61,187 DMRs from 6.57 million retained seeds in approximately three hours. (source: https://www.biorxiv.org/content/10.64898/2026.12.17.774797v1)
  - 187 reported value — In a whole-genome ONT dataset, CMEnt assembled 61,187 DMRs from 6.57 million retained seeds in approximately three hours. (source: https://www.biorxiv.org/content/10.64898/2026.12.17.774797v1)
  - 6.57 reported value — In a whole-genome ONT dataset, CMEnt assembled 61,187 DMRs from 6.57 million retained seeds in approximately three hours. (source: https://www.biorxiv.org/content/10.64898/2026.12.17.774797v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: benchmark, application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Results: We present CMEnt (Characterization of Methylation through positional Entanglement), an R/Bioconductor package that assembles differentially methylated regions (DMRs) from user-defined seeds using within-group me
- Inputs: paper abstract and metadata; dataset: ONT
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
