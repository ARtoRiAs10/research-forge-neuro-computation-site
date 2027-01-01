# The Language Model Proposes, the Swarm Refines: Automated Design of Optimization Algorithms

- Paper: [2612.50818](https://arxiv.org/abs/2612.50818v1)
- Authors: Camilo Chacón Sartori
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #44 · Score: 0.3709
- Topics: Computational Neuroscience Models

## Abstract

Language models can write optimization algorithms, but in the usual loop every change costs a call. We present SwarmRefine, which separates writing from refining: the model only proposes algorithms, and a swarm of agents---programs with no language model, one per core---refines them without another call. The agents repair what does not run, test promising algorithms more and search their parameter values, first apart, then together. On the BBOB functions in 5 dimensions, with the same model and number of calls, its final algorithms score higher than LLaMEA's: by 22% with 72 agents, and by 12% with only 3, in about the same processor hours. With 72, they also score significantly above LLaMEA-HPO's. Ablations on the same answers of the model show what the swarm adds: the final score is higher with it than without it in every run, and significantly lower if the 72 agents never work together. It also refines algorithms that were not written for it: from those of each LLaMEA run, it returns one that scores higher than the run's final one. These results show that writing an algorithm and this kind of refining can be decoupled, with a gain in the final score.

## Summary (pipeline, original wording)

- **Problem:** Language models can write optimization algorithms, but in the usual loop every change costs a call.
- **Method:** We present SwarmRefine, which separates writing from refining: the model only proposes algorithms, and a swarm of agents---programs with no language model, one per core---refines them without another call.
- **Key result:** On the BBOB functions in 5 dimensions, with the same model and number of calls, its final algorithms score higher than LLaMEA's: by 22% with 72 agents, and by 12% with only 3, in about the same processor hours.
- **Claimed novelty:** The agents repair what does not run, test promising algorithms more and search their parameter values, first apart, then together.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.50818v1
- **Key numbers:**
  - 22 reported value (%) — On the BBOB functions in 5 dimensions, with the same model and number of calls, its final algorithms score higher than LLaMEA's: by 22% with 72 agents, and by 12% with only 3, in about the same proces (source: https://arxiv.org/abs/2612.50818v1)
  - 72 reported value — On the BBOB functions in 5 dimensions, with the same model and number of calls, its final algorithms score higher than LLaMEA's: by 22% with 72 agents, and by 12% with only 3, in about the same proces (source: https://arxiv.org/abs/2612.50818v1)
  - 12 reported value (%) — On the BBOB functions in 5 dimensions, with the same model and number of calls, its final algorithms score higher than LLaMEA's: by 22% with 72 agents, and by 12% with only 3, in about the same proces (source: https://arxiv.org/abs/2612.50818v1)
  - 72 reported value — With 72, they also score significantly above LLaMEA-HPO's. (source: https://arxiv.org/abs/2612.50818v1)
  - 72 reported value — Ablations on the same answers of the model show what the swarm adds: the final score is higher with it than without it in every run, and significantly lower if the 72 agents never work together. (source: https://arxiv.org/abs/2612.50818v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: design, optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present SwarmRefine, which separates writing from refining: the model only proposes algorithms, and a swarm of agents---programs with no language model, one per core---refines them without another call.; The agents repair what does not run, test promising algorithms more and search their parameter values, first apart, then together.; On the BBOB functions in 5 dimensions, with the same model and number of calls, its final algorithms score higher than LLaMEA's: by 22% with 72 agents, and by 12% with only 3, in about the same processor hours.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
