# Cellular ion homeostasis: modeling the autonomous regulation of cell volume and membrane tension

- Paper: [10-64898-2026-12-16-774561](https://www.biorxiv.org/content/10.64898/2026.12.16.774561v1)
- Authors: Morris, C. E., Liu, Z. E., Joos, B.
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #41 · Score: 0.3711
- Topics: Computational Neuroscience Models

## Abstract

Cellular ion homeostasis is the always-on feedback process by which animal cells maintain and, if transiently perturbed, restore to steady-state (="feedback set-point") their solute concentrations, volume, and membrane potential. Its mechanism: the Pump-Leak/Donnan effector (P-L/D) process. Upon sustained shrink/swell perturbations, cells simply osmo-adjust their P-L/D set-point, unless, critically, shrinking/swelling recruits add-on machinery that allows for autonomous osmo-regulation to a desirable set-point. Charge difference (CD) approach modeling of perturbed cells, used here, simultaneously tracks all P-L/D system elements, plus add-ons. Apart from erythrocytes, whose regulatory processes have been modeled in exquisite detail, CD modeling of most cell-types has lagged. Here, to illustrate how the always-on P-L/D process necessarily underlies mechano-osmotic regulation, we devised a "biophysical toy", IT-CD (Ion&Tension homeostasis CD). Its continually monitored volume serves as proxy for membrane strain (thence tension). Upon sustained swell/shrink perturbations, IT-CD's tension-sensitive regulatory machinery prevents membrane rupture/floppiness. IT-CD's osmo-shock range ("safe" versus "rupture-inducing") is identified, then various osmo-recruitable "machinery" is tested. Augmented with rudimentary strain/floppiness redressing machinery, IT-CD variants autonomously and robustly achieve: A) membrane tension homeostasis (or buffering), B) tension-sensitive surface area regulation, and C) two versions of regulatory volume decrease ("RVD"). Simultaneous trajectory sets that reveal cause-and-effect interactions and feedback cross-talk are explained in detail. The code, PLDmechCD, is provided in GitHub in repository https://github.com/BelaJoos/Cellular-ion-homeostasis-PLDmechCD. It covers IT-CD variants plus the neuron and muscle CD models revisited here to explain P-L/D osmo-adjustment. With cell-type appropriate modifications/additions, PLDmechCD could be used to address a plethora of physiological, developmental and pathological cellular ion homeostasis scenarios.

## Summary (pipeline, original wording)

- **Problem:** Cellular ion homeostasis is the always-on feedback process by which animal cells maintain and, if transiently perturbed, restore to steady-state (="feedback set-point") their solute concentrations, volume, and membrane potential.
- **Method:** Its mechanism: the Pump-Leak/Donnan effector (P-L/D) process.
- **Key result:** Augmented with rudimentary strain/floppiness redressing machinery, IT-CD variants autonomously and robustly achieve: A) membrane tension homeostasis (or buffering), B) tension-sensitive surface area regulation, and C) two versions of regulatory volume decrease ("RVD").
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://www.biorxiv.org/content/10.64898/2026.12.16.774561v1

## Buildability

- Method family: lif_hh_simulator
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (lif_hh_simulator); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (lif_hh_simulator)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Cellular ion homeostasis is the always-on feedback process by which animal cells maintain and, if transiently perturbed, restore to steady-state (="feedback set-point") their solute concentrations, volume, and membrane p; Here, to illustrate how the always-on P-L/D process necessarily underlies mechano-osmotic regulation, we devised a "biophysical toy", IT-CD (Ion&Tension homeostasis CD).; Its continually monitored volume serves as proxy for membrane strain (thence tension).; IT-CD's osmo-shock range ("safe" versus "rupture-inducing") is identified, then various osmo-recruitable "machinery" is tested.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template lif_hh_simulator
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `lif_hh_simulator`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-neuro-computation-site/prototypes/10-64898-2026-12-16-774561/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-neuro-computation-site/prototypes/10-64898-2026-12-16-774561/index.md#reproduction-report)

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
