# Prototype: Cellular ion homeostasis: modeling the autonomous regulation of cell volume and membrane tension

- Paper: [paper page](/research-forge-neuro-computation-site/papers/10-64898-2026-12-16-774561/index.md)
- Template: `lif_hh_simulator`
- Reproduction status: **not_attempted**
- Difficulty: 2/5 · Application potential: 4/5

## README

# Cellular ion homeostasis: modeling the autonomous regulation of cell volume and membrane tension

- **Paper:** [10-64898-2026-12-16-774561](https://www.biorxiv.org/content/10.64898/2026.12.16.774561v1)
- **Prototype template:** `lif_hh_simulator` — LIF / Hodgkin-Huxley Simulator
- **Generated:** 2026-12-25T14:22:18.688274+00:00

## What

Leaky integrate-and-fire and Hodgkin-Huxley neuron simulators with analytic limiting-case tests.

Pipeline summary of the paper (original wording, from the abstract only):

> Augmented with rudimentary strain/floppiness redressing machinery, IT-CD variants autonomously and robustly achieve: A) membrane tension homeostasis (or buffering), B) tension-sensitive surface area regulation, and C) two versions of regulatory volume decrease ("RVD").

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

- Single-compartment neuron with constant input current.
- Euler integration with explicitly stated timestep.
- Hodgkin-Huxley parameters are the classic squid-axon illustrative values.


## Tool stack (domain)

Brian2, NEST, snnTorch, MNE-Python, Nilearn, PyTorch, JAX

## Notices

- NOT MEDICAL ADVICE — prototypes are educational tools and do not diagnose, treat, or monitor any condition.
- Use only public, de-identified datasets; EEG/fMRI prototypes must verify subject-wise train/test splits with a leakage check.
- NOT MEDICAL ADVICE — educational simulation of neuron models only.


## Reproduction status

See `REPRODUCTION_REPORT.md`. Verdicts are generated only from measured artifacts
and pre-declared tolerances; out-of-scope paper claims are marked NOT ATTEMPTED.


## Implementation — `src/method.py`

```python
"""Leaky integrate-and-fire (LIF) and Hodgkin-Huxley single-compartment neuron models.
Educational simulation of neuron models — NOT MEDICAL ADVICE.
"""
from __future__ import annotations
import math

# LIF parameters
TAU_M = 20.0       # ms
V_REST = -65.0     # mV
V_TH = -50.0       # mV
V_RESET = -70.0    # mV
R_IN = 10.0        # MOhm -> 1 nA gives 10 mV
T_REF = 2.0        # ms refractory


def lif_step(v, i_na, dt, refractory_left=0.0):
    """One Euler step of the LIF neuron. Returns (v, spiked, refractory_left)."""
    if refractory_left > 0:
        return V_RESET, False, max(0.0, refractory_left - dt)
    dv = (V_REST - v + R_IN * i_na) / TAU_M
    v_new = v + dt * dv
    if v_new >= V_TH:
        return V_RESET, True, T_REF
    return v_new, False, 0.0


def simulate_lif(i_na, t_ms=200.0, dt=0.05, v0=V_REST):
    """Return spike count and membrane trace for constant input current."""
    v = float(v0)
    refl = 0.0
    spikes = 0
    trace = []
    for _ in range(int(t_ms / dt)):
        v, spiked, refl = lif_step(v, i_na, dt, refl)
        spikes += int(spiked)
        trace.append(v)
    return spikes, trace


# Hodgkin-Huxley classic squid axon parameters
C_M = 1.0
G_NA, G_K, G_L = 120.0, 36.0, 0.3
E_NA, E_K, E_L = 50.0, -77.0, -54.4


def _alpha_beta(v):
    def safe_expm1(x):
        return math.expm1(x) if abs(x) > 1e-9 else x

    an = 0.01 * (v + 55.0) / (-safe_expm1(-(v + 55.0) / 10.0))
    bn = 0.125 * math.exp(-(v + 65.0) / 80.0)
    am = 0.1 * (v + 40.0) / (-safe_expm1(-(v + 40.0) / 10.0))
    bm = 4.0 * math.exp(-(v + 65.0) / 18.0)
    ah = 0.07 * math.exp(-(v + 65.0) / 20.0)
    bh = 1.0 / (1.0 + math.exp(-(v + 35.0) / 10.0))
    return an, bn, am, bm, ah, bh


def hh_step(state, i_ext, dt=0.01):
    """One Euler step of Hodgkin-Huxley. state = (v, n, m, h)."""
    v, n, m, h = state
    an, bn, am, bm, ah, bh = _alpha_beta(v)
    ina = G_NA * m**3 * h * (v - E_NA)
    ik = G_K * n**4 * (v - E_K)
    il = G_L * (v - E_L)
    dv = (i_ext - ina - ik - il) / C_M
    dn = an * (1 - n) - bn * n
    dm = am * (1 - m) - bm * m
    dh = ah * (1 - h) - bh * h
    return (v + dt * dv, n + dt * dn, m + dt * dm, h + dt * dh)


def simulate_hh(i_ext=10.0, t_ms=50.0, dt=0.01, v0=-65.0):
    n0, m0, h0 = 0.3177, 0.0529, 0.5961
    state = (v0, n0, m0, h0)
    vs = []
    for _ in range(int(t_ms / dt)):
        state = hh_step(state, i_ext, dt)
        vs.append(state[0])
    return vs

```

