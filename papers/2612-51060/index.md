# ARM-FAT: Adaptive veRtex Mixup Federated Adversarial Training Against Adversarial Attacks

- Paper: [2612.51060](https://arxiv.org/abs/2612.51060v1)
- Authors: Eyüpcan Çelik, Mehmet Kemal Güllü
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #3 · Score: 0.4242
- Topics: EEG/fMRI Analysis

## Abstract

The growing concerns regarding data privacy have propelled Federated Learning (FL) as a leading distributed machine learning paradigm, eliminating the need for centralized data pools. However, the distributed and heterogeneous nature of FL systems introduces critical security vulnerabilities, particularly rendering them highly susceptible to adversarial attacks. To address these threats, this study proposes a novel defense mechanism named Adaptive veRtex Mixup Federated Adversarial Training (ARM-FAT). Building upon the AVmixup algorithm, the proposed ARM-FAT method integrates a clean data representation loss and a robustness representation loss with an AVmixup loss term that is dynamically scaled by an adaptive coefficient based on cosine similarity. To validate its efficacy, ARM-FAT is extensively evaluated against state-of-the-art adversarial training methods across multiple datasets (MNIST, Fashion-MNIST, CIFAR-10, CIFAR-100), various deep learning architectures, diverse aggregation algorithms (FedAvg, FedProx), and varying client densities under both IID and non-IID settings. The experimental results demonstrate that ARM-FAT systematically outperforms or remains highly competitive with existing defense baselines against a wide spectrum of adversarial attacks. Ultimately, ARM-FAT presents a highly scalable and robust defense framework, ensuring the reliability of FL systems in real-world scenarios. The official implementation of ARM-FAT is available at https://github.com/Skyress1/ARM-FAT.

## Summary (pipeline, original wording)

- **Problem:** However, the distributed and heterogeneous nature of FL systems introduces critical security vulnerabilities, particularly rendering them highly susceptible to adversarial attacks.
- **Method:** However, the distributed and heterogeneous nature of FL systems introduces critical security vulnerabilities, particularly rendering them highly susceptible to adversarial attacks.
- **Key result:** To validate its efficacy, ARM-FAT is extensively evaluated against state-of-the-art adversarial training methods across multiple datasets (MNIST, Fashion-MNIST, CIFAR-10, CIFAR-100), various deep learning architectures, diverse aggregation algorithms (FedAvg, FedProx), and varying client densities under both IID and non-IID settings.
- **Claimed novelty:** To address these threats, this study proposes a novel defense mechanism named Adaptive veRtex Mixup Federated Adversarial Training (ARM-FAT).
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** To validate its efficacy, ARM-FAT is extensively evaluated against state-of-the-art adversarial training methods across multiple datasets (MNIST, Fashion-MNIST, CIFAR-10, CIFAR-100), various deep learning architectures, diverse aggregation algorithms (FedAvg, FedProx), and varying client densities under both IID and non-IID settings.
- **Limitations:** However, the distributed and heterogeneous nature of FL systems introduces critical security vulnerabilities, particularly rendering them highly susceptible to adversarial attacks.; The experimental results demonstrate that ARM-FAT systematically outperforms or remains highly competitive with existing defense baselines against a wide spectrum of adversarial attacks.
- **Datasets:** CIFAR-10, CIFAR-100, MNIST
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.51060v1
- **Key numbers:**
  - 10 reported value — To validate its efficacy, ARM-FAT is extensively evaluated against state-of-the-art adversarial training methods across multiple datasets (MNIST, Fashion-MNIST, CIFAR-10, CIFAR-100), various deep lear (source: https://arxiv.org/abs/2612.51060v1)
  - 100 reported value — To validate its efficacy, ARM-FAT is extensively evaluated against state-of-the-art adversarial training methods across multiple datasets (MNIST, Fashion-MNIST, CIFAR-10, CIFAR-100), various deep lear (source: https://arxiv.org/abs/2612.51060v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Building upon the AVmixup algorithm, the proposed ARM-FAT method integrates a clean data representation loss and a robustness representation loss with an AVmixup loss term that is dynamically scaled by an adaptive coeffi
- Inputs: paper abstract and metadata; dataset: CIFAR-10; dataset: CIFAR-100; dataset: MNIST
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
