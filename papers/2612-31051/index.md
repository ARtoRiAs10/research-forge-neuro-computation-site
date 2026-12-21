# State-Space, Attention or Hybrid? PRIMA: A Family of Foundation Models for Protein-Protein Interactions

- Paper: [2612.31051](https://arxiv.org/abs/2612.31051v1)
- Authors: Arturo Fiorellini-Bernardis, Sebastien Boyer, Oliver Bent
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #42 · Score: 0.2737
- Topics: Computational Neuroscience Models

## Abstract

Protein-protein interactions (PPIs) govern essential biological processes, yet most protein language models (PLMs) are transformers trained on single sequences. Our goal is to encode the semantics of the interaction: we ask which architectures are best suited to model PPIs, whether the sequence mixer matters, and at what scale it begins to. We present PRIMA, a family of PPI foundation models that differ only in their sequence mixer: bidirectional state-space layers (PRIMA-M), full FlashAttention (PRIMA-A), and a hybrid state-space/attention stack (PRIMA-H). Each is trained at 8M and 150M parameters in two phases: pre-trained on single sequences and post-trained on PPI pairs; PRIMA-H is scaled up to 650M. We evaluate against ESM2, LC-PLM 740M and the PPI specialist MINT 813M, and we build SKEMPI-R to expose homology leakage and recall. At 8M the benchmarks barely separate the mixers. At 150M they separate, and PRIMA-H matches or outperforms models several times larger. On SKEMPI-R it reaches Pearson 0.451, level with LC-PLM (0.453) and ahead of ESM2 650M (0.382) and MINT (0.401). On Gold Standard PPI it matches MINT and PRIMA-M, surpassed only by PRIMA-H 650M. Scaling PRIMA-H to 650M buys a better language model but yields diminishing returns as an interaction model: our analysis points to the extra capacity going mostly into representing each chain rather than the interaction. We believe a different approach is necessary. PRIMA-H needs no positional encoding, proved only for causal models. At 16,384 tokens PRIMA-H 150M encodes a complex in 74ms and 0.8GB against 10.5s and 78GB for MINT, and runs 65,536-token inputs on which MINT runs out of memory on an 80GB GPU; below $\sim$2,000 tokens the state-space stacks hold no speed advantage. PRIMA shows that a mixed state-space/attention stack produces specialist-level PPI representations at a fraction of the size and training budget.

## Summary (pipeline, original wording)

- **Problem:** Protein-protein interactions (PPIs) govern essential biological processes, yet most protein language models (PLMs) are transformers trained on single sequences.
- **Method:** We present PRIMA, a family of PPI foundation models that differ only in their sequence mixer: bidirectional state-space layers (PRIMA-M), full FlashAttention (PRIMA-A), and a hybrid state-space/attention stack (PRIMA-H).
- **Key result:** Each is trained at 8M and 150M parameters in two phases: pre-trained on single sequences and post-trained on PPI pairs; PRIMA-H is scaled up to 650M.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $\sim$
- **Source:** https://arxiv.org/abs/2612.31051v1
- **Key numbers:**
  - 8 reported value (M) — Each is trained at 8M and 150M parameters in two phases: pre-trained on single sequences and post-trained on PPI pairs; PRIMA-H is scaled up to 650M. (source: https://arxiv.org/abs/2612.31051v1)
  - 150 reported value (M) — Each is trained at 8M and 150M parameters in two phases: pre-trained on single sequences and post-trained on PPI pairs; PRIMA-H is scaled up to 650M. (source: https://arxiv.org/abs/2612.31051v1)
  - 650 reported value (M) — Each is trained at 8M and 150M parameters in two phases: pre-trained on single sequences and post-trained on PPI pairs; PRIMA-H is scaled up to 650M. (source: https://arxiv.org/abs/2612.31051v1)
  - 740 reported value (M) — We evaluate against ESM2, LC-PLM 740M and the PPI specialist MINT 813M, and we build SKEMPI-R to expose homology leakage and recall. (source: https://arxiv.org/abs/2612.31051v1)
  - 813 reported value (M) — We evaluate against ESM2, LC-PLM 740M and the PPI specialist MINT 813M, and we build SKEMPI-R to expose homology leakage and recall. (source: https://arxiv.org/abs/2612.31051v1)
  - 8 reported value (M) — At 8M the benchmarks barely separate the mixers. (source: https://arxiv.org/abs/2612.31051v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: benchmark
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Our goal is to encode the semantics of the interaction: we ask which architectures are best suited to model PPIs, whether the sequence mixer matters, and at what scale it begins to.; We present PRIMA, a family of PPI foundation models that differ only in their sequence mixer: bidirectional state-space layers (PRIMA-M), full FlashAttention (PRIMA-A), and a hybrid state-space/attention stack (PRIMA-H).; We evaluate against ESM2, LC-PLM 740M and the PPI specialist MINT 813M, and we build SKEMPI-R to expose homology leakage and recall.; On Gold Standard PPI it matches MINT and PRIMA-M, surpassed only by PRIMA-H 650M.; We believe a different approach is necessary.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
