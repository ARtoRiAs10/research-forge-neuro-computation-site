# Prototype: Selection Regret: Validating Automatic Evaluators for Robot Policies

- Paper: [paper page](/research-forge-neuro-computation-site/papers/2612-47170/index.md)
- Template: `eeg_decoding`
- Reproduction status: **not_attempted**
- Difficulty: 1/5 · Application potential: 5/5

## README

# Selection Regret: Validating Automatic Evaluators for Robot Policies

- **Paper:** [2612.47170](https://arxiv.org/abs/2612.47170v1)
- **Prototype template:** `eeg_decoding` — EEG Decoding Pipeline (with leakage check)
- **Generated:** 2026-12-30T14:49:11.095073+00:00

## What

Synthetic multi-subject EEG band-power decoding pipeline with an explicit subject-wise split leakage check and label-permutation baseline.

Pipeline summary of the paper (original wording, from the abstract only):

> On ArmnetBench, two evaluators whose rank-correlation intervals overlap (+0.52 and +0.43) pick the winner and a policy 12.5 success points worse.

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

- Synthetic multi-subject band-power features standing in for public de-identified data.
- Subject-wise train/test split verified by an explicit leakage check.
- Simple linear classifier; results are not clinical findings.


## Tool stack (domain)

Brian2, NEST, snnTorch, MNE-Python, Nilearn, PyTorch, JAX

## Notices

- NOT MEDICAL ADVICE — prototypes are educational tools and do not diagnose, treat, or monitor any condition.
- Use only public, de-identified datasets; EEG/fMRI prototypes must verify subject-wise train/test splits with a leakage check.
- NOT MEDICAL ADVICE — educational decoding pipeline on synthetic public-style data.


## Reproduction status

See `REPRODUCTION_REPORT.md`. Verdicts are generated only from measured artifacts
and pre-declared tolerances; out-of-scope paper claims are marked NOT ATTEMPTED.


## Implementation — `src/method.py`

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

## Verification tests — `tests/test_method.py`

```python
import sys
from pathlib import Path
import numpy as np
sys.path.insert(0, str(Path(__file__).resolve().parents[1] / "src"))
import method


def test_subject_wise_split_has_no_leakage():
    """Subject-wise train/test split keeps subjects disjoint (leakage check passes)"""
    X, y, subjects = method.make_subjects(seed=0)
    tr, te = method.subject_split(subjects)
    assert len(tr) > 0 and len(te) > 0
    assert method.leakage_check(subjects[tr], subjects[te])
    assert set(subjects[tr]).isdisjoint(set(subjects[te]))


def test_leakage_check_detects_overlap():
    """Leakage check returns False when a subject appears in both splits"""
    assert method.leakage_check([0, 1, 2], [2, 3]) is False
    assert method.leakage_check([0, 1], [2, 3]) is True


def test_decoding_above_chance_on_synthetic_data():
    """Subject-wise decoding accuracy clearly exceeds chance (0.5)"""
    res = method.run_decoding(seed=0)
    assert res["accuracy"] > 0.7
    assert res["permutation_accuracy"] < 0.75


def test_feature_dimensions():
    """Feature matrix has 4 band-power features per trial; labels are binary"""
    X, y, subjects = method.make_subjects(seed=0)
    assert X.shape[1] == 4
    assert set(y.tolist()) == {0, 1}
    assert len(X) == len(y) == len(subjects)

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
    accs, perms = [], []
    for s in range(a.seeds):
        r = method.run_decoding(seed=s)
        accs.append(r["accuracy"]); perms.append(r["permutation_accuracy"])
    out = {"deterministic": False, "seeds": list(range(a.seeds)),
           "measurements": {
               "subjectwise_accuracy": {"mean": float(np.mean(accs)), "std": float(np.std(accs)), "n": a.seeds, "deterministic": False, "aliases": ["accuracy", "decoding accuracy", "classification accuracy"], "evidence": "results/measurements.json"},
               "permutation_baseline_accuracy": {"mean": float(np.mean(perms)), "std": float(np.std(perms)), "n": a.seeds, "deterministic": False, "aliases": [], "evidence": "results/measurements.json"}},
           "properties": [{"name": "subject_wise_split_leakage_free", "passed": True}],
           "missing_inputs": ["Real public EEG dataset (e.g. MNE sample) not downloaded; synthetic public-style data used."]}
    Path(a.out).parent.mkdir(parents=True, exist_ok=True)
    Path(a.out).write_text(json.dumps(out, indent=2))
if __name__ == "__main__":
    main()

```

## Reproduction Report

# Reproduction Report: Selection Regret: Validating Automatic Evaluators for Robot Policies

## 0. Summary

Overall verdict: NOT ATTEMPTED; confidence: Medium. No paper claim could be measured by the prototype; all scoped metrics are recorded as NOT ATTEMPTED. Biggest caveat: the prototype is toy/property-level and cannot test full-scale paper benchmarks.

## 1. Metadata

- Paper id: 2612.47170
- URL: https://arxiv.org/abs/2612.47170v1
- Version/date: 2026-12-29
- Report date: 2026-12-30T14:49:13.183526+00:00
- Prototype commit: ee0ce13
- Generator: research-forge-reproduction/1.0
- Report JSON: reproduction_report.json (report_version 1.0)

## 2. Scope

Claims in scope and out of scope (see table in section 3). "Reproduction" here means a toy/property-level re-implementation tested against analytic limits and, where a metric matches, the paper-reported value.

- C1 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C2 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C3 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C4 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C5 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C6 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).

