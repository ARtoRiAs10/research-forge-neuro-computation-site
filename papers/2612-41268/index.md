# Beyond Full Rank: Jacobian Volume Inversion in Gaussianized JEPAs

- Paper: [2612.41268](https://arxiv.org/abs/2612.41268v1)
- Authors: Recep Kerem Çelik, Can Göloğlu
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #16 · Score: 0.3995
- Topics: Neuromorphic Hardware

## Abstract

Joint-embedding models such as LeJEPA train an encoder to map data to a standard Gaussian while giving augmented views the same embedding. If an invertible encoder met the Gaussian goal exactly, the volume change measured by its Jacobian would track data density. JEPA-SCORE exploits this link, using the Jacobian log-volume as a zero-shot density score, e.g. for out-of-distribution (OOD) detection. We show the score can rank inputs backwards even when embeddings look healthy. On FashionMNIST and CIFAR-10, Gaussianized 32-dimensional heads use over 98% of their rank, have low covariance error (at most 0.31), and support accurate linear probes (74.5-86.1% on the head, 80.0-89.3% on the backbone), yet OOD AUROC falls as low as 0.02 against chance 0.5. Pretrained LeJEPA, I-JEPA, DINO, and DINOv2 Vision Transformers likewise score patch-shuffled and semantically close OOD images above in-distribution ones, though most still rank unrelated textures and species correctly. We trace the inversion to view invariance: matching a Gaussian stretches regions where data are dense, while invariance flattens those same regions. In one dimension we prove LeJEPA's regularizer (SIGReg) caps the encoder's slope at a constant times 1/p(x), so the densest regions get the tightest cap; a KL objective contains a barrier that prevents this. For encoders that reduce dimension, invariance to crops and color changes can shrink the Jacobian around the training data without disturbing the Gaussian fit. We also prove rescaled random-projection sketches of the log-volume are biased upward on anisotropic spectra; the core bounds are checked in Lean 4. Rank, covariance, and probe accuracy do not certify a Jacobian-based OOD score, so its ranking should be tested directly before use.

## Summary (pipeline, original wording)

- **Problem:** Joint-embedding models such as LeJEPA train an encoder to map data to a standard Gaussian while giving augmented views the same embedding.
- **Method:** We show the score can rank inputs backwards even when embeddings look healthy.
- **Key result:** On FashionMNIST and CIFAR-10, Gaussianized 32-dimensional heads use over 98% of their rank, have low covariance error (at most 0.31), and support accurate linear probes (74.5-86.1% on the head, 80.0-89.3% on the backbone), yet OOD AUROC falls as low as 0.02 against chance 0.5.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** CIFAR-10, MNIST
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.41268v1
- **Key numbers:**
  - 10 reported value — On FashionMNIST and CIFAR-10, Gaussianized 32-dimensional heads use over 98% of their rank, have low covariance error (at most 0.31), and support accurate linear probes (74.5-86.1% on the head, 80.0-8 (source: https://arxiv.org/abs/2612.41268v1)
  - 32 reported value — On FashionMNIST and CIFAR-10, Gaussianized 32-dimensional heads use over 98% of their rank, have low covariance error (at most 0.31), and support accurate linear probes (74.5-86.1% on the head, 80.0-8 (source: https://arxiv.org/abs/2612.41268v1)
  - 98 reported value (%) — On FashionMNIST and CIFAR-10, Gaussianized 32-dimensional heads use over 98% of their rank, have low covariance error (at most 0.31), and support accurate linear probes (74.5-86.1% on the head, 80.0-8 (source: https://arxiv.org/abs/2612.41268v1)
  - 0.31 reported value — On FashionMNIST and CIFAR-10, Gaussianized 32-dimensional heads use over 98% of their rank, have low covariance error (at most 0.31), and support accurate linear probes (74.5-86.1% on the head, 80.0-8 (source: https://arxiv.org/abs/2612.41268v1)
  - 74.5 reported value — On FashionMNIST and CIFAR-10, Gaussianized 32-dimensional heads use over 98% of their rank, have low covariance error (at most 0.31), and support accurate linear probes (74.5-86.1% on the head, 80.0-8 (source: https://arxiv.org/abs/2612.41268v1)
  - 86.1 reported value (%) — On FashionMNIST and CIFAR-10, Gaussianized 32-dimensional heads use over 98% of their rank, have low covariance error (at most 0.31), and support accurate linear probes (74.5-86.1% on the head, 80.0-8 (source: https://arxiv.org/abs/2612.41268v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: If an invertible encoder met the Gaussian goal exactly, the volume change measured by its Jacobian would track data density.; We show the score can rank inputs backwards even when embeddings look healthy.; We trace the inversion to view invariance: matching a Gaussian stretches regions where data are dense, while invariance flattens those same regions.; In one dimension we prove LeJEPA's regularizer (SIGReg) caps the encoder's slope at a constant times 1/p(x), so the densest regions get the tightest cap; a KL objective contains a barrier that prevents this.; We also prove rescaled random-projection sketches of the log-volume are biased upward on anisotropic spectra; the core bounds are checked in Lean 4.
- Inputs: paper abstract and metadata; dataset: CIFAR-10; dataset: MNIST
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
