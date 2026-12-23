# Mode-Avoiding Unlearning via Negative-Order Rényi Divergence

- Paper: [2612.37178](https://arxiv.org/abs/2612.37178v1)
- Authors: Efstratios Zaradoukas, Yuxiao Li, Davide Gabrielli, Gjergji Kasneci
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Recent work on continual learning in Large Language Models (LLMs) shows that on-policy finetuning is implicitly biased toward the solution of minimal KL divergence from the base model, allowing reverse-KL-driven objectives to learn new knowledge while largely preserving prior capabilities. We argue that unlearning can be viewed as the inverse analogue of continual learning: rather than adding a mode while preserving the rest of the distribution, it must remove a specific forget mode while leaving the rest of the distribution untouched. Existing unlearning methods, however, typically rely on off-policy objectives that push the model toward an idealized unlearning target, leading to utility collapse. Since KL divergence is itself the $α\to 1$ limit of the Rényi divergence family and minimizing any positive-order Rényi divergence only attracts a model toward a target distribution, we introduce MARU (Mode-Avoiding Rényi Unlearning), a method that uses the negative-order Rényi divergence as a natural mode-avoiding objective for unlearning. Unlike most existing methods, which regularize against a retain set, MARU is defined on the forget set alone and requires no retain data. Extensive experiments on the TOFU benchmark show that MARU leads in forgetting on the hardest forget split (10\%) at 1B scale, while delivering substantially better resistance to membership inference attacks than comparable distillation-based methods, though these gains transfer less cleanly on MUSE. These results suggest that reframing unlearning through divergence geometry, rather than heuristic gradient objectives, offers a principled and effective path toward safe, controllable and utility-preserving unlearning in LLMs.

## Summary (pipeline, original wording)

_No summary generated._
