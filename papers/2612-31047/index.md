# Machine-learning-based thunderstorm guidance from NWP: Quantification of the benefit of convection-permitting simulations

- Paper: [2612.31047](https://arxiv.org/abs/2612.31047v1)
- Authors: Kianusch Vahid Yousefnia, Guido Schröder, Manuel Baumgartner, Cristina Primo Ramos, Tobias Bölle
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Convection-permitting ensembles are expected to provide better thunderstorm guidance than convection-parameterizing ensembles, but their computational cost limits domain and ensemble sizes. We investigate whether machine-learning (ML) postprocessing changes the relative value of the two model types for hourly lightning forecasts up to 48 h. We compare forecasts over Central Europe from the convection-permitting ICON-D2-EPS (2 km, 20 members) and the convection-parameterizing ICON-EU-EPS (13 km, 40 members) of the German Meteorological Service, initialized daily in summer 2025. Each ensemble is postprocessed with a neural network that infers the probability of lightning from vertical profiles of NWP state variables, and with a neighborhood method based on the Lightning Potential Index (LPI). For ICON-D2-EPS, we use an existing ML model; for ICON-EU-EPS, we train SALAMA-EU on ICON-DREAM reanalysis. All systems predict lightning within 15 km and 1 h observed by the ground-based LINET network. When its member-wise output is averaged over the ensemble, SALAMA-EU retains its reanalysis skill in terms of resolution, and a saliency analysis indicates physically plausible patterns. With LPI-based guidance, the convection-permitting ensemble is more skillful at nearly all forecast hours. With ML-based guidance, its advantage is limited to the first 18 forecast hours, after which both are equally skillful. This shift mainly results from SALAMA-EU clearly outperforming LPI-based ICON-EU-EPS guidance; from forecast hour 3 on, it is competitive with the LPI-based guidance from the convection-permitting ensemble. ML-based postprocessing can thus substantially change the relative value of convection-permitting and convection-parameterizing ensembles for thunderstorm guidance.

## Summary (pipeline, original wording)

_No summary generated._
