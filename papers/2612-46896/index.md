# When and How to Apply Visual Instructions for Vision-Language-Action Models

- Paper: [2612.46896](https://arxiv.org/abs/2612.46896v1)
- Authors: Aleksander Wojsz, Franciszek Sobota, Marek Cygan, Markus Wulfmeier, Mateusz Wyszyński
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Vision-Language-Action (VLA) models require precise task instructions to reliably control robots. Visual instructions can reduce the ambiguity of language inputs and improve steerability by marking targets directly in camera images, but their effectiveness depends on when and how targets are marked. We systematically ablate instruction timing, shape, delivery format, and view coverage in simulation, using existing policy image inputs without architectural changes. Live markers updated at every observation substantially outperform static, first-frame markers. Short delays have little effect, enabling computationally complex live annotations, whereas delays of several seconds make policies trained with live markers perform worse than policies trained and evaluated with static markers. Across policy backbones and tasks, marker shape interacts with policy and task characteristics, with masks and bounding boxes providing reliable overlay choices. We further compare overlays, blur, blackout, and separate-image instructions, as well as which camera views carry them. On three real-robot tasks, visual instructions consistently improve performance over language alone. These results establish the practical benefits of visual steering and identify temporal alignment and visual design as key factors in reliable robot control.

## Summary (pipeline, original wording)

_No summary generated._
