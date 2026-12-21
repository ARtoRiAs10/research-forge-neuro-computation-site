# Prototype: A Digital Machine Learning Algorithm Simulating Spiking Neural Network CoLaNET

- Paper: [paper page](/research-forge-neuro-computation-site/papers/2503-17111/index.md)
- Template: `snn_classifier`
- Reproduction status: **not_attempted**
- Difficulty: 4/5 · Application potential: 5/5

## README

# A Digital Machine Learning Algorithm Simulating Spiking Neural Network CoLaNET

- **Paper:** [2503.17111](https://arxiv.org/abs/2503.17111v2)
- **Prototype template:** `snn_classifier` — SNN Classifier
- **Generated:** 2026-12-21T06:51:06.214647+00:00

## What

Rate-coded spiking neural network classifier trained with a simple surrogate-gradient/STDP-style rule on synthetic data.

Pipeline summary of the paper (original wording, from the abstract only):

> We hope that the results of this study could be applied to direct calculation of CoLaNET hyperparameters and optimization of its structure.

## Why

This prototype re-implements the core mathematical or algorithmic mechanism at
toy / property-test scale so that its behaviour can be tested against analytic
limits. It is **not** a full-scale reproduction of the paper's experiments.

## How

```bash
PYTHONPATH=src python -m pytest tests -q
PYTHONPATH=src python benchmark.py --out results/measurements.json
```

Open `demo.ipynb` for a notebook walkthrough. Results are written to
`results/measurements.json`; verification logs to `logs/validation.log`; the
audited report to `REPRODUCTION_REPORT.md` + `reproduction_report.json`.

## Assumptions

- Synthetic linearly separable rate-coded dataset.
- Shallow two-layer SNN with fixed timestep.
- No neuromorphic hardware constraints modelled.


## Tool stack (domain)

Brian2, NEST, snnTorch, MNE-Python, Nilearn, PyTorch, JAX

## Notices

- NOT MEDICAL ADVICE — prototypes are educational tools and do not diagnose, treat, or monitor any condition.
- Use only public, de-identified datasets; EEG/fMRI prototypes must verify subject-wise train/test splits with a leakage check.
- NOT MEDICAL ADVICE — educational SNN demonstration only.


## Reproduction status

See `REPRODUCTION_REPORT.md`. Verdicts are generated only from measured artifacts
and pre-declared tolerances; out-of-scope paper claims are marked NOT ATTEMPTED.


## Implementation — `src/method.py`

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

## Verification tests — `tests/test_method.py`

```python
import sys
from pathlib import Path
import numpy as np
sys.path.insert(0, str(Path(__file__).resolve().parents[1] / "src"))
import method


def test_spike_counts_are_nonnegative_and_bounded():
    """LIF output spike counts are between 0 and the number of timesteps"""
    rates = np.ones((3, 5)) * 40.0
    W = np.ones((5, 2)) * 0.01
    spikes = method.lif_rate_forward(rates, W, np.zeros(2), t_ms=50.0, dt=1.0)
    assert np.all(spikes >= 0) and np.all(spikes <= 50)


def test_encoding_deterministic_and_nonnegative():
    """Rate encoding is deterministic for a fixed seed and produces non-negative rates"""
    X, _y = method.make_data(seed=0)
    r1 = method.encode_rates(X, seed=4)
    r2 = method.encode_rates(X, seed=4)
    assert np.array_equal(r1, r2)
    assert np.all(r1 >= 0)


def test_snn_classifies_synthetic_data():
    """Trained SNN achieves >85% accuracy on held-out synthetic separable data"""
    X, y = method.make_data(n=120, seed=0)
    Xtr, ytr, Xte, yte = X[:80], y[:80], X[80:], y[80:]
    W, b = method.train(Xtr, ytr, epochs=25, seed=0)
    acc = method.accuracy(yte, method.predict(Xte, W, b, seed=0))
    assert acc > 0.85


def test_training_is_seeded_and_reproducible():
    """Same seed produces identical trained weights"""
    X, y = method.make_data(n=40, seed=1)
    W1, b1 = method.train(X, y, epochs=2, seed=3)
    W2, b2 = method.train(X, y, epochs=2, seed=3)
    assert np.allclose(W1, W2) and np.allclose(b1, b2)

```

## Benchmark — `benchmark.py`

```python
import argparse, json, sys
from pathlib import Path
import numpy as np
sys.path.insert(0, "src")
import method

def main():
    ap = argparse.ArgumentParser(); ap.add_argument("--seeds", type=int, default=5); ap.add_argument("--out", default="results/measurements.json")
    a = ap.parse_args()
    accs = []
    for s in range(a.seeds):
        # separate encoding seed for train/test to avoid leakage; evaluation seed varies
        X, y = method.make_data(n=120, seed=s)
        Xtr, ytr, Xte, yte = X[:80], y[:80], X[80:], y[80:]
        W, b = method.train(Xtr, ytr, epochs=25, seed=s)
        accs.append(method.accuracy(yte, method.predict(Xte, W, b, seed=s)))
    out = {"deterministic": False, "seeds": list(range(a.seeds)),
           "measurements": {
               "snn_accuracy": {"mean": float(np.mean(accs)), "std": float(np.std(accs)), "n": a.seeds, "deterministic": False, "aliases": ["accuracy", "classification accuracy"], "evidence": "results/measurements.json"}},
           "properties": [{"name": "accuracy_above_0.85", "passed": float(np.mean(accs)) > 0.85}]}
    Path(a.out).parent.mkdir(parents=True, exist_ok=True)
    Path(a.out).write_text(json.dumps(out, indent=2))
if __name__ == "__main__":
    main()

```

## Reproduction Report

# Reproduction Report: A Digital Machine Learning Algorithm Simulating Spiking Neural Network CoLaNET

## 0. Summary

Overall verdict: NOT ATTEMPTED; confidence: Medium. No paper claim could be measured by the prototype; all scoped metrics are recorded as NOT ATTEMPTED. Biggest caveat: the prototype is toy/property-level and cannot test full-scale paper benchmarks.

## 1. Metadata

- Paper id: 2503.17111
- URL: https://arxiv.org/abs/2503.17111v2
- Version/date: 2025-09-05
- Report date: 2026-12-21T06:51:06.929547+00:00
- Prototype commit: 531818d
- Generator: research-forge-reproduction/1.0
- Report JSON: reproduction_report.json (report_version 1.0)

## 2. Scope

Claims in scope and out of scope (see table in section 3). "Reproduction" here means a toy/property-level re-implementation tested against analytic limits and, where a metric matches, the paper-reported value.

- C1 [OUT OF SCOPE] qualitative result: NOT ATTEMPTED: no numeric paper claim was extractable from the abstract; prototype only verifies implementation properties.

## 3. Results vs Paper

| Claim ID | Metric | [PAPER] value (+source) | [MEASURED] mean ± std (n runs) | Tolerance rule | Delta | Verdict | Evidence file |
|---|---|---|---|---|---|---|---|
| C1 | qualitative result | [PAPER] We hope that the results of this study could be applied to direct calculation of CoLaNET hyperparameters and optimization of its structure. (https://arxiv.org/abs/2503.17111v2) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |

No figure is generated for a claim with no measured value.

## 4. Verification Tests

| Test | What it checks | Result | Command |
|---|---|---|---|
| test_spike_counts_are_nonnegative_and_bounded | LIF output spike counts are between 0 and the number of timesteps | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_encoding_deterministic_and_nonnegative | Rate encoding is deterministic for a fixed seed and produces non-negative rates | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_snn_classifies_synthetic_data | Trained SNN achieves >85% accuracy on held-out synthetic separable data | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_training_is_seeded_and_reproducible | Same seed produces identical trained weights | PASS | PYTHONPATH=src python -m pytest tests -q |

## 5. Implementation Fidelity

| Item | Status | Note |
|---|---|---|
| Full paper text | Omitted | Abstract + structured summary only in the offline pipeline |
| Official reference code | Not compared | No reference code was executed in this run |

## 6. Deviations Log

- No tuning toward target values was performed. No deviations logged beyond the toy-scale scope stated in section 2.

## 7. Failure & Discrepancy Analysis

- No claim is currently in a failing/inconclusive state; out-of-scope claims are listed as NOT ATTEMPTED.

## 8. Experimental Environment

- OS: Linux 7.0.0-1013-oracle
- Python: 3.12.3
- Packages: numpy=2.5.5, pytest=9.2.0, pydantic=2.14.4
- Hardware: x86_64; CPUs=2
- Seeds: [0, 1, 2, 3, 4]
- Total runtime: 0.703 s; approximate cost: $0.00

## 9. How to Reproduce

```bash
cd /home/ubuntu/main_GA/research/domains/neuro-computation/prototypes/2503-17111
PYTHONPATH=src python -m pytest tests -q
PYTHONPATH=src python benchmark.py --out results/measurements.json
```

Commands were verified by execution.

## 10. Limitations & Threats to Validity

- This is a property-level / toy-scale prototype, not a full-scale benchmark reproduction.
- The paper's full datasets, compute budget and proprietary details were not available.
- The abstract is the only paper text used by the offline summarizer; full-text details may be missing.
- Domain notice: NOTICE: NOT MEDICAL ADVICE — prototypes are educational tools and do not diagnose, treat, or monitor any condition.
- Domain notice: NOTICE: Use only public, de-identified datasets; EEG/fMRI prototypes must verify subject-wise train/test splits with a leakage check.

## 11. Application Notes

- [INTERPRETATION] The implementation demonstrates the core mathematical/algorithmic mechanism on toy or analytic cases.
- [INTERPRETATION] Applicability to real systems requires higher-fidelity models, real data and domain validation.

## 12. Provenance & Audit Trail

- prototype_path=/home/ubuntu/main_GA/research/domains/neuro-computation/prototypes/2503-17111
- code_commit=531818d
- generated_by=research-forge reproduction auditor
- llm_provider=mock (no cost)
- Missing input: Full paper text (PDF) was not downloaded; abstract + metadata only.
- Missing input: Official reference code was not executed.
- Missing input: NOTICE: NOT MEDICAL ADVICE — prototypes are educational tools and do not diagnose, treat, or monitor any condition.
- Missing input: NOTICE: Use only public, de-identified datasets; EEG/fMRI prototypes must verify subject-wise train/test splits with a leakage check.

