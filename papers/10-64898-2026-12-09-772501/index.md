# Single-cell perturbation and outcome prediction in CAR-T therapy with CAR-CellGemma

- Paper: [10-64898-2026-12-09-772501](https://www.biorxiv.org/content/10.64898/2026.12.09.772501v2)
- Authors: Ling, R., Zhang, C., Zhou, G., Xiong, G., Li, K., Chen, D., Chen, M., Zhou, R.
- Published: 2026-12-23 · Venue: bioRxiv
- Citations: 1 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Chimeric antigen receptor T-cell (CAR-T) therapy induces durable remissions in hematologic malignancies and refractory autoimmune diseases, yet clinical efficacy remains constrained by T-cell exhaustion, variable co-stimulatory signaling, and immunosuppressive tumor microenvironments. Here, we harmonize 49 human single-cell RNA sequencing cohorts comprising 5,553,113 quality-controlled cells, 546 patients or donors, and 19,662 paired transitions across 20,273 genes to train CAR-CellGemma, a language-conditioned continuous perturbation model built on a low-rank adapted CellGemma-E4B backbone and bounded feature-wise linear modulation (FiLM). CAR-CellGemma predicts whole-transcriptome perturbation residuals in a single forward pass. Across held-out benchmarks, it surpasses linear, graph, and single-cell foundation-model baselines on unseen genetic perturbations and generalizes across six external clinical centers. Removing the language backbone degrades six-module CAR pathway concordance sixfold (+0.301 versus +0.050). Applied zero-shot to a blind clinical lymphoma infusion product, an in silico screen of 36 edits and CAR constructs recovers validated epigenetic and checkpoint enhancers of stemness (SUV39H1, DNMT3A, PDCD1, TCF7, ID3, NR4A1) over T-cell receptor and effector knockout controls (8/8 controls negative; P = 0.0063). Transferred without exposure to clinical outcome labels across 446 baseline patients, CAR-CellGemma stratifies clinical response (AUROC = 0.638) and complete response (AUROC = 0.640) across unseen hospitals, and early post-infusion landmark updating improves progression-free survival stratification (disease-stratified C-index = 0.747; Harrell C = 0.778).

## Summary (pipeline, original wording)

_No summary generated._
