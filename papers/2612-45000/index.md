# Bilaterally Equivariant and Modular Architecture for Learning General-Terrain Humanoid Locomotion

- Paper: [2612.45000](https://arxiv.org/abs/2612.45000v1)
- Authors: Yoonyoung Cho, Dongjae Moon, Beomjoon Kim
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

General-terrain humanoid locomotion requires coordinated control to accommodate diverse terrain constraints, such as elevation changes, obstacles, and overhead clearances. When learning behaviors that satisfy such diverse conditions, two challenges arise: first, conflicting control constraints across terrains can hinder optimization and potentially yield suboptimal behavior; second, the bilateral morphology of humanoids creates redundancy in skill acquisition, as behaviors for contralateral limbs may need to be learned independently despite their underlying symmetry. We present Bi-HAM, a modular architecture that integrates terrain-conditioned network adaptation with bilateral equivariance. A geometry-conditioned router composes layerwise network parameters from learned modules, facilitating parameter reuse across related behaviors and specialization to distinct terrain constraints. We enforce bilateral equivariance by sharing block-level modules across contralateral components and ensuring that routing predictions interchange under reflection. To facilitate training, we additionally develop a procedural terrain generator that combines geometric factors into diverse terrain configurations. Together, the resulting framework accelerates skill acquisition across diverse terrains, with Bi-HAM surpassing the terrain-traversal proficiency of conventional monolithic architectures using one-third as many training interactions. In real-world experiments on a G1 humanoid, the policy succeeds in 73 of 80 isolated-terrain trials (91.25%) across eight terrain categories and five chained-course trials. These results demonstrate efficient learning of versatile humanoid locomotion and transfer to diverse real-world terrain.

## Summary (pipeline, original wording)

_No summary generated._