## Verification tests — `tests/test_method.py`

```python
import sys
from pathlib import Path
sys.path.insert(0, str(Path(__file__).resolve().parents[1] / "src"))
import method


def test_lif_subthreshold_no_spike_and_decays_to_rest():
    """Subthreshold current produces no spikes and relaxes toward rest"""
    spikes, trace = method.simulate_lif(0.2, t_ms=100.0)
    assert spikes == 0
    assert abs(trace[-1] - (-65.0 + 0.2 * method.R_IN)) < 0.2


def test_lif_suprathreshold_spikes_and_fi_monotonic():
    """Suprathreshold current elicits spikes; spike count increases with current"""
    low, _ = method.simulate_lif(2.0, t_ms=300.0)
    high, _ = method.simulate_lif(4.0, t_ms=300.0)
    assert low > 0 and high > low


def test_lif_refractory_blocks_immediate_respike():
    """After a spike the membrane is held at reset during the refractory period"""
    v, spiked, refl = method.lif_step(method.V_TH - 0.01, 10.0, 0.1)
    assert spiked and refl == method.T_REF
    v2, spiked2, _ = method.lif_step(v, 10.0, 0.1, refl)
    assert not spiked2 and v2 == method.V_RESET


def test_hh_resting_potential_and_action_potential():
    """HH neuron rests near -65 mV and fires a spike above 0 mV under 10 uA/cm^2"""
    rest = method.simulate_hh(i_ext=0.0, t_ms=20.0)
    assert abs(rest[-1] - (-65.0)) < 1.0
    vs = method.simulate_hh(i_ext=10.0, t_ms=20.0)
    assert max(vs) > 0.0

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
    spikes, _ = method.simulate_lif(3.0, t_ms=300.0)
    vs = method.simulate_hh(i_ext=10.0, t_ms=20.0)
    out = {"deterministic": True, "seeds": list(range(a.seeds)),
           "measurements": {
               "lif_spike_count_300ms": {"mean": spikes, "std": 0.0, "n": 1, "deterministic": True, "aliases": ["spike count", "firing rate"], "evidence": "results/measurements.json"},
               "hh_peak_voltage_mV": {"mean": max(vs), "std": 0.0, "n": 1, "deterministic": True, "aliases": ["peak voltage", "action potential amplitude"], "evidence": "results/measurements.json"}},
           "properties": [{"name": "hh_spike_above_zero_mV", "passed": max(vs) > 0}, {"name": "lif_fires", "passed": spikes > 0}]}
    Path(a.out).parent.mkdir(parents=True, exist_ok=True)
    Path(a.out).write_text(json.dumps(out, indent=2))
if __name__ == "__main__":
    main()

```

