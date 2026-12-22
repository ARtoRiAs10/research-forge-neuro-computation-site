# When the Population Prior Is the Ceiling: On the Recoverability of Individual Affective Differences in EEG-fNIRS Continuous Emotion Regression under Small-Cohort Data

- Paper: [2612.35404](https://arxiv.org/abs/2612.35404v1)
- Authors: Jiaxi Yuan, Mingyu Li, Wenjin Qin, Licong Liu
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #39 · Score: 0.2960
- Topics: EEG/fMRI Analysis, Connectomics

## Abstract

We study continuous valence-arousal regression from synchronized EEG and fNIRS, under an evaluation protocol that pairs a fixed set of stimulus videos with new subjects. This shared-stimulus setting makes a population stimulus prior - the per-video, per-second average reaction of the training cohort - an admissible and, we find, near-optimal predictor. We adopt a simple decomposition of the per-second label into a stimulus-shared component, a subject-specific component, and within-subject noise, and validate it empirically: a variance decomposition attributes 71%/46% of valence/arousal label variance to the shared stimulus (inter-subject correlation 0.84/0.67), while the systematic individual part is only 7-9%. We then ask whether the neural signal can recover that individual part. Framed as a ladder of increasingly expressive hypotheses - per-second residual, per-subject offset, per-subject affine calibration, and a deep multimodal graph-temporal model - none recovers it under leave-one-subject-out (LOSO) evaluation, and for arousal neural prediction is anti-predictive; against an oracle upper bound the recovered fraction is essentially zero. A learning curve over cohort size (N = 8 to 23) shows the failure does not diminish as subjects are added. Under this protocol and cohort size we observe evidence consistent with an apparent information limit - the calibration does not appear in the cross-subject-generalizable features we extract - rather than a mere shortage of data or model capacity, and we discuss the implications for evaluation and model design.

## Summary (pipeline, original wording)

- **Problem:** We study continuous valence-arousal regression from synchronized EEG and fNIRS, under an evaluation protocol that pairs a fixed set of stimulus videos with new subjects.
- **Method:** This shared-stimulus setting makes a population stimulus prior - the per-video, per-second average reaction of the training cohort - an admissible and, we find, near-optimal predictor.
- **Key result:** We adopt a simple decomposition of the per-second label into a stimulus-shared component, a subject-specific component, and within-subject noise, and validate it empirically: a variance decomposition attributes 71%/46% of valence/arousal label variance to the shared stimulus (inter-subject correlation 0.84/0.67), while the systematic individual part is only 7-9%.
- **Claimed novelty:** We study continuous valence-arousal regression from synchronized EEG and fNIRS, under an evaluation protocol that pairs a fixed set of stimulus videos with new subjects.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** This shared-stimulus setting makes a population stimulus prior - the per-video, per-second average reaction of the training cohort - an admissible and, we find, near-optimal predictor.
- **Limitations:** A learning curve over cohort size (N = 8 to 23) shows the failure does not diminish as subjects are added.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35404v1
- **Key numbers:**
  - 71 reported value (%) — We adopt a simple decomposition of the per-second label into a stimulus-shared component, a subject-specific component, and within-subject noise, and validate it empirically: a variance decomposition  (source: https://arxiv.org/abs/2612.35404v1)
  - 46 reported value (%) — We adopt a simple decomposition of the per-second label into a stimulus-shared component, a subject-specific component, and within-subject noise, and validate it empirically: a variance decomposition  (source: https://arxiv.org/abs/2612.35404v1)
  - 0.84 reported value — We adopt a simple decomposition of the per-second label into a stimulus-shared component, a subject-specific component, and within-subject noise, and validate it empirically: a variance decomposition  (source: https://arxiv.org/abs/2612.35404v1)
  - 0.67 reported value — We adopt a simple decomposition of the per-second label into a stimulus-shared component, a subject-specific component, and within-subject noise, and validate it empirically: a variance decomposition  (source: https://arxiv.org/abs/2612.35404v1)
  - 9 reported value (%) — We adopt a simple decomposition of the per-second label into a stimulus-shared component, a subject-specific component, and within-subject noise, and validate it empirically: a variance decomposition  (source: https://arxiv.org/abs/2612.35404v1)
  - 23 reported value — A learning curve over cohort size (N = 8 to 23) shows the failure does not diminish as subjects are added. (source: https://arxiv.org/abs/2612.35404v1)

## Buildability

- Method family: eeg_decoding
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (eeg_decoding)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (eeg_decoding); +1: practical cues: design, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We study continuous valence-arousal regression from synchronized EEG and fNIRS, under an evaluation protocol that pairs a fixed set of stimulus videos with new subjects.; This shared-stimulus setting makes a population stimulus prior - the per-video, per-second average reaction of the training cohort - an admissible and, we find, near-optimal predictor.; We adopt a simple decomposition of the per-second label into a stimulus-shared component, a subject-specific component, and within-subject noise, and validate it empirically: a variance decomposition attributes 71%/46% o; We then ask whether the neural signal can recover that individual part.; Under this protocol and cohort size we observe evidence consistent with an apparent information limit - the calibration does not appear in the cross-subject-generalizable features we extract - rather than a mere shortage
- Inputs: paper abstract and metadata; toy/synthetic inputs per template eeg_decoding
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
