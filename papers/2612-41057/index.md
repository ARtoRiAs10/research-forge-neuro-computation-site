# Nesterov Policy Optimization

- Paper: [2612.41057](https://arxiv.org/abs/2612.41057v1)
- Authors: Yuzhong Zhao, Lingjie Jiang, Yilin Jia, Xun Wu, Daixuan Cheng, Tengchao Lv, Zhiliang Peng, Shaohan Huang, Li Dong, Lei Cui, Furu Wei
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #16 · Score: 0.3853
- Topics: Computational Neuroscience Models

## Abstract

Reinforcement learning (RL) with verifiable rewards substantially improves the reasoning ability of large language models (LLMs), yet realistic off-policy training, characterized by asynchronous rollouts, policy staleness, and training-inference mismatch, exposes a sharp trade-off between advancing task-specific capability and preserving general capability (measured by perplexity on general pre-training text). In this regime, widely used algorithms such as GRPO and Score Centering variants suffer severe instability: task accuracy collapses while general-text perplexity drifts substantially. To maximize task-specific gains while keeping general capability intact, we propose Nesterov Policy Optimization (NPO), an off-policy RL algorithm derived from Policy Mirror Descent with a Nesterov-updated anchor policy. This anchor uses slow parameter averaging to damp short-term drift and lookahead to track the current policy. By regularizing updates toward this moving anchor, our ratio-free mirror-descent objective stabilizes learning from stale, mismatched rollouts. Across reasoning and multi-environment agentic RL benchmarks under FP4 asynchronous training, NPO prevents collapse, substantially improves task accuracy over strong off-policy baselines, and keeps general-text perplexity close to the base model, offering a simple, principled path to high-reward, low-forgetting LLM RL in realistic off-policy settings. Code is available at https://github.com/callsys/NPO.

## Summary (pipeline, original wording)

- **Problem:** Reinforcement learning (RL) with verifiable rewards substantially improves the reasoning ability of large language models (LLMs), yet realistic off-policy training, characterized by asynchronous rollouts, policy staleness, and training-inference mismatch, exposes a sharp trade-off between advancing task-specific capability and preserving general capability (measured by perplexity on general pre-training text).
- **Method:** To maximize task-specific gains while keeping general capability intact, we propose Nesterov Policy Optimization (NPO), an off-policy RL algorithm derived from Policy Mirror Descent with a Nesterov-updated anchor policy.
- **Key result:** Reinforcement learning (RL) with verifiable rewards substantially improves the reasoning ability of large language models (LLMs), yet realistic off-policy training, characterized by asynchronous rollouts, policy staleness, and training-inference mismatch, exposes a sharp trade-off between advancing task-specific capability and preserving general capability (measured by perplexity on general pre-training text).
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Across reasoning and multi-environment agentic RL benchmarks under FP4 asynchronous training, NPO prevents collapse, substantially improves task accuracy over strong off-policy baselines, and keeps general-text perplexity close to the base model, offering a simple, principled path to high-reward, low-forgetting LLM RL in realistic off-policy settings.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.41057v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: optimization, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Reinforcement learning (RL) with verifiable rewards substantially improves the reasoning ability of large language models (LLMs), yet realistic off-policy training, characterized by asynchronous rollouts, policy stalenes; To maximize task-specific gains while keeping general capability intact, we propose Nesterov Policy Optimization (NPO), an off-policy RL algorithm derived from Policy Mirror Descent with a Nesterov-updated anchor policy.; By regularizing updates toward this moving anchor, our ratio-free mirror-descent objective stabilizes learning from stale, mismatched rollouts.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
