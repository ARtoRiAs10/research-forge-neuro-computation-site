# Reducing the expected cost of robot morphology-control co-design via progress-aware joint optimization

- Paper: [2612.46706](https://arxiv.org/abs/2612.46706v1)
- Authors: Woohyun Byun, Sungwon Lim, Woochul Nam
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Sharing a single morphology-conditioned policy across candidate morphologies eliminates the nested policy training required by deep reinforcement learning-based co-design, thereby reducing the cost per run. The saving has a price: a morphology is no longer ranked by the return of its best policy but by that of the current shared policy, a surrogate. Outcomes vary across random seeds, so runs are repeated until one reaches a required level. The practical cost is therefore the budget of one run multiplied by the expected number of runs, yet prior work has mainly reduced the former and has not counted the latter. This study compares methods by this expected cost and examines what drives each factor in a representative joint method, Base-JO. First, morphology parameters given to the policy in physical units are barely used, and the policy learns one behavior for all morphologies; input normalization restores morphology-specific adaptation, and together with larger learning rates for the morphology distribution they cut the cost of reaching the original performance level to one-twentieth. Second, for the score-function update, only the non-uniform part of the surrogate gap, which arises when policy progress differs across morphologies, distorts the morphology update. Progress-aware joint optimization (PA-JO) mitigates this distortion by revising initialization, sampling, policy sharing, and the update rule. Because co-design seeks the best outcome, demanding targets matter: in Walker2d, all five PA-JO runs reached 75% of the best-known return, which at most two of five runs of any baseline reached. Ablations showed the signature of each targeted distortion.

## Summary (pipeline, original wording)

_No summary generated._
