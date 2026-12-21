# kRISP-meR: A Reference-free Guide-RNA Design Tool for CRISPR/Cas9

- Paper: [10-1101-869115](https://www.biorxiv.org/content/10.1101/869115v3)
- Authors: Hera, M. R., Navid, W. A. A., Udoy, F. A., Rahman, A., Pachter, L., Rahman, A.
- Published: 2026-12-18 · Venue: bioRxiv
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Designing specific guide RNAs for CRISPR/Cas9 typically relies on reference genomes, which limits the applicability in non-model organisms and fails to account for individual-specific genomic variations. To address this, we present a reference-free method for single-guide RNA (sgRNA) design that operates directly on raw sequencing reads, implemented in a tool called kRISP-meR. Instead of relying on whole genome assembly, kRISP-meR models the k-mer frequency spectrum of the sequencing data using an Expectation-Maximization (EM) algorithm and uses a probabilistic model to calculate the expected number of cuts for candidate gRNAs by estimating genomic copy numbers. Results on datasets from three different organisms show that the expected cuts estimated by kRISP-meR from reads agree closely with those computed from reference assemblies. Furthermore, analysis of human and rice sequencing data reveals that kRISP-meR successfully detects and filters candidate gRNAs within repetitive genomic regions with high off-target risk, highlighting its importance for gRNA design when references are unavailable or incomplete.

## Summary (pipeline, original wording)

_No summary generated._
