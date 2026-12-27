# Beyond the noisy ground truth: when do in silico predictions outperform spatial transcriptomics observations?

- Paper: [10-64898-2026-12-11-773232](https://www.biorxiv.org/content/10.64898/2026.12.11.773232v2)
- Authors: Vert, J.-P.
- Published: 2026-12-24 · Venue: bioRxiv
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Spatial transcriptomics (ST) measurements are routinely used as the ground truth to benchmark methods that predict gene expression from histology. Yet each measurement is itself a noisy, low-count sample of the true expression, so a prediction may be closer to the truth than the measurement it is compared with. We show that, when prediction and measurement errors are independent given the truth, the correlation between prediction and measurement factorizes into the product of their correlations with the truth. This yields a simple criterion for when the prediction is more accurate than the measurement, which can be tested from observed data alone. We provide estimators of measurement precision, a bootstrap test validated on held-out counts, and an estimate of the fraction of genes on which the prediction wins. With predictors built on the M-Optimus foundation model, we estimate that, on the scale of gene proportions, the prediction is more accurate than the Visium measurement for 35--71% of tested genes when trained on other regions of the same slide, 27% when trained on other patients, and 18% (prostate) to 32% (breast and rectum) when used zero-shot, without any training on these data. On the more precise Xenium measurements, the zero-shot prediction still wins for 8% of genes with the 5,000-gene panel and 2% with standard panels. Prediction from histology can therefore denoise, and not merely imitate, spatial transcriptomics.

## Summary (pipeline, original wording)

_No summary generated._
