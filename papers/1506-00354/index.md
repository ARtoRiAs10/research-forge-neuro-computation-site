# Learning with hidden variables

- Paper: [1506.00354](https://arxiv.org/abs/1506.00354v2)
- Authors: Yasser Roudi, Graham Taylor
- Published: 2015-06-01 · Venue: Current Opinion in Neurobiology (2015), 35: 110-118
- Citations: 0 (0 influential)
- Rank: #15 · Score: 0.0503
- Topics: Learning Rules, Computational Neuroscience Models

## Abstract

Learning and inferring features that generate sensory input is a task continuously performed by cortex. In recent years, novel algorithms and learning rules have been proposed that allow neural network models to learn such features from natural images, written text, audio signals, etc. These networks usually involve deep architectures with many layers of hidden neurons. Here we review recent advancements in this area emphasizing, amongst other things, the processing of dynamical inputs by networks with hidden nodes and the role of single neuron models. These points and the questions they arise can provide conceptual advancements in understanding of learning in the cortex and the relationship between machine learning approaches to learning with hidden nodes and those in cortical circuits.

## Summary (pipeline, original wording)

- **Problem:** Learning and inferring features that generate sensory input is a task continuously performed by cortex.
- **Method:** In recent years, novel algorithms and learning rules have been proposed that allow neural network models to learn such features from natural images, written text, audio signals, etc.
- **Key result:** These points and the questions they arise can provide conceptual advancements in understanding of learning in the cortex and the relationship between machine learning approaches to learning with hidden nodes and those in cortical circuits.
- **Claimed novelty:** In recent years, novel algorithms and learning rules have been proposed that allow neural network models to learn such features from natural images, written text, audio signals, etc.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/1506.00354v2

## Buildability

- Method family: lif_hh_simulator
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (lif_hh_simulator); +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (lif_hh_simulator)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Learning and inferring features that generate sensory input is a task continuously performed by cortex.; Here we review recent advancements in this area emphasizing, amongst other things, the processing of dynamical inputs by networks with hidden nodes and the role of single neuron models.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template lif_hh_simulator
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
