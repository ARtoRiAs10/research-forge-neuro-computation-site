# Selectivity considered harmful: evaluating the causal impact of class selectivity in DNNs

- Paper: [2003.01262](https://arxiv.org/abs/2003.01262v3)
- Authors: Matthew L. Leavitt, Ari Morcos
- Published: 2020-03-03 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #8 · Score: 0.0741
- Topics: Neural Coding

## Abstract

The properties of individual neurons are often analyzed in order to understand the biological and artificial neural networks in which they're embedded. Class selectivity-typically defined as how different a neuron's responses are across different classes of stimuli or data samples-is commonly used for this purpose. However, it remains an open question whether it is necessary and/or sufficient for deep neural networks (DNNs) to learn class selectivity in individual units. We investigated the causal impact of class selectivity on network function by directly regularizing for or against class selectivity. Using this regularizer to reduce class selectivity across units in convolutional neural networks increased test accuracy by over 2% for ResNet18 trained on Tiny ImageNet. For ResNet20 trained on CIFAR10 we could reduce class selectivity by a factor of 2.5 with no impact on test accuracy, and reduce it nearly to zero with only a small ($\sim$2%) drop in test accuracy. In contrast, regularizing to increase class selectivity significantly decreased test accuracy across all models and datasets. These results indicate that class selectivity in individual units is neither sufficient nor strictly necessary, and can even impair DNN performance. They also encourage caution when focusing on the properties of single units as representative of the mechanisms by which DNNs function.

## Summary (pipeline, original wording)

- **Problem:** However, it remains an open question whether it is necessary and/or sufficient for deep neural networks (DNNs) to learn class selectivity in individual units.
- **Method:** Class selectivity-typically defined as how different a neuron's responses are across different classes of stimuli or data samples-is commonly used for this purpose.
- **Key result:** Using this regularizer to reduce class selectivity across units in convolutional neural networks increased test accuracy by over 2% for ResNet18 trained on Tiny ImageNet.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, it remains an open question whether it is necessary and/or sufficient for deep neural networks (DNNs) to learn class selectivity in individual units.
- **Datasets:** ImageNet
- **Equations (LaTeX):** $\sim$
- **Source:** https://arxiv.org/abs/2003.01262v3
- **Key numbers:**
  - 2 reported value (%) — Using this regularizer to reduce class selectivity across units in convolutional neural networks increased test accuracy by over 2% for ResNet18 trained on Tiny ImageNet. (source: https://arxiv.org/abs/2003.01262v3)
  - 2.5 reported value — For ResNet20 trained on CIFAR10 we could reduce class selectivity by a factor of 2.5 with no impact on test accuracy, and reduce it nearly to zero with only a small ($\sim$2%) drop in test accuracy. (source: https://arxiv.org/abs/2003.01262v3)
  - 2 reported value (%) — For ResNet20 trained on CIFAR10 we could reduce class selectivity by a factor of 2.5 with no impact on test accuracy, and reduce it nearly to zero with only a small ($\sim$2%) drop in test accuracy. (source: https://arxiv.org/abs/2003.01262v3)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We investigated the causal impact of class selectivity on network function by directly regularizing for or against class selectivity.; Using this regularizer to reduce class selectivity across units in convolutional neural networks increased test accuracy by over 2% for ResNet18 trained on Tiny ImageNet.; For ResNet20 trained on CIFAR10 we could reduce class selectivity by a factor of 2.5 with no impact on test accuracy, and reduce it nearly to zero with only a small ($\sim$2%) drop in test accuracy.; They also encourage caution when focusing on the properties of single units as representative of the mechanisms by which DNNs function.
- Inputs: paper abstract and metadata; dataset: ImageNet
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
