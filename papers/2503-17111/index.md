# A Digital Machine Learning Algorithm Simulating Spiking Neural Network CoLaNET

- Paper: [2503.17111](https://arxiv.org/abs/2503.17111v2)
- Authors: Mikhail Kiselev
- Published: 2025-03-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #6 · Score: 0.0771
- Topics: Spiking Neural Networks, Learning Rules, Computational Neuroscience Models, Brain-Inspired ML

## Abstract

During last several years, our research team worked on development of a spiking neural network (SNN) architecture, which could be used in the wide range of supervised learning classification tasks. It should work under the condition, that all participating signals (the classified object description, correct class label and SNN decision) should have spiking nature. As a result, the CoLaNET (columnar layered network) SNN architecture was invented. The distinctive feature of this architecture is a combination of prototypical network structures corresponding to different classes and significantly distinctive instances of one class (=columns) and functionally differing populations of neurons inside columns (=layers). The other distinctive feature is a novel combination of anti-Hebbian and dopamine-modulated plasticity. While CoLaNET is relatively simple, it includes several hyperparameters. Their choice for particular classification tasks is not trivial. Besides that, specific features of the data classified (e.g. classification of separate pictures like in MNIST dataset vs. classifying objects in a continuous video stream) require certain modifications of CoLaNET structure. To solve these problems, the deep mathematical exploration of CoLaNET should be carried out. However, SNNs, being stochastic discrete systems, are usually very hard for exact mathematical analysis. To make it easier, I developed a continuous numeric (non-spiking) machine learning algorithm which approximates CoLaNET behavior with satisfactory accuracy. It is described in the paper. At present, it is being studied by exact analytic methods. We hope that the results of this study could be applied to direct calculation of CoLaNET hyperparameters and optimization of its structure.

## Summary (pipeline, original wording)

- **Problem:** To solve these problems, the deep mathematical exploration of CoLaNET should be carried out.
- **Method:** It should work under the condition, that all participating signals (the classified object description, correct class label and SNN decision) should have spiking nature.
- **Key result:** We hope that the results of this study could be applied to direct calculation of CoLaNET hyperparameters and optimization of its structure.
- **Claimed novelty:** The other distinctive feature is a novel combination of anti-Hebbian and dopamine-modulated plasticity.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, SNNs, being stochastic discrete systems, are usually very hard for exact mathematical analysis.
- **Datasets:** MATH, MNIST
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2503.17111v2

## Buildability

- Method family: snn_classifier
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (snn_classifier); +1: no reported numeric results in the abstract
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (snn_classifier); +1: practical cues: optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: At present, it is being studied by exact analytic methods.; We hope that the results of this study could be applied to direct calculation of CoLaNET hyperparameters and optimization of its structure.
- Inputs: paper abstract and metadata; dataset: MATH; dataset: MNIST; toy/synthetic inputs per template snn_classifier
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `snn_classifier`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-neuro-computation-site/prototypes/2503-17111/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-neuro-computation-site/prototypes/2503-17111/index.md#reproduction-report)

```python
"""Rate-coded two-layer spiking neural network classifier trained with a delta rule
on output spike counts. Educational SNN demonstration — NOT MEDICAL ADVICE.
"""
from __future__ import annotations
import numpy as np


def make_data(n=120, seed=0):
    """Synthetic two-class 2-D blobs, linearly separable."""
    rng = np.random.default_rng(seed)
    n0 = n // 2
    class0 = rng.normal(loc=[-1.0, -0.5], scale=0.35, size=(n0, 2))
    class1 = rng.normal(loc=[1.0, 0.5], scale=0.35, size=(n - n0, 2))
    X = np.vstack([class0, class1])
    y = np.array([0] * n0 + [1] * (n - n0))
    idx = rng.permutation(n)
    return X[idx], y[idx]


def encode_rates(X, n_inputs=24, t_ms=50.0, seed=0):
    """Rate-code 2-D inputs into Poisson-like spike counts over n_inputs neurons."""
    rng = np.random.default_rng(seed)
    centers = rng.uniform(-2.0, 2.0, size=(n_inputs, 2))
    width = 1.0
    # Tuning-curve rates in Hz, capped
    rates = np.exp(-np.sum((X[:, None, :] - centers[None, :, :]) ** 2, axis=2) / (2 * width**2)) * 120.0
    counts = rng.poisson(rates * t_ms / 1000.0).astype(float)
    return counts / max(t_ms / 1000.0, 1e-9)  # firing rates in Hz


def lif_rate_forward(rates, weights, bias, v_th=1.0, tau=20.0, dt=1.0, t_ms=50.0):
    """Rate-coded LIF output firing: returns spike counts for one or many inputs."""
    rates_arr = np.atleast_2d(np.asarray(rates, dtype=float))
    weights = np.asarray(weights, dtype=float)
    n_out = weights.shape[1]
    all_spikes = np.zeros((rates_arr.shape[0], n_out))
    steps = int(t_ms / dt)
    for r_i, row in enumerate(rates_arr):
        drive = row @ weights + bias
        v = np.zeros(n_out)
        for _ in range(steps):
            v += (drive - v) * dt / tau
            fired = v >= v_th
            if np.any(fired):
                all_spikes[r_i, fired] += 1
                v = np.where(fired, 0.0, v)
    return all_spikes[0] if rates_arr.shape[0] == 1 else all_spikes


def _norm_rates(X, seed=0):
    rates = encode_rates(X, seed=seed)
    return rates / 120.0


def train(X, y, epochs=30, lr=0.5, seed=0):
    """Perceptron-style delta rule on rate-coded LIF inputs."""
    rates = _norm_rates(X, seed=seed)
    n_in = rates.shape[1]
    rng = np.random.default_rng(seed)
    W = rng.normal(0, 0.01, size=(n_in, 2))
    b = np.zeros(2)
    labels = np.asarray(y, dtype=int)
    for _ in range(epochs):
        for xi, yi in zip(rates, labels, strict=True):
            drive = xi @ W + b
            pred = 1 if drive[1] > drive[0] else 0
            err = float(yi - pred)
            W[:, 0] += lr * err * (-xi) * 0.1
            W[:, 1] += lr * err * xi * 0.1
            b[0] -= lr * err * 0.01
            b[1] += lr * err * 0.01
    return W, b


def predict(X, W, b, seed=0):
    rates = _norm_rates(X, seed=seed)
    drive = rates @ W + b
    return (drive[:, 1] > drive[:, 0]).astype(int)


def accuracy(y_true, y_pred):
    return float(np.mean(np.asarray(y_true) == np.asarray(y_pred)))
```
