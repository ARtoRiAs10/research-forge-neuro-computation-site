# What Transformer FFNs Never See: Theory, Diagnosis, and Lightweight Remediation

- Paper: [2612.37213](https://arxiv.org/abs/2612.37213v1)
- Authors: Tinghe Zhang, Yucheng Xiao, Alex Lamb
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #38 · Score: 0.3246
- Topics: Connectomics

## Abstract

In Transformer attention, distinct weight vectors can yield the same aggregated representation. When the value matrix has rank at most n-2, routes with different dominant source tokens collide on a positive-measure set, a condition met by over 97% of BERT-Base attention heads. The feed-forward layer then receives identical inputs and must produce identical outputs, which limits computation that depends on the attention source, including multi-hop reasoning, attribution, and retrieval. Depth, width, and data cannot compensate, because the routing weights are discarded before that layer. We call this structural loss routing non-identifiability. In BERT-Base it suppresses at least 107 routing dimensions, over 84% of the degrees of freedom, before any feed-forward computation. On the Routing Reconstruction Task, standard Transformers reach 31.4% source-identification accuracy and oracle routing statistics reach 94.6%. Route-Aware FFN appends four compact routing statistics to each feed-forward block at under 1.1% extra parameters and recovers over 75% of that oracle gain. At 110M scale it improves language modelling and translation, with multi-hop gains 6 times the single-hop gains. At 7B scale on Llama-2-7B and Mistral-7B, gains on MuSiQue, HotpotQA, and GSM8K exceed a parameter-matched rank-32 QLoRA baseline, while broader reasoning metrics move less, in line with routing sensitivity.

## Summary (pipeline, original wording)

- **Problem:** In Transformer attention, distinct weight vectors can yield the same aggregated representation.
- **Method:** When the value matrix has rank at most n-2, routes with different dominant source tokens collide on a positive-measure set, a condition met by over 97% of BERT-Base attention heads.
- **Key result:** When the value matrix has rank at most n-2, routes with different dominant source tokens collide on a positive-measure set, a condition met by over 97% of BERT-Base attention heads.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** GSM8K, HotpotQA
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37213v1
- **Key numbers:**
  - 97 reported value (%) — When the value matrix has rank at most n-2, routes with different dominant source tokens collide on a positive-measure set, a condition met by over 97% of BERT-Base attention heads. (source: https://arxiv.org/abs/2612.37213v1)
  - 107 reported value — In BERT-Base it suppresses at least 107 routing dimensions, over 84% of the degrees of freedom, before any feed-forward computation. (source: https://arxiv.org/abs/2612.37213v1)
  - 84 reported value (%) — In BERT-Base it suppresses at least 107 routing dimensions, over 84% of the degrees of freedom, before any feed-forward computation. (source: https://arxiv.org/abs/2612.37213v1)
  - 31.4 reported value (%) — On the Routing Reconstruction Task, standard Transformers reach 31.4% source-identification accuracy and oracle routing statistics reach 94.6%. (source: https://arxiv.org/abs/2612.37213v1)
  - 94.6 reported value (%) — On the Routing Reconstruction Task, standard Transformers reach 31.4% source-identification accuracy and oracle routing statistics reach 94.6%. (source: https://arxiv.org/abs/2612.37213v1)
  - 1.1 reported value (%) — Route-Aware FFN appends four compact routing statistics to each feed-forward block at under 1.1% extra parameters and recovers over 75% of that oracle gain. (source: https://arxiv.org/abs/2612.37213v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: When the value matrix has rank at most n-2, routes with different dominant source tokens collide on a positive-measure set, a condition met by over 97% of BERT-Base attention heads.; The feed-forward layer then receives identical inputs and must produce identical outputs, which limits computation that depends on the attention source, including multi-hop reasoning, attribution, and retrieval.; We call this structural loss routing non-identifiability.
- Inputs: paper abstract and metadata; dataset: GSM8K; dataset: HotpotQA
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
