# How Robust are Diffusion Classifiers to Data Poisoning Attacks?

- Paper: [2612.48958](https://arxiv.org/abs/2612.48958v1)
- Authors: Mohammad Hosseinpour, Mohammad Mahmoody
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Diffusion classifiers (DCs) classify based on class-conditional reconstruction errors and have demonstrated promising robustness to test-time adversarial attacks. However, their robustness to training-time poisoning has been unexplored beyond specific settings. In this work, we initiate a systematic study of the robustness of DCs to data poisoning. We first evaluate DCs against targeted clean-label, backdoor, and indiscriminate poisoning attacks using accuracy-matched ResNets as a baseline. We find that both targeted clean-label and backdoor attacks are considerably less successful when applied to DCs fine-tuned from clean checkpoints, and indiscriminate poisoning is also less successful in both white-box and black-box (ResNet-to-DC transfer) settings. On the other hand, DCs do not exhibit the same level of resistance to random label flipping, since in this scenario the corrupted labels cannot be eliminated through denoising. Second, we examine why DCs are more robust against poisoning. We find that poisoning causes much smaller shifts in the decision margins of DCs than in ResNets, even though DCs do not have wider clean margins. We also offer evidence that this smaller margin shift cannot be fully explained by stochastic gradient obfuscation. Third, inspired by these findings, we propose DiffPoison, a targeted clean-label attack designed specifically for the DC's reconstruction-based decision mechanism. DiffPoison achieves representation collisions across multiple U-Net layers, at different noise levels. We test DiffPoison across datasets and DC architectures. With 2% poisoned CIFAR-10 training data at $\ell_\infty=16/255$, it flips 28/50 targets, whereas existing targeted clean-label attacks succeed on at most 7/50 targets. Furthermore, on CIFAR-100, at the attack budget of $\ell_\infty=16/255$, it flips 28/50 targets, compared to at most 20/50 for other attacks.

## Summary (pipeline, original wording)

_No summary generated._
