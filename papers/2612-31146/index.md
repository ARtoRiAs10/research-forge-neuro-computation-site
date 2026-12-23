# FlashTransducer: Memory-Efficient RNN-T with IO Awareness

- Paper: [2612.31146](https://arxiv.org/abs/2612.31146v1)
- Authors: Matthew Zhang, Conor Williams
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #41 · Score: 0.3182
- Topics: EEG/fMRI Analysis

## Abstract

Transducer models are ubiquitous in streaming and low-latency automatic speech recognition (ASR), but are notoriously memory-hungry. Their joint network materialises hidden activations and vocabulary logits at every cell of the $T \times U$ alignment lattice, requiring $\mathcal{O}(BTU(V+H))$ memory, which reaches tens of gigabytes at typical scales. Several operations on these logits, such as the LogSumExp and the logit gradient, are also memory-bandwidth-bound. We introduce FlashTransducer, a family of exact, IO-aware fused kernels for the RNN-T joint network and logit normalisation, which exploit the fact that the loss's dynamic program consumes only three scalars per lattice cell. The deep-fused variant computes the joint network, LogSumExp and logit selection in a single kernel, reducing joint memory to $\mathcal{O}(BTU)$ at the cost of 33% more GEMM FLOPs from backward recomputation. The shallow-fused variant fuses only the memory-bound operations into the adjacent GEMMs, adding no FLOPs and negligible atomic traffic; its joint network and loss are up to 18% faster than NVIDIA Apex. Combined with memory-aware batch splitting, which decouples joint memory from batch size, shallow-fused matches full-batch Apex training throughput with 33-48% less memory.

## Summary (pipeline, original wording)

- **Problem:** Transducer models are ubiquitous in streaming and low-latency automatic speech recognition (ASR), but are notoriously memory-hungry.
- **Method:** We introduce FlashTransducer, a family of exact, IO-aware fused kernels for the RNN-T joint network and logit normalisation, which exploit the fact that the loss's dynamic program consumes only three scalars per lattice cell.
- **Key result:** The deep-fused variant computes the joint network, LogSumExp and logit selection in a single kernel, reducing joint memory to $\mathcal{O}(BTU)$ at the cost of 33% more GEMM FLOPs from backward recomputation.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $T \times U$; $\mathcal{O}(BTU(V+H))$; $\mathcal{O}(BTU)$
- **Source:** https://arxiv.org/abs/2612.31146v1
- **Key numbers:**
  - 33 reported value (%) — The deep-fused variant computes the joint network, LogSumExp and logit selection in a single kernel, reducing joint memory to $\mathcal{O}(BTU)$ at the cost of 33% more GEMM FLOPs from backward recomp (source: https://arxiv.org/abs/2612.31146v1)
  - 18 reported value (%) — The shallow-fused variant fuses only the memory-bound operations into the adjacent GEMMs, adding no FLOPs and negligible atomic traffic; its joint network and loss are up to 18% faster than NVIDIA Ape (source: https://arxiv.org/abs/2612.31146v1)
  - 33 reported value — Combined with memory-aware batch splitting, which decouples joint memory from batch size, shallow-fused matches full-batch Apex training throughput with 33-48% less memory. (source: https://arxiv.org/abs/2612.31146v1)
  - 48 reported value (%) — Combined with memory-aware batch splitting, which decouples joint memory from batch size, shallow-fused matches full-batch Apex training throughput with 33-48% less memory. (source: https://arxiv.org/abs/2612.31146v1)

## Buildability

- Method family: eeg_decoding
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (eeg_decoding)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (eeg_decoding); +1: practical cues: efficient, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce FlashTransducer, a family of exact, IO-aware fused kernels for the RNN-T joint network and logit normalisation, which exploit the fact that the loss's dynamic program consumes only three scalars per lattice 
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template eeg_decoding
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
