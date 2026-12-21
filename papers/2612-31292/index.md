# A comprehensive benchmark for water with foundation machine learned interatomic potentials

- Paper: [2612.31292](https://arxiv.org/abs/2612.31292v1)
- Authors: Scott Kaiser, Yuxing Peng, Franco Pellegrini, Aidan Lindsay, Kuntal Ghosh, Christopher Knight, Emine Kucukbenli, Gregory A. Voth
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #44 · Score: 0.2727
- Topics: EEG/fMRI Analysis

## Abstract

Foundation machine learned interatomic potentials (FMLIPs) may provide for transferable and accurate simulations of complex chemical systems where polarization, charge transfer, and bond rearrangements can be important. Their ability to faithfully reproduce the competing many-body interactions that govern liquid water is crucial for their application to condensed phase aqueous simulation, and a test of FMLIP capability in its own right. We benchmark here a number of frontier FMLIPs against experiment, established water potentials, and coupled-cluster energies, while examining thermodynamics, liquid structure, transport, and collective orientational correlations. Agreement with experiment varies substantially across observables: several models predict overly dense liquids with reduced tetrahedral order, and agreement in individual properties does not ensure an accurate overall description. Many-body decomposition of water cluster interaction energies reveals both inheritance of electronic structure reference biases and energy cancellation between body orders as contributions to condensed phase errors. Together, the results show that accurate total cluster energies or isolated bulk observables can conceal deficiencies in the underlying interactions and collective organization of liquid water. Assessing these quantities together provides a stringent test of whether apparently successful predictions reflect transferable molecular physics or compensating errors.

## Summary (pipeline, original wording)

- **Problem:** Foundation machine learned interatomic potentials (FMLIPs) may provide for transferable and accurate simulations of complex chemical systems where polarization, charge transfer, and bond rearrangements can be important.
- **Method:** Their ability to faithfully reproduce the competing many-body interactions that govern liquid water is crucial for their application to condensed phase aqueous simulation, and a test of FMLIP capability in its own right.
- **Key result:** Agreement with experiment varies substantially across observables: several models predict overly dense liquids with reduced tetrahedral order, and agreement in individual properties does not ensure an accurate overall description.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31292v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: benchmark, application, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We benchmark here a number of frontier FMLIPs against experiment, established water potentials, and coupled-cluster energies, while examining thermodynamics, liquid structure, transport, and collective orientational corr
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
