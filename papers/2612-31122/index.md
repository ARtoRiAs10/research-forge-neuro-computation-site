# External Knowledge Augmented Anomaly Detection

- Paper: [2612.31122](https://arxiv.org/abs/2612.31122v1)
- Authors: Ryan Berry, Haiping Xu, Donghui Yan
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #29 · Score: 0.2787
- Topics: Computational Neuroscience Models

## Abstract

Anomaly detection is an important problem in pattern classification and data mining. It is often an essential part of many business operations and mission-critical tasks. As the data scales in size and complexity, it is becoming increasingly challenging. Instead of attempting to learn about the underlying data distribution, we tackle the problem by examining the locality of data points. Our random projection forests based approach can efficiently learn about the local neighborhood of data points for anomaly detection. One aspect often missing in the literature is the use of external knowledge to help anomaly detection. For a long running system, those historically detected anomaly instances often become an important source of knowledge. Also it is possible to stitch additional features from external data or to generate additional features that reflect our meta knowledge in terms of probability ranges. Such different forms of knowledge leads to additional information that we can leverage to construct anomaly detection algorithms. Experiments show that these additional information substantially improves anomaly detection.

## Summary (pipeline, original wording)

- **Problem:** Anomaly detection is an important problem in pattern classification and data mining.
- **Method:** It is often an essential part of many business operations and mission-critical tasks.
- **Key result:** Experiments show that these additional information substantially improves anomaly detection.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31122v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Instead of attempting to learn about the underlying data distribution, we tackle the problem by examining the locality of data points.; Such different forms of knowledge leads to additional information that we can leverage to construct anomaly detection algorithms.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
