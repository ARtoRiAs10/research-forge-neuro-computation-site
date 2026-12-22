# VetDINOv3: Specialising on Vet Data to Generalise To Human Radiographs

- Paper: [2612.35079](https://arxiv.org/abs/2612.35079v1)
- Authors: Nicole McNally, Xiaoli Qiao, Tim Elsner, Andre Dourson, Michael Fitzke
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Recent advances in (medical) computer vision have largely been driven by increasing computational resources, foregoing explicit inductive biases. Explicit inductive data-aware biases and regularisation are now often left to data-scarce regimes. In specialised domains such as veterinary radiology, however, where tens of millions of images are available despite limited domain diversity, neither strategy alone may be optimal. In this work, we combine both paradigms, and show the effectiveness of using the generalist, domain-agnostic, and mostly bias-free pre-training paradigm of DINO, followed by a domain-specific adaptation. For this, we introduce additional data-specific biases and regularisation that help our model to move from pixels towards semantics in veterinary radiology tasks. This specialisation encourages our model to develop a stronger anatomical understanding, leading away from pixels and to a more semantic features. Our resulting model outperforms both existing domain-specific approaches and generalists across downstream tasks. Initially counter-intuitive, our stronger guidance and data biases obtained through specialisation on our data, produce a model that even outperforms specialised human radiograph approaches despite never seeing human radiographs. These findings show that general-purpose scaling principles and carefully designed domain-specific inductive biases are complementary rather than competing strategies.

## Summary (pipeline, original wording)

_No summary generated._
