# CryoEmu: From Raw Cryo-EM Particles to All-Atom Biomolecular Ensembles via Pair-Representation Mixtures

- Paper: [2612.44996](https://arxiv.org/abs/2612.44996v1)
- Authors: James M. Krieger, Adam Foster, Sarah Lewis, Alexandru-Nicolae Popescu, Wai Shing Tang, Frank Noé, Radoslav I. Enchev
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Cryo-electron microscopy (cryo-EM) can capture individual copies of a molecular machine at many stages of its functional cycle. In routine single-particle analysis, the demands on expert time and computing resources often limit atomic modelling to a few well-populated states. We develop CryoEmu to model a broader range of conformations directly from particle images, without first reconstructing a density map for each state. CryoEmu represents an ensemble as a mixture model in the pair representation space of a pretrained biomolecular diffusion model, either Boltz2 or BioEmu2. We train our ensembles by maximum a posteriori estimation, marginalise over unknown particle poses and adapt the number of mixture components by split-merge expectation maximisation. For the bacterial DNA damage sensor UvrA, CryoEmu recovers both activated conformations, including one that neither base model sampled. For the ABC transporter MsbA, it recovers inward- and outward-open states, a feat that requires significant large-scale conformational change away from the unguided base model. From a heterogeneous, unlabelled MsbA particle set, CryoEmu identified the known PDB-deposited states as well as hinting at a previously uncharacterised intermediate state.

## Summary (pipeline, original wording)

_No summary generated._
