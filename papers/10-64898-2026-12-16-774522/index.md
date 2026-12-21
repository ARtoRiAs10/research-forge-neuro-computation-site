# EthoPACER estimates the 3D scene state of interacting mice under physical constraints

- Paper: [10-64898-2026-12-16-774522](https://www.biorxiv.org/content/10.64898/2026.12.16.774522v2)
- Authors: Chen, K., Sun, K., Zou, J., Dai, F., Yao, Z., Li, Z., Huang, K.
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #45 · Score: 0.2723
- Topics: EEG/fMRI Analysis, Brain-Computer Interfaces

## Abstract

Quantifying social behavior helps characterize neural circuit function, psychiatric disease models and pharmacological responses. However, fine-grained measurements in freely moving groups require reconstructing each animal's 3D posture and maintaining its identity across frequent close contact and mutual occlusion. When animals huddle, cross or climb over one another, occlusion can cause markerless tracking systems to swap identities or misidentify body parts. Here we present EthoPACER, an online framework that estimates the 3D scene state from five synchronized camera views to track each animal's 3D pose and identity in a calibrated arena. Predicted 3D skeletons constrain cross-view keypoint association, and in five-mouse groups projected predictions also constrain view-level matching before final triangulation. Candidate 3D poses are scored by confidence-weighted reprojection error, motion continuity and agreement with individual body dimensions, while an interaction-aware filter downweights uncertain observations during close contact. Weak markers worn on each mouse provide intermittent, time-invariant identity cues. Across ten five-mouse clips, 2D tracking IDF1 reached 90.24%. Across six 3D test clips, mean 3D joint errors were 3.27 mm for two mice and 7.23 mm for five mice. On consumer-grade hardware, EthoPACER processed more than 30 synchronized five-view frames per second in both group sizes while continuously outputting individual 3D poses and identities, enabling quantitative phenotyping of naturalistic social behaviors and potentially supporting closed-loop neurobehavioral experiments.

## Summary (pipeline, original wording)

- **Problem:** However, fine-grained measurements in freely moving groups require reconstructing each animal's 3D posture and maintaining its identity across frequent close contact and mutual occlusion.
- **Method:** Here we present EthoPACER, an online framework that estimates the 3D scene state from five synchronized camera views to track each animal's 3D pose and identity in a calibrated arena.
- **Key result:** However, fine-grained measurements in freely moving groups require reconstructing each animal's 3D posture and maintaining its identity across frequent close contact and mutual occlusion.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, fine-grained measurements in freely moving groups require reconstructing each animal's 3D posture and maintaining its identity across frequent close contact and mutual occlusion.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://www.biorxiv.org/content/10.64898/2026.12.16.774522v2
- **Key numbers:**
  - 90.24 reported value (%) — Across ten five-mouse clips, 2D tracking IDF1 reached 90.24%. (source: https://www.biorxiv.org/content/10.64898/2026.12.16.774522v2)
  - 3.27 reported value — Across six 3D test clips, mean 3D joint errors were 3.27 mm for two mice and 7.23 mm for five mice. (source: https://www.biorxiv.org/content/10.64898/2026.12.16.774522v2)
  - 7.23 reported value — Across six 3D test clips, mean 3D joint errors were 3.27 mm for two mice and 7.23 mm for five mice. (source: https://www.biorxiv.org/content/10.64898/2026.12.16.774522v2)
  - 30 reported value — On consumer-grade hardware, EthoPACER processed more than 30 synchronized five-view frames per second in both group sizes while continuously outputting individual 3D poses and identities, enabling qua (source: https://www.biorxiv.org/content/10.64898/2026.12.16.774522v2)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: prediction
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Here we present EthoPACER, an online framework that estimates the 3D scene state from five synchronized camera views to track each animal's 3D pose and identity in a calibrated arena.; Candidate 3D poses are scored by confidence-weighted reprojection error, motion continuity and agreement with individual body dimensions, while an interaction-aware filter downweights uncertain observations during close 
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
