# Beyond i.i.d. Streams: Exploiting Label Persistence in Test-Time Adaptation of Vision-Language Models

- Paper: [2612.37250](https://arxiv.org/abs/2612.37250v1)
- Authors: Meghna P Ayyar, Jenny Benois-Pineau, Akka Zemmari
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Test-time adaptation (TTA) enables vision-language models such as CLIP to adapt to distribution shifts using unlabelled test images. Recent training-free adapters update their state after each image but are typically evaluated on i.i.d. streams, obtained by shuffling the test set. Test images need not arrive in a random order, and consecutive images can share a label, a property we call label persistence. To exploit this structure, we propose Persist, a lightweight Bayesian filter that models label persistence with a single scalar and operates on the posterior of a frozen VLM or online adapter. Persist estimates label persistence online and without labels from the frozen zero-shot predictions, so that changes in the adapter's state are not mistaken for persistence. We evaluate Persist with zero-shot CLIP and four adapters across natural-shift datasets and corruption benchmarks. It improves performance on persistent streams while keeping accuracy within $0.2$ points on the i.i.d. streams. Its advantage over full-transition filtering increases with the number of classes.

## Summary (pipeline, original wording)

_No summary generated._
