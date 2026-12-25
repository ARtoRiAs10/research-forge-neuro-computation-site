# CREMA: Stable RL in LLMs without importance ratios or router replay

- Paper: [2612.40955](https://arxiv.org/abs/2612.40955v1)
- Authors: Laurence Aitchison
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

In LLM RL, trainer/generator mismatch and staleness causes a loss of performance and often complete collapse of RL runs. Here, we investigate how to stabilise RL without two common tricks: importance ratios and router replay. We find that if we have three different policies: trainer, a fixed generator, and a fixed reference, and train using score-centering with a token-level KL penalty to a fixed reference, then the trained distribution converges to a fixed, known target distribution, formed by tilting the reference policy towards the action-value for the generator. We therefore consider an asynchronous variant of this algorithm, in which the reference is formed by an EMA of the trainer, and the generator is updated periodically. We call our recipe CREMA (Score-Centred REINFORCE with KL-to-EMA). On a six-family Reasoning Gym mix with Mistral 5 Nano, CREMA trains smoothly to 93.2 $\pm$ 0.7% held-out Pass@1 (96.7% terminated normally) over 200 steps, and 91.0 $\pm$ 0.8% without the KL baseline. In the same setting, removing either component breaks stability: score centring alone drops to 63.5 $\pm$ 1.6% (79.4% terminated), REINFORCE with KL but no score centring collapses to 1.4% by step 96, plain REINFORCE collapses to 0.0%, and CISPO with router replay degrades to 47.1 $\pm$ 1.6% (73.7% terminated).

## Summary (pipeline, original wording)

_No summary generated._
