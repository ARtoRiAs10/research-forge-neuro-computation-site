# Beyond Representation Collapse: How Action Learning Reshapes JEPA Features for Robot Manipulation

- Paper: [2612.39328](https://arxiv.org/abs/2612.39328v1)
- Authors: Kunyi Tang, Shupei Gong, Haojie Zhang, Jing Wang, Shuailong Mou, Jun Wu, Qiuguo Zhu
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Representation collapse is a central challenge in training joint-embedding predictive architectures (JEPAs). LeWorldModel (LeWM) uses sketched isotropic Gaussian regularization (SIGReg) to prevent collapse. Whether a closer Gaussian match yields more useful visual features for manipulation remains unclear. We study a compact LeWM variant pretrained on robot demonstrations. Across four adaptation settings, neither a closer Gaussian match nor higher effective rank consistently predicts better control. Retaining SIGReg during fine-tuning improves the match but lowers success in all three training runs. Paired trials on three tasks indicate that projector adaptation mainly affects contact, whereas full adaptation mainly improves completion after contact. To adapt the visual encoder end-to-end, we design a compact action head that combines consecutive observations with a separate task token and decodes action chunks through a conditional mixer. Training the 17M-parameter base policy end-to-end raises mean success on 40 LIBERO tasks from 54.77% with frozen features to 86.82%, compared with 83.08% for OFT-style regression (58M) and 81.13% for flow matching (83M). With history and gripper readers, the full policy achieves 91.54% under the main protocol and 95.25% in a separate full-data experiment. On three Piper tasks, it succeeds in 101 of 120 trials versus 83 for a PSG-JEPA baseline.

## Summary (pipeline, original wording)

_No summary generated._
