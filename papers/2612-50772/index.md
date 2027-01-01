# Robustness from Execution Structure in Learning-Augmented Non-Clairvoyant Scheduling

- Paper: [2612.50772](https://arxiv.org/abs/2612.50772v1)
- Authors: Meiqi Tu, Anbang Liu, Max Z. J. Shen
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Learning-augmented non-clairvoyant scheduling uses machine-learned predictions to reduce completion times, yet prior work analyzes consistency and robustness one algorithm at a time. We shift the analysis to \emph{execution structure}, characterizing the performance guarantees implied directly by observable constraints on service allocation, independently of how predictions are trained or updated. For single-machine total weighted completion time, we introduce the \emph{service envelope}, which bounds each job's weight-normalized service within a factor $β\ge 1$ of the least-served unfinished job. On every weighted instance, we determine the exact minimum and supremum cost over all non-idling executions respecting this envelope, proving a sharp uniform worst-case ratio of $2\sqrtβ$. Holding $β$ fixed, we compare nested floor-boost classes that allow repeated versus single exclusive priority grants per job. Repeated boosts retain the $2\sqrtβ$ ratio, whereas one boost preserves the minimum cost on every instance while strictly lowering the worst-case ratio for all $β>1$. We characterize this improvement exactly, tightening the single-signal algorithm's robustness bound from $1+β$ to an exact ratio asymptotic to $2\sqrtβ$, and show that both class bounds are saturated by causal rules. Experiments on Alibaba PAI and Google Borg traces confirm that the envelope shields against misaligned ML forecasts while separating worst-case structural guarantees from average-case cost.

## Summary (pipeline, original wording)

_No summary generated._
