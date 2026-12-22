# Self-Fulfilling Views: Robot Policies Act Where They Look, Not on What They See

- Paper: [2612.35085](https://arxiv.org/abs/2612.35085v1)
- Authors: Chongyi Wang, Jianing Liang, Jiacheng Qv, Jiarui Zhu, Xiaoting Ye, Hengyang Zhou, Yipeng Yu, Jian Huang
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A robot that chooses where to look can mistake its own prediction for visual evidence. Because the expert's next action guides the training view, a policy can learn to act where it looks. At deployment, the policy can take its own choice of where to look as evidence of the target's location, creating a self-fulfilling view. After we swap a red target block with a blue one, a Unitree G1-D reaches toward blue in 19 of 20 trials with the zoom fixed on red's former location. Rerunning its localizer finds red within 14 mm on every post-swap image. In simulated button swaps, RVT-2 and SAM2Act press the distractor first in all 480 trials, whereas re-aiming on the same images reverses every first press. We create anchor conflict by aiming some training views at a distractor while preserving the expert's action. This raises red-block placements on the G1-D from 4 to 19 of 20. With five camera updates left after a swap, See2Act's first-grasp errors fall from 78 to 4 in 360 trials. When close-ups are ambiguous and initial guesses reliable, benchmarks can reward copying because false switches outnumber corrections. For similar-colored bulbs, we predict a break-even error rate of 38.4% and estimate 37.7% on 160 new layouts. In RVT-2, breaking the zoom shortcut can shift reliance to the wrist camera, another view the robot controls, especially when training introduces conflict at gripper closure.

## Summary (pipeline, original wording)

_No summary generated._
