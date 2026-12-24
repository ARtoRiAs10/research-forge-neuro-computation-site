# Which Weights Should Change, and by How Much? Machine Unlearning with Language Agents

- Paper: [2612.37502](https://arxiv.org/abs/2612.37502v1)
- Authors: Fabio Giampaolo, Stefano Izzo, Sara Amitrano, Francesco Piccialli
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #48 · Score: 0.3435
- Topics: Computational Neuroscience Models

## Abstract

How precisely can a language agent control a learned association once it has identified the relevant weights? In weight-space programming (WSP), language agents inspect and directly modify the parameters of neural networks to alter their behavior. While identifying which weights to change is central to this process, less is known about how agents determine the strength of an intervention. Machine unlearning offers a natural setting for studying this question, since removing the influence of some training examples may require preserving an association supported by others. By varying the removal request for the same network, we can examine how agents adapt their edits to the evidence that remains for the association, using retraining on the retained data as a behavioral reference. We trained six small MNIST classifiers to associate a visual pattern on handwritten threes with the label eight and asked four open-weight language models to remove the influence of either all or half of the mislabeled examples. Although all four agents independently identified the connections carrying the signal from the pattern, their edits brought predictions on marked threes closer to retraining in 46 of 47 cases for full removal but only 14 of 47 for partial removal in the initial study. Reconstructing the intermediate networks revealed that agents sometimes discarded better interventions as validation accuracy improved. In a separate experiment, calibrating the strength of the intervention using the retained training labels improved agreement with the matched retrained classifiers in all six networks, yet reproduced little of the difference in predictions between retained and excluded examples. Our findings suggest that locating the weights underlying a learned association and controlling how strongly it is expressed pose distinct challenges for language agents operating in weight space.

## Summary (pipeline, original wording)

- **Problem:** Our findings suggest that locating the weights underlying a learned association and controlling how strongly it is expressed pose distinct challenges for language agents operating in weight space.
- **Method:** We trained six small MNIST classifiers to associate a visual pattern on handwritten threes with the label eight and asked four open-weight language models to remove the influence of either all or half of the mislabeled examples.
- **Key result:** Although all four agents independently identified the connections carrying the signal from the pattern, their edits brought predictions on marked threes closer to retraining in 46 of 47 cases for full removal but only 14 of 47 for partial removal in the initial study.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Machine unlearning offers a natural setting for studying this question, since removing the influence of some training examples may require preserving an association supported by others.
- **Limitations:** By varying the removal request for the same network, we can examine how agents adapt their edits to the evidence that remains for the association, using retraining on the retained data as a behavioral reference.
- **Datasets:** MNIST
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37502v1
- **Key numbers:**
  - 46 reported value — Although all four agents independently identified the connections carrying the signal from the pattern, their edits brought predictions on marked threes closer to retraining in 46 of 47 cases for full (source: https://arxiv.org/abs/2612.37502v1)
  - 47 reported value — Although all four agents independently identified the connections carrying the signal from the pattern, their edits brought predictions on marked threes closer to retraining in 46 of 47 cases for full (source: https://arxiv.org/abs/2612.37502v1)
  - 14 reported value — Although all four agents independently identified the connections carrying the signal from the pattern, their edits brought predictions on marked threes closer to retraining in 46 of 47 cases for full (source: https://arxiv.org/abs/2612.37502v1)
  - 47 reported value — Although all four agents independently identified the connections carrying the signal from the pattern, their edits brought predictions on marked threes closer to retraining in 46 of 47 cases for full (source: https://arxiv.org/abs/2612.37502v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: control, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Machine unlearning offers a natural setting for studying this question, since removing the influence of some training examples may require preserving an association supported by others.; By varying the removal request for the same network, we can examine how agents adapt their edits to the evidence that remains for the association, using retraining on the retained data as a behavioral reference.; We trained six small MNIST classifiers to associate a visual pattern on handwritten threes with the label eight and asked four open-weight language models to remove the influence of either all or half of the mislabeled e
- Inputs: paper abstract and metadata; dataset: MNIST
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
