# A Stochastic Approach to STDP

- Paper: [1603.04080](https://arxiv.org/abs/1603.04080v1)
- Authors: Runchun Wang, Chetan Singh Thakur, Tara Julia Hamilton, Jonathan Tapson, André van Schaik
- Published: 2016-03-13 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #10 · Score: 0.0684
- Topics: Learning Rules, Spiking Neural Networks, Computational Neuroscience Models

## Abstract

We present a digital implementation of the Spike Timing Dependent Plasticity (STDP) learning rule. The proposed digital implementation consists of an exponential decay generator array and a STDP adaptor array. On the arrival of a pre- and post-synaptic spike, the STDP adaptor will send a digital spike to the decay generator. The decay generator will then generate an exponential decay, which will be used by the STDP adaptor to perform the weight adaption. The exponential decay, which is computational expensive, is efficiently implemented by using a novel stochastic approach, which we analyse and characterise here. We use a time multiplexing approach to achieve 8192 (8k) virtual STDP adaptors and decay generators with only one physical implementation of each. We have validated our stochastic STDP approach with measurement results of a balanced excitation/inhibition experiment. Our stochastic approach is ideal for implementing the STDP learning rule in large-scale spiking neural networks running in real time.

## Summary (pipeline, original wording)

- **Problem:** We present a digital implementation of the Spike Timing Dependent Plasticity (STDP) learning rule.
- **Method:** We present a digital implementation of the Spike Timing Dependent Plasticity (STDP) learning rule.
- **Key result:** We use a time multiplexing approach to achieve 8192 (8k) virtual STDP adaptors and decay generators with only one physical implementation of each.
- **Claimed novelty:** The exponential decay, which is computational expensive, is efficiently implemented by using a novel stochastic approach, which we analyse and characterise here.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/1603.04080v1
- **Key numbers:**
  - 8192 reported value — We use a time multiplexing approach to achieve 8192 (8k) virtual STDP adaptors and decay generators with only one physical implementation of each. (source: https://arxiv.org/abs/1603.04080v1)

## Buildability

- Method family: stdp_demo
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (stdp_demo)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (stdp_demo); +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present a digital implementation of the Spike Timing Dependent Plasticity (STDP) learning rule.; The decay generator will then generate an exponential decay, which will be used by the STDP adaptor to perform the weight adaption.; The exponential decay, which is computational expensive, is efficiently implemented by using a novel stochastic approach, which we analyse and characterise here.; We use a time multiplexing approach to achieve 8192 (8k) virtual STDP adaptors and decay generators with only one physical implementation of each.; We have validated our stochastic STDP approach with measurement results of a balanced excitation/inhibition experiment.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template stdp_demo
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
