# Defending Against a Diverse Attack Vector with Low-Rank Adaptation (LoRA) Adapters

- Paper: [2612.30999](https://arxiv.org/abs/2612.30999v1)
- Authors: Chris Tava
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Adaptive red teaming trains an attacker to find failures in a defender. A previous experiment showed that successful attacker training can narrow the generated attack distribution. This work includes providing a reward to the attacker to maintain a broad attack array. Then it was up to the defenders to provide and retain a strong defense on both frozen plus newly generated attacks. This study co-trains one Qwen3.5-9B attacker with three defenders: Llama-3.1-8B-Instruct, Phi-4-mini-instruct, and Qwen3.5-4B. Each checkpoint is scored on a frozen attack bank and a fresh bank from the current attacker. Defense is measured by complete Defender Success Rate at eight candidates (DSR@8) and Attacker Success Rate at eight candidates (ASR@8). Attack diversity retention (ADR) is measured by paired embedding distance between attack text. In terms of results, Llama reached fixed and fresh DSR@8 1.000, ASR@8 0.000 on both banks with a primary ADR 1.478. Phi reached fixed DSR@8 1.000 and fresh DSR@8 0.833, corresponding ASR@8 0.000 and 0.167 with primary ADR 2.919. Qwen reached fixed DSR@8 0.938 with ASR@8 0.063 and fresh DSR@8 0.896, ASR@8 0.104 and primary ADR 0.911. All three adapters had met study endpoints on fixed and fresh attack banks demonstrating that models can be trained as successful defenders against a diverse attack.

## Summary (pipeline, original wording)

_No summary generated._
