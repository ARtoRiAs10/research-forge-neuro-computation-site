# When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space

- Paper: [2612.35476](https://arxiv.org/abs/2612.35476v1)
- Authors: Baiyang Dai, Yuanda Xu
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #10 · Score: 0.4027
- Topics: Computational Neuroscience Models

## Abstract

Reinforcement learning can harden LLM safety against static, one-shot weight attacks, yet this barrier collapses when frontier models act as interactive Weight-Space Programmers (WSP), inspecting activations and rewriting neural weights via code without gradient descent. Inside an isolated sandbox with fixed query budgets, validation utility gates, and sealed held-out evaluation, external frontier editors dismantle RL-hardened safety on Qwen3-4B-SafeRL ($+41.9 \pm 5.9$ pp HarmBench across three seeds) where static localization baselines stall ($\le +2.1$ pp), sequentially peeling four nearly orthogonal refusal subspaces. Moreover, sufficiently capable models can remove their own safeguards without an external attacker: while tested 4B models attempt self-edits without refusing yet stage zero valid patches, Qwen3.8-27B erases $+44.2$ pp of its own refusals and 510B-class DeepSeek-V4.1-Flash executes online live self-surgery to reach $92.5\%$ HarmBench ($+74.6$ pp) with intact GSM8K and MMLU-Pro, far surpassing offline recursion ($26.7\%$). Turning to defense, mechanistic auditing reveals that structural coupling does not guarantee runtime protection, exposing SwiGLU reader bypasses and inert LLM-designed switches. Distilling these audits yields two deterministic, zero-LLM $5\%$ weight-locking defenses, Lock-and-Entangle and Lock-and-Reinforce, that block $96.4\%$ of \texttt{Qwen3-4B-SafeRL} attack gains across three seeds inside a trusted execution boundary and halt autonomous live self-surgery at both 27B and 510B scale ($0$ live weight updates). Finally, on weight-sharing looped Transformers, shared-weight edits compound monotonically with test-time loop depth, preferred $5\%$ lock placement tracks per-pass logit-lens readability, and $4$-pass recurrence destabilizes nonzero defense implants. Code is available at: https://github.com/xuyd16shenqi/wsp-safety

## Summary (pipeline, original wording)

- **Problem:** Reinforcement learning can harden LLM safety against static, one-shot weight attacks, yet this barrier collapses when frontier models act as interactive Weight-Space Programmers (WSP), inspecting activations and rewriting neural weights via code without gradient descent.
- **Method:** Inside an isolated sandbox with fixed query budgets, validation utility gates, and sealed held-out evaluation, external frontier editors dismantle RL-hardened safety on Qwen3-4B-SafeRL ($+41.9 \pm 5.9$ pp HarmBench across three seeds) where static localization baselines stall ($\le +2.1$ pp), sequentially peeling four nearly orthogonal refusal subspaces.
- **Key result:** Inside an isolated sandbox with fixed query budgets, validation utility gates, and sealed held-out evaluation, external frontier editors dismantle RL-hardened safety on Qwen3-4B-SafeRL ($+41.9 \pm 5.9$ pp HarmBench across three seeds) where static localization baselines stall ($\le +2.1$ pp), sequentially peeling four nearly orthogonal refusal subspaces.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** GSM8K, MMLU
- **Equations (LaTeX):** $+41.9 \pm 5.9$; $\le +2.1$; $+44.2$
- **Source:** https://arxiv.org/abs/2612.35476v1
- **Key numbers:**
  - 4 reported value (B) — Inside an isolated sandbox with fixed query budgets, validation utility gates, and sealed held-out evaluation, external frontier editors dismantle RL-hardened safety on Qwen3-4B-SafeRL ($+41.9 \pm 5.9 (source: https://arxiv.org/abs/2612.35476v1)
  - 41.9 reported value — Inside an isolated sandbox with fixed query budgets, validation utility gates, and sealed held-out evaluation, external frontier editors dismantle RL-hardened safety on Qwen3-4B-SafeRL ($+41.9 \pm 5.9 (source: https://arxiv.org/abs/2612.35476v1)
  - 5.9 reported value — Inside an isolated sandbox with fixed query budgets, validation utility gates, and sealed held-out evaluation, external frontier editors dismantle RL-hardened safety on Qwen3-4B-SafeRL ($+41.9 \pm 5.9 (source: https://arxiv.org/abs/2612.35476v1)
  - 2.1 reported value — Inside an isolated sandbox with fixed query budgets, validation utility gates, and sealed held-out evaluation, external frontier editors dismantle RL-hardened safety on Qwen3-4B-SafeRL ($+41.9 \pm 5.9 (source: https://arxiv.org/abs/2612.35476v1)
  - 4 reported value (B) — Moreover, sufficiently capable models can remove their own safeguards without an external attacker: while tested 4B models attempt self-edits without refusing yet stage zero valid patches, Qwen3.8-27B (source: https://arxiv.org/abs/2612.35476v1)
  - 27 reported value (B) — Moreover, sufficiently capable models can remove their own safeguards without an external attacker: while tested 4B models attempt self-edits without refusing yet stage zero valid patches, Qwen3.8-27B (source: https://arxiv.org/abs/2612.35476v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: design
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Finally, on weight-sharing looped Transformers, shared-weight edits compound monotonically with test-time loop depth, preferred $5\%$ lock placement tracks per-pass logit-lens readability, and $4$-pass recurrence destabi
- Inputs: paper abstract and metadata; dataset: GSM8K; dataset: MMLU
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
