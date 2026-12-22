# Protein Complex Jigsaw: exact counting and evidence-based weighting of protein complex assembly pathways

- Paper: [10-64898-2026-12-14-773791](https://www.biorxiv.org/content/10.64898/2026.12.14.773791v1)
- Authors: Lio, P.
- Published: 2026-12-19 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #14 · Score: 0.3738
- Topics: Computational Neuroscience Models

## Abstract

Protein complexes can assemble by alternative pathways, and the evidence about the order conflicts. Results: Protein Complex Jigsaw (PCJ) separates what the evidence allows from what a weighting makes likely. From a table of interfaces, dependencies and competitions, one command counts the allowed pathways exactly, without listing them, and gives each intermediate's probability under the chosen weights. It identifies constraints that block a proposed intermediate, the interfaces every allowed pathway requires, and the smallest number of pathways that together explain the observed intermediates. We prove that interface scores read at each step leave all assembly trees equally likely without a loop. Exact answers test two new GFlowNets: PCJ-GFN, which mirrors the recursion, and PCJ-WLGFN, which reads fixed Weisfeiler--Lehman features with no learned encoder. Both approximate the exact split probabilities of a 16-chain complex (mean total variation below 0.04). The tests cover real and synthetic complexes against exact answers, and a designed complex is read like an observed one, placing PCJ in a design pipeline. PCJ traces each conclusion to its evidence, recomputes it when a piece is removed, and reports how far it rests on predicted interfaces. It tests descriptors beyond size as hypotheses about assembly order. Availability and implementation: Software, models, examples and tests are at https://github.com/219plgit/protein-complex-jigsaw/tree/v6.0 (MIT licence).

## Summary (pipeline, original wording)

- **Problem:** Protein complexes can assemble by alternative pathways, and the evidence about the order conflicts.
- **Method:** Results: Protein Complex Jigsaw (PCJ) separates what the evidence allows from what a weighting makes likely.
- **Key result:** Both approximate the exact split probabilities of a 16-chain complex (mean total variation below 0.04).
- **Claimed novelty:** Exact answers test two new GFlowNets: PCJ-GFN, which mirrors the recursion, and PCJ-WLGFN, which reads fixed Weisfeiler--Lehman features with no learned encoder.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://www.biorxiv.org/content/10.64898/2026.12.14.773791v1
- **Key numbers:**
  - 16 reported value — Both approximate the exact split probabilities of a 16-chain complex (mean total variation below 0.04). (source: https://www.biorxiv.org/content/10.64898/2026.12.14.773791v1)
  - 0.04 reported value — Both approximate the exact split probabilities of a 16-chain complex (mean total variation below 0.04). (source: https://www.biorxiv.org/content/10.64898/2026.12.14.773791v1)
  - 219 reported value — Availability and implementation: Software, models, examples and tests are at https://github.com/219plgit/protein-complex-jigsaw/tree/v6.0 (MIT licence). (source: https://www.biorxiv.org/content/10.64898/2026.12.14.773791v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: design
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Protein complexes can assemble by alternative pathways, and the evidence about the order conflicts.; We prove that interface scores read at each step leave all assembly trees equally likely without a loop.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
