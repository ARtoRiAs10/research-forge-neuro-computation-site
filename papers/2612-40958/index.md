# CoLES: A Continual Learning Evaluation Suite for Forgetting and Plasticity in LLM Post-Training

- Paper: [2612.40958](https://arxiv.org/abs/2612.40958v1)
- Authors: Peng Mi, Zhaoqing Wang, Enneng Yang, Li Shen, Tongliang Liu
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Large language models (LLMs) must continually acquire new capabilities during post-training without eroding prior ones. However, current continual learning benchmarks often rely on limited training data and narrow task formulations, leaving the post-training dynamics of complex capabilities poorly understood. To bridge this gap, we introduce \textbf{CoLES}, a continual learning evaluation suite spanning six heterogeneous tasks with 520K curated training examples. Building on CoLES, we investigate forgetting and plasticity across four LLMs, evaluating both classical continual learning methods and modern post-training paradigms. Our experiments yield four main findings: (i) shared LoRA learns less and forgets more than full fine-tuning; (ii) sequential full fine-tuning can yield positive backward transfer and outperform joint training by 1.31 points on Qwen3-4B; (iii) \emph{format hijacking} can mask retained capabilities, causing apparent forgetting without knowledge loss; and (iv) our proposed update-free, length-normalized gradient-based metric for task-specific plasticity exhibits an overall negative correlation with task performance.

## Summary (pipeline, original wording)

_No summary generated._
