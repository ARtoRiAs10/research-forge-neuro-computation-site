# Toner: Improving Muon and AdamW with Input Geometry

- Paper: [2612.47176](https://arxiv.org/abs/2612.47176v1)
- Authors: Mohamad Amin Mohamadi, Kaiyue Wen, Tianhao Wang, Zhiyuan Li
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #40 · Score: 0.3747
- Topics: EEG/fMRI Analysis

## Abstract

In transformers, layer inputs are strongly anisotropic: they have much larger components along a few directions than along the rest. Yet standard pretraining optimizers such as Muon and AdamW do not explicitly account for this input geometry. We introduce Toner, a lightweight preconditioning rule that uses each layer's running input second moment to construct updates in transformed coordinates where layer inputs are better conditioned and map them back to the original weights. Applied to Muon (MuonT), this places inverse powers of the input second moment before and after orthogonalization, paired with weight decay shaped by the outer factor. Although the coordinate derivation uses equal exponents on both sides, the inner and outer factors play distinct roles: the inner factor primarily reorients the update, while the outer factor rescales output changes along each input direction. Decoupling the two exponents to use stronger inner than outer preconditioning works markedly better in practice. The same preconditioning rule extends to AdamW (AdamT) with equal exponents. Across Marin and modded-nanoGPT pretraining, MuonT (up to 1.2B parameters) and AdamT (up to 520M) match or improve on their base optimizers, with larger gains at larger batch sizes. At 1.2B, MuonT saves an estimated 13.0% of tokens at a 4M-token batch while adding under 2% to training time, and 22.5% at an 8M-token batch; at 130M, it beats Muon using one-third fewer updates at the same token budget.

## Summary (pipeline, original wording)

- **Problem:** In transformers, layer inputs are strongly anisotropic: they have much larger components along a few directions than along the rest.
- **Method:** We introduce Toner, a lightweight preconditioning rule that uses each layer's running input second moment to construct updates in transformed coordinates where layer inputs are better conditioned and map them back to the original weights.
- **Key result:** Across Marin and modded-nanoGPT pretraining, MuonT (up to 1.2B parameters) and AdamT (up to 520M) match or improve on their base optimizers, with larger gains at larger batch sizes.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.47176v1
- **Key numbers:**
  - 1.2 reported value (B) — Across Marin and modded-nanoGPT pretraining, MuonT (up to 1.2B parameters) and AdamT (up to 520M) match or improve on their base optimizers, with larger gains at larger batch sizes. (source: https://arxiv.org/abs/2612.47176v1)
  - 520 reported value (M) — Across Marin and modded-nanoGPT pretraining, MuonT (up to 1.2B parameters) and AdamT (up to 520M) match or improve on their base optimizers, with larger gains at larger batch sizes. (source: https://arxiv.org/abs/2612.47176v1)
  - 1.2 reported value (B) — At 1.2B, MuonT saves an estimated 13.0% of tokens at a 4M-token batch while adding under 2% to training time, and 22.5% at an 8M-token batch; at 130M, it beats Muon using one-third fewer updates at th (source: https://arxiv.org/abs/2612.47176v1)
  - 13.0 reported value (%) — At 1.2B, MuonT saves an estimated 13.0% of tokens at a 4M-token batch while adding under 2% to training time, and 22.5% at an 8M-token batch; at 130M, it beats Muon using one-third fewer updates at th (source: https://arxiv.org/abs/2612.47176v1)
  - 4 reported value (M) — At 1.2B, MuonT saves an estimated 13.0% of tokens at a 4M-token batch while adding under 2% to training time, and 22.5% at an 8M-token batch; at 130M, it beats Muon using one-third fewer updates at th (source: https://arxiv.org/abs/2612.47176v1)
  - 2 reported value (%) — At 1.2B, MuonT saves an estimated 13.0% of tokens at a 4M-token batch while adding under 2% to training time, and 22.5% at an 8M-token batch; at 130M, it beats Muon using one-third fewer updates at th (source: https://arxiv.org/abs/2612.47176v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We introduce Toner, a lightweight preconditioning rule that uses each layer's running input second moment to construct updates in transformed coordinates where layer inputs are better conditioned and map them back to the; Applied to Muon (MuonT), this places inverse powers of the input second moment before and after orthogonalization, paired with weight decay shaped by the outer factor.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
