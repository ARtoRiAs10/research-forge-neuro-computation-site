# Compact Spatiotemporal Representations via Summary Tokens for Human Intracranial Recordings

- Paper: [2612.39699](https://arxiv.org/abs/2612.39699v1)
- Authors: Mohammad Hosseini, Enes Burak Bilgin, Eray Erturk, Alireza Habibzadeh, Alper Ozdemir, Saba Hashemi, Parastoo Azizeddin, Didem Zeynep Unal, Lucine L. Oganesian, Maryam M. Shanechi
- Published: 2026-12-23 · Venue: ICLR 2027
- Citations: 0 (0 influential)
- Rank: #15 · Score: 0.3921
- Topics: EEG/fMRI Analysis, Brain-Computer Interfaces, Connectomics, Neural Coding

## Abstract

Intracranial EEG (iEEG) provides high-resolution measurements of human brain activity, but building models that transfer across subjects and tasks is complicated by irregular electrode placement and by downstream tasks that rely on within-channel temporal dynamics and cross-channel population activity to different degrees. Existing iEEG foundation models typically preserve channel-level structure during pretraining while leaving cross-channel aggregation to downstream adaptation, where labeled data are limited. We introduce a factorized spatiotemporal masked autoencoder for iEEG foundation modeling that preserves channel-level tokens while learning two complementary summary representations: temporal summary tokens that aggregate information within each channel and spatial summary tokens that aggregate information across channels. During pretraining, an information bottleneck enforces reconstruction through these summary tokens, explicitly encouraging them to capture temporal and population-level structure. For downstream decoding, we use the learned summary representations across a range of iEEG tasks. Our results show that explicitly training the summary representations during pretraining improves downstream transfer across tasks with different spatial requirements. Also, we show that these representations capture task-relevant information and selectively aggregate signals from channels and time patches that contribute to downstream decoding. Finally, across diverse iEEG datasets spanning a wide range of decoding tasks, our model outperforms prior iEEG foundation models.

## Summary (pipeline, original wording)

- **Problem:** Intracranial EEG (iEEG) provides high-resolution measurements of human brain activity, but building models that transfer across subjects and tasks is complicated by irregular electrode placement and by downstream tasks that rely on within-channel temporal dynamics and cross-channel population activity to different degrees.
- **Method:** We introduce a factorized spatiotemporal masked autoencoder for iEEG foundation modeling that preserves channel-level tokens while learning two complementary summary representations: temporal summary tokens that aggregate information within each channel and spatial summary tokens that aggregate information across channels.
- **Key result:** Our results show that explicitly training the summary representations during pretraining improves downstream transfer across tasks with different spatial requirements.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39699v1

## Buildability

- Method family: eeg_decoding
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (eeg_decoding); +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (eeg_decoding)
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Intracranial EEG (iEEG) provides high-resolution measurements of human brain activity, but building models that transfer across subjects and tasks is complicated by irregular electrode placement and by downstream tasks t; We introduce a factorized spatiotemporal masked autoencoder for iEEG foundation modeling that preserves channel-level tokens while learning two complementary summary representations: temporal summary tokens that aggregat; For downstream decoding, we use the learned summary representations across a range of iEEG tasks.; Also, we show that these representations capture task-relevant information and selectively aggregate signals from channels and time patches that contribute to downstream decoding.; Finally, across diverse iEEG datasets spanning a wide range of decoding tasks, our model outperforms prior iEEG foundation models.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template eeg_decoding
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `eeg_decoding`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-neuro-computation-site/prototypes/2612-39699/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-neuro-computation-site/prototypes/2612-39699/index.md#reproduction-report)

```python
"""Synthetic multi-subject EEG band-power decoding with subject-wise split leakage check.
Uses synthetic public-style data only — NOT MEDICAL ADVICE. No real patient data.
"""
from __future__ import annotations
import numpy as np


def make_subjects(n_subjects=12, trials_per_subject=24, seed=0):
    """Synthetic band-power features (4 bands) with subject-specific gain/offset."""
    rng = np.random.default_rng(seed)
    X, y, subjects = [], [], []
    for s in range(n_subjects):
        gain = rng.uniform(0.7, 1.4, size=4)
        offset = rng.uniform(-0.5, 0.5, size=4)
        for t in range(trials_per_subject):
            label = t % 2
            base = np.array([1.0, 0.4, 0.3, 0.2]) if label == 0 else np.array([0.3, 0.9, 0.7, 0.5])
            # subject-specific amplitude and noise; signal present in all subjects
            feat = base * gain + offset + rng.normal(0, 0.35, size=4)
            X.append(feat)
            y.append(label)
            subjects.append(s)
    return np.array(X), np.array(y), np.array(subjects)


def leakage_check(train_subjects, test_subjects):
    """Return True iff train and test subject sets are disjoint."""
    return len(set(map(int, train_subjects)) & set(map(int, test_subjects))) == 0


def subject_split(subjects, n_train_subjects=8):
    uniq = sorted(set(map(int, subjects)))
    train_s = set(uniq[:n_train_subjects])
    test_s = set(uniq[n_train_subjects:])
    train_idx = np.array([i for i, s in enumerate(subjects) if int(s) in train_s])
    test_idx = np.array([i for i, s in enumerate(subjects) if int(s) in test_s])
    if not leakage_check(subjects[train_idx], subjects[test_idx]):
        raise AssertionError("subject leakage detected")
    return train_idx, test_idx


class NearestCentroid:
    def fit(self, X, y):
        self.classes_ = sorted(set(map(int, y)))
        self.centroids_ = {c: X[np.asarray(y) == c].mean(axis=0) for c in self.classes_}
        return self

    def predict(self, X):
        dists = np.stack([np.linalg.norm(X - self.centroids_[c], axis=1) for c in self.classes_], axis=1)
        return np.array(self.classes_)[np.argmin(dists, axis=1)]


def accuracy(y_true, y_pred):
    return float(np.mean(np.asarray(y_true) == np.asarray(y_pred)))


def run_decoding(seed=0):
    X, y, subjects = make_subjects(seed=seed)
    tr, te = subject_split(subjects)
    clf = NearestCentroid().fit(X[tr], y[tr])
    acc = accuracy(y[te], clf.predict(X[te]))
    # Permutation baseline: shuffle test labels
    rng = np.random.default_rng(seed + 123)
    perm_acc = accuracy(rng.permutation(y[te]), clf.predict(X[te]))
    return {"accuracy": acc, "permutation_accuracy": perm_acc, "n_train": int(len(tr)), "n_test": int(len(te)), "leakage_free": True}
```
