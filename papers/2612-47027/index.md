# Orbit: State Tracking with Orthogonal and Triangular State-Space Models

- Paper: [2612.47027](https://arxiv.org/abs/2612.47027v1)
- Authors: Dennis Rochau
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #32 · Score: 0.3815
- Topics: EEG/fMRI Analysis

## Abstract

We study state tracking where tokens name group elements and targets depend on their running product. We prove that some continuous stack of $d$ linear-recurrent layers with given block sizes decides a finite group if and only if it has a subgroup chain of length $d$ whose successive coset actions are quotients of finite groups of orthogonal matrices with these block sizes; uniformly decaying blocks add nothing, and simultaneously triangularizable transitions, such as Mamba-3's commuting ones, leave exactly the solvable groups of derived length at most $d$. For rigid motions the least number of triangular levels of an exact tracker with a write is one for the start seen from the moving frame, two for the world-frame position. Orbit layers have one level of rotation blocks (Orbit-O) or two with a coupling (Orbit-T). Trained without decay, one layer solves $A_5$ and $S_5$ at the least rotation block sizes, and only Orbit-T is accurate on the world-frame position. In 250M- and 500M-parameter language models, Orbit-O with commuting blocks, block-wise decays, gates and Mamba-3's MIMO lift has the lowest test loss, 0.0071 and 0.0018 nats below Mamba-3 MIMO and further below Gated DeltaNet-2. Without the lift, non-commuting blocks give no lower loss.

## Summary (pipeline, original wording)

- **Problem:** We study state tracking where tokens name group elements and targets depend on their running product.
- **Method:** We prove that some continuous stack of $d$ linear-recurrent layers with given block sizes decides a finite group if and only if it has a subgroup chain of length $d$ whose successive coset actions are quotients of finite groups of orthogonal matrices with these block sizes; uniformly decaying blocks add nothing, and simultaneously triangularizable transitions, such as Mamba-3's commuting ones, leave exactly the solvable groups of derived length at most $d$.
- **Key result:** We prove that some continuous stack of $d$ linear-recurrent layers with given block sizes decides a finite group if and only if it has a subgroup chain of length $d$ whose successive coset actions are quotients of finite groups of orthogonal matrices with these block sizes; uniformly decaying blocks add nothing, and simultaneously triangularizable transitions, such as Mamba-3's commuting ones, leave exactly the solvable groups of derived length at most $d$.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $linear-recurrent layers with given block sizes decides a finite group if and only if it has a subgroup chain of length$; $A_5$; $S_5$
- **Source:** https://arxiv.org/abs/2612.47027v1
- **Key numbers:**
  - 250 reported value (M) — In 250M- and 500M-parameter language models, Orbit-O with commuting blocks, block-wise decays, gates and Mamba-3's MIMO lift has the lowest test loss, 0.0071 and 0.0018 nats below Mamba-3 MIMO and fur (source: https://arxiv.org/abs/2612.47027v1)
  - 500 reported value (M) — In 250M- and 500M-parameter language models, Orbit-O with commuting blocks, block-wise decays, gates and Mamba-3's MIMO lift has the lowest test loss, 0.0071 and 0.0018 nats below Mamba-3 MIMO and fur (source: https://arxiv.org/abs/2612.47027v1)
  - 0.0071 reported value — In 250M- and 500M-parameter language models, Orbit-O with commuting blocks, block-wise decays, gates and Mamba-3's MIMO lift has the lowest test loss, 0.0071 and 0.0018 nats below Mamba-3 MIMO and fur (source: https://arxiv.org/abs/2612.47027v1)
  - 0.0018 reported value — In 250M- and 500M-parameter language models, Orbit-O with commuting blocks, block-wise decays, gates and Mamba-3's MIMO lift has the lowest test loss, 0.0071 and 0.0018 nats below Mamba-3 MIMO and fur (source: https://arxiv.org/abs/2612.47027v1)

## Buildability

- Method family: lif_hh_simulator
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We study state tracking where tokens name group elements and targets depend on their running product.; We prove that some continuous stack of $d$ linear-recurrent layers with given block sizes decides a finite group if and only if it has a subgroup chain of length $d$ whose successive coset actions are quotients of finite
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
