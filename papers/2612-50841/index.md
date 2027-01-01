# From Calendar Dates to Holiday Phases: A Transformer With Hierarchical Event Memory for Multi-Store Sales Forecasting

- Paper: [2612.50841](https://arxiv.org/abs/2612.50841v1)
- Authors: Zhenkun Zhou, Zhanhong Wu, Baiying Li, Jun Zhang
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Multi-store retail demand forecasting degrades sharply during moving lunar holidays and statutory adjusted workdays, when demand surges shift across the solar calendar from year to year and vary widely in amplitude across stores. Global deep forecasting models typically rely on fixed lookback windows and contemporaneous calendar indicators, leaving them unable to align cross-year event phases or selectively combine historical trajectories across store hierarchies. We propose the Transformer With Hierarchical Event Memory (THEM), an interpretable probabilistic multi-horizon forecasting architecture that embeds a causal four-level event-phase memory directly into temporal self-attention. THEM uses multi-scale depthwise convolutions to absorb small calendar-shift offsets, coverage-masked cross-attention to weight retrieved store and peer trajectories, and decomposed residual calibration to generate non-crossing predictive quantiles. Evaluated on a multi-year panel of 3,971 Chinese retail stores against statistical regressions, gradient-boosted trees, and modern deep forecasting architectures, THEM substantially improves point, probabilistic, and inventory-aligned accuracy during moving holidays while maintaining equivalent accuracy on ordinary days.

## Summary (pipeline, original wording)

_No summary generated._
