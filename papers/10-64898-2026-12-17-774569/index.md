# How well does a single AlphaFold structure predict HDX-MS? A benchmark of 1,454 public datasets using CaudipteryX

- Paper: [10-64898-2026-12-17-774569](https://www.biorxiv.org/content/10.64898/2026.12.17.774569v1)
- Authors: Bhattacharjee, R., Masson, G. R.
- Published: 2026-12-19 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Hydrogen deuterium exchange mass spectrometry (HDX-MS) is widely used to study protein dynamics and interactions. Interpreting HDX data structurally usually requires a protein model that maps solvent uptake in three-dimensional space. Recent methods fit ensembles of structures to HDX data, but most experimentalists work with a single experimental or AlphaFold structure, and few forward models have been tested at scale against peptide-level data on single structures. Here we present CaudipteryX, an open-source program that predicts peptide-level deuterium uptake from a single structure. It uses the Best and Vendruscolo (BV) protection-factor model with intrinsic exchange rates corrected for pH, temperature and D2O content. We curated a benchmark databank from public HDX-MS deposits: 536,851 measurements from 147 studies of 261 proteins producing 1,454 datasets, with labelling conditions, time units and back-exchange handling checked against each study's own files. Predictions from AlphaFold structures using the BV model agreed with measured uptake with a pooled Pearson r of 0.59 (RMSE 0.28, the median dataset had r = 0.68 and the median study r = 0.67). X-ray structures performed no better. Using 2,343 partially misfolded decoys of 237 proteins, we found HDX-MS readily identified unfolded segments and misplaced structural elements (correct structure preferred in 90% and 84% of cases) but detected register shifts in only about 65% of cases. Normalising each peptide to a fully deuterated control improved agreement in each study where this was possible. Inclusion of fitted per-peptide loss factors, electrostatic terms and alternative reference rates were systematically tested and each failed to significantly improve the fit. CaudipteryX and the benchmark databank provide a baseline for structure-based interpretation of HDX-MS and a test set for ensemble methods.

## Summary (pipeline, original wording)

_No summary generated._
