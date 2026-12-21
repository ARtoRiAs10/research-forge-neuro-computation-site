# First-spike based visual categorization using reward-modulated STDP

- Paper: [1705.09132](https://arxiv.org/abs/1705.09132v3)
- Authors: Milad Mozafari, Saeed Reza Kheradpisheh, Timothée Masquelier, Abbas Nowzari-Dalini, Mohammad Ganjtabesh
- Published: 2017-05-25 · Venue: Mozafari, Milad, et al. "First-Spike-Based Visual Categorization Using Reward-Modulated STDP". IEEE Transactions on Neural Networks and Learning Systems (2018). DOI: https://doi.org/10.1109/TNNLS.2018.2826721
- Citations: 0 (0 influential)
- Rank: #14 · Score: 0.0537
- Topics: Learning Rules, Spiking Neural Networks, Computational Neuroscience Models, EEG/fMRI Analysis

## Abstract

Reinforcement learning (RL) has recently regained popularity, with major achievements such as beating the European game of Go champion. Here, for the first time, we show that RL can be used efficiently to train a spiking neural network (SNN) to perform object recognition in natural images without using an external classifier. We used a feedforward convolutional SNN and a temporal coding scheme where the most strongly activated neurons fire first, while less activated ones fire later, or not at all. In the highest layers, each neuron was assigned to an object category, and it was assumed that the stimulus category was the category of the first neuron to fire. If this assumption was correct, the neuron was rewarded, i.e. spike-timing-dependent plasticity (STDP) was applied, which reinforced the neuron's selectivity. Otherwise, anti-STDP was applied, which encouraged the neuron to learn something else. As demonstrated on various image datasets (Caltech, ETH-80, and NORB), this reward modulated STDP (R-STDP) approach extracted particularly discriminative visual features, whereas classic unsupervised STDP extracts any feature that consistently repeats. As a result, R-STDP outperformed STDP on these datasets. Furthermore, R-STDP is suitable for online learning, and can adapt to drastic changes such as label permutations. Finally, it is worth mentioning that both feature extraction and classification were done with spikes, using at most one spike per neuron. Thus the network is hardware friendly and energy efficient.

## Summary (pipeline, original wording)

- **Problem:** Reinforcement learning (RL) has recently regained popularity, with major achievements such as beating the European game of Go champion.
- **Method:** Here, for the first time, we show that RL can be used efficiently to train a spiking neural network (SNN) to perform object recognition in natural images without using an external classifier.
- **Key result:** Reinforcement learning (RL) has recently regained popularity, with major achievements such as beating the European game of Go champion.
- **Claimed novelty:** Here, for the first time, we show that RL can be used efficiently to train a spiking neural network (SNN) to perform object recognition in natural images without using an external classifier.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** In the highest layers, each neuron was assigned to an object category, and it was assumed that the stimulus category was the category of the first neuron to fire.; If this assumption was correct, the neuron was rewarded, i.e.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/1705.09132v3
- **Key numbers:**
  - 80 reported value — As demonstrated on various image datasets (Caltech, ETH-80, and NORB), this reward modulated STDP (R-STDP) approach extracted particularly discriminative visual features, whereas classic unsupervised  (source: https://arxiv.org/abs/1705.09132v3)

## Buildability

- Method family: stdp_demo
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (stdp_demo)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (stdp_demo); +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here, for the first time, we show that RL can be used efficiently to train a spiking neural network (SNN) to perform object recognition in natural images without using an external classifier.; We used a feedforward convolutional SNN and a temporal coding scheme where the most strongly activated neurons fire first, while less activated ones fire later, or not at all.; In the highest layers, each neuron was assigned to an object category, and it was assumed that the stimulus category was the category of the first neuron to fire.; Finally, it is worth mentioning that both feature extraction and classification were done with spikes, using at most one spike per neuron.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template stdp_demo
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
