# ALP-FINEv1.0: Investigating kilometre-scale super-resolution for bias-corrected climate projections over Switzerland

- Paper: [2612.31163](https://arxiv.org/abs/2612.31163v1)
- Authors: Shivanshi Asthana, Erwan Koch, Sven Kotlarski, Tom Beucler
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #42 · Score: 0.2915
- Topics: Neuromorphic Hardware

## Abstract

Regional climate models (RCMs) remain too coarse for local impact assessments, while km-scale dynamical ensembles remain expensive to run routinely. Machine-learning super-resolution (SR) could bridge this gap, but SR is mostly evaluated in idealised 'paired' settings, with coarse inputs derived from fine-scale observations. However, climate projections often require applying SR to bias-corrected (BC) runs with no daily correspondence to observations ('unpaired' setup). It is unclear what BC, SR and their interaction each contribute, and how the result compares with gridwise BC methods. Our ALP-FINEv1.0 framework separates the two: BC of RCM projections at their native ~12 km resolution, followed by SR trained on 1 km MeteoSwiss Spatial Analysis. For daily temperature and precipitation over Switzerland, we demonstrate our approach using three BC methods in combination with a deterministic U-Net and two generative SR models (residual diffusion and full-field conditional flow matching). We apply this BC+SR approach to three CMIP6 EUROCORDEX RCM simulations (SSP3-7.0), and undertake evaluation in both setups using a nine-year independent test set (2015--2023). While in the 'paired' setting, SR models outperform interpolation, the relative performance depends on the BC method in the 'unpaired' setup, with univariate BC providing the most robust inputs to SR models. 'Paired' benchmarks are thus an incomplete test of SR for climate projections, for which testing robustness to bias-corrected inputs, not only to warming, should become the standard. On trend preservation, all BC-SR chains stay within ~ 0.1 deg. of warming simulated by the RCM, whereas precipitation changes are largely affected by the BC method. Overall, combining univariate BC with SR offers an affordable route to km-scale projections where well-tuned km-scale dynamical ensembles remain unavailable.

## Summary (pipeline, original wording)

- **Problem:** However, climate projections often require applying SR to bias-corrected (BC) runs with no daily correspondence to observations ('unpaired' setup).
- **Method:** Machine-learning super-resolution (SR) could bridge this gap, but SR is mostly evaluated in idealised 'paired' settings, with coarse inputs derived from fine-scale observations.
- **Key result:** Our ALP-FINEv1.0 framework separates the two: BC of RCM projections at their native ~12 km resolution, followed by SR trained on 1 km MeteoSwiss Spatial Analysis.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Machine-learning super-resolution (SR) could bridge this gap, but SR is mostly evaluated in idealised 'paired' settings, with coarse inputs derived from fine-scale observations.; While in the 'paired' setting, SR models outperform interpolation, the relative performance depends on the BC method in the 'unpaired' setup, with univariate BC providing the most robust inputs to SR models.
- **Limitations:** Regional climate models (RCMs) remain too coarse for local impact assessments, while km-scale dynamical ensembles remain expensive to run routinely.; However, climate projections often require applying SR to bias-corrected (BC) runs with no daily correspondence to observations ('unpaired' setup).; Overall, combining univariate BC with SR offers an affordable route to km-scale projections where well-tuned km-scale dynamical ensembles remain unavailable.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31163v1
- **Key numbers:**
  - 12 reported value — Our ALP-FINEv1.0 framework separates the two: BC of RCM projections at their native ~12 km resolution, followed by SR trained on 1 km MeteoSwiss Spatial Analysis. (source: https://arxiv.org/abs/2612.31163v1)
  - 7.0 reported value — We apply this BC+SR approach to three CMIP6 EUROCORDEX RCM simulations (SSP3-7.0), and undertake evaluation in both setups using a nine-year independent test set (2015--2023). (source: https://arxiv.org/abs/2612.31163v1)
  - 2015 reported value — We apply this BC+SR approach to three CMIP6 EUROCORDEX RCM simulations (SSP3-7.0), and undertake evaluation in both setups using a nine-year independent test set (2015--2023). (source: https://arxiv.org/abs/2612.31163v1)
  - 2023 reported value — We apply this BC+SR approach to three CMIP6 EUROCORDEX RCM simulations (SSP3-7.0), and undertake evaluation in both setups using a nine-year independent test set (2015--2023). (source: https://arxiv.org/abs/2612.31163v1)
  - 0.1 reported value — On trend preservation, all BC-SR chains stay within ~ 0.1 deg. (source: https://arxiv.org/abs/2612.31163v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Our ALP-FINEv1.0 framework separates the two: BC of RCM projections at their native ~12 km resolution, followed by SR trained on 1 km MeteoSwiss Spatial Analysis.; For daily temperature and precipitation over Switzerland, we demonstrate our approach using three BC methods in combination with a deterministic U-Net and two generative SR models (residual diffusion and full-field condi; We apply this BC+SR approach to three CMIP6 EUROCORDEX RCM simulations (SSP3-7.0), and undertake evaluation in both setups using a nine-year independent test set (2015--2023).; of warming simulated by the RCM, whereas precipitation changes are largely affected by the BC method.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
