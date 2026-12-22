# CLASP: Elastic Shape Clustering of Closed Curves

- Paper: [2612.31135](https://arxiv.org/abs/2612.31135v1)
- Authors: Samuel V. Singh
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #11 · Score: 0.3794
- Topics: Neural Coding, Brain-Computer Interfaces, Connectomics

## Abstract

We introduce CLASP, a novel unified framework for cluster analysis of closed curves, functional data that trace a loop and return to their starting point, arising in applications such as vectorcardiography, cardiac imaging, and spirometry. Our framework features an ambient Gauss-Newton retraction onto the closure manifold, whose Gram matrix we show to be uniformly well conditioned; an FFT-based seed search whose candidate set provably contains the optimal starting point whenever its width bounds the elastic gain, at a fraction of the cost of exhaustive search; and a provably invariant amplitude-phase decomposition that separates the geometry of a curve from its timing. Additionally, we incorporate a compositional clustering layer that combines nine standard feature channels and fuses them without labels through two complementary weighted consensus paths, arbitrated into a single partition using fixed default hyperparameters throughout. We establish the universal approximation property of closure-respecting decoders built on the retraction and the proximal smoothness of the closure manifold, and validate the effectiveness of our framework through extensive experiments on simulated designs, shape-outline benchmarks, and clinical closed-loop datasets.

## Summary (pipeline, original wording)

- **Problem:** We introduce CLASP, a novel unified framework for cluster analysis of closed curves, functional data that trace a loop and return to their starting point, arising in applications such as vectorcardiography, cardiac imaging, and spirometry.
- **Method:** We introduce CLASP, a novel unified framework for cluster analysis of closed curves, functional data that trace a loop and return to their starting point, arising in applications such as vectorcardiography, cardiac imaging, and spirometry.
- **Key result:** We establish the universal approximation property of closure-respecting decoders built on the retraction and the proximal smoothness of the closure manifold, and validate the effectiveness of our framework through extensive experiments on simulated designs, shape-outline benchmarks, and clinical closed-loop datasets.
- **Claimed novelty:** We introduce CLASP, a novel unified framework for cluster analysis of closed curves, functional data that trace a loop and return to their starting point, arising in applications such as vectorcardiography, cardiac imaging, and spirometry.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31135v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: design, benchmark, application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce CLASP, a novel unified framework for cluster analysis of closed curves, functional data that trace a loop and return to their starting point, arising in applications such as vectorcardiography, cardiac imagi; Our framework features an ambient Gauss-Newton retraction onto the closure manifold, whose Gram matrix we show to be uniformly well conditioned; an FFT-based seed search whose candidate set provably contains the optimal ; Additionally, we incorporate a compositional clustering layer that combines nine standard feature channels and fuses them without labels through two complementary weighted consensus paths, arbitrated into a single partit; We establish the universal approximation property of closure-respecting decoders built on the retraction and the proximal smoothness of the closure manifold, and validate the effectiveness of our framework through extens
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
