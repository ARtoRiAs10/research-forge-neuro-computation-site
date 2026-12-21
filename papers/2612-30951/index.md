# 3-Colorability of Graphs of Diameter 2 in Quasi-Polynomial Time via PAC List Learning

- Paper: [2612.30951](https://arxiv.org/abs/2612.30951v1)
- Authors: Julian Albert, Christoph Brause, Maximilian Krone, Dominik Scheder
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #33 · Score: 0.2776
- Topics: Connectomics

## Abstract

We present a deterministic quasipolynomial-time algorithm for 3-coloring graphs of diameter 2. Previously, the best known running time was $2^{O(n^{1/3} \log^2 n)}$ (Dębski, Piecyk, and Rzążewski). We first show that for any diameter-2 graph, the set of proper 3-colorings has VC dimension at most $\log(n+1)$. This implies that proper 3-colorings are PAC list learnable (Charikar and Pabbaraju); from this one can build a sample compression scheme and brute-force over all compressed representations. Each reconstructed hypothesis gives a list of two colors for each vertex; the problem thus restricted can be solved by a reduction to 2-SAT. We show how to implement the PAC list learner and the reconstruction algorithm efficiently even though the set of proper 3-colorings is unknown: it suffices to give the learner a set $H$ of precolorings defined on the sample points and the query that (1) contains all restrictions of proper 3-colorings and (2) also has small VC dimension.

## Summary (pipeline, original wording)

- **Problem:** Each reconstructed hypothesis gives a list of two colors for each vertex; the problem thus restricted can be solved by a reduction to 2-SAT.
- **Method:** We present a deterministic quasipolynomial-time algorithm for 3-coloring graphs of diameter 2.
- **Key result:** We present a deterministic quasipolynomial-time algorithm for 3-coloring graphs of diameter 2.
- **Claimed novelty:** We first show that for any diameter-2 graph, the set of proper 3-colorings has VC dimension at most $\log(n+1)$.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $2^{O(n^{1/3} \log^2 n)}$; $\log(n+1)$
- **Source:** https://arxiv.org/abs/2612.30951v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present a deterministic quasipolynomial-time algorithm for 3-coloring graphs of diameter 2.; We first show that for any diameter-2 graph, the set of proper 3-colorings has VC dimension at most $\log(n+1)$.; Each reconstructed hypothesis gives a list of two colors for each vertex; the problem thus restricted can be solved by a reduction to 2-SAT.; We show how to implement the PAC list learner and the reconstruction algorithm efficiently even though the set of proper 3-colorings is unknown: it suffices to give the learner a set $H$ of precolorings defined on the sa
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
