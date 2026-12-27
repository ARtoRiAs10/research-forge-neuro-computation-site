# Masking Strategies for FastSurfer Integration into the HCP Pipeline at Standard Resolution

- Paper: [10-64898-2026-05-29-728714](https://www.biorxiv.org/content/10.64898/2026.05.29.728714v2)
- Authors: Hatano, K., Hirakawa, H., Matsuda, H., Hoaki, N., Terao, T., Shimomura, T.
- Published: 2026-12-24 · Venue: bioRxiv
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

The conventional Human Connectome Project (HCP) pipeline uses T2-weighted (T2w) images to refine pial surfaces. Our FastSurfer implementation did not include this step (T2pial). To integrate FastSurfer into the HCP pipeline at 1-mm resolution, we evaluated two strategies that use T2w information before surface reconstruction to limit nonbrain tissue inclusion. LogStrip refines the T2w-derived brain mask using thresholds calculated from log-transformed T2w intensities. LogHybrid uses the T1-weighted (T1w) mask alone in a predefined inferior-anterior region and its intersection with the refined T2w mask elsewhere. We compared both strategies with FastSurfer using its standard mask in 10 participants with clinical MRI acquired at 1-mm isotropic resolution and 20 participants with HCP images resampled to 1 mm. Both strategies altered pial surface placement locally while maintaining high cortical ribbon overlap with FastSurfer (Dice for LogStrip/LogHybrid: 0.9716/0.9712 in the clinical cohort and 0.9729/0.9733 in the HCP cohort). The mean percentage of cortical vertices classified as high T1w/T2w outliers decreased from 1.191% with FastSurfer to 0.361% with either strategy in the clinical cohort and from 0.673% to 0.184% with LogStrip and 0.208% with LogHybrid in the HCP cohort. Both strategies yielded lower outlier percentages than FastSurfer in all 30 participants (Holm-adjusted p < 0.001 for each comparison within each cohort). LogStrip and LogHybrid yielded different local thickness distributions in the orbitofrontal cortex. These proof-of-concept findings suggest that mask selection may depend on the cortical region and outcome of interest.

## Summary (pipeline, original wording)

_No summary generated._
