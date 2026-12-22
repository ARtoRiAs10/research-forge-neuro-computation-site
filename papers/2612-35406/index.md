# Judging the Thinking Pattern Enables Self-Distillation on Hard Reasoning Tasks

- Paper: [2612.35406](https://arxiv.org/abs/2612.35406v1)
- Authors: Jingwu Tang, Xingzhi Guo, Chen Henry Wu, Zhiwei Steven Wu, Fei Fang, Joo-Kyung Kim
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #30 · Score: 0.3104
- Topics: Learning Rules

## Abstract

Self-distillation has emerged as a strong alternative to reinforcement learning with verifiable rewards (RLVR). A self-teacher with privileged information (e.g., a reference solution) provides dense token-level supervision on hard problems where RLVR rarely receives positive reward. In practice, however, on-policy self-distillation (on-policy SD) often fails on long chain-of-thought tasks such as mathematical reasoning. Privileged information induces a distribution gap -- the teacher reasons very differently than the student, causing the student's reasoning to collapse. Prior methods constrain the teacher with token-level similarity rewards, which are easily reward-hacked and fail to semantically preserve thinking patterns of the student. To address this challenge, we introduce Jupiter, where we use the frozen base model as a judge to reward traces that reason faithfully and match the student's own thinking pattern. Jupiter teachers produce traces that reliably improve the student's reasoning performance without reasoning collapse. On hard reasoning problems where RLVR receives little reward signal (e.g., problems the model cannot get correct in 64 attempts), students trained from Jupiter surpass GRPO, whereas on-policy SD and existing pedagogical-teacher methods cause reasoning collapse. Notably, we find that once the self-teacher is trained in the right way, on-policy SD is not required to learn from this teacher -- supervised fine-tuning (SFT) on teacher traces becomes a strong default. Furthermore, on-policy distillation from the SFT student back into the original model mitigates the slight distribution shift SFT introduces and can outperform SFT alone on out-of-distribution benchmarks, including hard problems from a domain it was not trained on.

## Summary (pipeline, original wording)

- **Problem:** A self-teacher with privileged information (e.g., a reference solution) provides dense token-level supervision on hard problems where RLVR rarely receives positive reward.
- **Method:** To address this challenge, we introduce Jupiter, where we use the frozen base model as a judge to reward traces that reason faithfully and match the student's own thinking pattern.
- **Key result:** Jupiter teachers produce traces that reliably improve the student's reasoning performance without reasoning collapse.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** In practice, however, on-policy self-distillation (on-policy SD) often fails on long chain-of-thought tasks such as mathematical reasoning.; Prior methods constrain the teacher with token-level similarity rewards, which are easily reward-hacked and fail to semantically preserve thinking patterns of the student.
- **Datasets:** MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35406v1
- **Key numbers:**
  - 64 reported value — On hard reasoning problems where RLVR receives little reward signal (e.g., problems the model cannot get correct in 64 attempts), students trained from Jupiter surpass GRPO, whereas on-policy SD and e (source: https://arxiv.org/abs/2612.35406v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: To address this challenge, we introduce Jupiter, where we use the frozen base model as a judge to reward traces that reason faithfully and match the student's own thinking pattern.; Notably, we find that once the self-teacher is trained in the right way, on-policy SD is not required to learn from this teacher -- supervised fine-tuning (SFT) on teacher traces becomes a strong default.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
