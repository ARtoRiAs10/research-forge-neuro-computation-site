# One Bond Away: In Silico Training Spectra Turn De Novo Structure Elucidation Into Analog Recall

- Paper: [2612.31335](https://arxiv.org/abs/2612.31335v1)
- Authors: Karol Musielinski, Fanurs Chi-En Teh, Artur Dubrawski
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #11 · Score: 0.3608
- Topics: Neuromorphic Hardware

## Abstract

MassSpecGym evaluates de novo molecular structure elucidation with experimental training and test molecules separated by at least ten bond edits, but simulated augmentation can reintroduce close test analogs. In the original ICEBERG augmentation corpus distributed with FRIGID, 63.8% of test molecules have a training neighbor within one edit. To measure the effect of this exposure, we removed either all test analogs or the same number of molecules at random from a common pool. Across three paired MIST training seeds with a fixed structure decoder, mean top-10 recovery fell from 12.12% under random removal to 0.72% under targeted removal, a difference of 11.40 percentage points. To support large-scale training while preserving the benchmark's structural separation, we introduce AURIC, comprising 16,794,327 training entries screened at the ten-edit threshold and 254,511,216 simulated spectra. In a fixed-budget comparison, expanding the screened single-simulator pool improved fingerprint prediction. On the full corpus, a discrete-flow fingerprint predictor also modestly improved mean Tanimoto over MIST, without a consistent gain in structure recovery. With a decoder trained on AURIC structures, both predictors achieved top-10 recovery below 1%, compared with 91.82% when the same decoder received true fingerprints. Spectrum-to-fingerprint inference is therefore the principal recovery bottleneck for the studied models. These findings show that structural separation must extend to simulated augmentation if benchmark accuracy is to measure generalization.

## Summary (pipeline, original wording)

- **Problem:** MassSpecGym evaluates de novo molecular structure elucidation with experimental training and test molecules separated by at least ten bond edits, but simulated augmentation can reintroduce close test analogs.
- **Method:** To support large-scale training while preserving the benchmark's structural separation, we introduce AURIC, comprising 16,794,327 training entries screened at the ten-edit threshold and 254,511,216 simulated spectra.
- **Key result:** In the original ICEBERG augmentation corpus distributed with FRIGID, 63.8% of test molecules have a training neighbor within one edit.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31335v1
- **Key numbers:**
  - 63.8 reported value (%) — In the original ICEBERG augmentation corpus distributed with FRIGID, 63.8% of test molecules have a training neighbor within one edit. (source: https://arxiv.org/abs/2612.31335v1)
  - 10 reported value — Across three paired MIST training seeds with a fixed structure decoder, mean top-10 recovery fell from 12.12% under random removal to 0.72% under targeted removal, a difference of 11.40 percentage poi (source: https://arxiv.org/abs/2612.31335v1)
  - 12.12 reported value (%) — Across three paired MIST training seeds with a fixed structure decoder, mean top-10 recovery fell from 12.12% under random removal to 0.72% under targeted removal, a difference of 11.40 percentage poi (source: https://arxiv.org/abs/2612.31335v1)
  - 0.72 reported value (%) — Across three paired MIST training seeds with a fixed structure decoder, mean top-10 recovery fell from 12.12% under random removal to 0.72% under targeted removal, a difference of 11.40 percentage poi (source: https://arxiv.org/abs/2612.31335v1)
  - 11.4 reported value (percent) — Across three paired MIST training seeds with a fixed structure decoder, mean top-10 recovery fell from 12.12% under random removal to 0.72% under targeted removal, a difference of 11.40 percentage poi (source: https://arxiv.org/abs/2612.31335v1)
  - 16 reported value — To support large-scale training while preserving the benchmark's structural separation, we introduce AURIC, comprising 16,794,327 training entries screened at the ten-edit threshold and 254,511,216 si (source: https://arxiv.org/abs/2612.31335v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: benchmark, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: MassSpecGym evaluates de novo molecular structure elucidation with experimental training and test molecules separated by at least ten bond edits, but simulated augmentation can reintroduce close test analogs.; To measure the effect of this exposure, we removed either all test analogs or the same number of molecules at random from a common pool.; To support large-scale training while preserving the benchmark's structural separation, we introduce AURIC, comprising 16,794,327 training entries screened at the ten-edit threshold and 254,511,216 simulated spectra.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
