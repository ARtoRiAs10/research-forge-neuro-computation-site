# Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning

- Paper: [2612.37570](https://arxiv.org/abs/2612.37570v1)
- Authors: Shengda Fan, Zihao Tang, Shengze Huang, Murong Ma, Haizhen Huang, Weiwei Deng, Yeyun Gong, Jian Jiao, Yankai Lin
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #26 · Score: 0.3717
- Topics: Computational Neuroscience Models

## Abstract

Training long-horizon large language model (LLM) agents with outcome-based reinforcement learning poses a credit-assignment challenge. GRPO assigns the same trajectory-level advantage to all actions, despite their different contributions to task success. Through a policy-gradient analysis, we identify two sources of mismatch between this trajectory-level advantage and the ideal action-specific credit: value shifts inherited from preceding history and stochasticity in subsequent interactions. Empirical analysis further reveals that sharp value changes are concentrated at a small fraction of actions. Motivated by these observations, we propose FocalRL, which tackles long-horizon credit assignment through local action repair. Specifically, an LLM-based locator first identifies consequential errors in failed trajectories and generates rubrics specifying the desired corrections. Then, we restore the interaction state before each identified error and sample bounded local continuations, which are evaluated against the repair rubrics. We combine these rubric-scored local groups with outcome-scored full-trajectory groups for policy optimization, providing targeted supervision that mitigates history value offsets and reduces the influence of downstream stochasticity. Experimental results show that FocalRL outperforms GRPO and most related methods under same rollout budget on representative agentic search and coding benchmarks, including BrowseComp, GAIA, and SWE-bench Verified. Notably, our deep research agent built on Qwen3.5-9B achieves 57.9% accuracy on BrowseComp, setting a new state-of-the-art among sub-10B models. Our code is available at https://github.com/microsoft/FocalRL.

## Summary (pipeline, original wording)

- **Problem:** Training long-horizon large language model (LLM) agents with outcome-based reinforcement learning poses a credit-assignment challenge.
- **Method:** Motivated by these observations, we propose FocalRL, which tackles long-horizon credit assignment through local action repair.
- **Key result:** We combine these rubric-scored local groups with outcome-scored full-trajectory groups for policy optimization, providing targeted supervision that mitigates history value offsets and reduces the influence of downstream stochasticity.
- **Claimed novelty:** Specifically, an LLM-based locator first identifies consequential errors in failed trajectories and generates rubrics specifying the desired corrections.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Notably, our deep research agent built on Qwen3.5-9B achieves 57.9% accuracy on BrowseComp, setting a new state-of-the-art among sub-10B models.
- **Limitations:** Specifically, an LLM-based locator first identifies consequential errors in failed trajectories and generates rubrics specifying the desired corrections.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37570v1
- **Key numbers:**
  - 9 reported value (B) — Notably, our deep research agent built on Qwen3.5-9B achieves 57.9% accuracy on BrowseComp, setting a new state-of-the-art among sub-10B models. (source: https://arxiv.org/abs/2612.37570v1)
  - 57.9 reported value (%) — Notably, our deep research agent built on Qwen3.5-9B achieves 57.9% accuracy on BrowseComp, setting a new state-of-the-art among sub-10B models. (source: https://arxiv.org/abs/2612.37570v1)
  - 10 reported value (B) — Notably, our deep research agent built on Qwen3.5-9B achieves 57.9% accuracy on BrowseComp, setting a new state-of-the-art among sub-10B models. (source: https://arxiv.org/abs/2612.37570v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: optimization, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Through a policy-gradient analysis, we identify two sources of mismatch between this trajectory-level advantage and the ideal action-specific credit: value shifts inherited from preceding history and stochasticity in sub; Motivated by these observations, we propose FocalRL, which tackles long-horizon credit assignment through local action repair.; Specifically, an LLM-based locator first identifies consequential errors in failed trajectories and generates rubrics specifying the desired corrections.; Then, we restore the interaction state before each identified error and sample bounded local continuations, which are evaluated against the repair rubrics.; We combine these rubric-scored local groups with outcome-scored full-trajectory groups for policy optimization, providing targeted supervision that mitigates history value offsets and reduces the influence of downstream 
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