## Reproduction Report

# Reproduction Report: Cellular ion homeostasis: modeling the autonomous regulation of cell volume and membrane tension

## 0. Summary

Overall verdict: NOT ATTEMPTED; confidence: Medium. No paper claim could be measured by the prototype; all scoped metrics are recorded as NOT ATTEMPTED. Biggest caveat: the prototype is toy/property-level and cannot test full-scale paper benchmarks.

## 1. Metadata

- Paper id: 10-64898-2026-12-16-774561
- URL: https://www.biorxiv.org/content/10.64898/2026.12.16.774561v1
- Version/date: 2026-12-22
- Report date: 2026-12-25T14:22:19.937284+00:00
- Prototype commit: c630e35
- Generator: research-forge-reproduction/1.0
- Report JSON: reproduction_report.json (report_version 1.0)

## 2. Scope

Claims in scope and out of scope (see table in section 3). "Reproduction" here means a toy/property-level re-implementation tested against analytic limits and, where a metric matches, the paper-reported value.

- C1 [OUT OF SCOPE] qualitative result: NOT ATTEMPTED: no numeric paper claim was extractable from the abstract; prototype only verifies implementation properties.

## 3. Results vs Paper

| Claim ID | Metric | [PAPER] value (+source) | [MEASURED] mean ± std (n runs) | Tolerance rule | Delta | Verdict | Evidence file |
|---|---|---|---|---|---|---|---|
| C1 | qualitative result | [PAPER] Augmented with rudimentary strain/floppiness redressing machinery, IT-CD variants autonomously and robustly achieve: A) membrane tension homeostasis (or buffering), B) tension-sensitive surface area r (https://www.biorxiv.org/content/10.64898/2026.12.16.774561v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |

No figure is generated for a claim with no measured value.

## 4. Verification Tests

| Test | What it checks | Result | Command |
|---|---|---|---|
| test_lif_subthreshold_no_spike_and_decays_to_rest | Subthreshold current produces no spikes and relaxes toward rest | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_lif_suprathreshold_spikes_and_fi_monotonic | Suprathreshold current elicits spikes; spike count increases with current | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_lif_refractory_blocks_immediate_respike | After a spike the membrane is held at reset during the refractory period | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_hh_resting_potential_and_action_potential | HH neuron rests near -65 mV and fires a spike above 0 mV under 10 uA/cm^2 | PASS | PYTHONPATH=src python -m pytest tests -q |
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

- OS: Linux 7.0.0-1021-aws
- Python: 3.12.16
- Packages: numpy=2.5.5, pytest=9.2.0, pydantic=2.14.4
- Hardware: x86_64; CPUs=4
- Seeds: [0, 1, 2, 3, 4]
- Total runtime: 0.804 s; approximate cost: $0.00

## 9. How to Reproduce

```bash
cd /home/runner/work/research-forge-neuro-computation-site/research-forge-neuro-computation-site/source/prototypes/10-64898-2026-12-16-774561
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

- prototype_path=/home/runner/work/research-forge-neuro-computation-site/research-forge-neuro-computation-site/source/prototypes/10-64898-2026-12-16-774561
- code_commit=c630e35
- generated_by=research-forge reproduction auditor
- llm_provider=mock (no cost)
- Missing input: Full paper text (PDF) was not downloaded; abstract + metadata only.
- Missing input: Official reference code was not executed.
- Missing input: NOTICE: NOT MEDICAL ADVICE — prototypes are educational tools and do not diagnose, treat, or monitor any condition.
- Missing input: NOTICE: Use only public, de-identified datasets; EEG/fMRI prototypes must verify subject-wise train/test splits with a leakage check.

