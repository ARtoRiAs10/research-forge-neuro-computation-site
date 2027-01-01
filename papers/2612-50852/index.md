# ReflexNN: A Neural Architecture for Editable Memory and Procedural Control

- Paper: [2612.50852](https://arxiv.org/abs/2612.50852v1)
- Authors: Hailong Jiang
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A correction to one memory can change the next instruction and, through it, an entire computation. We propose ReflexNN, a neural architecture that makes this dependence explicit. A sparse recurrent network retrieves symbols and their successors. A threshold network learned from demonstrations decides when to query memory, commit a result, or call another procedure. We characterize when a teacher can correct an association by changing only weights leaving its active units while preserving every other registered response. We then give a sufficient condition for preserving a complete execution. Across eight synthetic worlds, refining three control regions per world retains all 480 old tasks and solves 469 of 480 new ones. Overwriting the same regions retains 192. A separate capacity study finds that the fraction of sources admitting protected writes falls from 100% at eight symbols to 51.2% at 32. Direct evaluation of the learned rules reproduces the operation sequences. Jaccard cue matching eliminates the remaining failures.

## Summary (pipeline, original wording)

_No summary generated._
