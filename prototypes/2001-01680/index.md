# Prototype: High-parallelism Inception-like Spiking Neural Networks for Unsupervised Feature Learning

- Paper: [paper page](/research-forge-neuro-computation-site/papers/2001-01680/index.md)
- Template: `stdp_demo`
- Reproduction status: **not_attempted**
- Difficulty: 3/5 · Application potential: 5/5

## README

# High-parallelism Inception-like Spiking Neural Networks for Unsupervised Feature Learning

- **Paper:** [2001.01680](https://arxiv.org/abs/2001.01680v5)
- **Prototype template:** `stdp_demo` — STDP Learning Demo
- **Generated:** 2026-12-21T06:51:05.249848+00:00

## What

Pair-based spike-timing-dependent plasticity rule demonstrating long-term potentiation and depression windows.

Pipeline summary of the paper (original wording, from the abstract only):

> In this paper, we overcome these limitations with: 1) a design of high-parallelism network architecture, inspired by the Inception module in Artificial Neural Networks (ANNs); 2) use of a Vote-for-All (VFA) decoding layer as a replacement to the standard vote-based spike decoding scheme, to reduce the information loss in spike decoding and, 3) a proposed adaptive repolarization (resetting) mechanism that accelerates SNNs' learning by enhancing spiking activities.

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

- Pair-based exponential STDP window.
- Single synapse with fixed pre/post spike pairs.
- No homeostasis, triplet terms or network effects.


## Tool stack (domain)

Brian2, NEST, snnTorch, MNE-Python, Nilearn, PyTorch, JAX

## Notices

- NOT MEDICAL ADVICE — prototypes are educational tools and do not diagnose, treat, or monitor any condition.
- Use only public, de-identified datasets; EEG/fMRI prototypes must verify subject-wise train/test splits with a leakage check.
- NOT MEDICAL ADVICE — educational plasticity demonstration only.


## Reproduction status

See `REPRODUCTION_REPORT.md`. Verdicts are generated only from measured artifacts
and pre-declared tolerances; out-of-scope paper claims are marked NOT ATTEMPTED.


## Implementation — `src/method.py`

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

## Verification tests — `tests/test_method.py`

```python
import sys
from pathlib import Path
sys.path.insert(0, str(Path(__file__).resolve().parents[1] / "src"))
import method


def test_pre_before_post_potentiates():
    """Pre-before-post timing (dt>0) produces long-term potentiation (positive dw)"""
    assert method.stdp_delta_weight(10.0) > 0
    assert method.apply_stdp(0.5, 10.0) > 0.5


def test_post_before_pre_depresses():
    """Post-before-pre timing (dt<0) produces long-term depression (negative dw)"""
    assert method.stdp_delta_weight(-10.0) < 0
    assert method.apply_stdp(0.5, -10.0) < 0.5


def test_zero_timing_gives_no_change_and_bounds_hold():
    """Simultaneous spikes cause no weight change; weights stay within bounds"""
    assert method.stdp_delta_weight(0.0) == 0.0
    w = 0.001
    for _ in range(100):
        w = method.apply_stdp(w, 1.0)
    assert 0.0 <= w <= 1.0
    for _ in range(100):
        w = method.apply_stdp(w, -1.0)
    assert 0.0 <= w <= 1.0


def test_exponential_window_decays_with_timing():
    """Plasticity magnitude decays exponentially with |dt|"""
    assert method.stdp_delta_weight(10.0) > method.stdp_delta_weight(40.0) > 0
    assert abs(method.stdp_delta_weight(20.0, a_plus=1.0, tau_plus=20.0) - 0.36787944) < 1e-6


def test_repeated_pre_before_post_strengthens_synapse():
    """Repeated causal pairs strengthen the synapse above its initial weight"""
    w, trace = method.train_synapse(w0=0.5, spike_pairs=((0.0, 5.0),), repeats=10)
    assert w > 0.5 and len(trace) == 11

```

## Benchmark — `benchmark.py`

