# cinnamon: A Python Library for Declaring, Checking, and Reusing Configuration Spaces in Machine Learning

- Paper: [2612.41309](https://arxiv.org/abs/2612.41309v1)
- Authors: Federico Ruggeri
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #39 · Score: 0.3681
- Topics: EEG/fMRI Analysis

## Abstract

A machine learning study compares many configurations of an experiment, and may build on the models and data loaders of other projects. In Python configuration libraries, however, a configuration typically describes a single run. An invalid combination of parameter values may thus be detected only after other runs have completed, and a study that reuses the configuration of another project has to select or declare its alternative values again. We present cinnamon, an open-source Python library that declares the configuration space of a study, namely the set of configurations it compares, independently of the Python classes implementing its experiments, which we call components. A typed configuration declares each parameter with its default value, range, description, and alternative values, as well as the conditions between parameters. A registration binds each configuration to its component through a key, and other configurations, including those of other projects, depend on it by naming this key. Before constructing any component, cinnamon follows these dependencies, derives every combination of alternative values, and rejects each combination that violates a range or a condition, reporting the reason. cinnamon is available under the MIT license at https://github.com/nlp-unibo/cinnamon.

## Summary (pipeline, original wording)

- **Problem:** In Python configuration libraries, however, a configuration typically describes a single run.
- **Method:** We present cinnamon, an open-source Python library that declares the configuration space of a study, namely the set of configurations it compares, independently of the Python classes implementing its experiments, which we call components.
- **Key result:** cinnamon is available under the MIT license at https://github.com/nlp-unibo/cinnamon.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** In Python configuration libraries, however, a configuration typically describes a single run.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.41309v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: open-source
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present cinnamon, an open-source Python library that declares the configuration space of a study, namely the set of configurations it compares, independently of the Python classes implementing its experiments, which w; A registration binds each configuration to its component through a key, and other configurations, including those of other projects, depend on it by naming this key.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
