# Wasserstein-Barycenter Parts for Robust Visual Retrieval

- Paper: [2612.37547](https://arxiv.org/abs/2612.37547v1)
- Authors: Dao Sy Duy Minh, Tran Chi Nguyen, Trung-Kiet Huynh, Phu-Hoa Pham, Phu Quy Nguyen Lam, Long Tran-Thanh
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #38 · Score: 0.3683
- Topics: Computational Neuroscience Models

## Abstract

Visual retrieval has to work under severe nuisance more and more often, where changes in sensor, viewpoint or modality alter the pixels but not the identity of the target. Such changes wash out texture and colour, while the layout of recurring local parts often survives. Part-based methods already find these parts, but they usually summarise each part with a single mean vector, the slot mean. We argue that this is insufficient: after this averaging step only the part mean is retained, which is not enough for accurate retrieval. To address this issue, we propose WBPrior, a lightweight plug-and-play part representation that brings a layout prior into retrieval. Each patch predicts a mean vector and a positive variance, which together define a diagonal Gaussian; the square root of the variance is a learned scale vector. Each part then becomes the 2-Wasserstein barycenter of the Gaussians assigned to it: the single Gaussian closest on average to all of them in optimal-transport distance. For diagonal Gaussians this barycenter has an exact closed form, so every part carries a mean vector and a learned scale vector with negligible additional aggregation cost. In a controlled study that changes only this step, the slot mean breaks down on corrupted images and performs worse than the global image descriptor used alone. The barycenter repairs this failure, and it helps most where appearance is most degraded. The same head makes each of seven published cross-view retrievers more robust. It is also competitive with specialised systems on drone geo-localisation, sketch retrieval and aerial-ground person re-identification. Robust retrieval depends not only on how parts are found, but also on how each part is represented.

## Summary (pipeline, original wording)

- **Problem:** Visual retrieval has to work under severe nuisance more and more often, where changes in sensor, viewpoint or modality alter the pixels but not the identity of the target.
- **Method:** To address this issue, we propose WBPrior, a lightweight plug-and-play part representation that brings a layout prior into retrieval.
- **Key result:** Each part then becomes the 2-Wasserstein barycenter of the Gaussians assigned to it: the single Gaussian closest on average to all of them in optimal-transport distance.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** The barycenter repairs this failure, and it helps most where appearance is most degraded.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37547v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We argue that this is insufficient: after this averaging step only the part mean is retained, which is not enough for accurate retrieval.; To address this issue, we propose WBPrior, a lightweight plug-and-play part representation that brings a layout prior into retrieval.; Each part then becomes the 2-Wasserstein barycenter of the Gaussians assigned to it: the single Gaussian closest on average to all of them in optimal-transport distance.; In a controlled study that changes only this step, the slot mean breaks down on corrupted images and performs worse than the global image descriptor used alone.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