```python
import argparse, json, sys
from pathlib import Path
sys.path.insert(0, "src")
import method

def main():
    ap = argparse.ArgumentParser(); ap.add_argument("--seeds", type=int, default=5); ap.add_argument("--out", default="results/measurements.json")
    a = ap.parse_args()
    ltp = method.stdp_delta_weight(10.0)
    ltd = method.stdp_delta_weight(-10.0)
    out = {"deterministic": True, "seeds": list(range(a.seeds)),
           "measurements": {
               "ltp_delta_w_at_10ms": {"mean": ltp, "std": 0.0, "n": 1, "deterministic": True, "aliases": ["ltp", "weight change", "potentiation"], "evidence": "results/measurements.json"},
               "ltd_delta_w_at_minus10ms": {"mean": ltd, "std": 0.0, "n": 1, "deterministic": True, "aliases": ["ltd", "depression"], "evidence": "results/measurements.json"}},
           "properties": [{"name": "ltp_positive_ltd_negative", "passed": ltp > 0 > ltd}]}
    Path(a.out).parent.mkdir(parents=True, exist_ok=True)
    Path(a.out).write_text(json.dumps(out, indent=2))
if __name__ == "__main__":
    main()

```

## Reproduction Report

# Reproduction Report: High-parallelism Inception-like Spiking Neural Networks for Unsupervised Feature Learning

## 0. Summary

Overall verdict: NOT ATTEMPTED; confidence: Medium. No paper claim could be measured by the prototype; all scoped metrics are recorded as NOT ATTEMPTED. Biggest caveat: the prototype is toy/property-level and cannot test full-scale paper benchmarks.

## 1. Metadata

- Paper id: 2001.01680
- URL: https://arxiv.org/abs/2001.01680v5
- Version/date: 2021-03-09
- Report date: 2026-12-21T06:51:05.697924+00:00
- Prototype commit: 531818d
- Generator: research-forge-reproduction/1.0
- Report JSON: reproduction_report.json (report_version 1.0)

## 2. Scope

Claims in scope and out of scope (see table in section 3). "Reproduction" here means a toy/property-level re-implementation tested against analytic limits and, where a metric matches, the paper-reported value.

- C1 [OUT OF SCOPE] reported value (%): NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C2 [OUT OF SCOPE] reported value (%): NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).

## 3. Results vs Paper

| Claim ID | Metric | [PAPER] value (+source) | [MEASURED] mean ± std (n runs) | Tolerance rule | Delta | Verdict | Evidence file |
|---|---|---|---|---|---|---|---|
| C1 | reported value (%) | [PAPER] 95.64 (https://arxiv.org/abs/2001.01680v5) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C2 | reported value (%) | [PAPER] 80.11 (https://arxiv.org/abs/2001.01680v5) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |

No figure is generated for a claim with no measured value.

## 4. Verification Tests

| Test | What it checks | Result | Command |
|---|---|---|---|
| test_pre_before_post_potentiates | Pre-before-post timing (dt>0) produces long-term potentiation (positive dw) | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_post_before_pre_depresses | Post-before-pre timing (dt<0) produces long-term depression (negative dw) | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_zero_timing_gives_no_change_and_bounds_hold | Simultaneous spikes cause no weight change; weights stay within bounds | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_exponential_window_decays_with_timing | Plasticity magnitude decays exponentially with |dt| | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_repeated_pre_before_post_strengthens_synapse | Repeated causal pairs strengthen the synapse above its initial weight | PASS | PYTHONPATH=src python -m pytest tests -q |
| determinism_check | Same seed and inputs produce identical measurements | PASS | python benchmark.py --out results/measurements.repeat.json |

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
- Total runtime: 0.437 s; approximate cost: $0.00

## 9. How to Reproduce

```bash
cd /home/ubuntu/main_GA/research/domains/neuro-computation/prototypes/2001-01680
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

- prototype_path=/home/ubuntu/main_GA/research/domains/neuro-computation/prototypes/2001-01680
- code_commit=531818d
- generated_by=research-forge reproduction auditor
- llm_provider=mock (no cost)
- Missing input: Full paper text (PDF) was not downloaded; abstract + metadata only.
- Missing input: Official reference code was not executed.
- Missing input: NOTICE: NOT MEDICAL ADVICE — prototypes are educational tools and do not diagnose, treat, or monitor any condition.
- Missing input: NOTICE: Use only public, de-identified datasets; EEG/fMRI prototypes must verify subject-wise train/test splits with a leakage check.

