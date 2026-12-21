# Alignment of embedding spaces using linear transformation to enable multi-modal cancer data projection

- Paper: [10-64898-2026-12-16-774647](https://www.biorxiv.org/content/10.64898/2026.12.16.774647v1)
- Authors: Coulter, K., Kolluri, P., Dulal, A., Song, X., Searcy, J., Ellrott, K.
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #41 · Score: 0.2741
- Topics: EEG/fMRI Analysis

## Abstract

Machine learning models such as neural networks that encode high-dimensional data into compact embedding spaces enable complex biological information to be represented in a lower-dimensional and more tractable form. Autoencoders have been shown to learn encoder/decoder pairs that map transcriptomic measurements into latent representations while preserving the key biological signal. Because each autoencoder-based embedding space depends on the specific training data and on the random initialization of the network weights, the latent patterns discovered in one model are likely not directly transferable to another. In this work, we show that, despite this inherent variability, it is possible to learn deterministic transformations that map one autoencoder embedding space onto another. We leverage alignment transforms composed of orthogonal rotation, scaling, and translation, preserving relative distances and angles between points in the latent space to construct an autoencoder-based framework that simultaneously performs alignment, batch correction and signal imputation across disparate omics modalities. The approach is validated on publicly available multi-platform transcriptomic datasets, where transformed embeddings are shown to reduce batch-specific variance while maintaining or improving downstream predictive performance relative to conventional batch-correction techniques. These results suggest that inter-embedding mappings based on orthonormal rotations provide a principled, generalizable strategy for harmonizing heterogeneous high-dimensional biological data.

## Summary (pipeline, original wording)

- **Problem:** Machine learning models such as neural networks that encode high-dimensional data into compact embedding spaces enable complex biological information to be represented in a lower-dimensional and more tractable form.
- **Method:** In this work, we show that, despite this inherent variability, it is possible to learn deterministic transformations that map one autoencoder embedding space onto another.
- **Key result:** The approach is validated on publicly available multi-platform transcriptomic datasets, where transformed embeddings are shown to reduce batch-specific variance while maintaining or improving downstream predictive performance relative to conventional batch-correction techniques.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://www.biorxiv.org/content/10.64898/2026.12.16.774647v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In this work, we show that, despite this inherent variability, it is possible to learn deterministic transformations that map one autoencoder embedding space onto another.; We leverage alignment transforms composed of orthogonal rotation, scaling, and translation, preserving relative distances and angles between points in the latent space to construct an autoencoder-based framework that sim
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
