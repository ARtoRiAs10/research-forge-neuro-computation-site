# Exploring Simple Emergent Intelligence through Organic Learning

- Paper: [2612.37237](https://arxiv.org/abs/2612.37237v1)
- Authors: Kristofher Sergio Muñoz Rojas, Sergio Francisco Aguilera Marinovic, Enrique Antonio Lorca Ponce
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #22 · Score: 0.3786
- Topics: EEG/fMRI Analysis

## Abstract

The strongest AI models today use paradigms which result in optimized performances for a narrow scope, which hinders the potential of real world robotic applications, but real brains can achieve a wider scope of tasks with biological architectures. We explore if this concept of emergent biological capabilities is what allows an architecture to improve generalization and at what scale can we expect hints of emergence. We built a learner from the parts of a simple nervous system with a focus on the hearing and vision architecture of primitive species, simulated as a simple static robot head, born with movements initially uncalibrated and living in a simulated room where three targets walk and talk. After one hour of life or more, it accurately follows whoever is talking by coordinating hearing and vision with a gaze on target of 0.39 whereas a typical controller in similar settings would hold a steady 0.45 and an RL PPO agent scores 0.41. The main gain for a small performance decay in perfect settings can be seen in sense sabotage experiments: if vision is removed suddenly performance does not drop and if audio channels are swapped the performance recovers within two hours in ten lives out of ten, versus PPO that recovers within 12 hours and only half of the time (a classic controller would not recover at all). We also observed that this ability to adapt tracking is present at a scale of 244+ units similar to C. elegans (302), thus making it possible to scale complexity systematically according to generalization capabilities of bigger species as a feature moving forward.

## Summary (pipeline, original wording)

- **Problem:** The strongest AI models today use paradigms which result in optimized performances for a narrow scope, which hinders the potential of real world robotic applications, but real brains can achieve a wider scope of tasks with biological architectures.
- **Method:** We explore if this concept of emergent biological capabilities is what allows an architecture to improve generalization and at what scale can we expect hints of emergence.
- **Key result:** The strongest AI models today use paradigms which result in optimized performances for a narrow scope, which hinders the potential of real world robotic applications, but real brains can achieve a wider scope of tasks with biological architectures.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** After one hour of life or more, it accurately follows whoever is talking by coordinating hearing and vision with a gaze on target of 0.39 whereas a typical controller in similar settings would hold a steady 0.45 and an RL PPO agent scores 0.41.; The main gain for a small performance decay in perfect settings can be seen in sense sabotage experiments: if vision is removed suddenly performance does not drop and if audio channels are swapped the performance recovers within two hours in ten lives out of ten, versus PPO that recovers within 12 hours and only half of the time (a classic controller would not recover at all).
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37237v1
- **Key numbers:**
  - 0.39 reported value — After one hour of life or more, it accurately follows whoever is talking by coordinating hearing and vision with a gaze on target of 0.39 whereas a typical controller in similar settings would hold a  (source: https://arxiv.org/abs/2612.37237v1)
  - 0.45 reported value — After one hour of life or more, it accurately follows whoever is talking by coordinating hearing and vision with a gaze on target of 0.39 whereas a typical controller in similar settings would hold a  (source: https://arxiv.org/abs/2612.37237v1)
  - 0.41 reported value — After one hour of life or more, it accurately follows whoever is talking by coordinating hearing and vision with a gaze on target of 0.39 whereas a typical controller in similar settings would hold a  (source: https://arxiv.org/abs/2612.37237v1)
  - 12 reported value — The main gain for a small performance decay in perfect settings can be seen in sense sabotage experiments: if vision is removed suddenly performance does not drop and if audio channels are swapped the (source: https://arxiv.org/abs/2612.37237v1)
  - 244 reported value — We also observed that this ability to adapt tracking is present at a scale of 244+ units similar to C. (source: https://arxiv.org/abs/2612.37237v1)
  - 302 reported value — elegans (302), thus making it possible to scale complexity systematically according to generalization capabilities of bigger species as a feature moving forward. (source: https://arxiv.org/abs/2612.37237v1)

## Buildability

- Method family: lif_hh_simulator
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control, application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We explore if this concept of emergent biological capabilities is what allows an architecture to improve generalization and at what scale can we expect hints of emergence.; We built a learner from the parts of a simple nervous system with a focus on the hearing and vision architecture of primitive species, simulated as a simple static robot head, born with movements initially uncalibrated a; After one hour of life or more, it accurately follows whoever is talking by coordinating hearing and vision with a gaze on target of 0.39 whereas a typical controller in similar settings would hold a steady 0.45 and an R; We also observed that this ability to adapt tracking is present at a scale of 244+ units similar to C.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
