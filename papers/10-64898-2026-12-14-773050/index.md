# Subject-Independent and External Validation of Reinforcement Learning-Based Adaptive Filter Selection for PPG Heart-Rate Estimation

- Paper: [10-64898-2026-12-14-773050](https://www.biorxiv.org/content/10.64898/2026.12.14.773050v1)
- Authors: Suvo, A., Azam, M., Islam, S.
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

This manuscript studies adaptive PPG preprocessing as a subject-independent generalization problem. Six interpretable signal-processing operations are evaluated with a common peak-based estimator, and all learned quantities are fitted only within subject-grouped training folds. The controller receives only quality, entropy, peak-regularity, estimate-history, and action-history descriptors that are available at deployment. Across 53 BIDMC subjects, Q-learning obtained 3.840 +/- 8.965 BPM MAE, while fixed 0.7-4 Hz Butterworth filtering obtained 3.819 +/- 8.956 BPM; no paired Q-learning comparison survived Holm correction. An independent public-dataset replication on SensSmartTech (338 recordings from 32 volunteers) was concordant: fixed Butterworth filtering reached 3.221 BPM MAE and Q-learning reached 3.744 BPM. Since acquisition protocols differ, external results are reported descriptively rather than pooled. The contribution is a reproducible, leakage-controlled benchmark that identifies the limits of tabular adaptation as explicitly as its potential benefits.

## Summary (pipeline, original wording)

_No summary generated._
