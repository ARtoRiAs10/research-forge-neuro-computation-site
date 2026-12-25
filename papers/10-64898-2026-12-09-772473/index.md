# Beyond Binding: Defining and Benchmarking Site-Level Perturbation Response in miRNA Target-Site Predictors

- Paper: [10-64898-2026-12-09-772473](https://www.biorxiv.org/content/10.64898/2026.12.09.772473v2)
- Authors: Hu, Y., Xu, Q., Li, X., Liao, C.
- Published: 2026-12-22 · Venue: bioRxiv
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

MicroRNA (miRNA) target-site predictors, trained only to recognise binding, are used to judge whether sequence variants in target sites weaken regulation, yet whether their score changes follow measured effects has not been tested. We formalize the property this use relies on, site-level perturbation response, as an evaluation task with four endpoints: the direction of an edit's effect, the ordering of edits, the response to the part of the duplex that changed, and whether an edit has an effect at all. Because perturbation data contain shortcuts, each primary metric is built so that a predictor-free reference scores 0.5. We benchmark seven predictors on three experimental resources: 1,895 curated wild-type-mutant pairs, 2,277 double mutants of a miR-17 site and 5,040 reporter site pairs. Conventional metrics mostly measured shortcuts: a seed-match lookup reached 0.950 concordance, and a position-based heuristic exceeded every predictor on the mutagenesis landscape. After control, the capabilities dissociated and no predictor was reliable in every scenario. Classical tools led on noncanonical sites but could not rank substitutions at the same positions, and most predictors defaulted to one direction when seed-3' spacing changed. We release the benchmark with scenario-specific guidance for choosing predictors.

## Summary (pipeline, original wording)

_No summary generated._
