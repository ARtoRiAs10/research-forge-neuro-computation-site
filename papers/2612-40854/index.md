# Handling Numeric Attribute Noise in Tables with a Corruption Prior

- Paper: [2612.40854](https://arxiv.org/abs/2612.40854v1)
- Authors: Julián Luengo
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #34 · Score: 0.3730
- Topics: EEG/fMRI Analysis

## Abstract

When dealing with real tables, it is difficult to know in advance what a corrupted numeric cell looks like. An erroneous value may be extreme, but it may also be a plausible value that contradicts the rest of its row. In this work, we present an approach that learns to detect attribute noise in numeric cells from an explicit prior over clean tables and corruption processes. A network trained only on synthetic tables approximates the posterior probability that each cell is corrupted, and it is applied to a new table in context, without fitting. We consider 53 test tables, three groups of injected mechanisms and fourteen reference methods without such a prior. The proposal, CellPFN, outperforms all of them on average. Networks trained without each family of mechanisms show that isolated extreme values largely transfer from the rest of the prior, whereas small perturbations, shifts, saturated values and values copied from other rows must be represented in it. Moreover, a predictor of each attribute from the others is better when the corrupted value is plausible within its attribute, and repairing the flagged cells barely helps robust learners, allowing the user to decide when such a detector is worth applying.

## Summary (pipeline, original wording)

- **Problem:** We consider 53 test tables, three groups of injected mechanisms and fourteen reference methods without such a prior.
- **Method:** In this work, we present an approach that learns to detect attribute noise in numeric cells from an explicit prior over clean tables and corruption processes.
- **Key result:** We consider 53 test tables, three groups of injected mechanisms and fourteen reference methods without such a prior.
- **Claimed novelty:** A network trained only on synthetic tables approximates the posterior probability that each cell is corrupted, and it is applied to a new table in context, without fitting.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** We consider 53 test tables, three groups of injected mechanisms and fourteen reference methods without such a prior.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.40854v1
- **Key numbers:**
  - 53 reported value — We consider 53 test tables, three groups of injected mechanisms and fourteen reference methods without such a prior. (source: https://arxiv.org/abs/2612.40854v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In this work, we present an approach that learns to detect attribute noise in numeric cells from an explicit prior over clean tables and corruption processes.; We consider 53 test tables, three groups of injected mechanisms and fourteen reference methods without such a prior.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
