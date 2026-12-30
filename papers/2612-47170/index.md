# Selection Regret: Validating Automatic Evaluators for Robot Policies

- Paper: [2612.47170](https://arxiv.org/abs/2612.47170v1)
- Authors: Dongda Li, Senem Velipasalar
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #21 · Score: 0.3863
- Topics: EEG/fMRI Analysis

## Abstract

Automatic evaluators choose which robot policy to deploy, yet they are validated by rank correlation with real-robot success over three to eight policies. A rank correlation does not say whether the evaluator's top pick is the best policy or what a wrong pick costs. We introduce a decision-level audit. It reports the pick, its selection regret (how much worse the pick is than the best policy under a human reference), and the uncertainty of both the regret and the reference. We apply it to eight open-weight evaluator configurations on two real-robot benchmarks. On ArmnetBench, two evaluators whose rank-correlation intervals overlap (+0.52 and +0.43) pick the winner and a policy 12.5 success points worse. Neither correlation is significant under an exact permutation test, and counting suboptimal rollouts as successes swaps them and keeps both picks. A scorer that prefers shorter clips detects success better than every evaluator, yet its pick costs 18.2 points. On RoboArena, we use double-blind human comparisons over 5,106 episodes of seven policies. Every evaluator with a positive rank correlation picks the reference winner or a near-tied runner-up when it sees the exterior camera, so these picks cost little. Of 36 published evaluator-reality correlations over four or more policies, 25 cannot rule out zero. Each finding rests on one benchmark, and the RoboArena cost analyses are exploratory. We release the code, the human reference, and a report-card script at https://github.com/dongdongbh/selection-regret.

## Summary (pipeline, original wording)

- **Problem:** Automatic evaluators choose which robot policy to deploy, yet they are validated by rank correlation with real-robot success over three to eight policies.
- **Method:** We introduce a decision-level audit.
- **Key result:** On ArmnetBench, two evaluators whose rank-correlation intervals overlap (+0.52 and +0.43) pick the winner and a policy 12.5 success points worse.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.47170v1
- **Key numbers:**
  - 0.52 reported value — On ArmnetBench, two evaluators whose rank-correlation intervals overlap (+0.52 and +0.43) pick the winner and a policy 12.5 success points worse. (source: https://arxiv.org/abs/2612.47170v1)
  - 0.43 reported value — On ArmnetBench, two evaluators whose rank-correlation intervals overlap (+0.52 and +0.43) pick the winner and a policy 12.5 success points worse. (source: https://arxiv.org/abs/2612.47170v1)
  - 12.5 reported value — On ArmnetBench, two evaluators whose rank-correlation intervals overlap (+0.52 and +0.43) pick the winner and a policy 12.5 success points worse. (source: https://arxiv.org/abs/2612.47170v1)
  - 18.2 reported value — A scorer that prefers shorter clips detects success better than every evaluator, yet its pick costs 18.2 points. (source: https://arxiv.org/abs/2612.47170v1)
  - 106 reported value — On RoboArena, we use double-blind human comparisons over 5,106 episodes of seven policies. (source: https://arxiv.org/abs/2612.47170v1)
  - 36 reported value — Of 36 published evaluator-reality correlations over four or more policies, 25 cannot rule out zero. (source: https://arxiv.org/abs/2612.47170v1)

## Buildability

- Method family: eeg_decoding
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (eeg_decoding)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (eeg_decoding); +1: practical cues: benchmark, deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Automatic evaluators choose which robot policy to deploy, yet they are validated by rank correlation with real-robot success over three to eight policies.; We introduce a decision-level audit.; We apply it to eight open-weight evaluator configurations on two real-robot benchmarks.; On RoboArena, we use double-blind human comparisons over 5,106 episodes of seven policies.; We release the code, the human reference, and a report-card script at https://github.com/dongdongbh/selection-regret.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template eeg_decoding
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `eeg_decoding`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-neuro-computation-site/prototypes/2612-47170/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-neuro-computation-site/prototypes/2612-47170/index.md#reproduction-report)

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
