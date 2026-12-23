# Correlation structures in English through the lens of large language models

- Paper: [2612.37392](https://arxiv.org/abs/2612.37392v1)
- Authors: Colin Scheibner, Lindsay M. Smith, William Bialek
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #42 · Score: 0.3180
- Topics: Neural Coding

## Abstract

The conditional entropy of a character given the $N$ characters that precede it is a classical probe of the statistical structure of language, and its dependence on $N$ discriminates among qualitatively different classes of models. We use large language models (LLMs) as instruments to bound this conditional entropy for English texts out to $N\sim 10^4$ characters, and we complement these model-based bounds with direct, model-independent estimates of the mutual information between characters. For most corpora of text, we find that the model code length $L(N)$, an upper bound on the conditional entropy, agrees well with a power-law-plus-floor decay, where the exponent of the power law resides in the range $0.5 < γ< 1.0$ and the asymptotic entropy rate $L_\infty$ is genre dependent. A series of controls, including shuffled and stitched texts, fixed-target truncation, variation of position within documents, and synthetic text of known entropy, demonstrate that the contextual information giving rise to decreasing $L(N)$ can be removed and distorted. We also characterize how these features emerge over training and how the full distribution of code lengths develops a near-certain component at long contexts.

## Summary (pipeline, original wording)

- **Problem:** The conditional entropy of a character given the $N$ characters that precede it is a classical probe of the statistical structure of language, and its dependence on $N$ discriminates among qualitatively different classes of models.
- **Method:** We use large language models (LLMs) as instruments to bound this conditional entropy for English texts out to $N\sim 10^4$ characters, and we complement these model-based bounds with direct, model-independent estimates of the mutual information between characters.
- **Key result:** We use large language models (LLMs) as instruments to bound this conditional entropy for English texts out to $N\sim 10^4$ characters, and we complement these model-based bounds with direct, model-independent estimates of the mutual information between characters.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $characters that precede it is a classical probe of the statistical structure of language, and its dependence on$; $N\sim 10^4$; $L(N)$
- **Source:** https://arxiv.org/abs/2612.37392v1
- **Key numbers:**
  - 10 reported value — We use large language models (LLMs) as instruments to bound this conditional entropy for English texts out to $N\sim 10^4$ characters, and we complement these model-based bounds with direct, model-ind (source: https://arxiv.org/abs/2612.37392v1)
  - 0.5 reported value — For most corpora of text, we find that the model code length $L(N)$, an upper bound on the conditional entropy, agrees well with a power-law-plus-floor decay, where the exponent of the power law resid (source: https://arxiv.org/abs/2612.37392v1)
  - 1.0 reported value — For most corpora of text, we find that the model code length $L(N)$, an upper bound on the conditional entropy, agrees well with a power-law-plus-floor decay, where the exponent of the power law resid (source: https://arxiv.org/abs/2612.37392v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We use large language models (LLMs) as instruments to bound this conditional entropy for English texts out to $N\sim 10^4$ characters, and we complement these model-based bounds with direct, model-independent estimates o; For most corpora of text, we find that the model code length $L(N)$, an upper bound on the conditional entropy, agrees well with a power-law-plus-floor decay, where the exponent of the power law resides in the range $0.5; We also characterize how these features emerge over training and how the full distribution of code lengths develops a near-certain component at long contexts.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
