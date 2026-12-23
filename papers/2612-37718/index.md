# DReg: Distributional Registration for Dynamic Risk Prediction with an Unknown Time Origin

- Paper: [2612.37718](https://arxiv.org/abs/2612.37718v1)
- Authors: Mehrdad Mohammadi, Douglas G. Simpson
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Dynamic prediction in longitudinal studies often conditions on age or disease duration measured from an estimated rather than observed origin, leading to systematic timing errors. We propose distributional registration (DReg), a modular approach that constructs a calibrated age from pre-landmark biomarker histories before modeling residual event risk. The method aligns individual biomarker histories with age-indexed population templates through a weighted maximum mean discrepancy criterion between kernel mean embeddings, allowing timing information to arise from changes in the biomarker distribution rather than only from mean trajectories. We establish identification and consistency results, characterize the prediction information gap created by an unknown origin, and derive finite-history bounds showing how biomarker timing information, template accuracy, within-subject dependence, and optimization error affect origin recovery and prediction. DReg avoids specifying a parametric longitudinal biomarker model. In simulations, it outperforms mixed-model landmarking, joint-model and machine-learning competitors in most settings, and nearly always when the mixed and joint models use misspecified longitudinal working models. In the Multicenter AIDS Cohort Study, calibrated landmarking substantially improves discrimination relative to landmarking on the recorded clock. The approach is most useful when origin-time error affects prediction and the biomarker history contains information about biological progression.

## Summary (pipeline, original wording)

_No summary generated._
