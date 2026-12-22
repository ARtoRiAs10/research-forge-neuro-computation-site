# Imprint Learning for Few-Step Generative Modeling

- Paper: [2612.35006](https://arxiv.org/abs/2612.35006v1)
- Authors: Ray Zhang, Weirui Ye
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Interactive image creation demands fast generative models that produce diverse images faithful to user prompts. Compressing a multi-step teacher generator into a few-step student accelerates sampling, but often sacrifices output diversity or realism. We show that a student's diversity and compositional accuracy track those of its teacher-generated targets, enabling effective per-prompt target selection, which unlocks much larger gains when the matching loss preserves those targets. We therefore introduce Imprint Learning, a post-training framework that pairs target selection with an attraction field designed to preserve the selected targets' properties when matching completed student samples in the teacher's feature space. This method separates layout learning from refinement of the student's own generations, requiring no reference images or external rewards. At 512x512 resolution, our 4-step SD3.5-Medium student achieves the lowest FID and highest diversity among the evaluated few-step baselines, including those trained with real images or rewards. Imprint Learning matches or exceeds its teacher targets in FID, diversity, and GenEval at 5.2x lower inference latency. Our method provides a scalable objective for training fast generators of diverse, high-quality images.

## Summary (pipeline, original wording)

_No summary generated._
