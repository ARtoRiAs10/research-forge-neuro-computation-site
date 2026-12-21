# Discovery of Adversarial Endgame Chess Positions

- Paper: [2612.31237](https://arxiv.org/abs/2612.31237v1)
- Authors: Jonathan Rosenthal, Ananth Shreekumar, Ruoyu Song, Raymond Muller, Zengxiang Lei, Z. Berkay Celik
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #16 · Score: 0.3071
- Topics: EEG/fMRI Analysis

## Abstract

Modern chess engines are widely treated as ground-truth oracles, yet in specific adversarial positions they choose moves that change the game-theoretic outcome. Because the state space is vast and errors are sparse, we study query-efficient discovery and analysis of such errors using endgame tablebases as a mathematical ground truth. Our core contribution is a data-driven characterization of the error landscape: adversarial positions are not uniformly distributed but instead form dense local clusters. For Stockfish, the probability of finding an adversarial position in the neighborhood of a known error is 13x to 46x the base rate. The effect is not an artifact of one engine, one search paradigm, or one game: it persists under Monte Carlo tree search and in other games (International Draughts and Xiangqi). Guided by this structure, we introduce Adversarial Search via Local Exploration (AS-LE), a hybrid sampling algorithm that combines global exploration with targeted local search. AS-LE discovers 1.65x to 4.1x as many unique adversarial positions as the strongest of the combinatorial search and learned baselines we adapt from other domains. Transferability separates shared errors from engine-specific ones: adversarial positions transfer readily between the engines Winter and Floyd, while the errors of the top-rated engine Stockfish are idiosyncratic. We further show that discovery does not require a tablebase, or any engine stronger than the one under audit: a proxy oracle built from the target engine's own per-move win/draw/loss labels, computed with a larger search budget, retains most true errors at usable precision. Finally, we close the loop from audit to repair: finetuning Winter's evaluation network on AS-LE's own discoveries leaves it measurably harder to attack, with AS-LE finding 16-26% fewer positions against the repaired engine at no measurable cost in playing strength.

## Summary (pipeline, original wording)

- **Problem:** Because the state space is vast and errors are sparse, we study query-efficient discovery and analysis of such errors using endgame tablebases as a mathematical ground truth.
- **Method:** Guided by this structure, we introduce Adversarial Search via Local Exploration (AS-LE), a hybrid sampling algorithm that combines global exploration with targeted local search.
- **Key result:** For Stockfish, the probability of finding an adversarial position in the neighborhood of a known error is 13x to 46x the base rate.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31237v1
- **Key numbers:**
  - 13 reported value (x) — For Stockfish, the probability of finding an adversarial position in the neighborhood of a known error is 13x to 46x the base rate. (source: https://arxiv.org/abs/2612.31237v1)
  - 46 reported value (x) — For Stockfish, the probability of finding an adversarial position in the neighborhood of a known error is 13x to 46x the base rate. (source: https://arxiv.org/abs/2612.31237v1)
  - 1.65 reported value (x) — AS-LE discovers 1.65x to 4.1x as many unique adversarial positions as the strongest of the combinatorial search and learned baselines we adapt from other domains. (source: https://arxiv.org/abs/2612.31237v1)
  - 4.1 reported value (x) — AS-LE discovers 1.65x to 4.1x as many unique adversarial positions as the strongest of the combinatorial search and learned baselines we adapt from other domains. (source: https://arxiv.org/abs/2612.31237v1)
  - 16 reported value — Finally, we close the loop from audit to repair: finetuning Winter's evaluation network on AS-LE's own discoveries leaves it measurably harder to attack, with AS-LE finding 16-26% fewer positions agai (source: https://arxiv.org/abs/2612.31237v1)
  - 26 reported value (%) — Finally, we close the loop from audit to repair: finetuning Winter's evaluation network on AS-LE's own discoveries leaves it measurably harder to attack, with AS-LE finding 16-26% fewer positions agai (source: https://arxiv.org/abs/2612.31237v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Because the state space is vast and errors are sparse, we study query-efficient discovery and analysis of such errors using endgame tablebases as a mathematical ground truth.; Guided by this structure, we introduce Adversarial Search via Local Exploration (AS-LE), a hybrid sampling algorithm that combines global exploration with targeted local search.; AS-LE discovers 1.65x to 4.1x as many unique adversarial positions as the strongest of the combinatorial search and learned baselines we adapt from other domains.; We further show that discovery does not require a tablebase, or any engine stronger than the one under audit: a proxy oracle built from the target engine's own per-move win/draw/loss labels, computed with a larger search; Finally, we close the loop from audit to repair: finetuning Winter's evaluation network on AS-LE's own discoveries leaves it measurably harder to attack, with AS-LE finding 16-26% fewer positions against the repaired eng
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
