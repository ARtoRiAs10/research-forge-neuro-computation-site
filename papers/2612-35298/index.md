# Reinforcement Learning for Multitype Epidemic Control

- Paper: [2612.35298](https://arxiv.org/abs/2612.35298v1)
- Authors: Giacomo Iannucci, Petros Barmpounakis, Alexandros Beskos, Nikolaos Demiris
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #48 · Score: 0.2838
- Topics: Connectomics, EEG/fMRI Analysis

## Abstract

Pandemic preparedness requires tools for optimally deploying mitigation measures. We investigate whether adaptive non-pharmaceutical interventions could have reduced the health burden of COVID-19 in England, Belgium and California without exceeding the social contact cost of historical government responses. We combine stochastic age-structured epidemic models and country-specific contact reconstructions with sequential particle filtering and receding-horizon reinforcement learning. Intervention decisions are informed by uncertainty about the latent epidemic state, while social expenditure is balanced against the cost of reconstructed government policies. In counterfactual simulations, the selected policies reduce mortality by 25.9% in England, 11.8% in Belgium and 10.1% in California relative to deaths under the respective historical government interventions. The corresponding reductions in intensive-care burden are 30.8%, 35.3% and 8.9%, respectively. These improvements are achieved with social costs of 24.71 versus 25.06 contact-loss days in England, 61.52 versus 61.71 in Belgium and 44.28 versus 44.35 in California. The findings suggest that adapting the timing and age-specific intensity of interventions could substantially improve epidemic outcomes at comparable aggregate social contact cost. Such conclusions remain conditional on the calibrated epidemic models, the reconstruction of historical interventions and the ability to implement amended policies in practice.

## Summary (pipeline, original wording)

- **Problem:** Pandemic preparedness requires tools for optimally deploying mitigation measures.
- **Method:** We investigate whether adaptive non-pharmaceutical interventions could have reduced the health burden of COVID-19 in England, Belgium and California without exceeding the social contact cost of historical government responses.
- **Key result:** We investigate whether adaptive non-pharmaceutical interventions could have reduced the health burden of COVID-19 in England, Belgium and California without exceeding the social contact cost of historical government responses.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Such conclusions remain conditional on the calibrated epidemic models, the reconstruction of historical interventions and the ability to implement amended policies in practice.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35298v1
- **Key numbers:**
  - 19 reported value — We investigate whether adaptive non-pharmaceutical interventions could have reduced the health burden of COVID-19 in England, Belgium and California without exceeding the social contact cost of histor (source: https://arxiv.org/abs/2612.35298v1)
  - 25.9 reported value (%) — In counterfactual simulations, the selected policies reduce mortality by 25.9% in England, 11.8% in Belgium and 10.1% in California relative to deaths under the respective historical government interv (source: https://arxiv.org/abs/2612.35298v1)
  - 11.8 reported value (%) — In counterfactual simulations, the selected policies reduce mortality by 25.9% in England, 11.8% in Belgium and 10.1% in California relative to deaths under the respective historical government interv (source: https://arxiv.org/abs/2612.35298v1)
  - 10.1 reported value (%) — In counterfactual simulations, the selected policies reduce mortality by 25.9% in England, 11.8% in Belgium and 10.1% in California relative to deaths under the respective historical government interv (source: https://arxiv.org/abs/2612.35298v1)
  - 30.8 reported value (%) — The corresponding reductions in intensive-care burden are 30.8%, 35.3% and 8.9%, respectively. (source: https://arxiv.org/abs/2612.35298v1)
  - 35.3 reported value (%) — The corresponding reductions in intensive-care burden are 30.8%, 35.3% and 8.9%, respectively. (source: https://arxiv.org/abs/2612.35298v1)

## Buildability

- Method family: lif_hh_simulator
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control, deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We investigate whether adaptive non-pharmaceutical interventions could have reduced the health burden of COVID-19 in England, Belgium and California without exceeding the social contact cost of historical government resp; We combine stochastic age-structured epidemic models and country-specific contact reconstructions with sequential particle filtering and receding-horizon reinforcement learning.; Intervention decisions are informed by uncertainty about the latent epidemic state, while social expenditure is balanced against the cost of reconstructed government policies.; In counterfactual simulations, the selected policies reduce mortality by 25.9% in England, 11.8% in Belgium and 10.1% in California relative to deaths under the respective historical government interventions.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
