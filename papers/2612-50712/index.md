# Score Centering Beyond The First Step

- Paper: [2612.50712](https://arxiv.org/abs/2612.50712v1)
- Authors: Yu Wang
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We recover Score Centering (SC) as gradient of the unregularized limit of a token-level objective, which (1) uses arbitrary fixed sampler, (2) requires no importance sampling, and (3) shares maximizer with the classical KL-regularized reward objective. Then we reformulate our objective as a least-squares regression problem and perform multi-steps optimization on the same batch. The first step recovers KL-regularized SC, while subsequent steps incorporate second-order information that are omitted by the first-order surrogate. Over 800 updates on INTELLECT-2 Math, our multi-step regression method improves peak and mean accuracy by 4.30 and 5.46 percentage points over the best GRPO results, and by 2.05 and 5.25 percentage points over single-step Score Centering, respectively, at the same rollout budget.

## Summary (pipeline, original wording)

_No summary generated._
