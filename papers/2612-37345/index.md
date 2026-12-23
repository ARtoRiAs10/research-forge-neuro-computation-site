# Shattering, Stars, and Thresholds

- Paper: [2612.37345](https://arxiv.org/abs/2612.37345v1)
- Authors: Steve Hanneke, Amirreza Shaeiri
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #37 · Score: 0.3268
- Topics: Connectomics

## Abstract

We prove that every finite binary concept class of VC dimension $d$, star number $\mathfrak{s}$, and threshold dimension $\mathfrak{t}$ has at most $(2+\mathfrak{s}+\mathfrak{t})^{O(d)}$ concepts, and that the linear dependence on $d$ in the exponent cannot be improved. These three parameters are tied to PAC, active, and online learning, respectively. On a domain of $m$ points, both $\mathfrak{s}$ and $\mathfrak{t}$ are at most $m$, so we recover the polynomial growth in the Sauer-Shelah-Perles Lemma. However, our bound goes further by extending the lemma to infinite domains and giving improved bounds for classes with more structure. Our bound is equivalent to a Ramsey theorem for bipartite graphs of bounded VC dimension on one side, which sharpens the polynomial bound of Hons (2026). Moreover, by adapting our proof technique, we determine the Erdős-Hajnal exponent of graphs of VC dimension $d$ to be $Θ(1/d)$, improving the lower bounds of Nguyen et al. (2025) and Sun et al. (2026). For these graphs, we also obtain the optimal dependence on the VC dimension in polynomial versions of the theorems of Rödl and Nikiforov, both closely connected to the Erdős-Hajnal conjecture. Finally, our cardinality bound proves a conjecture of Balogh and Bollobás (2005) on unavoidable traces, improving the bound of Anstee and Lu (2014).

## Summary (pipeline, original wording)

- **Problem:** However, our bound goes further by extending the lemma to infinite domains and giving improved bounds for classes with more structure.
- **Method:** These three parameters are tied to PAC, active, and online learning, respectively.
- **Key result:** We prove that every finite binary concept class of VC dimension $d$, star number $\mathfrak{s}$, and threshold dimension $\mathfrak{t}$ has at most $(2+\mathfrak{s}+\mathfrak{t})^{O(d)}$ concepts, and that the linear dependence on $d$ in the exponent cannot be improved.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, our bound goes further by extending the lemma to infinite domains and giving improved bounds for classes with more structure.
- **Datasets:** MATH
- **Equations (LaTeX):** $, star number$; $, and threshold dimension$; $has at most$
- **Source:** https://arxiv.org/abs/2612.37345v1
- **Key numbers:**
  - 2026 reported value — Our bound is equivalent to a Ramsey theorem for bipartite graphs of bounded VC dimension on one side, which sharpens the polynomial bound of Hons (2026). (source: https://arxiv.org/abs/2612.37345v1)
  - 2025 reported value — (2025) and Sun et al. (source: https://arxiv.org/abs/2612.37345v1)
  - 2005 reported value — Finally, our cardinality bound proves a conjecture of Balogh and Bollobás (2005) on unavoidable traces, improving the bound of Anstee and Lu (2014). (source: https://arxiv.org/abs/2612.37345v1)
  - 2014 reported value — Finally, our cardinality bound proves a conjecture of Balogh and Bollobás (2005) on unavoidable traces, improving the bound of Anstee and Lu (2014). (source: https://arxiv.org/abs/2612.37345v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We prove that every finite binary concept class of VC dimension $d$, star number $\mathfrak{s}$, and threshold dimension $\mathfrak{t}$ has at most $(2+\mathfrak{s}+\mathfrak{t})^{O(d)}$ concepts, and that the linear dep; On a domain of $m$ points, both $\mathfrak{s}$ and $\mathfrak{t}$ are at most $m$, so we recover the polynomial growth in the Sauer-Shelah-Perles Lemma.; However, our bound goes further by extending the lemma to infinite domains and giving improved bounds for classes with more structure.; Moreover, by adapting our proof technique, we determine the Erdős-Hajnal exponent of graphs of VC dimension $d$ to be $Θ(1/d)$, improving the lower bounds of Nguyen et al.; For these graphs, we also obtain the optimal dependence on the VC dimension in polynomial versions of the theorems of Rödl and Nikiforov, both closely connected to the Erdős-Hajnal conjecture.; Finally, our cardinality bound proves a conjecture of Balogh and Bollobás (2005) on unavoidable traces, improving the bound of Anstee and Lu (2014).
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
