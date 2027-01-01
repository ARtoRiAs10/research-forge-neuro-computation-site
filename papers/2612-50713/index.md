# TimesFM-Picker: Seismic Phase Picking With a General-Purpose Time-Series Foundation Model

- Paper: [2612.50713](https://arxiv.org/abs/2612.50713v1)
- Authors: Yusuf Sezer Car, Çağrı Diner, Barathan Aslan, Batuhan Kalem, Erdem Ata
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #42 · Score: 0.3728
- Topics: Learning Rules

## Abstract

Deep-learning phase pickers are typically trained from scratch on large labeled seismogram archives and often lose accuracy in new regions. We test whether a general-purpose time-series foundation model, pretrained without seismic data, can serve as the basis of a phase picker instead. TimesFM-Picker keeps TimesFM 3.0 frozen and trains only a compact head, with fewer parameters than PhaseNet, to map its internal representations to P- and S-phase probabilities. Evaluated within and across two large benchmark datasets (STEAD and INSTANCE), it achieves higher F1 scores and fewer false alarms than PhaseNet trained on the same traces. The gains are largest for arrivals with a low signal-to-noise ratio and when a picker is applied to the dataset it was not trained on. With a tenth of the training data, TimesFM-Picker approaches or exceeds PhaseNet trained on all of it. Across datasets it also outperforms the pretrained PhaseNet and EQTransformer, which were trained on 16 to 22 times more traces, and it matches or outperforms a fine-tuned seismic foundation model (SeisLM). Inference, however, is more than three orders of magnitude slower than with PhaseNet. General time-series foundation models therefore merit further study in seismology, as backbones in their own right and as a starting point for seismic foundation models.

## Summary (pipeline, original wording)

- **Problem:** Inference, however, is more than three orders of magnitude slower than with PhaseNet.
- **Method:** We test whether a general-purpose time-series foundation model, pretrained without seismic data, can serve as the basis of a phase picker instead.
- **Key result:** TimesFM-Picker keeps TimesFM 3.0 frozen and trains only a compact head, with fewer parameters than PhaseNet, to map its internal representations to P- and S-phase probabilities.
- **Claimed novelty:** Deep-learning phase pickers are typically trained from scratch on large labeled seismogram archives and often lose accuracy in new regions.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Inference, however, is more than three orders of magnitude slower than with PhaseNet.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.50713v1
- **Key numbers:**
  - 3.0 reported value — TimesFM-Picker keeps TimesFM 3.0 frozen and trains only a compact head, with fewer parameters than PhaseNet, to map its internal representations to P- and S-phase probabilities. (source: https://arxiv.org/abs/2612.50713v1)
  - 16 reported value — Across datasets it also outperforms the pretrained PhaseNet and EQTransformer, which were trained on 16 to 22 times more traces, and it matches or outperforms a fine-tuned seismic foundation model (Se (source: https://arxiv.org/abs/2612.50713v1)
  - 22 reported value — Across datasets it also outperforms the pretrained PhaseNet and EQTransformer, which were trained on 16 to 22 times more traces, and it matches or outperforms a fine-tuned seismic foundation model (Se (source: https://arxiv.org/abs/2612.50713v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We test whether a general-purpose time-series foundation model, pretrained without seismic data, can serve as the basis of a phase picker instead.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
