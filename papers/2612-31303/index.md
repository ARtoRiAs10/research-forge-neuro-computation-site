# FennecLens: Open Estimation of Age, Sex, Height and Weight from CT

- Paper: [2612.31303](https://arxiv.org/abs/2612.31303v1)
- Authors: Mohammed El Amine Mokhtari, Nour Islam Mokhtari
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #15 · Score: 0.3135
- Topics: Spiking Neural Networks

## Abstract

Age, sex, height and weight are needed to interpret CT, but they are often missing or wrong in image headers, and the best published estimators are trained on private scans. We present FennecLens, an estimator trained only on openly licensed CT: 7,646 adult scans from 12 public datasets. It combines anatomical measurements from automatic segmentations with an ImageNet-pretrained 2D network that reads front and side projections of the scan, and it answers "unknown" when the scan lacks the anatomy an estimate needs or its confidence is low. After development in which each dataset was held out in turn, we froze the configuration and scored it once on 1,991 mostly whole-body PET/CT scans from four public collections it had never seen, answering every scan. Mean absolute errors were 5.2 years for age, 4.4 cm for height and 5.0 kg for weight, and sex was correct for 99.2% of scans. Combining measurements and images helped weight and sex on the test, but the learned combination was unstable for weight in development. Weight was underestimated by about 12 kg above 100 kg. On 1,514 partial scans cut from 380 test scans, the rules kept sex answers 99.5-100% correct and withheld weight where the anatomy was missing, but height, which has no such rule, worsened to 7.7 cm on pelvis-only scans (released system, whose weight and height rule was chosen after the test). On public datasets shared with published models trained on far more private data, our errors were mixed for height, equal or larger for sex and larger for age and weight. Code and weights are open under Apache-2.0.

## Summary (pipeline, original wording)

- **Problem:** Age, sex, height and weight are needed to interpret CT, but they are often missing or wrong in image headers, and the best published estimators are trained on private scans.
- **Method:** We present FennecLens, an estimator trained only on openly licensed CT: 7,646 adult scans from 12 public datasets.
- **Key result:** We present FennecLens, an estimator trained only on openly licensed CT: 7,646 adult scans from 12 public datasets.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** ImageNet
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31303v1
- **Key numbers:**
  - 646 reported value — We present FennecLens, an estimator trained only on openly licensed CT: 7,646 adult scans from 12 public datasets. (source: https://arxiv.org/abs/2612.31303v1)
  - 12 reported value — We present FennecLens, an estimator trained only on openly licensed CT: 7,646 adult scans from 12 public datasets. (source: https://arxiv.org/abs/2612.31303v1)
  - 991 reported value — After development in which each dataset was held out in turn, we froze the configuration and scored it once on 1,991 mostly whole-body PET/CT scans from four public collections it had never seen, answ (source: https://arxiv.org/abs/2612.31303v1)
  - 5.2 reported value — Mean absolute errors were 5.2 years for age, 4.4 cm for height and 5.0 kg for weight, and sex was correct for 99.2% of scans. (source: https://arxiv.org/abs/2612.31303v1)
  - 4.4 reported value — Mean absolute errors were 5.2 years for age, 4.4 cm for height and 5.0 kg for weight, and sex was correct for 99.2% of scans. (source: https://arxiv.org/abs/2612.31303v1)
  - 5.0 reported value — Mean absolute errors were 5.2 years for age, 4.4 cm for height and 5.0 kg for weight, and sex was correct for 99.2% of scans. (source: https://arxiv.org/abs/2612.31303v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present FennecLens, an estimator trained only on openly licensed CT: 7,646 adult scans from 12 public datasets.; After development in which each dataset was held out in turn, we froze the configuration and scored it once on 1,991 mostly whole-body PET/CT scans from four public collections it had never seen, answering every scan.; Weight was underestimated by about 12 kg above 100 kg.
- Inputs: paper abstract and metadata; dataset: ImageNet
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
