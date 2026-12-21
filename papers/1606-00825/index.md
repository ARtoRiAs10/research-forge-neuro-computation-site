# Training a Hidden Markov Model with a Bayesian Spiking Neural Network

- Paper: [1606.00825](https://arxiv.org/abs/1606.00825v2)
- Authors: Amirhossein Tavanaei, Anthony S Maida
- Published: 2016-06-02 · Venue: Journal of Signal Processing Systems, (2016), 1-10
- Citations: 0 (0 influential)
- Rank: #12 · Score: 0.0671
- Topics: Spiking Neural Networks, Learning Rules, Computational Neuroscience Models

## Abstract

It is of some interest to understand how statistically based mechanisms for signal processing might be integrated with biologically motivated mechanisms such as neural networks. This paper explores a novel hybrid approach for classifying segments of sequential data, such as individual spoken works. The approach combines a hidden Markov model (HMM) with a spiking neural network (SNN). The HMM, consisting of states and transitions, forms a fixed backbone with nonadaptive transition probabilities. The SNN, however, implements a biologically based Bayesian computation that derives from the spike timing-dependent plasticity (STDP) learning rule. The emission (observation) probabilities of the HMM are represented in the SNN and trained with the STDP rule. A separate SNN, each with the same architecture, is associated with each of the states of the HMM. Because of the STDP training, each SNN implements an expectation maximization algorithm to learn the emission probabilities for one HMM state. The model was studied on synthesized spike-train data and also on spoken word data. Preliminary results suggest its performance compares favorably with other biologically motivated approaches. Because of the model's uniqueness and initial promise, it warrants further study. It provides some new ideas on how the brain might implement the equivalent of an HMM in a neural circuit.

## Summary (pipeline, original wording)

- **Problem:** The SNN, however, implements a biologically based Bayesian computation that derives from the spike timing-dependent plasticity (STDP) learning rule.
- **Method:** This paper explores a novel hybrid approach for classifying segments of sequential data, such as individual spoken works.
- **Key result:** It provides some new ideas on how the brain might implement the equivalent of an HMM in a neural circuit.
- **Claimed novelty:** This paper explores a novel hybrid approach for classifying segments of sequential data, such as individual spoken works.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** The SNN, however, implements a biologically based Bayesian computation that derives from the spike timing-dependent plasticity (STDP) learning rule.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/1606.00825v2

## Buildability

- Method family: snn_classifier
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (snn_classifier); +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (snn_classifier)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: It is of some interest to understand how statistically based mechanisms for signal processing might be integrated with biologically motivated mechanisms such as neural networks.; This paper explores a novel hybrid approach for classifying segments of sequential data, such as individual spoken works.; The approach combines a hidden Markov model (HMM) with a spiking neural network (SNN).
- Inputs: paper abstract and metadata; toy/synthetic inputs per template snn_classifier
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
