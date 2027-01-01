# Why Classifiers from Short Keys Work: Predicting Their Error Without Key Search

- Paper: [2612.48763](https://arxiv.org/abs/2612.48763v1)
- Authors: Gendo Kumoi
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #7 · Score: 0.4158
- Topics: Learning Rules

## Abstract

A 57-character string can hold a digit classifier: each character, raised to ten powers in overflowing 64-bit arithmetic, gives the ten weights of one feature, about 0.65 bits per weight. We view choosing such a key as training with the weights restricted to the few that a key can generate, and ask two questions. Can the error rate be known without searching for the key? We predict its mean over random tables of candidates, for the key that minimises a quadratic approximation of the training loss. Keys, predictions and criteria were frozen before the test images were opened. In a single test run on QMNIST digits and Fashion-MNIST, the primary estimate was 0.83 to 1.03 times the measured mean error of the best keys found by annealing in all 18 conditions, mostly too low. A coarser one was closer on average but missed one condition by a factor of 1.42. Why do so few bits suffice? The characters are chosen jointly, so that the errors of coupled columns cancel: choosing the columns separately raises the MNIST error from 7% to 56%. Two costs appear when a few columns matter most: all columns share one scale, and bits cannot move between columns. For principal components, moving bits to the important columns at the same key length lowers the MNIST validation error from 38% to 27%, and still helps after refinement on the exact loss, which our predictions do not cover. For the original features neither remedy gains much.

## Summary (pipeline, original wording)

- **Problem:** A 57-character string can hold a digit classifier: each character, raised to ten powers in overflowing 64-bit arithmetic, gives the ten weights of one feature, about 0.65 bits per weight.
- **Method:** We view choosing such a key as training with the weights restricted to the few that a key can generate, and ask two questions.
- **Key result:** A 57-character string can hold a digit classifier: each character, raised to ten powers in overflowing 64-bit arithmetic, gives the ten weights of one feature, about 0.65 bits per weight.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MNIST
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.48763v1
- **Key numbers:**
  - 57 reported value — A 57-character string can hold a digit classifier: each character, raised to ten powers in overflowing 64-bit arithmetic, gives the ten weights of one feature, about 0.65 bits per weight. (source: https://arxiv.org/abs/2612.48763v1)
  - 64 reported value — A 57-character string can hold a digit classifier: each character, raised to ten powers in overflowing 64-bit arithmetic, gives the ten weights of one feature, about 0.65 bits per weight. (source: https://arxiv.org/abs/2612.48763v1)
  - 0.65 reported value — A 57-character string can hold a digit classifier: each character, raised to ten powers in overflowing 64-bit arithmetic, gives the ten weights of one feature, about 0.65 bits per weight. (source: https://arxiv.org/abs/2612.48763v1)
  - 0.83 reported value — In a single test run on QMNIST digits and Fashion-MNIST, the primary estimate was 0.83 to 1.03 times the measured mean error of the best keys found by annealing in all 18 conditions, mostly too low. (source: https://arxiv.org/abs/2612.48763v1)
  - 1.03 reported value — In a single test run on QMNIST digits and Fashion-MNIST, the primary estimate was 0.83 to 1.03 times the measured mean error of the best keys found by annealing in all 18 conditions, mostly too low. (source: https://arxiv.org/abs/2612.48763v1)
  - 18 reported value — In a single test run on QMNIST digits and Fashion-MNIST, the primary estimate was 0.83 to 1.03 times the measured mean error of the best keys found by annealing in all 18 conditions, mostly too low. (source: https://arxiv.org/abs/2612.48763v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We view choosing such a key as training with the weights restricted to the few that a key can generate, and ask two questions.; We predict its mean over random tables of candidates, for the key that minimises a quadratic approximation of the training loss.; In a single test run on QMNIST digits and Fashion-MNIST, the primary estimate was 0.83 to 1.03 times the measured mean error of the best keys found by annealing in all 18 conditions, mostly too low.; A coarser one was closer on average but missed one condition by a factor of 1.42.
- Inputs: paper abstract and metadata; dataset: MNIST
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
