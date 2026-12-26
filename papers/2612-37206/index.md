# When World Models Stall: Execution-Conditioned Planning in Latent Space

- Paper: [2612.37206](https://arxiv.org/abs/2612.37206v1)
- Authors: Chen Lin, Hongwei Wang, Yiyang Tu, Jiacheng Zhou, Shuangkang Fang, Bin Li
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #45 · Score: 0.3654
- Topics: Brain-Computer Interfaces

## Abstract

Latent world models can plan directly from image goals, yet their objective remains Markovian and memoryless: it measures only the predicted distance to the goal and keeps no record of what the controller has already tried. When model mismatch, non-convex latent geometry, or multi-branch scale asymmetries prevent a plan from making progress, replanning from nearly the same state minimizes the same cost and reproduces the failed actions, trapping the active controller in a closed-loop limit cycle we call a stall. We propose Execution-Conditioned Planning (ECP), a framework that turns an episode's own execution history into a corrective planning signal. ECP detects stalls by comparing recent latent movement with remaining goal distance. It remembers stalled states to discourage revisits without penalizing the goal, and temporarily increases the weight of unfinished proprioceptive goal components. Inspired by DART and ACT, we pair noisy, interaction-biased training data with sustained planning corrections at inference. ECP adds no learned parameters, acts entirely through the existing action optimizer, and applies to both frozen and online-adapted world models. On PushObj, success rises from 43.7% to 72.3% (+28.6 points) with a frozen ResNet world model, surpassing online-adapting AdaJEPA (69.4%). With AdaJEPA, success reaches 77.7%. On PushT, we achieve 63.7% mean success across six visual shifts, 7.4 points above the strongest baseline. ECP improves Maze navigation without regressions and reduces Rope Chamfer distance by 30.2% with DINO-WM.

## Summary (pipeline, original wording)

- **Problem:** Latent world models can plan directly from image goals, yet their objective remains Markovian and memoryless: it measures only the predicted distance to the goal and keeps no record of what the controller has already tried.
- **Method:** We propose Execution-Conditioned Planning (ECP), a framework that turns an episode's own execution history into a corrective planning signal.
- **Key result:** It remembers stalled states to discourage revisits without penalizing the goal, and temporarily increases the weight of unfinished proprioceptive goal components.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Latent world models can plan directly from image goals, yet their objective remains Markovian and memoryless: it measures only the predicted distance to the goal and keeps no record of what the controller has already tried.; When model mismatch, non-convex latent geometry, or multi-branch scale asymmetries prevent a plan from making progress, replanning from nearly the same state minimizes the same cost and reproduces the failed actions, trapping the active controller in a closed-loop limit cycle we call a stall.; ECP detects stalls by comparing recent latent movement with remaining goal distance.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37206v1
- **Key numbers:**
  - 43.7 reported value (%) — On PushObj, success rises from 43.7% to 72.3% (+28.6 points) with a frozen ResNet world model, surpassing online-adapting AdaJEPA (69.4%). (source: https://arxiv.org/abs/2612.37206v1)
  - 72.3 reported value (%) — On PushObj, success rises from 43.7% to 72.3% (+28.6 points) with a frozen ResNet world model, surpassing online-adapting AdaJEPA (69.4%). (source: https://arxiv.org/abs/2612.37206v1)
  - 28.6 reported value — On PushObj, success rises from 43.7% to 72.3% (+28.6 points) with a frozen ResNet world model, surpassing online-adapting AdaJEPA (69.4%). (source: https://arxiv.org/abs/2612.37206v1)
  - 69.4 reported value (%) — On PushObj, success rises from 43.7% to 72.3% (+28.6 points) with a frozen ResNet world model, surpassing online-adapting AdaJEPA (69.4%). (source: https://arxiv.org/abs/2612.37206v1)
  - 77.7 reported value (%) — With AdaJEPA, success reaches 77.7%. (source: https://arxiv.org/abs/2612.37206v1)
  - 63.7 reported value (%) — On PushT, we achieve 63.7% mean success across six visual shifts, 7.4 points above the strongest baseline. (source: https://arxiv.org/abs/2612.37206v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: When model mismatch, non-convex latent geometry, or multi-branch scale asymmetries prevent a plan from making progress, replanning from nearly the same state minimizes the same cost and reproduces the failed actions, tra; We propose Execution-Conditioned Planning (ECP), a framework that turns an episode's own execution history into a corrective planning signal.; ECP detects stalls by comparing recent latent movement with remaining goal distance.; Inspired by DART and ACT, we pair noisy, interaction-biased training data with sustained planning corrections at inference.; On PushT, we achieve 63.7% mean success across six visual shifts, 7.4 points above the strongest baseline.; ECP improves Maze navigation without regressions and reduces Rope Chamfer distance by 30.2% with DINO-WM.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
