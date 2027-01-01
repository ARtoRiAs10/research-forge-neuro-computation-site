# Reversed Action Effects in Driving World Models

- Paper: [2612.50937](https://arxiv.org/abs/2612.50937v1)
- Authors: Jewel Benny
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #46 · Score: 0.3699
- Topics: Computational Neuroscience Models

## Abstract

World models for driving are typically trained on logs of expert drivers, and are then used to estimate the outcome of other actions. We show that such a model can learn the effect of an action with the wrong sign, which we refer to as a reversed action effect. A driver brakes when closing in on the car ahead, but a single frame only partly shows this closing speed. The model therefore attributes the effect of the speed to the action, and predicts that braking harder reduces the gap to the car ahead. In a highway simulator, the learned effect after one step is -14 times the true effect. It is also reversed in recorded driving, for a regression on nine datasets and for world models trained on five of them. In the simulator, noise on the actions alone does not correct the sign with a single frame, since the expert also reacts to the changes in speed that it causes. Visible motion alone is not reliable either, since the inputs that show it can reveal most of the next action. With sufficiently strong noise, both together correct the sign for models that predict latents (0.58 times the true effect) or generate images (1.05). This combination also corrects the sign when the noise is added to two of the recorded datasets in replay. Since the prediction error on expert driving does not reveal a reversed effect, world models should also be validated with varied actions. Code, models and data are available at https://github.com/jewelben/reversed-action-effects, and a project page at https://jewelben.vercel.app/reversed-action-effects.

## Summary (pipeline, original wording)

- **Problem:** World models for driving are typically trained on logs of expert drivers, and are then used to estimate the outcome of other actions.
- **Method:** We show that such a model can learn the effect of an action with the wrong sign, which we refer to as a reversed action effect.
- **Key result:** The model therefore attributes the effect of the speed to the action, and predicts that braking harder reduces the gap to the car ahead.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.50937v1
- **Key numbers:**
  - 14 reported value — In a highway simulator, the learned effect after one step is -14 times the true effect. (source: https://arxiv.org/abs/2612.50937v1)
  - 0.58 reported value — With sufficiently strong noise, both together correct the sign for models that predict latents (0.58 times the true effect) or generate images (1.05). (source: https://arxiv.org/abs/2612.50937v1)
  - 1.05 reported value — With sufficiently strong noise, both together correct the sign for models that predict latents (0.58 times the true effect) or generate images (1.05). (source: https://arxiv.org/abs/2612.50937v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: World models for driving are typically trained on logs of expert drivers, and are then used to estimate the outcome of other actions.; We show that such a model can learn the effect of an action with the wrong sign, which we refer to as a reversed action effect.; In a highway simulator, the learned effect after one step is -14 times the true effect.; Visible motion alone is not reliable either, since the inputs that show it can reveal most of the next action.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
