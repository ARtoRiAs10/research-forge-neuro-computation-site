# Beyond the Smoothness-Recall Paradox: Dual-Regime Composable NTK Memory for Long-Context Transformers

- Paper: [2612.37426](https://arxiv.org/abs/2612.37426v1)
- Authors: Xiaoyu Li, Chiwun Yang, Penghao Jiang, Zheng Gao, Jiaojiao Jiang
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #45 · Score: 0.3150
- Topics: EEG/fMRI Analysis, Connectomics

## Abstract

Compressing long prefix key-value (KV) caches into compact parametric operators promises $O(1)$-memory inference, as recently formulated by NTK-Attention (Liang et al., 2025). However, scaling static Neural Tangent Kernel (NTK) prefix operators to factual retrieval and multi-hop reasoning exposes a fundamental Smoothness---Recall Paradox: a rank-$D_{\mathrm{eff}}$ static operator achieves $1 - O(1/M)$ output cosine similarity on diffuse queries as prefix length $M$ grows, yet incurs an irreducible $Ω((1 - D_{\mathrm{eff}}/M)\mathrm{Var}(V))$ mean-squared error on sharp verbatim lookup, collapsing passkey recall to 0%. Further, under Rotary Position Embeddings (RoPE), token pooling fails to commute with $SO(2)^{d/2}$ rotations, inducing query-position covariate shift and high-frequency Dirichlet kernel cancellation across pooled keys. We resolve these pathologies by deriving Duo-NTK, a training-free, closed-form dual-regime composable memory over the exact partitioned Log-Sum-Exp (LSE) monoid that admits six major KV compression paradigms as boundary degenerations. Minimizing post-prefix reconstruction risk under a fixed memory budget bifurcates heads by spectral concentration: diffuse streaming heads (~65% of KV heads) compile into zero-KV-slot Cholesky NTK operators with closed-form holdout Wiener shrinkage at post-prefix Target-RoPE positions, freeing budget to concentrate un-averaged ridge-leverage span anchors with Top-$k$ chunk LSE routing onto sparse retrieval heads (~35%). We prove a chunk-count-independent partitioned error bound and closed-form Wiener optimality. Across Qwen2.5 (1.5B, 7B) and Llama-3.1-8B on LongBench and RULER (4K--16K) against 12 baselines (2023--2026), Duo-NTK (8.0x) ranks first on LongBench across both 7B/8B models (32.45 and 34.99) and reaches 75%--90% 16K RULER recall on Llama-3.1-8B at 3.6x--9.0x fewer active decode slots.

## Summary (pipeline, original wording)

- **Problem:** However, scaling static Neural Tangent Kernel (NTK) prefix operators to factual retrieval and multi-hop reasoning exposes a fundamental Smoothness---Recall Paradox: a rank-$D_{\mathrm{eff}}$ static operator achieves $1 - O(1/M)$ output cosine similarity on diffuse queries as prefix length $M$ grows, yet incurs an irreducible $Ω((1 - D_{\mathrm{eff}}/M)\mathrm{Var}(V))$ mean-squared error on sharp verbatim lookup, collapsing passkey recall to 0%.
- **Method:** However, scaling static Neural Tangent Kernel (NTK) prefix operators to factual retrieval and multi-hop reasoning exposes a fundamental Smoothness---Recall Paradox: a rank-$D_{\mathrm{eff}}$ static operator achieves $1 - O(1/M)$ output cosine similarity on diffuse queries as prefix length $M$ grows, yet incurs an irreducible $Ω((1 - D_{\mathrm{eff}}/M)\mathrm{Var}(V))$ mean-squared error on sharp verbatim lookup, collapsing passkey recall to 0%.
- **Key result:** Compressing long prefix key-value (KV) caches into compact parametric operators promises $O(1)$-memory inference, as recently formulated by NTK-Attention (Liang et al., 2025).
- **Claimed novelty:** Across Qwen2.5 (1.5B, 7B) and Llama-3.1-8B on LongBench and RULER (4K--16K) against 12 baselines (2023--2026), Duo-NTK (8.0x) ranks first on LongBench across both 7B/8B models (32.45 and 34.99) and reaches 75%--90% 16K RULER recall on Llama-3.1-8B at 3.6x--9.0x fewer active decode slots.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, scaling static Neural Tangent Kernel (NTK) prefix operators to factual retrieval and multi-hop reasoning exposes a fundamental Smoothness---Recall Paradox: a rank-$D_{\mathrm{eff}}$ static operator achieves $1 - O(1/M)$ output cosine similarity on diffuse queries as prefix length $M$ grows, yet incurs an irreducible $Ω((1 - D_{\mathrm{eff}}/M)\mathrm{Var}(V))$ mean-squared error on sharp verbatim lookup, collapsing passkey recall to 0%.; Further, under Rotary Position Embeddings (RoPE), token pooling fails to commute with $SO(2)^{d/2}$ rotations, inducing query-position covariate shift and high-frequency Dirichlet kernel cancellation across pooled keys.
- **Datasets:** MATH
- **Equations (LaTeX):** $O(1)$; $D_{\mathrm{eff}}$; $1 - O(1/M)$
- **Source:** https://arxiv.org/abs/2612.37426v1
- **Key numbers:**
  - 2025 reported value — Compressing long prefix key-value (KV) caches into compact parametric operators promises $O(1)$-memory inference, as recently formulated by NTK-Attention (Liang et al., 2025). (source: https://arxiv.org/abs/2612.37426v1)
  - 0 reported value (%) — However, scaling static Neural Tangent Kernel (NTK) prefix operators to factual retrieval and multi-hop reasoning exposes a fundamental Smoothness---Recall Paradox: a rank-$D_{\mathrm{eff}}$ static op (source: https://arxiv.org/abs/2612.37426v1)
  - 65 reported value (%) — Minimizing post-prefix reconstruction risk under a fixed memory budget bifurcates heads by spectral concentration: diffuse streaming heads (~65% of KV heads) compile into zero-KV-slot Cholesky NTK ope (source: https://arxiv.org/abs/2612.37426v1)
  - 35 reported value (%) — Minimizing post-prefix reconstruction risk under a fixed memory budget bifurcates heads by spectral concentration: diffuse streaming heads (~65% of KV heads) compile into zero-KV-slot Cholesky NTK ope (source: https://arxiv.org/abs/2612.37426v1)
  - 1.5 reported value (B) — Across Qwen2.5 (1.5B, 7B) and Llama-3.1-8B on LongBench and RULER (4K--16K) against 12 baselines (2023--2026), Duo-NTK (8.0x) ranks first on LongBench across both 7B/8B models (32.45 and 34.99) and re (source: https://arxiv.org/abs/2612.37426v1)
  - 7 reported value (B) — Across Qwen2.5 (1.5B, 7B) and Llama-3.1-8B on LongBench and RULER (4K--16K) against 12 baselines (2023--2026), Duo-NTK (8.0x) ranks first on LongBench across both 7B/8B models (32.45 and 34.99) and re (source: https://arxiv.org/abs/2612.37426v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Compressing long prefix key-value (KV) caches into compact parametric operators promises $O(1)$-memory inference, as recently formulated by NTK-Attention (Liang et al., 2025).; We resolve these pathologies by deriving Duo-NTK, a training-free, closed-form dual-regime composable memory over the exact partitioned Log-Sum-Exp (LSE) monoid that admits six major KV compression paradigms as boundary ; Minimizing post-prefix reconstruction risk under a fixed memory budget bifurcates heads by spectral concentration: diffuse streaming heads (~65% of KV heads) compile into zero-KV-slot Cholesky NTK operators with closed-f; We prove a chunk-count-independent partitioned error bound and closed-form Wiener optimality.; Across Qwen2.5 (1.5B, 7B) and Llama-3.1-8B on LongBench and RULER (4K--16K) against 12 baselines (2023--2026), Duo-NTK (8.0x) ranks first on LongBench across both 7B/8B models (32.45 and 34.99) and reaches 75%--90% 16K R
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
