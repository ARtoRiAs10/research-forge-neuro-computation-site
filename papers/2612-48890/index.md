# HEP-JEPA2: Dissecting Self-supervised Latent Prediction for Collider Physics

- Paper: [2612.48890](https://arxiv.org/abs/2612.48890v1)
- Authors: Cyrin Neeraj, Jai Bardhan, Abhiram Tilak, Subhadip Mitra
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #10 · Score: 0.4112
- Topics: Computational Neuroscience Models

## Abstract

Self-supervised pretraining on unlabelled jets promises a single encoder for many collider tasks, trained without simulated labels. Joint-embedding predictive architectures (JEPAs) predict the representations of hidden particles from visible ones; because the targets come from the model itself, the prediction task and targets decide what the encoder learns. Here we dissect this behaviour on jets and introduce HEP-JEPA2. Starting from the HEP-JEPA task applied to single particles, we vary one choice at a time and probe what the encoder and teacher retain. We query hidden particles by momentum rank rather than position, deepen the predictor, and mask Cambridge/Aachen subtrees; for the targets, we combine each particle's input features with teacher embeddings at every depth across hidden and visible particles. Together, these changes raise the JetClass frozen linear probe from 66.3% to 80.2%. The resulting encoders save over an order of magnitude of labels and improve background rejection over training from scratch in quark/gluon tagging and in fast and full-simulation ATLAS top tagging. Fine-tuned with all labels and generator-level masses, the deepest model matches the best published supervised tagger on JetClass. On the LHC Olympics anomaly-detection benchmark, a fine-tuned encoder yields the largest signal enhancement once sufficient signal is present, while frozen features with boosted trees remain effective below that. Probing across depth shows that early blocks keep particle-level detail while deep blocks encode prong roles and jet class, illustrating how task and target design can guide label-free pretraining for collider physics. Project website: https://hep-jepa.github.io/

## Summary (pipeline, original wording)

- **Problem:** Self-supervised pretraining on unlabelled jets promises a single encoder for many collider tasks, trained without simulated labels.
- **Method:** Joint-embedding predictive architectures (JEPAs) predict the representations of hidden particles from visible ones; because the targets come from the model itself, the prediction task and targets decide what the encoder learns.
- **Key result:** Here we dissect this behaviour on jets and introduce HEP-JEPA2.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** On the LHC Olympics anomaly-detection benchmark, a fine-tuned encoder yields the largest signal enhancement once sufficient signal is present, while frozen features with boosted trees remain effective below that.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.48890v1
- **Key numbers:**
  - 66.3 reported value (%) — Together, these changes raise the JetClass frozen linear probe from 66.3% to 80.2%. (source: https://arxiv.org/abs/2612.48890v1)
  - 80.2 reported value (%) — Together, these changes raise the JetClass frozen linear probe from 66.3% to 80.2%. (source: https://arxiv.org/abs/2612.48890v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: design, benchmark, fast
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Here we dissect this behaviour on jets and introduce HEP-JEPA2.; Starting from the HEP-JEPA task applied to single particles, we vary one choice at a time and probe what the encoder and teacher retain.; We query hidden particles by momentum rank rather than position, deepen the predictor, and mask Cambridge/Aachen subtrees; for the targets, we combine each particle's input features with teacher embeddings at every depth
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
