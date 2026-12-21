# EEG-EditBench: Probing Visual Information in EEG-Image Retrieval Models with Controlled Image Edits

- Paper: [2607.27857](https://arxiv.org/abs/2607.27857v2)
- Authors: Kaifan Zhang, Lihuo He, Yuqi Ji, Junjie Ke, Lukun Wu, Tianhao You, Xinbo Gao
- Published: 2026-07-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #1 · Score: 0.1693
- Topics: EEG/fMRI Analysis, Neural Coding, Brain-Computer Interfaces

## Abstract

Recent EEG-to-image retrieval models have achieved strong performance in identifying viewed images from semantically diverse candidates. Yet such success does not reveal what visual information supports the match. A model may readily identify a cheetah among tools, plants, and vehicles, but can it still distinguish the viewed cheetah from the same scene with the cheetah replaced by a dog? Motivated by this question, we introduce EEG-EditBench, a diagnostic benchmark that examines this question through controlled edits of object identity, attributes, background, and object presence. Built from the 200 THINGS-EEG2 test images, EEG-EditBench contains 2,137 quality-controlled edits and evaluates eight representative EEG visual decoding models. Our results show that strong standard retrieval does not consistently transfer to edit-based evaluation, with fine-grained attribute changes presenting the greatest challenge. EEG-EditBench reveals model behavior hidden by aggregate retrieval accuracy and provides a controlled basis for studying what visual information EEG--image models preserve. The code and complete dataset are available through the project repository.

## Summary (pipeline, original wording)

- **Problem:** Our results show that strong standard retrieval does not consistently transfer to edit-based evaluation, with fine-grained attribute changes presenting the greatest challenge.
- **Method:** Motivated by this question, we introduce EEG-EditBench, a diagnostic benchmark that examines this question through controlled edits of object identity, attributes, background, and object presence.
- **Key result:** Recent EEG-to-image retrieval models have achieved strong performance in identifying viewed images from semantically diverse candidates.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2607.27857v2
- **Key numbers:**
  - 200 reported value — Built from the 200 THINGS-EEG2 test images, EEG-EditBench contains 2,137 quality-controlled edits and evaluates eight representative EEG visual decoding models. (source: https://arxiv.org/abs/2607.27857v2)
  - 137 reported value — Built from the 200 THINGS-EEG2 test images, EEG-EditBench contains 2,137 quality-controlled edits and evaluates eight representative EEG visual decoding models. (source: https://arxiv.org/abs/2607.27857v2)

## Buildability

- Method family: eeg_decoding
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (eeg_decoding)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (eeg_decoding); +1: practical cues: control, benchmark, diagnostic
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: A model may readily identify a cheetah among tools, plants, and vehicles, but can it still distinguish the viewed cheetah from the same scene with the cheetah replaced by a dog?; Motivated by this question, we introduce EEG-EditBench, a diagnostic benchmark that examines this question through controlled edits of object identity, attributes, background, and object presence.; EEG-EditBench reveals model behavior hidden by aggregate retrieval accuracy and provides a controlled basis for studying what visual information EEG--image models preserve.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template eeg_decoding
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `eeg_decoding`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-neuro-computation-site/prototypes/2607-27857/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-neuro-computation-site/prototypes/2607-27857/index.md#reproduction-report)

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
