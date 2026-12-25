# sctrial: Design-Aware Participant-Level Inference for Longitudinal Single-Cell Studies

- Paper: [10-64898-2026-04-02-716219](https://www.biorxiv.org/content/10.64898/2026.04.02.716219v2)
- Authors: Vasanthakumari, P., Valencia, I., Aghmiouni, M. R., Magana, B., Osrodek, M., Le, A., Coleman, K., Omar, M. N.
- Published: 2026-12-22 · Venue: bioRxiv
- Citations: 1 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Background Longitudinal single-cell studies seek to determine how molecular programs change within participants and whether those changes differ between treatment or response groups. Unequal cell yields, repeated sampling, and heterogeneous responses make the choice of contrast and participant weighting central to interpretation. These studies require a framework that connects the clinical question to the quantity estimated, its uncertainty, and the participants supporting the result. Results We present sctrial, an open-source Python framework that maps longitudinal, paired, and cross-sectional study designs to participant-level estimands. Integrated with AnnData and scverse, sctrial combines difference-in-differences, within-participant changes, standardized between-group comparisons, and response-stratified contrasts with wild cluster bootstrap inference, participant-level permutation testing, influence diagnostics, individual trajectories, and pathway analysis matched to the original contrast. We evaluated sctrial across 93 hierarchical simulation scenarios comprising 32.0 million method-gene results, varying participant numbers, signal architecture, effect magnitude, cell yield, missing visits, arm imbalance, and effect heterogeneity. Its change-score implementation maintained global-null Type I error rates of 4.5-5.5%, with detection power comparable to calibrated pseudobulk methods. At 2,000 tested genes, this implementation completed analysis in 1.83 seconds, 5.8-fold faster than limma-voom and more than 70-fold faster than dreamlet and NEBULA on the benchmark hardware. We applied sctrial to six clinical datasets spanning triple-negative breast cancer chemoimmunotherapy, melanoma immunotherapy, COVID-19 severity, BNT162b2 vaccination, acute myeloid leukemia chemotherapy, and chimeric antigen receptor T cell therapy. Across the clinical applications, sctrial linked group-level estimates to individual trajectories, participant influence, and contrast-specific pathway enrichment. Conclusions sctrial provides a unified framework for estimating and interrogating molecular changes across clinical study designs. It connects treatment-arm comparisons, response-associated trajectories, and disease-severity differences to explicit estimands and participant-level evidence, supporting reproducible interpretation of clinical single-cell studies. Software, documentation, and tutorials are available at https://www.omar-lab.com/sctrial/.

## Summary (pipeline, original wording)

_No summary generated._
