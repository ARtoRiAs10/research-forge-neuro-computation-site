# $χ_0$: Empirical Laws Guide Atomistic Modeling at Scale

- Paper: [2612.35451](https://arxiv.org/abs/2612.35451v1)
- Authors: Eric Qu, Tobias Kreiman, Kelvin Lee, Atul Thakur, Yutong Bai, Aditi S. Krishnapriyan
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #38 · Score: 0.2964
- Topics: Connectomics

## Abstract

Computational modeling underpins advances across physics, chemistry, and materials science, and growing quantum mechanical datasets and compute create an opportunity for more general atomistic models. We show that empirical laws can systematically guide this scaling of resources, informing chemistry-dependent data sampling, compute-optimal model sizes, and hyperparameters, while also predicting how learned physical properties improve with scale. To study these scaling laws and efficiently leverage modern hardware, we develop $χ_0$, a graph-free model that learns atomic locality from data. With a single set of weights, $χ_0$ achieves state-of-the-art performance on both experimental and computational evaluations covering molecules, catalysts, and materials. We show that $χ_0$ deploys practically at scale: distillation produces faster models while retaining accuracy, and less than an hour of fine-tuning adapts the model to higher levels of theory, enabling modeling across electrolytes, catalyst surfaces, and billion-atom systems. As data and compute expand, pairing general architectures with empirical scaling laws offers a principled path to exploring new chemistries and objectives without costly redesign for each task. We hope $χ_0$ provides a framework for harnessing these growing resources and look forward to working with the community to push the frontier of data-driven chemistry. We open-source our models at https://ask-berkeley.github.io/chi .

## Summary (pipeline, original wording)

- **Problem:** Computational modeling underpins advances across physics, chemistry, and materials science, and growing quantum mechanical datasets and compute create an opportunity for more general atomistic models.
- **Method:** We show that empirical laws can systematically guide this scaling of resources, informing chemistry-dependent data sampling, compute-optimal model sizes, and hyperparameters, while also predicting how learned physical properties improve with scale.
- **Key result:** We show that empirical laws can systematically guide this scaling of resources, informing chemistry-dependent data sampling, compute-optimal model sizes, and hyperparameters, while also predicting how learned physical properties improve with scale.
- **Claimed novelty:** As data and compute expand, pairing general architectures with empirical scaling laws offers a principled path to exploring new chemistries and objectives without costly redesign for each task.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $χ_0$; $χ_0$; $χ_0$
- **Source:** https://arxiv.org/abs/2612.35451v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, design, deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We show that empirical laws can systematically guide this scaling of resources, informing chemistry-dependent data sampling, compute-optimal model sizes, and hyperparameters, while also predicting how learned physical pr; To study these scaling laws and efficiently leverage modern hardware, we develop $χ_0$, a graph-free model that learns atomic locality from data.; We show that $χ_0$ deploys practically at scale: distillation produces faster models while retaining accuracy, and less than an hour of fine-tuning adapts the model to higher levels of theory, enabling modeling across el; We hope $χ_0$ provides a framework for harnessing these growing resources and look forward to working with the community to push the frontier of data-driven chemistry.; We open-source our models at https://ask-berkeley.github.io/chi .
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
