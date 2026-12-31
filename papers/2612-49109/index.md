# Learning When to Forget at Long Contexts

- Paper: [2612.49109](https://arxiv.org/abs/2612.49109v1)
- Authors: Jatin Prakash, Aviv Bick, Luke McDermott, Rajesh Ranganath, Albert Gu, Nimit Sohoni
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #13 · Score: 0.4046
- Topics: Brain-Inspired ML

## Abstract

Decay-based position encodings such as ALiBi and FoX favor nearby tokens by down-weighting distant ones. This recency bias aids language modeling and extrapolation beyond the training length, where rotation-based encodings such as RoPE fail. However, this bias also makes the model forget distant information, hurting recall at long contexts. At the other extreme, removing the position encoding entirely (NoPE) keeps every token reachable, but without any recency bias language modeling suffers. Neither approach suits every query token: some need local context, others need distant information. Since attention keeps every past token in the cache already, each query could set its own decay at read time. To do just that, we introduce Query-Dependent Decay (QDecay), a controller that sets the strength of the decay for each query: keeping it to favor recent tokens, or removing it entirely to recover NoPE. Applied to ALiBi, QDecay keeps perplexity stable through 16x the training length, where every other tested encoding degrades. On RULER recall tasks, it beats every baseline by at least 17 absolute points at 32K and 64K, and after context extension to 128K, it more than doubles the recall of the strongest baseline. These gains come at no cost at short context, where QDecay matches the best tested encodings and outperforms RoPE. QDecay adds under 0.1% parameters, and is fully compatible with fast FlashAttention-style algorithms. Our efficient kernels are available at https://github.com/bicycleman15/qdecay

## Summary (pipeline, original wording)

- **Problem:** However, this bias also makes the model forget distant information, hurting recall at long contexts.
- **Method:** To do just that, we introduce Query-Dependent Decay (QDecay), a controller that sets the strength of the decay for each query: keeping it to favor recent tokens, or removing it entirely to recover NoPE.
- **Key result:** Applied to ALiBi, QDecay keeps perplexity stable through 16x the training length, where every other tested encoding degrades.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** This recency bias aids language modeling and extrapolation beyond the training length, where rotation-based encodings such as RoPE fail.; However, this bias also makes the model forget distant information, hurting recall at long contexts.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.49109v1
- **Key numbers:**
  - 16 reported value (x) — Applied to ALiBi, QDecay keeps perplexity stable through 16x the training length, where every other tested encoding degrades. (source: https://arxiv.org/abs/2612.49109v1)
  - 17 reported value — On RULER recall tasks, it beats every baseline by at least 17 absolute points at 32K and 64K, and after context extension to 128K, it more than doubles the recall of the strongest baseline. (source: https://arxiv.org/abs/2612.49109v1)
  - 32 reported value (K) — On RULER recall tasks, it beats every baseline by at least 17 absolute points at 32K and 64K, and after context extension to 128K, it more than doubles the recall of the strongest baseline. (source: https://arxiv.org/abs/2612.49109v1)
  - 64 reported value (K) — On RULER recall tasks, it beats every baseline by at least 17 absolute points at 32K and 64K, and after context extension to 128K, it more than doubles the recall of the strongest baseline. (source: https://arxiv.org/abs/2612.49109v1)
  - 128 reported value (K) — On RULER recall tasks, it beats every baseline by at least 17 absolute points at 32K and 64K, and after context extension to 128K, it more than doubles the recall of the strongest baseline. (source: https://arxiv.org/abs/2612.49109v1)
  - 0.1 reported value (%) — QDecay adds under 0.1% parameters, and is fully compatible with fast FlashAttention-style algorithms. (source: https://arxiv.org/abs/2612.49109v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: efficient, control, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Decay-based position encodings such as ALiBi and FoX favor nearby tokens by down-weighting distant ones.; To do just that, we introduce Query-Dependent Decay (QDecay), a controller that sets the strength of the decay for each query: keeping it to favor recent tokens, or removing it entirely to recover NoPE.; On RULER recall tasks, it beats every baseline by at least 17 absolute points at 32K and 64K, and after context extension to 128K, it more than doubles the recall of the strongest baseline.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
