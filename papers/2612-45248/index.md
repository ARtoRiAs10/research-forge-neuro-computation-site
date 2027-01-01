# Efficient Agnostic Learning of DNFs with Queries

- Paper: [2612.45248](https://arxiv.org/abs/2612.45248v1)
- Authors: Alexandru Gheorghiu
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #11 · Score: 0.4111
- Topics: EEG/fMRI Analysis

## Abstract

We consider the task of agnostically learning $s$-term DNFs with membership queries up to error $\varepsilon > 0.$ Our main result is an algorithm that runs in time $n^{O(\log n / \log\log n)}$ when $s=n$ and $\varepsilon = 1/n$. This improves over the prior best result of $n^{O(\log n \log\log n)}$ in the same regime, as well as over the $n^{O(\log n)}$ runtime one would get from using the Fourier approximation of Mansour's conjecture. In fact, we observe that certain DNFs require $n^{Ω(\log n)}$ parities in any global Fourier approximation, so that even listing the parities would take longer than our algorithm. Furthermore, for constant or even inverse-polylogarithmic error, our algorithm runs in polynomial time, partially resolving the question posed by Gopalan, Kalai and Klivans (COLT 2008) on the existence of efficient agnostic learners for DNFs. Our main idea is that instead of searching for a global approximation to a DNF, we approximate it on different random restrictions separately and then combine these approximations to make predictions on the entire Boolean cube. To do so, we partition the variables into blocks and sample a collection of assignments to each block. The Cartesian product of these collections forms what we call a Cartesian grid, which is then used to make predictions. By bounding the loss in correlation with a fixed DNF one block at a time, we show that the final predictor's error is at most $\varepsilon$ above that of the best $s$-term DNF. We also use this approach to construct faster agnostic learning algorithms for $\mathsf{AC^0}$ circuits.

## Summary (pipeline, original wording)

- **Problem:** We consider the task of agnostically learning $s$-term DNFs with membership queries up to error $\varepsilon > 0.$ Our main result is an algorithm that runs in time $n^{O(\log n / \log\log n)}$ when $s=n$ and $\varepsilon = 1/n$.
- **Method:** By bounding the loss in correlation with a fixed DNF one block at a time, we show that the final predictor's error is at most $\varepsilon$ above that of the best $s$-term DNF.
- **Key result:** We consider the task of agnostically learning $s$-term DNFs with membership queries up to error $\varepsilon > 0.$ Our main result is an algorithm that runs in time $n^{O(\log n / \log\log n)}$ when $s=n$ and $\varepsilon = 1/n$.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** We consider the task of agnostically learning $s$-term DNFs with membership queries up to error $\varepsilon > 0.$ Our main result is an algorithm that runs in time $n^{O(\log n / \log\log n)}$ when $s=n$ and $\varepsilon = 1/n$.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $-term DNFs with membership queries up to error$; $Our main result is an algorithm that runs in time$; $when$
- **Source:** https://arxiv.org/abs/2612.45248v1
- **Key numbers:**
  - 2008 reported value — Furthermore, for constant or even inverse-polylogarithmic error, our algorithm runs in polynomial time, partially resolving the question posed by Gopalan, Kalai and Klivans (COLT 2008) on the existenc (source: https://arxiv.org/abs/2612.45248v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: efficient, fast, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We consider the task of agnostically learning $s$-term DNFs with membership queries up to error $\varepsilon > 0.$ Our main result is an algorithm that runs in time $n^{O(\log n / \log\log n)}$ when $s=n$ and $\varepsilo; In fact, we observe that certain DNFs require $n^{Ω(\log n)}$ parities in any global Fourier approximation, so that even listing the parities would take longer than our algorithm.; Furthermore, for constant or even inverse-polylogarithmic error, our algorithm runs in polynomial time, partially resolving the question posed by Gopalan, Kalai and Klivans (COLT 2008) on the existence of efficient agnos; Our main idea is that instead of searching for a global approximation to a DNF, we approximate it on different random restrictions separately and then combine these approximations to make predictions on the entire Boolea; To do so, we partition the variables into blocks and sample a collection of assignments to each block.; The Cartesian product of these collections forms what we call a Cartesian grid, which is then used to make predictions.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
