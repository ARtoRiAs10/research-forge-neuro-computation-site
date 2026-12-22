# Learning Self-Supervised Multimodal Health Time Series Representations by Selecting from a Library of Shared Dynamical Systems

- Paper: [2612.35302](https://arxiv.org/abs/2612.35302v1)
- Authors: Yenho Chen, Maxwell A. Xu, Christopher Rozell
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Multimodal time-series contrastive learning is a promising approach for learning features that track health states across subjects from unlabeled continuous wearable recordings. Many clinical states of interest are defined by their temporal patterns that recur across subjects, or \emph{shared dynamics}. However, existing methods are trained with an unstructured view-matching task that can be solved without modeling these dynamics. As a result, these methods may fail to distinguish closely related states that differ in how they evolve and rely on subject-specific features that transfer poorly. To address this gap, we introduce pretraining with SALSA (Selecting from A Library of Systems Across subjects), a structured contrastive learning task that explicitly models dynamical features shared across subjects. We show that SALSA pretraining improves class separability and label efficiency over existing methods, and that encouraging shared dynamics improves transfer to unseen subjects. SALSA embeddings also transfer to clinical seizure detection, detecting 95\% of tonic-clonic seizures with 12$\times$ fewer false alarms than comparably sensitive baselines in a simulated online evaluation.

## Summary (pipeline, original wording)

_No summary generated._
