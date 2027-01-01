# Impact of Attack-Contaminated Traffic History on Unsupervised IoT Intrusion Detection

- Paper: [2612.50930](https://arxiv.org/abs/2612.50930v1)
- Authors: Thi Thu Hang Nguyen, Chien Trinh Nguyen, Khac-Tuan Nguyen, Hai-Chau Le
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Unsupervised intrusion detectors for the Internet of Things (IoT) often use the recent traffic history of a device to evaluate a new flow. In an infected device, attack flows contaminate this history. In this paper, we investigate the impact of this contamination and propose a context-free admission (CFA) rule, which stores a flow only if it looks benign without using the history. On 14 held-out captures of IoT-23, the contaminated history reduces the mean area under the ROC curve (AUROC) of a flow-matching detector from 0.694 without history to 0.398, and CFA removes this loss. A test on nine devices of CTU-SME-11, with hypotheses fixed in advance, confirms that previous attack flows hide later ones, with an AUROC loss of 0.144 compared with attack-free history (0.287 on IoT-23). However, it confirms neither the loss compared with no history nor the benefit of CFA. Hence, detectors with and without history should be compared on infected devices.

## Summary (pipeline, original wording)

_No summary generated._
