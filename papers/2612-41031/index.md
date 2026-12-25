# Bringing Back State to State-Space Models

- Paper: [2612.41031](https://arxiv.org/abs/2612.41031v1)
- Authors: Po-Han Chiang
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

The state of linear diagonal state-space models (SSMs) is called an illusion because, with parallel training and a fixed depth, they cannot track the state of a non-solvable group. The Parallelized Hierarchical Connectome (PHC) framework gives any diagonal SSM a connectome in a Multi-Transmission Loop. With a synaptic delay, finitely many iterations make parallel training exactly equivalent to serial deployment of the same weights. In seven of eight architectures, PHC models with one layer learn the word problem of A5 and extrapolate to 2-32 times the training length, which multilayer base models and transformers do not. On local A5, the same models reach 64 times, where base models need several layers and transformers still fail. On real data every PHC model has a lower rotation error on quadrotor flight and a higher Matthews correlation coefficient in gene finding than its base model. Overall, the PHC framework brings state back to diagonal SSMs while keeping the parallel scan.

## Summary (pipeline, original wording)

_No summary generated._
