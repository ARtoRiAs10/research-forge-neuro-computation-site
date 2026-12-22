# What Matters When Distilling a Chest X-Ray Foundation Model into an Efficient Student? A Controlled Study under Teacher-Familiar and Teacher-Unseen Cohorts

- Paper: [2612.35144](https://arxiv.org/abs/2612.35144v1)
- Authors: Muhammad Awais Tariq, Tehseen Zia, Iqrar Abbas
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Distilling domain-pretrained Vision Transformers into compact backbones offers a practical path to efficient chest X-ray (CXR) deployment, yet what actually drives cross-hospital generalization remains unclear. We conduct a controlled empirical study of RAD-DINO ViT-B/14 distillation on CheXpert-small across six evaluation panels: unseen VinDr-CXR and teacher-familiar NIH, MIMIC-CXR (validation, manual, automatic), and BRAX. Under matched foundations and 6-epoch budgets, we compare clean distillation (Clean-KD), patient-bank Fourier amplitude mixing with view-matched teacher targets (PB-FKD), and three-seed control experiments (No-KD, Photometric Jitter, Fourier + Clean Teacher, Random-Donor FDA), alongside ResNet-50 KD and native $518^2$ teacher evaluation. Clean-KD gained 4.08 percentage points of mean VinDr AP over No-KD. View-matched teacher targets improved mean AUROC over clean teacher targets on all six panels. PB-FKD had small, endpoint-specific effects relative to Clean-KD on both tested backbones. Photometric jitter exceeded PB-FKD on both NIH endpoints.

## Summary (pipeline, original wording)

_No summary generated._
