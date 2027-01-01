# Circular Topological Transforms: Geometric Chirality with Completeness

- Paper: [2612.51048](https://arxiv.org/abs/2612.51048v1)
- Authors: Jorge Luiz Franco, Mattie Ji, Indradyumna Roy, Vikas Garg
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #26 · Score: 0.3848
- Topics: Connectomics

## Abstract

Geometric graphs such as point clouds, 3D shapes, and molecular conformations require representations that are both (1) \emph{$\operatorname{SE}(n)$-complete}, that representations agree if and only if they differ only by translations and rotations, and (2) \emph{chirality-aware}, that distinct geometries and their mirror images remain distinguishable. Existing approaches do not provide both properties at scale. Many $\operatorname{SE}(n)$-invariant geometric networks are limited by geometric Weisfeiler--Leman expressivity and capture chirality only locally, while popular topological directional transforms, such as the persistent homology transform (PHT), are injective (can distinguish any shape), but therefore not $\operatorname{SE}(n)$-complete. In this work, we propose \emph{Circular Topological Transforms} (CIRCUiT), a principled methodology that turns admissible injective directional transforms such as the PHT to be both $\operatorname{SE}(n)$-complete and chirality-aware on shape classes admitting an equivariant frame. Our construction organizes directional information into ordered circular scans invariant to proper rotations, whereas reflections reverse the scan on appropriate discretizations. We also show that two naive approaches (group averaging and best-directions canonicalization) to symmetrizing directional transforms will fail to detect chirality. Applying our methodology to the PHT, \textsc{Circ-PHT} achieves perfect chirality-sensitive retrieval on multiple molecular benchmarks and captures long-range chirality across all tested graph distances without the increase in graph density required by the evaluated equivariant transformer. Code is available at https://github.com/Aalto-QuML/Circuit

## Summary (pipeline, original wording)

- **Problem:** Geometric graphs such as point clouds, 3D shapes, and molecular conformations require representations that are both (1) \emph{$\operatorname{SE}(n)$-complete}, that representations agree if and only if they differ only by translations and rotations, and (2) \emph{chirality-aware}, that distinct geometries and their mirror images remain distinguishable.
- **Method:** In this work, we propose \emph{Circular Topological Transforms} (CIRCUiT), a principled methodology that turns admissible injective directional transforms such as the PHT to be both $\operatorname{SE}(n)$-complete and chirality-aware on shape classes admitting an equivariant frame.
- **Key result:** Geometric graphs such as point clouds, 3D shapes, and molecular conformations require representations that are both (1) \emph{$\operatorname{SE}(n)$-complete}, that representations agree if and only if they differ only by translations and rotations, and (2) \emph{chirality-aware}, that distinct geometries and their mirror images remain distinguishable.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Geometric graphs such as point clouds, 3D shapes, and molecular conformations require representations that are both (1) \emph{$\operatorname{SE}(n)$-complete}, that representations agree if and only if they differ only by translations and rotations, and (2) \emph{chirality-aware}, that distinct geometries and their mirror images remain distinguishable.; We also show that two naive approaches (group averaging and best-directions canonicalization) to symmetrizing directional transforms will fail to detect chirality.
- **Datasets:** none
- **Equations (LaTeX):** $\operatorname{SE}(n)$; $\operatorname{SE}(n)$; $\operatorname{SE}(n)$
- **Source:** https://arxiv.org/abs/2612.51048v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Geometric graphs such as point clouds, 3D shapes, and molecular conformations require representations that are both (1) \emph{$\operatorname{SE}(n)$-complete}, that representations agree if and only if they differ only b; Many $\operatorname{SE}(n)$-invariant geometric networks are limited by geometric Weisfeiler--Leman expressivity and capture chirality only locally, while popular topological directional transforms, such as the persisten; In this work, we propose \emph{Circular Topological Transforms} (CIRCUiT), a principled methodology that turns admissible injective directional transforms such as the PHT to be both $\operatorname{SE}(n)$-complete and ch; We also show that two naive approaches (group averaging and best-directions canonicalization) to symmetrizing directional transforms will fail to detect chirality.; Applying our methodology to the PHT, \textsc{Circ-PHT} achieves perfect chirality-sensitive retrieval on multiple molecular benchmarks and captures long-range chirality across all tested graph distances without the incre
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
