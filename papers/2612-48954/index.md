# Mobformer: A Spatiotemporal Mobility Behavior-Guided Transformer for Shared Bike Status Identification Using GPS Trajectories and Trip Records

- Paper: [2612.48954](https://arxiv.org/abs/2612.48954v1)
- Authors: Yin Huang, Yongqi Dong, Youhua Tang, Zhiyuan Liu
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

The rapid expansion of Dockless Bike-Sharing Systems has greatly improved urban last-mile connectivity, yet large-scale deployments face growing challenges in fleet maintenance and service reliability, creating a need for accurate shared bike status identification. Existing approaches often rely on aggregated representations that obscure dynamic behavioral patterns or inadequately capture how movement relates to actual usage and spatiotemporal context. Class imbalance and the limited availability of faulty training samples further complicate reliable status identification. To address these limitations, this paper proposes Mobformer, a spatiotemporal mobility behavior-guided Transformer using GPS trajectories and trip records. Its core innovation is to interpret movement through usage context, recognizing that similar movement patterns may have different implications for bike condition under different usage circumstances. A movement-usage interaction encoding module generates dynamic convolution kernels from local usage patterns to aggregate displacement and elapsed-time features into behavior representations. Within the encoder, self-attention captures dependencies among behavior observations, while cross-attention uses the updated behavior representations as queries to integrate separately encoded and fused spatial and temporal context. Padding masks exclude artificial observations from representation learning and aggregation, and class-weighted training accounts for unequal class frequencies. Comprehensive experiments on a real-world dataset of 42,000 shared bikes from Chengdu, China, show that Mobformer achieves a favorable precision-recall balance compared with the evaluated ML and DL baselines. Extensive ablation studies and analyses further validate the effectiveness of each core component and its superior performance in scenarios with sparse faulty samples.

## Summary (pipeline, original wording)

_No summary generated._
