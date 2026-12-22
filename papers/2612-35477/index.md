# SyncStream: Implicit Two-View Video Streaming

- Paper: [2612.35477](https://arxiv.org/abs/2612.35477v1)
- Authors: Edward Bartrum, Wonbong Jang, Iasonas Kokkinos, Jong Chul Ye
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We introduce SyncStream, an implicit few-step model that streams synchronised two-view video: two views of one dynamic scene, generated jointly in four denoising steps per chunk, with the first frames ready in about a second. One network streams both text-to-two-view generation and video re-angling, which existing streaming methods treat separately. It reconstructs no scene geometry at inference: a 3D network is used only in training, to reward the relative pose of the generated views. Training combines DMD distillation from a bidirectional two-view teacher with GRPO on the relative pose reward. With fixed cameras, the student has lower pose error than its teacher and produces an 81-frame two-view video 24x faster, and the reward, although defined on the first frame only, improves pose accuracy over the whole video. On text-to-multi-view generation, SyncStream is more pose-accurate than the reconstruction-based MV-Forcing at two and a half times its steady-state frame rate, also on videos twice its training length. For video re-angling, SyncStream is fully auto-regressive, is not conditioned on future source-view frames, and has the lowest camera error and processing time of the compared implicit methods.

## Summary (pipeline, original wording)

_No summary generated._
