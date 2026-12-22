# EgoWhale: High-Throughput Ego2Robot Data Synthesis

- Paper: [2612.35170](https://arxiv.org/abs/2612.35170v1)
- Authors: Qijun He, Youcheng Fang, Binghua Ren, Mingqi Yuan, Jiayu Chen
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Egocentric human-manipulation data has been widely used for robot task training due to its easy collection and large scale. However, the graphical gap between human arms and robots has led to worse training performance. To bridge this gap, a pipeline has been built to convert egocentric human data to synthesized robot data, but this serial execution pipeline cannot efficiently and continuously process the large-scale data stream. To establish a sustainable data processing pipeline and accelerate it, we present EgoWhale, a high-throughput pipeline that combines asynchronous pipeline parallelism with GPU-accelerated execution. EgoWhale runs independent stages concurrently, reuses loaded models across episodes, and batches inverse kinematics queries from multiple episodes on the GPU, achieving much higher throughput while maintaining the quality of the synthesized results. We conduct evaluations on three datasets, and the results show that EgoWhale exceeds 100 FPS in end-to-end throughput on an 8-GPU configuration. Compared with the serial Ego2Robot baseline under matched GPU budgets, EgoWhale typically achieves over 6 times higher throughput with equivalent synthesis quality.

## Summary (pipeline, original wording)

_No summary generated._
