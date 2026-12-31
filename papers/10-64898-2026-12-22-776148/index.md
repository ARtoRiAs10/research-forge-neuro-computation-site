# Calibrated Shrinkage Pooling and Transfer Boundaries for Zero-Shot CRISPRi Perturbation Prediction

- Paper: [10-64898-2026-12-22-776148](https://www.biorxiv.org/content/10.64898/2026.12.22.776148v1)
- Authors: Helal, M., Riedel, A.
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Profiling every human cell type with genome-scale CRISPR interference (CRISPRi) is costly and slow. Predicting knockdown responses zero-shot from existing screens could accelerate perturbation studies, yet what drives transfer accuracy remains unclear. We developed calibrated shrinkage pooling (CPOOL), keeping a shared cross-target mean while down-weighting cross-study noise, and Tether (Tether-v1/v2), extending CPOOL with a compact per-gene neural network. After leave-study-out cross-validation on 15 public CRISPRi screens, we evaluated profiled targets in two pre-registered blind tests: smooth muscle cells (HCASMC, 971 targets) and stimulated macrophages (THP-1, 563 targets). In HCASMC, pre-registered Tether-v1 reduced response-weighted MSE versus averaging (12.8%), ridge regression (14.5%) and PIE (17.1%), though zero-change and screen-average baselines gave similar reductions in additional comparisons. In THP-1, CPOOL and Tether reduced response-weighted MSE by 3.3%-4.3%, with Tether-v2 also outperforming the screen average and Tether-v1. Benchmark comparisons showed preserving the shared mean drove most gains, while neural corrections acted mainly as rescaling and unperturbed controls barely altered predictions in tested architectures. However, median split-half reliability was negative in all but one evaluated single-cell screen. In THP-1, equal weighting reversed ridge-regression rankings and lower MSE masked below-chance direction calls. Furthermore, amplitude shifts undermined uncertainty-interval coverage, while synthetic counts distorted single-cell distributions even at true means. Finally, simulated 20-target pilots improved scale calibration versus Tether-v1. Here, calibrated shrinkage pooling around a shared response drove most zero-shot accuracy without relying on unperturbed controls. Overcoming shallow-screen noise, cross-study scale shifts and metric traps requires noise-aware, multi-metric evaluation and small target-cell calibration pilots.

## Summary (pipeline, original wording)

_No summary generated._
