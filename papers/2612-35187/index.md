# Weight-Space Programming Doesn't Replace Thinking, But It Can Decide When to Think: Steerable Activation Nudge Decoding

- Paper: [2612.35187](https://arxiv.org/abs/2612.35187v1)
- Authors: John T. Halloran
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #11 · Score: 0.4020
- Topics: Neural Coding, Brain-Computer Interfaces

## Abstract

Hybrid reasoning models, which may either answer directly or reason first, have become widely adopted, allowing a single model to trade inference cost for accuracy on demand. For such models, reasoning often significantly improves accuracy, yet may cost thousands of additional generated tokens per query. Recently, weight-space programming (WSP) has been shown to correct reasoning failures of hybrid models by directly editing their weights, without any training. However, whether WSP may transfer the accuracy of reasoning to a model's non-thinking mode remains unexplored. To fill this gap, we evaluate 42 WSP configurations, spanning steering vectors and weight edits, and show that none closes the gap between the two modes; for Qwen3-1.7B on GSM8K, the best raises non-thinking accuracy by just 2 points, compared to 8 points for reasoning. Thus, rather than replace reasoning, we introduce Steerable Activation Nudge Decoding (SAND), a training-free algorithm which decodes two non-thinking drafts, one steered by a thinking nudge, and invokes reasoning only when the drafts disagree. Across three hybrid reasoning models and two benchmarks (GSM8K and MATH-500), we show that SAND closes 87-104% of the accuracy gap between the two modes, while generating up to 41% fewer tokens than reasoning. As these token savings shrink for models with larger thinking gaps, we further introduce QuickSAND, a hardware-aware implementation of SAND for Apple silicon, which runs 1.4 to 2.9 times faster than reasoning across all three models and both benchmarks. Code is available at https://github.com/johnhalloran321/sand-steer.

## Summary (pipeline, original wording)

- **Problem:** However, whether WSP may transfer the accuracy of reasoning to a model's non-thinking mode remains unexplored.
- **Method:** Thus, rather than replace reasoning, we introduce Steerable Activation Nudge Decoding (SAND), a training-free algorithm which decodes two non-thinking drafts, one steered by a thinking nudge, and invokes reasoning only when the drafts disagree.
- **Key result:** For such models, reasoning often significantly improves accuracy, yet may cost thousands of additional generated tokens per query.
- **Claimed novelty:** Hybrid reasoning models, which may either answer directly or reason first, have become widely adopted, allowing a single model to trade inference cost for accuracy on demand.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Recently, weight-space programming (WSP) has been shown to correct reasoning failures of hybrid models by directly editing their weights, without any training.; However, whether WSP may transfer the accuracy of reasoning to a model's non-thinking mode remains unexplored.
- **Datasets:** GSM8K, MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35187v1
- **Key numbers:**
  - 42 reported value — To fill this gap, we evaluate 42 WSP configurations, spanning steering vectors and weight edits, and show that none closes the gap between the two modes; for Qwen3-1.7B on GSM8K, the best raises non-t (source: https://arxiv.org/abs/2612.35187v1)
  - 1.7 reported value (B) — To fill this gap, we evaluate 42 WSP configurations, spanning steering vectors and weight edits, and show that none closes the gap between the two modes; for Qwen3-1.7B on GSM8K, the best raises non-t (source: https://arxiv.org/abs/2612.35187v1)
  - 500 reported value — Across three hybrid reasoning models and two benchmarks (GSM8K and MATH-500), we show that SAND closes 87-104% of the accuracy gap between the two modes, while generating up to 41% fewer tokens than r (source: https://arxiv.org/abs/2612.35187v1)
  - 87 reported value — Across three hybrid reasoning models and two benchmarks (GSM8K and MATH-500), we show that SAND closes 87-104% of the accuracy gap between the two modes, while generating up to 41% fewer tokens than r (source: https://arxiv.org/abs/2612.35187v1)
  - 104 reported value (%) — Across three hybrid reasoning models and two benchmarks (GSM8K and MATH-500), we show that SAND closes 87-104% of the accuracy gap between the two modes, while generating up to 41% fewer tokens than r (source: https://arxiv.org/abs/2612.35187v1)
  - 41 reported value (%) — Across three hybrid reasoning models and two benchmarks (GSM8K and MATH-500), we show that SAND closes 87-104% of the accuracy gap between the two modes, while generating up to 41% fewer tokens than r (source: https://arxiv.org/abs/2612.35187v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: benchmark, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Hybrid reasoning models, which may either answer directly or reason first, have become widely adopted, allowing a single model to trade inference cost for accuracy on demand.; Recently, weight-space programming (WSP) has been shown to correct reasoning failures of hybrid models by directly editing their weights, without any training.; To fill this gap, we evaluate 42 WSP configurations, spanning steering vectors and weight edits, and show that none closes the gap between the two modes; for Qwen3-1.7B on GSM8K, the best raises non-thinking accuracy by ; Thus, rather than replace reasoning, we introduce Steerable Activation Nudge Decoding (SAND), a training-free algorithm which decodes two non-thinking drafts, one steered by a thinking nudge, and invokes reasoning only w; Across three hybrid reasoning models and two benchmarks (GSM8K and MATH-500), we show that SAND closes 87-104% of the accuracy gap between the two modes, while generating up to 41% fewer tokens than reasoning.; As these token savings shrink for models with larger thinking gaps, we further introduce QuickSAND, a hardware-aware implementation of SAND for Apple silicon, which runs 1.4 to 2.9 times faster than reasoning across all 
- Inputs: paper abstract and metadata; dataset: GSM8K; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
