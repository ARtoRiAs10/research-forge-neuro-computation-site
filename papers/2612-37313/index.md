# Defending Against Partial-Label Backdoor Attacks via Feature Regularization and Label Confusion

- Paper: [2612.37313](https://arxiv.org/abs/2612.37313v1)
- Authors: Hao Wei, Haoran Xu, Zhifang Zhang, Yuena Lin, Gengyu Lyu, Shaofu Yang, Lei Feng
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Partial-label learning (PLL) is an important weakly supervised learning paradigm that allows each training example to be equipped with a set of candidate labels where only one is the true label. In practice, the PLL training datasets are often crawled from the Internet, making them inevitably exposed to backdoor attacks, where adversaries can poison training samples with maliciously crafted triggers to manipulate the learned model to produce the adversary-desirable target label. In this paper, we show that existing PLL methods are vulnerable to a simple backdoor attack scheme, where adversaries determine the target class in the label space and selectively poison samples whose candidate label sets contain the target label. To defend against this attack, we propose a novel Feature Regularization and Label Confusion (FRLC) framework. Specifically, we first introduce a balanced classification-consistency loss that facilitates label disambiguation while regularizing feature representations to constrain backdoor learning behavior. Subsequently, we identify potential poisoned samples via the extent to which their features deviate from original class clusters and augment their candidate label sets with several identical auxiliary labels to disrupt the unique mapping exploited by the backdoor attack. Extensive experiments on various attacks have verified that our proposed FRLC framework can effectively defend against backdoors while maintaining high accuracy on PLL tasks.

## Summary (pipeline, original wording)

_No summary generated._
