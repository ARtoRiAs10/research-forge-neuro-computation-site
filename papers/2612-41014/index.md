# Which Repairs Would Have Failed? Partial Identification of Watermark Effects in Coding Agents

- Paper: [2612.41014](https://arxiv.org/abs/2612.41014v1)
- Authors: Xiaoyu Li, Penghao Jiang, Bokang Zeng, Zheng Gao, Zhicheng Bao, Jiaojiao Jiang
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #32 · Score: 0.3699
- Topics: Neural Coding

## Abstract

A watermark is a signal embedded in a record to help verify its origin or integrity. A file read inserted to mark a coding agent's log also changes what the agent sees. Which successful repairs would have failed after the read? We show that two ways of pairing runs can preserve both policies and the joint law of test outcomes, yet assign losses to complementary sets of successful histories. Under squared loss, Bayes risk for prediction from both runs is nonincreasing in history length, whereas minimax regret for attribution from the baseline alone is nondecreasing. We compute sharp bounds on failure risk by bicausal optimal transport for 612 pairs of six-step review policies on 34 selected SWE-bench Verified issues. We fix each pair's outcome table at its value under shared random draws. Histories whose failure risk can lie on either side of the pair's mean account for 22.45% of baseline success probability. Requiring a margin of five percentage points on both sides reduces this share to 1.48%.

## Summary (pipeline, original wording)

- **Problem:** A watermark is a signal embedded in a record to help verify its origin or integrity.
- **Method:** We show that two ways of pairing runs can preserve both policies and the joint law of test outcomes, yet assign losses to complementary sets of successful histories.
- **Key result:** We compute sharp bounds on failure risk by bicausal optimal transport for 612 pairs of six-step review policies on 34 selected SWE-bench Verified issues.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Which successful repairs would have failed after the read?; We compute sharp bounds on failure risk by bicausal optimal transport for 612 pairs of six-step review policies on 34 selected SWE-bench Verified issues.; Histories whose failure risk can lie on either side of the pair's mean account for 22.45% of baseline success probability.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.41014v1
- **Key numbers:**
  - 612 reported value — We compute sharp bounds on failure risk by bicausal optimal transport for 612 pairs of six-step review policies on 34 selected SWE-bench Verified issues. (source: https://arxiv.org/abs/2612.41014v1)
  - 34 reported value — We compute sharp bounds on failure risk by bicausal optimal transport for 612 pairs of six-step review policies on 34 selected SWE-bench Verified issues. (source: https://arxiv.org/abs/2612.41014v1)
  - 22.45 reported value (%) — Histories whose failure risk can lie on either side of the pair's mean account for 22.45% of baseline success probability. (source: https://arxiv.org/abs/2612.41014v1)
  - 1.48 reported value (%) — Requiring a margin of five percentage points on both sides reduces this share to 1.48%. (source: https://arxiv.org/abs/2612.41014v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We show that two ways of pairing runs can preserve both policies and the joint law of test outcomes, yet assign losses to complementary sets of successful histories.; We compute sharp bounds on failure risk by bicausal optimal transport for 612 pairs of six-step review policies on 34 selected SWE-bench Verified issues.; We fix each pair's outcome table at its value under shared random draws.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
