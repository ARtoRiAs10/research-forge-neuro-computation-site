# Mixture of Components (MoC): Composable Models and Efficient Serving for Long-Horizon Physical AI Inference

- Paper: [2612.35034](https://arxiv.org/abs/2612.35034v1)
- Authors: Siddhant Ray, Ganesh Ananthanarayanan, Xenofon Foukas, Sanjeev Mehrotra, Bozidar Radunovic, Nick Feamster, Junchen Jiang
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #40 · Score: 0.2953
- Topics: Computational Neuroscience Models

## Abstract

Physical AI applications increasingly rely on fleets of robots executing long-horizon tasks, which contain individual milestones with different computational requirements. Serving these tasks using a single generalist model is inefficient as expensive models waste compute on simpler milestones, while lightweight models compromise reliability on harder ones. While milestone-specific models can improve the tradeoff between inference latency and task success, serving them independently incurs redundant model weight storage, fragmented batching, and costly model switching delays. We present Mixture of Components (MoC), a new, modular model architecture for physical AI, that enables component sharing and specialization within a unified model. We instantiate our MoC with a shared backbone and heterogeneous, specialized action heads, with an inbuilt routing layer to select heads matching milestone requirements. This preserves specialization, enables shared-backbone batching, and reduces memory and model switching overheads. To serve MoC under limited GPU memory deployments, we develop MoC-Serve, which employs an affinity-aware component management policy to anticipate future requirements and manage GPU residency. Its scheduler combines estimated milestone execution times, component usage, and loading delays to jointly schedule tasks with component management for inference. Across a range of real and simulator long-horizon robotic workloads, MoC and MoC-Serve improve successful task completion rates by 1.38 - 3.39x and reduce task completion latency by 1.26 - 3.33x compared to existing model-serving baselines.

## Summary (pipeline, original wording)

- **Problem:** Physical AI applications increasingly rely on fleets of robots executing long-horizon tasks, which contain individual milestones with different computational requirements.
- **Method:** We present Mixture of Components (MoC), a new, modular model architecture for physical AI, that enables component sharing and specialization within a unified model.
- **Key result:** While milestone-specific models can improve the tradeoff between inference latency and task success, serving them independently incurs redundant model weight storage, fragmented batching, and costly model switching delays.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35034v1
- **Key numbers:**
  - 1.38 reported value — Across a range of real and simulator long-horizon robotic workloads, MoC and MoC-Serve improve successful task completion rates by 1.38 - 3.39x and reduce task completion latency by 1.26 - 3.33x compa (source: https://arxiv.org/abs/2612.35034v1)
  - 3.39 reported value (x) — Across a range of real and simulator long-horizon robotic workloads, MoC and MoC-Serve improve successful task completion rates by 1.38 - 3.39x and reduce task completion latency by 1.26 - 3.33x compa (source: https://arxiv.org/abs/2612.35034v1)
  - 1.26 reported value — Across a range of real and simulator long-horizon robotic workloads, MoC and MoC-Serve improve successful task completion rates by 1.38 - 3.39x and reduce task completion latency by 1.26 - 3.33x compa (source: https://arxiv.org/abs/2612.35034v1)
  - 3.33 reported value (x) — Across a range of real and simulator long-horizon robotic workloads, MoC and MoC-Serve improve successful task completion rates by 1.38 - 3.39x and reduce task completion latency by 1.26 - 3.33x compa (source: https://arxiv.org/abs/2612.35034v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, deploy, application
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We present Mixture of Components (MoC), a new, modular model architecture for physical AI, that enables component sharing and specialization within a unified model.; We instantiate our MoC with a shared backbone and heterogeneous, specialized action heads, with an inbuilt routing layer to select heads matching milestone requirements.; To serve MoC under limited GPU memory deployments, we develop MoC-Serve, which employs an affinity-aware component management policy to anticipate future requirements and manage GPU residency.; Across a range of real and simulator long-horizon robotic workloads, MoC and MoC-Serve improve successful task completion rates by 1.38 - 3.39x and reduce task completion latency by 1.26 - 3.33x compared to existing mode
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
