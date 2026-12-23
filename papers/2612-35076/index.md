# Tunnel-Taught: Mirroring Frontier Rankings in a Wind Tunnel, Then Matching Them for $5.82

- Paper: [2612.35076](https://arxiv.org/abs/2612.35076v1)
- Authors: Zuhal Karadavut, Yücel Numan Karadavut
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #24 · Score: 0.3732
- Topics: Computational Neuroscience Models

## Abstract

Physics simulators offer deterministic rewards for language models, yet every solver is a finite discretisation with grid and boundary weak spots. We evaluate an open 2D/3D lattice Boltzmann wind tunnel validated on the Schaefer-Turek benchmark across 29 untuned models, 2,048 smooth CMA-ES runs, 5 ppm reverse-mode autodiff, and fine-tuned 1.7B-4B models. The cheap 12-cell practice judge tracks the 24-cell curved-wall official judge tightly (Spearman rho = 0.987 over 48 blind shapes), and the uncontaminated exam ranks the same top three untuned models as December 2026 general intelligence leaderboards (Claude Fable, Gemini 4 Neon, GPT-6.2 Astra). Three surprises emerge. First, 655 non-adversarial model answers exposed five simulator bugs that smooth search missed; patching them cut max sub-cell offset spread from 3.60 to 0.017 in C_D. Second, LFM3-1.7B trained on tunnel drag for USD 5.82 suppresses von Karman shedding to tie the top frontier median (1.103 vs. 1.105, over 20x faster: 1.2 vs. 25.7-33.5 min); a leakage audit caught 7/64 tasks sharing the exam cargo at lower Re, and retraining with zero overlap keeps SFT intact (1.118) while shifting GRPO from rank 1 to 6 of 38 (1.118). Third, exact 5 ppm autodiff climbs uphill from the drag floor (1.099 to 1.118-1.123) because shedding noise exceeds the gradient 4-5x. Code, data, and a live WebGPU wind tunnel: https://zuhalsicimkaradavut.com/tunnel-taught/

## Summary (pipeline, original wording)

- **Problem:** Physics simulators offer deterministic rewards for language models, yet every solver is a finite discretisation with grid and boundary weak spots.
- **Method:** We evaluate an open 2D/3D lattice Boltzmann wind tunnel validated on the Schaefer-Turek benchmark across 29 untuned models, 2,048 smooth CMA-ES runs, 5 ppm reverse-mode autodiff, and fine-tuned 1.7B-4B models.
- **Key result:** We evaluate an open 2D/3D lattice Boltzmann wind tunnel validated on the Schaefer-Turek benchmark across 29 untuned models, 2,048 smooth CMA-ES runs, 5 ppm reverse-mode autodiff, and fine-tuned 1.7B-4B models.
- **Claimed novelty:** First, 655 non-adversarial model answers exposed five simulator bugs that smooth search missed; patching them cut max sub-cell offset spread from 3.60 to 0.017 in C_D.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35076v1
- **Key numbers:**
  - 29 reported value — We evaluate an open 2D/3D lattice Boltzmann wind tunnel validated on the Schaefer-Turek benchmark across 29 untuned models, 2,048 smooth CMA-ES runs, 5 ppm reverse-mode autodiff, and fine-tuned 1.7B-4 (source: https://arxiv.org/abs/2612.35076v1)
  - 048 reported value — We evaluate an open 2D/3D lattice Boltzmann wind tunnel validated on the Schaefer-Turek benchmark across 29 untuned models, 2,048 smooth CMA-ES runs, 5 ppm reverse-mode autodiff, and fine-tuned 1.7B-4 (source: https://arxiv.org/abs/2612.35076v1)
  - 1.7 reported value (B) — We evaluate an open 2D/3D lattice Boltzmann wind tunnel validated on the Schaefer-Turek benchmark across 29 untuned models, 2,048 smooth CMA-ES runs, 5 ppm reverse-mode autodiff, and fine-tuned 1.7B-4 (source: https://arxiv.org/abs/2612.35076v1)
  - 4 reported value (B) — We evaluate an open 2D/3D lattice Boltzmann wind tunnel validated on the Schaefer-Turek benchmark across 29 untuned models, 2,048 smooth CMA-ES runs, 5 ppm reverse-mode autodiff, and fine-tuned 1.7B-4 (source: https://arxiv.org/abs/2612.35076v1)
  - 12 reported value — The cheap 12-cell practice judge tracks the 24-cell curved-wall official judge tightly (Spearman rho = 0.987 over 48 blind shapes), and the uncontaminated exam ranks the same top three untuned models  (source: https://arxiv.org/abs/2612.35076v1)
  - 24 reported value — The cheap 12-cell practice judge tracks the 24-cell curved-wall official judge tightly (Spearman rho = 0.987 over 48 blind shapes), and the uncontaminated exam ranks the same top three untuned models  (source: https://arxiv.org/abs/2612.35076v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: benchmark, fast
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We evaluate an open 2D/3D lattice Boltzmann wind tunnel validated on the Schaefer-Turek benchmark across 29 untuned models, 2,048 smooth CMA-ES runs, 5 ppm reverse-mode autodiff, and fine-tuned 1.7B-4B models.; First, 655 non-adversarial model answers exposed five simulator bugs that smooth search missed; patching them cut max sub-cell offset spread from 3.60 to 0.017 in C_D.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
