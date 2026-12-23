# When Does Blocking a Copy Repair Code in Masked Diffusion Language Models?

- Paper: [2612.37294](https://arxiv.org/abs/2612.37294v1)
- Authors: Chang Wu, Junfeng Wu, Hengrong Han, Rui Zhang
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #40 · Score: 0.3185
- Topics: Neuromorphic Hardware

## Abstract

A masked diffusion model can confidently restore its own bug after remasking. When does blocking that copy repair code, and when do local edits repay a shorter retry? Choosing positions before penalizing copies gives an exact switch threshold at commitment and tight bounds of $k+1$ parallel or $2^k$ sequential trajectories for $k$ sites ($2T$ when penalty coupling shifts one target's priority over $T$ rounds). The parallel bound yields a tuning-free, one-pass two-site fallback evaluated through extraction, public (Base), and augmented (Strict) tests on MBPP and HumanEval across LLaDA, Dream, and Dream-Coder (seven to eight billion parameters). At known sites, 203 of 204 Strict gains come from Strict-passing patches (15 problems), and margins separate problems rather than masks within a problem. At original widths, our 32-call fallback beats full retries by +3.24 pp on instruction models and +4.87 pp on Dream-Coder, with no clear shift when doubling steps. Under compact retries, non-diagnostic gains span 4 problems with zero reranking headroom, and confidence remasking helps Dream-Coder mainly on empty edit lists. Auditing learned remasking (RemeDi) shows copy inertia persists after training (0.10%-0.14% flip rates), pointing DLM repair toward breaking copy lock-in and expanding candidate coverage.

## Summary (pipeline, original wording)

- **Problem:** At known sites, 203 of 204 Strict gains come from Strict-passing patches (15 problems), and margins separate problems rather than masks within a problem.
- **Method:** When does blocking that copy repair code, and when do local edits repay a shorter retry?
- **Key result:** Choosing positions before penalizing copies gives an exact switch threshold at commitment and tight bounds of $k+1$ parallel or $2^k$ sequential trajectories for $k$ sites ($2T$ when penalty coupling shifts one target's priority over $T$ rounds).
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** HumanEval, MBPP
- **Equations (LaTeX):** $k+1$; $2^k$; $sites ($
- **Source:** https://arxiv.org/abs/2612.37294v1
- **Key numbers:**
  - 203 reported value — At known sites, 203 of 204 Strict gains come from Strict-passing patches (15 problems), and margins separate problems rather than masks within a problem. (source: https://arxiv.org/abs/2612.37294v1)
  - 204 reported value — At known sites, 203 of 204 Strict gains come from Strict-passing patches (15 problems), and margins separate problems rather than masks within a problem. (source: https://arxiv.org/abs/2612.37294v1)
  - 15 reported value — At known sites, 203 of 204 Strict gains come from Strict-passing patches (15 problems), and margins separate problems rather than masks within a problem. (source: https://arxiv.org/abs/2612.37294v1)
  - 32 reported value — At original widths, our 32-call fallback beats full retries by +3.24 pp on instruction models and +4.87 pp on Dream-Coder, with no clear shift when doubling steps. (source: https://arxiv.org/abs/2612.37294v1)
  - 3.24 reported value — At original widths, our 32-call fallback beats full retries by +3.24 pp on instruction models and +4.87 pp on Dream-Coder, with no clear shift when doubling steps. (source: https://arxiv.org/abs/2612.37294v1)
  - 4.87 reported value — At original widths, our 32-call fallback beats full retries by +3.24 pp on instruction models and +4.87 pp on Dream-Coder, with no clear shift when doubling steps. (source: https://arxiv.org/abs/2612.37294v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: diagnostic
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: At original widths, our 32-call fallback beats full retries by +3.24 pp on instruction models and +4.87 pp on Dream-Coder, with no clear shift when doubling steps.
- Inputs: paper abstract and metadata; dataset: HumanEval; dataset: MBPP
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
