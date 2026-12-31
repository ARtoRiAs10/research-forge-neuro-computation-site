# Fuzzy Prototype Network for Unsupervised Discovery of Compact Prototypes for Minimal-Supervision Classification

- Paper: [2612.45161](https://arxiv.org/abs/2612.45161v1)
- Authors: Yuri Gurov, Alexander Yusupov, Andrey Sukhanov
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #6 · Score: 0.4186
- Topics: Computational Neuroscience Models

## Abstract

We present the Fuzzy Prototype Network (FPN), a compact convolutional encoder with explicit fuzzy prototype terms. Training uses augmented views and a self-supervised objective without ground-truth class labels. We evaluate minimal supervision, in which labels are supplied for a small set of selected training images at the readout stage. On MNIST, USPS, and Fashion-MNIST, fixed-budget experiments compare the membership classifier with ridge regression on the same labeled representatives and with a random-image ridge control. The FPN readout exceeds the random control on MNIST and USPS, while ridge is slightly more accurate in common-budget comparisons. Fashion-MNIST results depend on label budget and class coverage. Additional clustering diagnostics and additional baselines show higher mean purity for FPN on MNIST and USPS, while FPN and SwAV are comparable on Fashion-MNIST.

## Summary (pipeline, original wording)

- **Problem:** We present the Fuzzy Prototype Network (FPN), a compact convolutional encoder with explicit fuzzy prototype terms.
- **Method:** We present the Fuzzy Prototype Network (FPN), a compact convolutional encoder with explicit fuzzy prototype terms.
- **Key result:** Additional clustering diagnostics and additional baselines show higher mean purity for FPN on MNIST and USPS, while FPN and SwAV are comparable on Fashion-MNIST.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MNIST
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.45161v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: control, diagnostic
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present the Fuzzy Prototype Network (FPN), a compact convolutional encoder with explicit fuzzy prototype terms.; We evaluate minimal supervision, in which labels are supplied for a small set of selected training images at the readout stage.
- Inputs: paper abstract and metadata; dataset: MNIST
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
