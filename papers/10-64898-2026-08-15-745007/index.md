# CryoForge: a high-fidelity cryo-EM modeling agent that knows when to act and stop

- Paper: [10-64898-2026-08-15-745007](https://www.biorxiv.org/content/10.64898/2026.08.15.745007v2)
- Authors: Feng, W., Feng, C., Zhou, L., Wen, B., Sun, F., Yang, J., Carazo, J. M., Gao, X., Zhang, F., Han, R.
- Published: 2026-12-25 · Venue: bioRxiv
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Determining high-fidelity atomic structures from cryo-EM maps remains challenging. Deep-learning builders accelerate initial modeling, but their one-shot outputs often contain steric clashes, chain breaks, distorted backbones, or hallucinated atoms, requiring extensive manual correction by domain experts. Here we present CryoForge, a builder-independent, evidence-gated agentic framework that bridges initial model generation and reliable structure determination through iterative inspection, repair, and validation of atomic models against cryo-EM evidence, with substantially reduced manual intervention. CryoForge operates as a closed-loop agent: it localizes defects via graph-based density geometry perception, schedules staged repairs through reinforcement learning, and uses a multimodal large language model to inspect local 3D views and retrieve pre-deposition literature for ambiguous boundaries. An independent evidence gate separates proposals from acceptance validated edits are retained, unsupported changes rolled back, and data-deficient regions halted for human inspection. Developed across 840 cryo-EM complexes (2.5-4.0 &Aring) and benchmarked on 120 post-2024 non-redundant targets, CryoForge reduced chain breaks by 69.6% and median Clashscore by 70.5% on ModelAngelo models, and transferred without retraining to CryoAtom models. In blinded expert review, CryoForge-refined models scored higher for overall fidelity (4.50 vs. 3.40; P = 0.00274) and readiness for use (4.47 vs. 3.40).

## Summary (pipeline, original wording)

_No summary generated._
