# Decomposing scanner batch effects and their impact on pathology foundation models

- Paper: [10-64898-2026-10-07-757122](https://www.biorxiv.org/content/10.64898/2026.10.07.757122v2)
- Authors: Lee, J., Takemaru, L., Zhu, Y., Sullivan, W., Lee, M. E., Ge, A., Kreiger, P. A., Baxter, A. E., Huang, Z., Kim, D., Oldridge, D. A.
- Published: 2026-12-24 · Venue: bioRxiv
- Citations: 1 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Pathology foundation models (PFMs) pretrained on large datasets are expected to represent tissue biology consistently across acquisition scanners, but their embeddings still encode scanner-associated variation. Recent studies have therefore developed methods to quantify and correct scanner effects. However, it remains poorly understood how scanner-induced image changes shift PFM embeddings. To separate scanner effects from tissue biology, we built PanNormal by imaging slides from 37 normal tissue types across six scanners and matched the same tissue locations across scanners. Decomposing the image differences showed that each scanner had a distinct phenotype of joint changes in color and spatial frequency, which combinations of image augmentations could not easily reproduce. Scanner effects also interacted with tissue type: a scanner's effect could not be fully described without considering the tissue. In line with these findings, corrections toward the real paired target improved image fidelity more than representation alignment. The same corrected images decreased the embedding distance to the target in some PFMs but increased it in others. Thus, image correction did not consistently reduce scanner signals in PFM embeddings. Across eight PFMs pretrained on whole-slide image tiles, sensitivity to small spatial-frequency changes was strongly and negatively correlated with robustness to real scanner differences. In a continued-pretraining experiment, changing the scanner composition of the training data altered both this sensitivity and the embedding distance between scanners. These changes suggest that PFMs learn the image characteristics of the scanners in their pretraining data alongside tissue biology.

## Summary (pipeline, original wording)

_No summary generated._
