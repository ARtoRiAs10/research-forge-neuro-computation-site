# Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning

- Paper: [2612.41432](https://arxiv.org/abs/2612.41432v1)
- Authors: Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker, Fahad Khan, Salman Khan
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #24 · Score: 0.3742
- Topics: Spiking Neural Networks

## Abstract

Large language models (LLMs) can explain an algorithm far better than they can execute it themselves in text. Instead, we ask the LLM to write a single step of the algorithm into the weights of a block, and a looped transformer repeats the block as many times as the input needs. We call this looped weight-space programming. On Maze-Hard, a written transformer with 20K weights solves 100% of the test mazes, yet gradient descent on the same architecture solves 0%. Even with a 16x wider variant, trained with more computation than the strongest trained baselines, it still solves 0%. Because the loop repeats a single deterministic step, the written weights generalize far beyond the sizes they were checked on, up to a 100,000 x 100,000 maze. The same recipe carries to eight more benchmarks, where the written transformers reach 100% for only 1 to 37 US dollars in tokens each. We hope this work will encourage the use of written transformers as known solutions for testing optimization and interpretability methods. Code and weights are available at https://github.com/mbzuai-oryx/LoopedWSP.

## Summary (pipeline, original wording)

- **Problem:** Large language models (LLMs) can explain an algorithm far better than they can execute it themselves in text.
- **Method:** Instead, we ask the LLM to write a single step of the algorithm into the weights of a block, and a looped transformer repeats the block as many times as the input needs.
- **Key result:** On Maze-Hard, a written transformer with 20K weights solves 100% of the test mazes, yet gradient descent on the same architecture solves 0%.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.41432v1
- **Key numbers:**
  - 20 reported value (K) — On Maze-Hard, a written transformer with 20K weights solves 100% of the test mazes, yet gradient descent on the same architecture solves 0%. (source: https://arxiv.org/abs/2612.41432v1)
  - 100 reported value (%) — On Maze-Hard, a written transformer with 20K weights solves 100% of the test mazes, yet gradient descent on the same architecture solves 0%. (source: https://arxiv.org/abs/2612.41432v1)
  - 0 reported value (%) — On Maze-Hard, a written transformer with 20K weights solves 100% of the test mazes, yet gradient descent on the same architecture solves 0%. (source: https://arxiv.org/abs/2612.41432v1)
  - 16 reported value (x) — Even with a 16x wider variant, trained with more computation than the strongest trained baselines, it still solves 0%. (source: https://arxiv.org/abs/2612.41432v1)
  - 0 reported value (%) — Even with a 16x wider variant, trained with more computation than the strongest trained baselines, it still solves 0%. (source: https://arxiv.org/abs/2612.41432v1)
  - 100 reported value — Because the loop repeats a single deterministic step, the written weights generalize far beyond the sizes they were checked on, up to a 100,000 x 100,000 maze. (source: https://arxiv.org/abs/2612.41432v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: optimization, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Instead, we ask the LLM to write a single step of the algorithm into the weights of a block, and a looped transformer repeats the block as many times as the input needs.; We call this looped weight-space programming.; Because the loop repeats a single deterministic step, the written weights generalize far beyond the sizes they were checked on, up to a 100,000 x 100,000 maze.; We hope this work will encourage the use of written transformers as known solutions for testing optimization and interpretability methods.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