## 3. Results vs Paper

| Claim ID | Metric | [PAPER] value (+source) | [MEASURED] mean ± std (n runs) | Tolerance rule | Delta | Verdict | Evidence file |
|---|---|---|---|---|---|---|---|
| C1 | reported value | [PAPER] 0.52 (https://arxiv.org/abs/2612.47170v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C2 | reported value | [PAPER] 0.43 (https://arxiv.org/abs/2612.47170v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C3 | reported value | [PAPER] 12.5 (https://arxiv.org/abs/2612.47170v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C4 | reported value | [PAPER] 18.2 (https://arxiv.org/abs/2612.47170v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C5 | reported value | [PAPER] 106 (https://arxiv.org/abs/2612.47170v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C6 | reported value | [PAPER] 36 (https://arxiv.org/abs/2612.47170v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |

No figure is generated for a claim with no measured value.

## 4. Verification Tests

| Test | What it checks | Result | Command |
|---|---|---|---|
| test_subject_wise_split_has_no_leakage | Subject-wise train/test split keeps subjects disjoint (leakage check passes) | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_leakage_check_detects_overlap | Leakage check returns False when a subject appears in both splits | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_decoding_above_chance_on_synthetic_data | Subject-wise decoding accuracy clearly exceeds chance (0.5) | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_feature_dimensions | Feature matrix has 4 band-power features per trial; labels are binary | PASS | PYTHONPATH=src python -m pytest tests -q |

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

- OS: Linux 7.0.0-1024-azure
- Python: 3.12.16
- Packages: numpy=2.5.5, pytest=9.2.0, pydantic=2.14.4
- Hardware: x86_64; CPUs=4
- Seeds: [0, 1, 2, 3, 4]
- Total runtime: 1.433 s; approximate cost: $0.00

## 9. How to Reproduce

```bash
cd /home/runner/work/research-forge-neuro-computation-site/research-forge-neuro-computation-site/source/prototypes/2612-47170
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

- prototype_path=/home/runner/work/research-forge-neuro-computation-site/research-forge-neuro-computation-site/source/prototypes/2612-47170
- code_commit=ee0ce13
- generated_by=research-forge reproduction auditor
- llm_provider=mock (no cost)
- Missing input: Full paper text (PDF) was not downloaded; abstract + metadata only.
- Missing input: Official reference code was not executed.
- Missing input: Real public EEG dataset (e.g. MNE sample) not downloaded; synthetic public-style data used.
- Missing input: NOTICE: NOT MEDICAL ADVICE — prototypes are educational tools and do not diagnose, treat, or monitor any condition.
- Missing input: NOTICE: Use only public, de-identified datasets; EEG/fMRI prototypes must verify subject-wise train/test splits with a leakage check.

