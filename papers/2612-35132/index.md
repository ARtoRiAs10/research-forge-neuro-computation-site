# Spherical Möbius-Poisson Density Networks: Native Probability-Density Representations, Hyperbolic Group Evolution, and Multi-Sphere Factorization

- Paper: [2612.35132](https://arxiv.org/abs/2612.35132v1)
- Authors: Huazhen Ding, Ben Niu
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #48 · Score: 0.3119
- Topics: Brain-Inspired ML

## Abstract

Standard autoregressive models like Transformers represent hidden states as unbounded Euclidean vectors without concentration semantics, estimating uncertainty via Softmax entropy or external probes. Building on the Möbius group reduction of spherical Kuramoto oscillators, we introduce MobiusPDN, an end-to-end sequence model in a multi-sphere density space without Euclidean residuals or linear heads. Tokens initialize as hyperbolic Poisson kernel densities and evolve inside $(\mathbb{B}^d)^M$, where $a_m\in\mathbb{B}^d$ encodes direction $a_m/\|a_m\|_2$ and concentration $r_m=\|a_m\|_2\in(0,1)$. Each layer forms driving fields from analytic barycenters and concentrations, applies an open-ball-preserving Möbius step with shared $W\in\mathfrak{so}(d)$, and scores prototypes via hyperbolic Poisson log-kernels. Under strict parameter matching ($N_{\mathrm{MobiusPDN}}\le N_{\mathrm{TF}}$), RoPE Transformers stall at the prior plateau on two exact-Bayes tasks (KL 0.796, 1.827; norms 25-400), while multi-sphere MobiusPDN converges on all seeds (best KL 0.020, 0.026; $(S^{31})^4$: 0.026, 0.031). Fixed-radius ablations ($r\equiv 0.50$) solve changepoint tracking ($V=32$) but fail on conflict recall ($V=145$), while contrasting exact Möbius evolution with a faster pullback approximation. Probe-free native radius detects conflict (AUROC 0.857 for $(S^{31})^4$, above entropy 0.761; 0.968 for $(S^{127})^1$, vs. 0.472 for Transformer norms). A 7-point sweep ($S^{127}$ to $S^1$) shows near-100% utilization, fault tolerance under masking, and cross-domain scaling laws. Base models ($W=0$) beat baselines on MAD fuzzy recall (NLL 0.132 vs. 0.416) and TinyStories 0.9M (PPL 18.73 vs. 19.23), while on WikiText-103 (3.36M, 15M tokens) MobiusPDN trails RoPE Transformer (80.90-82.28 vs. 68.57 PPL).

## Summary (pipeline, original wording)

- **Problem:** Standard autoregressive models like Transformers represent hidden states as unbounded Euclidean vectors without concentration semantics, estimating uncertainty via Softmax entropy or external probes.
- **Method:** Building on the Möbius group reduction of spherical Kuramoto oscillators, we introduce MobiusPDN, an end-to-end sequence model in a multi-sphere density space without Euclidean residuals or linear heads.
- **Key result:** Tokens initialize as hyperbolic Poisson kernel densities and evolve inside $(\mathbb{B}^d)^M$, where $a_m\in\mathbb{B}^d$ encodes direction $a_m/\|a_m\|_2$ and concentration $r_m=\|a_m\|_2\in(0,1)$.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Fixed-radius ablations ($r\equiv 0.50$) solve changepoint tracking ($V=32$) but fail on conflict recall ($V=145$), while contrasting exact Möbius evolution with a faster pullback approximation.
- **Datasets:** MATH, WikiText-103
- **Equations (LaTeX):** $(\mathbb{B}^d)^M$; $a_m\in\mathbb{B}^d$; $a_m/\|a_m\|_2$
- **Source:** https://arxiv.org/abs/2612.35132v1
- **Key numbers:**
  - 0.796 reported value — Under strict parameter matching ($N_{\mathrm{MobiusPDN}}\le N_{\mathrm{TF}}$), RoPE Transformers stall at the prior plateau on two exact-Bayes tasks (KL 0.796, 1.827; norms 25-400), while multi-sphere (source: https://arxiv.org/abs/2612.35132v1)
  - 1.827 reported value — Under strict parameter matching ($N_{\mathrm{MobiusPDN}}\le N_{\mathrm{TF}}$), RoPE Transformers stall at the prior plateau on two exact-Bayes tasks (KL 0.796, 1.827; norms 25-400), while multi-sphere (source: https://arxiv.org/abs/2612.35132v1)
  - 25 reported value — Under strict parameter matching ($N_{\mathrm{MobiusPDN}}\le N_{\mathrm{TF}}$), RoPE Transformers stall at the prior plateau on two exact-Bayes tasks (KL 0.796, 1.827; norms 25-400), while multi-sphere (source: https://arxiv.org/abs/2612.35132v1)
  - 400 reported value — Under strict parameter matching ($N_{\mathrm{MobiusPDN}}\le N_{\mathrm{TF}}$), RoPE Transformers stall at the prior plateau on two exact-Bayes tasks (KL 0.796, 1.827; norms 25-400), while multi-sphere (source: https://arxiv.org/abs/2612.35132v1)
  - 0.02 reported value — Under strict parameter matching ($N_{\mathrm{MobiusPDN}}\le N_{\mathrm{TF}}$), RoPE Transformers stall at the prior plateau on two exact-Bayes tasks (KL 0.796, 1.827; norms 25-400), while multi-sphere (source: https://arxiv.org/abs/2612.35132v1)
  - 0.026 reported value — Under strict parameter matching ($N_{\mathrm{MobiusPDN}}\le N_{\mathrm{TF}}$), RoPE Transformers stall at the prior plateau on two exact-Bayes tasks (KL 0.796, 1.827; norms 25-400), while multi-sphere (source: https://arxiv.org/abs/2612.35132v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Building on the Möbius group reduction of spherical Kuramoto oscillators, we introduce MobiusPDN, an end-to-end sequence model in a multi-sphere density space without Euclidean residuals or linear heads.; Each layer forms driving fields from analytic barycenters and concentrations, applies an open-ball-preserving Möbius step with shared $W\in\mathfrak{so}(d)$, and scores prototypes via hyperbolic Poisson log-kernels.
- Inputs: paper abstract and metadata; dataset: MATH; dataset: WikiText-103
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
