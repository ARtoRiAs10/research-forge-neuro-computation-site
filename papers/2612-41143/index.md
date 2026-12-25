# Good Readers Can Be Poor Writers: KV Cache Reuse in Looped Language Models

- Paper: [2612.41143](https://arxiv.org/abs/2612.41143v1)
- Authors: Mengqi Li, Xiao Li
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #1 · Score: 0.4376
- Topics: Computational Neuroscience Models

## Abstract

A looped Transformer reuses its layers across $R$ passes per token, writing new keys and values (KV) each pass. As each pass reads earlier KV and forwards its hidden state, even a discarded pass reshapes later writes, coupling how well a policy reads a cache with the cache it builds. Separating roles on frozen Ouro and ARLoop shows strong readers can be poor writers: on Ouro-1.4B (1,280 MMLU-Pro items), half-KV policy 1133 leads 1222 by 4.4 points on Ouro's cache yet trails by 8.0 when each builds its own; on ARLoop, pairing one policy's writes with another's reads beats both, and changes propagate through unread passes into generation and dialogue. Tracing read dependencies gives exact prefill critical paths (linear in prompt length with lookahead), copying bounds, and $2R-3$ prefix classes for $2^R-R-1$ two-slot policies. In vLLM, class-keyed prefixes prevent silent corruption and halve 8K serving time on 8-token replies ($1.04\times$ at 256), while read-only terminal reuse (RTR-RO) shares one trained-depth prefix across depths ($2.97\times$ faster prefill; 72 to 24 GiB at 12 passes) and shows when extra passes beat native depth. The code is available at https://github.com/ElementQi/looped-kv.

## Summary (pipeline, original wording)

- **Problem:** A looped Transformer reuses its layers across $R$ passes per token, writing new keys and values (KV) each pass.
- **Method:** As each pass reads earlier KV and forwards its hidden state, even a discarded pass reshapes later writes, coupling how well a policy reads a cache with the cache it builds.
- **Key result:** Separating roles on frozen Ouro and ARLoop shows strong readers can be poor writers: on Ouro-1.4B (1,280 MMLU-Pro items), half-KV policy 1133 leads 1222 by 4.4 points on Ouro's cache yet trails by 8.0 when each builds its own; on ARLoop, pairing one policy's writes with another's reads beats both, and changes propagate through unread passes into generation and dialogue.
- **Claimed novelty:** A looped Transformer reuses its layers across $R$ passes per token, writing new keys and values (KV) each pass.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MMLU
- **Equations (LaTeX):** $2R-3$; $2^R-R-1$; $1.04\times$
- **Source:** https://arxiv.org/abs/2612.41143v1
- **Key numbers:**
  - 1.4 reported value (B) — Separating roles on frozen Ouro and ARLoop shows strong readers can be poor writers: on Ouro-1.4B (1,280 MMLU-Pro items), half-KV policy 1133 leads 1222 by 4.4 points on Ouro's cache yet trails by 8.0 (source: https://arxiv.org/abs/2612.41143v1)
  - 280 reported value — Separating roles on frozen Ouro and ARLoop shows strong readers can be poor writers: on Ouro-1.4B (1,280 MMLU-Pro items), half-KV policy 1133 leads 1222 by 4.4 points on Ouro's cache yet trails by 8.0 (source: https://arxiv.org/abs/2612.41143v1)
  - 1133 reported value — Separating roles on frozen Ouro and ARLoop shows strong readers can be poor writers: on Ouro-1.4B (1,280 MMLU-Pro items), half-KV policy 1133 leads 1222 by 4.4 points on Ouro's cache yet trails by 8.0 (source: https://arxiv.org/abs/2612.41143v1)
  - 1222 reported value — Separating roles on frozen Ouro and ARLoop shows strong readers can be poor writers: on Ouro-1.4B (1,280 MMLU-Pro items), half-KV policy 1133 leads 1222 by 4.4 points on Ouro's cache yet trails by 8.0 (source: https://arxiv.org/abs/2612.41143v1)
  - 4.4 reported value — Separating roles on frozen Ouro and ARLoop shows strong readers can be poor writers: on Ouro-1.4B (1,280 MMLU-Pro items), half-KV policy 1133 leads 1222 by 4.4 points on Ouro's cache yet trails by 8.0 (source: https://arxiv.org/abs/2612.41143v1)
  - 8.0 reported value — Separating roles on frozen Ouro and ARLoop shows strong readers can be poor writers: on Ouro-1.4B (1,280 MMLU-Pro items), half-KV policy 1133 leads 1222 by 4.4 points on Ouro's cache yet trails by 8.0 (source: https://arxiv.org/abs/2612.41143v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Separating roles on frozen Ouro and ARLoop shows strong readers can be poor writers: on Ouro-1.4B (1,280 MMLU-Pro items), half-KV policy 1133 leads 1222 by 4.4 points on Ouro's cache yet trails by 8.0 when each builds it
- Inputs: paper abstract and metadata; dataset: MMLU
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
