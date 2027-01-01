# Loocas: a skillful small looped neural network for global weather forecasting

- Paper: [2612.49145](https://arxiv.org/abs/2612.49145v1)
- Authors: Zhanxiang Hua, Chengqian Ma
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #45 · Score: 0.3706
- Topics: Brain-Computer Interfaces

## Abstract

A numerical weather model forecasts the atmosphere by applying the same equations again and again. Learned transformer weather models have mostly taken another path to skill: they stack more layers, each with its own weights, and have grown to hundreds of millions or billions of parameters. We ask whether a learned model can also gain depth by reuse. In every forecast step, Loocas passes the state of the atmosphere four times through the same few blocks: two Transformer blocks that connect all places on the globe, and two convolutional blocks that refine the fine detail. It predicts 69 variables on a global 1.4° grid with only 9.9 million parameters. In controlled experiments, training the loop with a fixed number of passes gives 3 to 5% lower errors than drawing the number at random. At equal size, the looped model is about 2% more accurate than one without shared weights. Letting the loop also work at full grid resolution lowers the error by a further 6% without additional parameters. One small noise layer, with 0.7% of the parameters, acts in every pass and turns the deterministic forecast into an ensemble. On WeatherBench 2 for 2020, the 50-member ensemble has a lower CRPS than the operational IFS-ENS for 96% of the evaluated variables and lead times from day 1 to 10, and its CRPS is about 5% lower on average. The deterministic forecast has a lower RMSE than IFS-HRES for all of these variables and lead times. For the Atlantic hurricanes of 2020, the ensemble's track errors are 16 to 32% smaller than those of IFS-ENS during the first three days. Loocas lies on the Pareto frontier of size, speed and skill: every model in our comparison that is more accurate is also larger and slower. It computes 50 ten-day forecasts in 23 seconds on one Nvidia A100 GPU, or in 12 seconds with our custom inference engine. Project page: https://zhanxianghua.github.io/loocas/

## Summary (pipeline, original wording)

- **Problem:** A numerical weather model forecasts the atmosphere by applying the same equations again and again.
- **Method:** Learned transformer weather models have mostly taken another path to skill: they stack more layers, each with its own weights, and have grown to hundreds of millions or billions of parameters.
- **Key result:** It predicts 69 variables on a global 1.4° grid with only 9.9 million parameters.
- **Claimed novelty:** For the Atlantic hurricanes of 2020, the ensemble's track errors are 16 to 32% smaller than those of IFS-ENS during the first three days.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.49145v1
- **Key numbers:**
  - 69 reported value — It predicts 69 variables on a global 1.4° grid with only 9.9 million parameters. (source: https://arxiv.org/abs/2612.49145v1)
  - 1.4 reported value — It predicts 69 variables on a global 1.4° grid with only 9.9 million parameters. (source: https://arxiv.org/abs/2612.49145v1)
  - 9.9 reported value — It predicts 69 variables on a global 1.4° grid with only 9.9 million parameters. (source: https://arxiv.org/abs/2612.49145v1)
  - 5 reported value (%) — In controlled experiments, training the loop with a fixed number of passes gives 3 to 5% lower errors than drawing the number at random. (source: https://arxiv.org/abs/2612.49145v1)
  - 2 reported value (%) — At equal size, the looped model is about 2% more accurate than one without shared weights. (source: https://arxiv.org/abs/2612.49145v1)
  - 6 reported value (%) — Letting the loop also work at full grid resolution lowers the error by a further 6% without additional parameters. (source: https://arxiv.org/abs/2612.49145v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: A numerical weather model forecasts the atmosphere by applying the same equations again and again.; We ask whether a learned model can also gain depth by reuse.; In every forecast step, Loocas passes the state of the atmosphere four times through the same few blocks: two Transformer blocks that connect all places on the globe, and two convolutional blocks that refine the fine det; Letting the loop also work at full grid resolution lowers the error by a further 6% without additional parameters.; For the Atlantic hurricanes of 2020, the ensemble's track errors are 16 to 32% smaller than those of IFS-ENS during the first three days.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
