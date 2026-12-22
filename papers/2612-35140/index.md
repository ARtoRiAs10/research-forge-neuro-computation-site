# Are Feature Discovery Algorithms Geometrically Biased?

- Paper: [2612.35140](https://arxiv.org/abs/2612.35140v1)
- Authors: Se Eun Choi, Paul Breiding
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

When feature discovery algorithms in mechanistic interpretability decompose neural activations, does the recovered geometry reflect the structure learned by the network or the geometric preferences of the algorithm? We study this question in synthetic configurations with known features, explore known feature discovery failures, and connect our findings to the condition number of join decompositions by Breiding-Vannieuwenhoven. Our experiments are guided by the geometry of that condition number. Even when the decomposition with respect to the ground-truth features is unique, poorly conditioned feature arrangements can lead to feature splitting and merging, often resulting in smaller reported condition numbers. For a simplified linear encoder, we show that under certain assumptions, the reconstruction loss contains a condition-dependent term. This provides a possible mechanism for favoring well-conditioned arrangements. Our results show that a well-conditioned recovered feature arrangement does not necessarily imply a well-conditioned underlying one. This calls into question whether learned dictionaries can be used as evidence for the geometry of neural representations. We further show that when features are considered as nonlinear manifolds, decompositions on these feature manifolds can be substantially better conditioned than those in their linear spans.

## Summary (pipeline, original wording)

_No summary generated._
