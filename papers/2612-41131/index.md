# How Transformers Learn the Semantic Structure of Language: Compositionality and Invariants of Internal Representations

- Paper: [2612.41131](https://arxiv.org/abs/2612.41131v1)
- Authors: Hennadii Kutomanov
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #17 · Score: 0.3792
- Topics: Computational Neuroscience Models

## Abstract

We establish conditions under which a causal transformer, trained to predict the next token, reproduces in its computations the hierarchy of semantic operations of a language. The same semantic unit may enter into various patterns of higher order; in the network, this relation corresponds to the reuse of an intermediate result. This correspondence is described by two homomorphisms: the first relates the construction of linguistic expressions to the formation of semantic units, and the second relates semantic units to invariants of the transformer's internal representations. Matching the algebra of semantic ensembles of the language with the algebra of actions of functional ensembles of the network identifies which internal structures carry meaning and how the network uses them in subsequent operations. We establish conditions under which such training helps to decrease the homomorphism defect. They relate the cost advantage of reusing semantic units to the sensitivity of internal operations to weight changes and to the direction of the training signal. We also show that the cost advantage alone is not sufficient for this. For full gradient descent on the expected risk, we bound the total homomorphism defect over training on a finite trial catalog with positive weights, in which the defect at each step is weighted by the saving at that step. Hence, for every sequence of operations of positive weight, the homomorphism defect tends to zero if the saving on it stably exceeds a positive quantity. Under full coverage of the operations and preservation in the limit of semantic distinctions, admissibility of operations, shared roles, and actual transfer of values, the approximate correspondence becomes asymptotically exact. We call such a homomorphism accommodative, since it arises during the accommodation of the transformer, the restructuring of its internal mechanisms by training.

## Summary (pipeline, original wording)

- **Problem:** We establish conditions under which a causal transformer, trained to predict the next token, reproduces in its computations the hierarchy of semantic operations of a language.
- **Method:** The same semantic unit may enter into various patterns of higher order; in the network, this relation corresponds to the reuse of an intermediate result.
- **Key result:** We call such a homomorphism accommodative, since it arises during the accommodation of the transformer, the restructuring of its internal mechanisms by training.
- **Claimed novelty:** This correspondence is described by two homomorphisms: the first relates the construction of linguistic expressions to the formation of semantic units, and the second relates semantic units to invariants of the transformer's internal representations.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.41131v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We establish conditions under which a causal transformer, trained to predict the next token, reproduces in its computations the hierarchy of semantic operations of a language.; This correspondence is described by two homomorphisms: the first relates the construction of linguistic expressions to the formation of semantic units, and the second relates semantic units to invariants of the transform; We establish conditions under which such training helps to decrease the homomorphism defect.; We also show that the cost advantage alone is not sufficient for this.; For full gradient descent on the expected risk, we bound the total homomorphism defect over training on a finite trial catalog with positive weights, in which the defect at each step is weighted by the saving at that ste; We call such a homomorphism accommodative, since it arises during the accommodation of the transformer, the restructuring of its internal mechanisms by training.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
