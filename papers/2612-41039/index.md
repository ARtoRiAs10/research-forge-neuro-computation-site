# SDE Matching with Mixture Posteriors

- Paper: [2612.41039](https://arxiv.org/abs/2612.41039v1)
- Authors: Odysseas Boufalis, Grigory Bartosh, Christian A. Naesseth
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

SDE Matching trains latent stochastic differential equations using samples from the posterior marginals, avoiding expensive simulation of posterior trajectories. A single Gaussian at each time can be restrictive when the observations admit several latent explanations or leave open how the state evolves between sparse measurements. We extend SDE Matching to Gaussian mixtures and retain simulation-free training by averaging the component drifts using their responsibilities at the current state. Experiments with ambiguous observations and branching dynamics illustrate the benefits of mixtures. On Müller-Brown, where observing only the endpoints leaves the transition time uncertain, the mixture achieves a lower mean test objective than a full-covariance Gaussian. We also observe gains on this objective in experiments that jointly learn the prior and posterior on stochastic Lorenz and Porto taxi. The effect on generated observation marginals varies across settings.

## Summary (pipeline, original wording)

_No summary generated._
