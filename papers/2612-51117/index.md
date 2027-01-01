# Understanding State Tracking in Multimodal LLMs: A Study of Final-State Sufficiency in Graph Reasoning

- Paper: [2612.51117](https://arxiv.org/abs/2612.51117v1)
- Authors: Zixiang Xu, Yuyang Peng, Chenxiao Yu, Jiate Li, Yue Zhao
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #49 · Score: 0.3668
- Topics: Connectomics

## Abstract

State tracking asks a model to answer questions about the state that a sequence of updates produces. A multimodal large language model can answer such a question correctly under two orders of the same updates even when the relative likelihood of the correct answer differs between them, which accuracy does not reveal. We introduce final-state sufficiency as a requirement on state tracking: once the final state is reached, the answer distribution depends on that state alone. We also introduce a controlled test using matched histories that add the same two edges to a graph in opposite orders while keeping the final graph, question, candidate answers, and input modality fixed. We measure the correct-answer margin, the advantage in log-likelihood of the correct answer over the strongest other candidate answer. From its change when updates are reversed, we subtract that for a matched control, a question of the same type about a property the updates leave unchanged. When the update histories result in the complete graph on four nodes, all seven models we tested violate final-state sufficiency because their margins depend on the update order. For Qwen3-VL-8B and Gemma-4-12B, the two models analyzed in detail, accuracy is perfect under both orders in four of the eight combinations of model, question type, and input modality. In three of the four, the correct-answer margin still depends on the order. For Gemma-4-12B, this dependence extends to larger graphs across four non-complete graph families. In an interpretability analysis of both models, activation patching replaces the hidden state at the final prompt token with that from the other history. It transfers 80 to 96 percent of the order effect from one history to the other. Evaluations of state tracking should therefore compare the correct-answer margin across orders that reach the same state, even when accuracy is perfect.

## Summary (pipeline, original wording)

- **Problem:** State tracking asks a model to answer questions about the state that a sequence of updates produces.
- **Method:** We introduce final-state sufficiency as a requirement on state tracking: once the final state is reached, the answer distribution depends on that state alone.
- **Key result:** For Qwen3-VL-8B and Gemma-4-12B, the two models analyzed in detail, accuracy is perfect under both orders in four of the eight combinations of model, question type, and input modality.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.51117v1
- **Key numbers:**
  - 8 reported value (B) — For Qwen3-VL-8B and Gemma-4-12B, the two models analyzed in detail, accuracy is perfect under both orders in four of the eight combinations of model, question type, and input modality. (source: https://arxiv.org/abs/2612.51117v1)
  - 12 reported value (B) — For Qwen3-VL-8B and Gemma-4-12B, the two models analyzed in detail, accuracy is perfect under both orders in four of the eight combinations of model, question type, and input modality. (source: https://arxiv.org/abs/2612.51117v1)
  - 12 reported value (B) — For Gemma-4-12B, this dependence extends to larger graphs across four non-complete graph families. (source: https://arxiv.org/abs/2612.51117v1)
  - 80 reported value — It transfers 80 to 96 percent of the order effect from one history to the other. (source: https://arxiv.org/abs/2612.51117v1)
  - 96 reported value (percent) — It transfers 80 to 96 percent of the order effect from one history to the other. (source: https://arxiv.org/abs/2612.51117v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce final-state sufficiency as a requirement on state tracking: once the final state is reached, the answer distribution depends on that state alone.; We also introduce a controlled test using matched histories that add the same two edges to a graph in opposite orders while keeping the final graph, question, candidate answers, and input modality fixed.; We measure the correct-answer margin, the advantage in log-likelihood of the correct answer over the strongest other candidate answer.; From its change when updates are reversed, we subtract that for a matched control, a question of the same type about a property the updates leave unchanged.; When the update histories result in the complete graph on four nodes, all seven models we tested violate final-state sufficiency because their margins depend on the update order.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
