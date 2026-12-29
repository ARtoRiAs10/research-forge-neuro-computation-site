# RL Can Be Unscrambled: LLM Checkpoints Show What Was Really Rewarded

- Paper: [2612.45376](https://arxiv.org/abs/2612.45376v1)
- Authors: Ely Sheikh
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #1 · Score: 0.4321
- Topics: Computational Neuroscience Models

## Abstract

Developers say what their language models were rewarded for, and outsiders have to take it on trust; even the log can be lost, incomplete or wrong. Copies saved during reinforcement learning hold a second record, and it can be unscrambled. Between two copies, training mixes thousands of responses into one weight change. Each trained response pushes its words up if it scored above average and down if below, so we can separate them again and see what was really rewarded. The clearest case: we trained four 30B models on one log claiming twelve penalties and really applied all of them, none, or half. The log cannot tell them apart; the weights got every claim right, 48 of 48. The check held on 8B math full fine-tuning across AdamW, Hybrid Muon, averaged checkpoints and PPO, and broke when Pure Muon updated the output matrix directly. In public runs, weights gave away all 479 hidden steps and, read blind, named the rewarded response in 94% of pairs (against chance on an imitation model). In a sealed test on an unopened 120B run, weights exposed 194 of 200 falsified logs when told where to look, a text judge tuned afterwards exposed 192, and a 25 kB one-bit digest keeping weights private still exposed 193. Without a hint the 120B search failed, yet on twelve online runs a separate language model reading weight residuals separated hidden behavioral rules from clean runs and stated three of six in plain English with no clean false alarms. With LoRA, missing steps do not show, yet rewards do, from a midpoint copy or one pass over the log. Weights can contradict a log, not prove it.

## Summary (pipeline, original wording)

- **Problem:** Developers say what their language models were rewarded for, and outsiders have to take it on trust; even the log can be lost, incomplete or wrong.
- **Method:** The clearest case: we trained four 30B models on one log claiming twelve penalties and really applied all of them, none, or half.
- **Key result:** The clearest case: we trained four 30B models on one log claiming twelve penalties and really applied all of them, none, or half.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Without a hint the 120B search failed, yet on twelve online runs a separate language model reading weight residuals separated hidden behavioral rules from clean runs and stated three of six in plain English with no clean false alarms.
- **Datasets:** MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.45376v1
- **Key numbers:**
  - 30 reported value (B) — The clearest case: we trained four 30B models on one log claiming twelve penalties and really applied all of them, none, or half. (source: https://arxiv.org/abs/2612.45376v1)
  - 48 reported value — The log cannot tell them apart; the weights got every claim right, 48 of 48. (source: https://arxiv.org/abs/2612.45376v1)
  - 48 reported value — The log cannot tell them apart; the weights got every claim right, 48 of 48. (source: https://arxiv.org/abs/2612.45376v1)
  - 8 reported value (B) — The check held on 8B math full fine-tuning across AdamW, Hybrid Muon, averaged checkpoints and PPO, and broke when Pure Muon updated the output matrix directly. (source: https://arxiv.org/abs/2612.45376v1)
  - 479 reported value — In public runs, weights gave away all 479 hidden steps and, read blind, named the rewarded response in 94% of pairs (against chance on an imitation model). (source: https://arxiv.org/abs/2612.45376v1)
  - 94 reported value (%) — In public runs, weights gave away all 479 hidden steps and, read blind, named the rewarded response in 94% of pairs (against chance on an imitation model). (source: https://arxiv.org/abs/2612.45376v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Each trained response pushes its words up if it scored above average and down if below, so we can separate them again and see what was really rewarded.; The clearest case: we trained four 30B models on one log claiming twelve penalties and really applied all of them, none, or half.; In public runs, weights gave away all 479 hidden steps and, read blind, named the rewarded response in 94% of pairs (against chance on an imitation model).; With LoRA, missing steps do not show, yet rewards do, from a midpoint copy or one pass over the log.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
