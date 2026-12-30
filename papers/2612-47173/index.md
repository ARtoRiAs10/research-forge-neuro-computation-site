# Which Interventions Leave the Training Set? Guidance and Composition in Exact Conditional Flow Matching

- Paper: [2612.47173](https://arxiv.org/abs/2612.47173v1)
- Authors: Khoi Tran, Minh-Khang Tran, Minh-Hieu Duong
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #36 · Score: 0.3703
- Topics: Computational Neuroscience Models

## Abstract

For a finite training set, the exact field of conditional flow matching, which networks approximate, memorises: its deterministic flow returns training examples almost surely. Which modifications of this field, by label noise, classifier-free guidance or compositional generation, move its endpoints off the training set? If every combined field gives all training examples positive weight, as under Gaussian label noise, then fixed positive mixtures and fixed affine combinations of two fields, guidance included, only change how often each example is returned; if a trained sampler copies less under them, the endpoint law of the exact flow does not account for it. Leaving the training set at constant coefficients then takes three or more fields, some subtracted. The conjunction of two conditions averages their fields and subtracts the unconditional one. If they favour one example each with log-odds $2B$, and no third example is as near to the midpoint of the two, it ends at this midpoint, a blend, with positive probability exactly when the guidance weight exceeds $1/\sinh^2B$. Without label noise, two classes that share no example can blend at every nonnegative weight; for guidance at one class this is open. Our standard velocity networks trained in at most two dimensions with label noise do not reproduce the threshold, and whether deployed compositional samplers reach blends is open.

## Summary (pipeline, original wording)

- **Problem:** For a finite training set, the exact field of conditional flow matching, which networks approximate, memorises: its deterministic flow returns training examples almost surely.
- **Method:** Which modifications of this field, by label noise, classifier-free guidance or compositional generation, move its endpoints off the training set?
- **Key result:** If they favour one example each with log-odds $2B$, and no third example is as near to the midpoint of the two, it ends at this midpoint, a blend, with positive probability exactly when the guidance weight exceeds $1/\sinh^2B$.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $2B$; $1/\sinh^2B$
- **Source:** https://arxiv.org/abs/2612.47173v1
- **Key numbers:**
  - 2 reported value (B) — If they favour one example each with log-odds $2B$, and no third example is as near to the midpoint of the two, it ends at this midpoint, a blend, with positive probability exactly when the guidance w (source: https://arxiv.org/abs/2612.47173v1)
  - 2 reported value (B) — If they favour one example each with log-odds $2B$, and no third example is as near to the midpoint of the two, it ends at this midpoint, a blend, with positive probability exactly when the guidance w (source: https://arxiv.org/abs/2612.47173v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: efficient, deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Which modifications of this field, by label noise, classifier-free guidance or compositional generation, move its endpoints off the training set?; If every combined field gives all training examples positive weight, as under Gaussian label noise, then fixed positive mixtures and fixed affine combinations of two fields, guidance included, only change how often each ; Leaving the training set at constant coefficients then takes three or more fields, some subtracted.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
