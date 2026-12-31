# Reliable 3-D Head Pose from Multi-View Keypoint Detections

- Paper: [10-64898-2026-12-22-776288](https://www.biorxiv.org/content/10.64898/2026.12.22.776288v1)
- Authors: Nyema, N. T., Lubenov, E. V., Siapas, A. G.
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Many problems in computer vision require accurate estimates of the 3-D position and orientation (pose) of a rigid body. In neuroscience, one rigid body of particular importance is the animal's head. Keypoint detection frameworks such as DeepLabCut have made it routine to track pixel coordinates of body parts in videos of freely moving animals, but head pose is typically derived by computing angles between pairs of 3-D keypoint detections. This approach is vulnerable to temporal and geometric inconsistencies in keypoint detections, especially under occlusion, and provides no principled measure of uncertainty. We introduce the Ensemble Iterative Multiplicative Extended Kalman Smoother (EiMEKS), which estimates 6-degrees of freedom rigid-body pose directly from multi-view 2-D keypoint detections by explicitly modeling rigid-body dynamics. Applied to head pose on the Rat 7M dataset, EiMEKS matched or exceeded existing pipelines with six cameras, outperformed them as cameras were removed, and an uncertainty metric based on the posterior covariance correctly identified accurate estimates. In separate datasets with two cameras, EiMEKS was also the most accurate method under frequent occlusions, benefited from head-mounted accelerometer measurements, and extended to anatomical keypoints in an unimplanted animal. A Python implementation is provided for integration into existing tracking pipelines.

## Summary (pipeline, original wording)

_No summary generated._
