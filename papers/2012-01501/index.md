# Moment-generating function of output stream of leaky integrate-and-fire neuron

- Paper: [2012.01501](https://arxiv.org/abs/2012.01501v1)
- Authors: Alexander Vidybida, Olha Shchur
- Published: 2020-12-02 · Venue: Vidybida, A., & Shchur, O. (2021). Moment-Generating Function of Output Stream of Leaky Integrate-and-Fire Neuron. Ukrainian Journal of Physics, 66(3), 254
- Citations: 0 (0 influential)
- Rank: #17 · Score: 0.0410
- Topics: Computational Neuroscience Models, Brain-Computer Interfaces

## Abstract

The statistics of the output activity of a neuron during its stimulation by the stream of input impulses that forms the stochastic Poisson process is studied. The leaky integrate-and-fire neuron is considered as a neuron model. A new representation of the probability distribution function of the output interspike interval durations is found. Based on it, the moment-generating function of the probability distribution is calculated explicitly. The latter, according to Curtiss theorem, completely determines the distribution itself. In particular, explicit expressions are derived from the moment-generating function for the moments of all orders. The first moment coincides with the one found earlier. Formulas for the second and third moments have been checked numerically by direct modeling of the stochastic dynamics of a neuron with specific physical parameters.

## Summary (pipeline, original wording)

- **Problem:** The statistics of the output activity of a neuron during its stimulation by the stream of input impulses that forms the stochastic Poisson process is studied.
- **Method:** The leaky integrate-and-fire neuron is considered as a neuron model.
- **Key result:** Formulas for the second and third moments have been checked numerically by direct modeling of the stochastic dynamics of a neuron with specific physical parameters.
- **Claimed novelty:** A new representation of the probability distribution function of the output interspike interval durations is found.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2012.01501v1

## Buildability

- Method family: lif_hh_simulator
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (lif_hh_simulator); +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (lif_hh_simulator)
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: The statistics of the output activity of a neuron during its stimulation by the stream of input impulses that forms the stochastic Poisson process is studied.; The first moment coincides with the one found earlier.; Formulas for the second and third moments have been checked numerically by direct modeling of the stochastic dynamics of a neuron with specific physical parameters.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template lif_hh_simulator
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
