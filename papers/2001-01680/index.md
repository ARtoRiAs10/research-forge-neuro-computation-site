# High-parallelism Inception-like Spiking Neural Networks for Unsupervised Feature Learning

- Paper: [2001.01680](https://arxiv.org/abs/2001.01680v5)
- Authors: Mingyuan Meng, Xingyu Yang, Lei Bi, Jinman Kim, Shanlin Xiao, Zhiyi Yu
- Published: 2019-12-02 · Venue: Neurocomputing, vol. 441, pp. 92-104, 2021
- Citations: 0 (0 influential)
- Rank: #3 · Score: 0.1174
- Topics: Spiking Neural Networks, Learning Rules, Computational Neuroscience Models, Brain-Inspired ML

## Abstract

Spiking Neural Networks (SNNs) are brain-inspired, event-driven machine learning algorithms that have been widely recognized in producing ultra-high-energy-efficient hardware. Among existing SNNs, unsupervised SNNs based on synaptic plasticity, especially Spike-Timing-Dependent Plasticity (STDP), are considered to have great potential in imitating the learning process of the biological brain. Nevertheless, the existing STDP-based SNNs have limitations in constrained learning capability and/or slow learning speed. Most STDP-based SNNs adopted a slow-learning Fully-Connected (FC) architecture and used a sub-optimal vote-based scheme for spike decoding. In this paper, we overcome these limitations with: 1) a design of high-parallelism network architecture, inspired by the Inception module in Artificial Neural Networks (ANNs); 2) use of a Vote-for-All (VFA) decoding layer as a replacement to the standard vote-based spike decoding scheme, to reduce the information loss in spike decoding and, 3) a proposed adaptive repolarization (resetting) mechanism that accelerates SNNs' learning by enhancing spiking activities. Our experimental results on two established benchmark datasets (MNIST/EMNIST) show that our network architecture resulted in superior performance compared to the widely used FC architecture and a more advanced Locally-Connected (LC) architecture, and that our SNN achieved competitive results with state-of-the-art unsupervised SNNs (95.64%/80.11% accuracy on the MNIST/EMNISE dataset) while having superior learning efficiency and robustness against hardware damage. Our SNN achieved great classification accuracy with only hundreds of training iterations, and random destruction of large numbers of synapses or neurons only led to negligible performance degradation.

## Summary (pipeline, original wording)

- **Problem:** Spiking Neural Networks (SNNs) are brain-inspired, event-driven machine learning algorithms that have been widely recognized in producing ultra-high-energy-efficient hardware.
- **Method:** In this paper, we overcome these limitations with: 1) a design of high-parallelism network architecture, inspired by the Inception module in Artificial Neural Networks (ANNs); 2) use of a Vote-for-All (VFA) decoding layer as a replacement to the standard vote-based spike decoding scheme, to reduce the information loss in spike decoding and, 3) a proposed adaptive repolarization (resetting) mechanism that accelerates SNNs' learning by enhancing spiking activities.
- **Key result:** In this paper, we overcome these limitations with: 1) a design of high-parallelism network architecture, inspired by the Inception module in Artificial Neural Networks (ANNs); 2) use of a Vote-for-All (VFA) decoding layer as a replacement to the standard vote-based spike decoding scheme, to reduce the information loss in spike decoding and, 3) a proposed adaptive repolarization (resetting) mechanism that accelerates SNNs' learning by enhancing spiking activities.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** In this paper, we overcome these limitations with: 1) a design of high-parallelism network architecture, inspired by the Inception module in Artificial Neural Networks (ANNs); 2) use of a Vote-for-All (VFA) decoding layer as a replacement to the standard vote-based spike decoding scheme, to reduce the information loss in spike decoding and, 3) a proposed adaptive repolarization (resetting) mechanism that accelerates SNNs' learning by enhancing spiking activities.
- **Limitations:** Nevertheless, the existing STDP-based SNNs have limitations in constrained learning capability and/or slow learning speed.; In this paper, we overcome these limitations with: 1) a design of high-parallelism network architecture, inspired by the Inception module in Artificial Neural Networks (ANNs); 2) use of a Vote-for-All (VFA) decoding layer as a replacement to the standard vote-based spike decoding scheme, to reduce the information loss in spike decoding and, 3) a proposed adaptive repolarization (resetting) mechanism that accelerates SNNs' learning by enhancing spiking activities.
- **Datasets:** EMNISE, MNIST
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2001.01680v5
- **Key numbers:**
  - 95.64 reported value (%) — Our experimental results on two established benchmark datasets (MNIST/EMNIST) show that our network architecture resulted in superior performance compared to the widely used FC architecture and a more (source: https://arxiv.org/abs/2001.01680v5)
  - 80.11 reported value (%) — Our experimental results on two established benchmark datasets (MNIST/EMNIST) show that our network architecture resulted in superior performance compared to the widely used FC architecture and a more (source: https://arxiv.org/abs/2001.01680v5)

## Buildability

- Method family: stdp_demo
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (stdp_demo)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (stdp_demo); +1: practical cues: efficient, design, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In this paper, we overcome these limitations with: 1) a design of high-parallelism network architecture, inspired by the Inception module in Artificial Neural Networks (ANNs); 2) use of a Vote-for-All (VFA) decoding laye
- Inputs: paper abstract and metadata; dataset: EMNISE; dataset: MNIST; toy/synthetic inputs per template stdp_demo
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `stdp_demo`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-neuro-computation-site/prototypes/2001-01680/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-neuro-computation-site/prototypes/2001-01680/index.md#reproduction-report)

```python
"""Pair-based spike-timing-dependent plasticity (STDP) learning demo.
Educational plasticity demonstration — NOT MEDICAL ADVICE.
"""
from __future__ import annotations
import math

TAU_PLUS = 20.0   # ms
TAU_MINUS = 20.0  # ms
A_PLUS = 0.010
A_MINUS = 0.012


def stdp_delta_weight(dt_ms, a_plus=A_PLUS, a_minus=A_MINUS, tau_plus=TAU_PLUS, tau_minus=TAU_MINUS):
    """Weight change for pre-before-post (dt=t_post-t_pre > 0 => LTP)."""
    if dt_ms > 0:
        return a_plus * math.exp(-dt_ms / tau_plus)
    if dt_ms < 0:
        return -a_minus * math.exp(dt_ms / tau_minus)
    return 0.0


def apply_stdp(w, dt_ms, w_min=0.0, w_max=1.0, **kwargs):
    return min(w_max, max(w_min, w + stdp_delta_weight(dt_ms, **kwargs)))


def train_synapse(w0=0.5, spike_pairs=((10.0, 0.0), (20.0, 0.0)), repeats=1, **kwargs):
    """spike_pairs are (t_pre, t_post) in ms; returns final weight and trace."""
    w = float(w0)
    trace = [w]
    for _ in range(repeats):
        for t_pre, t_post in spike_pairs:
            w = apply_stdp(w, t_post - t_pre, **kwargs)
            trace.append(w)
    return w, trace
```
