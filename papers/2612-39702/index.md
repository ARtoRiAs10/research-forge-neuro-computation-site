# ResearchTree: Measuring the Research Horizon of Language Models

- Paper: [2612.39702](https://arxiv.org/abs/2612.39702v1)
- Authors: Zechen Zhang, Yikun Ding, Junkai Wang, Junyuan Hong, Jingjia Peng, Takuma Akimoto, Fien Apers, Sk Ruhul Azgor, Andrea Crisanti, Emine Ertugrul, Zhen-Mu Hong, Tomoi Koide, Matthias Lanzinger, Yao Li, Juan Miguel Nieto García, Matteo Paoluzzi, Trifce Sandev, Zhanchun Tu, Antoine Vinciguerra, Pengcheng Wei, Kewen Wu, Yilin Ye, Xin Zheng, Yan Zhong, Hong Zhou, Dianzhuo Wang
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #27 · Score: 0.3838
- Topics: Computational Neuroscience Models

## Abstract

How capable are language models at research? We measure how much of existing human research a model can reconstruct on its own, from a single step up to a whole paper. We introduce ResearchTree, which turns a research paper into a tree of self-contained problems, from its main result down to atomic steps with solutions taken from the paper. The model under test answers every problem independently, and a judge scores each answer against the paper's derivation beneath it. Two measurements follow. The research horizon is the problem size, in atomic steps, at which a model's expected score falls to one half. The decomposition curve shows how much of a paper a model recovers as it is given in smaller parts, and its deficit is the share still missed, averaged across decomposition levels. On 40 recent theoretical papers and ten models, the strongest models solve almost every atomic step but recover much less of each whole paper. Research horizons range from under one step to about 30 and differ several-fold between fields. Across the three most recent frontier releases, the horizon has doubled roughly every four months and the deficit has halved roughly every eight months. When a model falls short on a whole paper, the judge attributes most of the lost score to omitted parts of the derivation rather than errors. Built automatically from newly posted papers, ResearchTree is both a dynamic benchmark, renewed after every model release, and a training environment. We propose Curriculum RL, which trains a model bottom-up through the trees, from atomic steps to larger composite problems; on Qwen3.5-9B it transfers to unseen papers and outside benchmarks and outperforms standard mixed-batch RL under both the reward judge and an independent judge. We release ResearchTree as a public dataset (40 trees, 2,065 problems, 20,650 answers, 62,540 judgments) with code to build new trees.

## Summary (pipeline, original wording)

- **Problem:** We introduce ResearchTree, which turns a research paper into a tree of self-contained problems, from its main result down to atomic steps with solutions taken from the paper.
- **Method:** We introduce ResearchTree, which turns a research paper into a tree of self-contained problems, from its main result down to atomic steps with solutions taken from the paper.
- **Key result:** On 40 recent theoretical papers and ten models, the strongest models solve almost every atomic step but recover much less of each whole paper.
- **Claimed novelty:** We release ResearchTree as a public dataset (40 trees, 2,065 problems, 20,650 answers, 62,540 judgments) with code to build new trees.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39702v1
- **Key numbers:**
  - 40 reported value — On 40 recent theoretical papers and ten models, the strongest models solve almost every atomic step but recover much less of each whole paper. (source: https://arxiv.org/abs/2612.39702v1)
  - 30 reported value — Research horizons range from under one step to about 30 and differ several-fold between fields. (source: https://arxiv.org/abs/2612.39702v1)
  - 9 reported value (B) — We propose Curriculum RL, which trains a model bottom-up through the trees, from atomic steps to larger composite problems; on Qwen3.5-9B it transfers to unseen papers and outside benchmarks and outpe (source: https://arxiv.org/abs/2612.39702v1)
  - 40 reported value — We release ResearchTree as a public dataset (40 trees, 2,065 problems, 20,650 answers, 62,540 judgments) with code to build new trees. (source: https://arxiv.org/abs/2612.39702v1)
  - 065 reported value — We release ResearchTree as a public dataset (40 trees, 2,065 problems, 20,650 answers, 62,540 judgments) with code to build new trees. (source: https://arxiv.org/abs/2612.39702v1)
  - 20 reported value — We release ResearchTree as a public dataset (40 trees, 2,065 problems, 20,650 answers, 62,540 judgments) with code to build new trees. (source: https://arxiv.org/abs/2612.39702v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We measure how much of existing human research a model can reconstruct on its own, from a single step up to a whole paper.; We introduce ResearchTree, which turns a research paper into a tree of self-contained problems, from its main result down to atomic steps with solutions taken from the paper.; The research horizon is the problem size, in atomic steps, at which a model's expected score falls to one half.; On 40 recent theoretical papers and ten models, the strongest models solve almost every atomic step but recover much less of each whole paper.; Research horizons range from under one step to about 30 and differ several-fold between fields.; We propose Curriculum RL, which trains a model bottom-up through the trees, from atomic steps to larger composite problems; on Qwen3.5-9B it transfers to unseen papers and outside benchmarks and outperforms standard mixe
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
