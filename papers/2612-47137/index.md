# uFedProto: Unsupervised Prototype Based Federated Learning for Non-IID Load Forecasting

- Paper: [2612.47137](https://arxiv.org/abs/2612.47137v1)
- Authors: Yohannis Kifle Telila, Dumindu Tissera, Katarina Grolinger
- Published: 2026-12-29 · Venue: IEEE Transactions on Sustainable Computing, early access, pp. 1-14, December 23, 2026
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Accurate energy load forecasting is essential for the reliable and cost-effective operation of modern power systems. The increasing availability of energy consumption data from distributed sources, such as smart meters and IoT devices, offers opportunities to improve forecasting accuracy. However, aggregating sensitive data for centralized model training raises privacy concerns. Federated learning (FL) addresses this challenge by enabling model training across distributed clients without sharing raw data. Nevertheless, heterogeneity in client data distributions often leads to slow convergence and degraded generalization. Recent federated prototype learning methods have demonstrated strong predictive performance and improved communication efficiency under non-IID data distributions by exchanging class-level prototypes rather than full model updates. However, these approaches rely on discrete class labels, preventing their application to energy load forecasting, a regression problem with continuous outputs. This paper proposes uFedProto, a federated supervised energy load forecasting approach with unsupervised prototype learning under non-IID data distributions. uFedProto learns global prototypes without forecasting targets and aligns local representations with shared global prototypes through a contrastive regularization loss, enabling representation alignment for regression tasks. Extensive experiments on three real-world energy datasets show that uFedProto consistently outperforms state-of-the-art FL methods across multiple backbone architectures, remains effective under model heterogeneity, and reduces communication overhead. Through reduced communication overhead and support for heterogeneous devices, uFedProto enables scalable and sustainable FL deployment across diverse edge environments.

## Summary (pipeline, original wording)

_No summary generated._
