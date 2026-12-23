# Foundation Models and Natural Benchmarks for Image Vertical Federated Learning: When Is One Upload Enough?

- Paper: [2612.37342](https://arxiv.org/abs/2612.37342v1)
- Authors: Xavier Desprez, Oudom Kem
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #46 · Score: 0.3134
- Topics: Connectomics

## Abstract

Few public image datasets are naturally partitioned across parties, so image vertical federated learning (VFL) methods are mostly evaluated on synthetic splits of centralized datasets. Such splits can make parties strongly complementary: on CIFAR-100, four quadrants give 17 to 22 accuracy points more than one with frozen encoders. We curate three natural benchmarks from existing datasets, in which parties hold different observations of each entity (satellite revisits, two satellite sensors, and a clinical and a dermoscopic photograph of each skin lesion). Their parties are far less complementary. On these benchmarks, we compare the main VFL methods with FedOnce-FM, in which each party uploads frozen features of a public foundation model once. No tested method without a foundation encoder beats it on the primary metric; on VertiBench Satellite, it leads the reproduced split learning by 4.3 accuracy points. Adapting the foundation encoder by split learning, about a thousand messages with every party online, brought at most a small gain on the satellite benchmarks (under 2 points on VertiBench Satellite, uncertain on WorldStrat). On dermatology, where it helped, parties that adapted their encoders locally without labels before a single upload came within 1 point of it in an exploratory variant. Image VFL methods should therefore be judged on natural views, against one upload of frozen or locally adapted features.

## Summary (pipeline, original wording)

- **Problem:** Few public image datasets are naturally partitioned across parties, so image vertical federated learning (VFL) methods are mostly evaluated on synthetic splits of centralized datasets.
- **Method:** Such splits can make parties strongly complementary: on CIFAR-100, four quadrants give 17 to 22 accuracy points more than one with frozen encoders.
- **Key result:** Such splits can make parties strongly complementary: on CIFAR-100, four quadrants give 17 to 22 accuracy points more than one with frozen encoders.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** CIFAR-10, CIFAR-100
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37342v1
- **Key numbers:**
  - 100 reported value — Such splits can make parties strongly complementary: on CIFAR-100, four quadrants give 17 to 22 accuracy points more than one with frozen encoders. (source: https://arxiv.org/abs/2612.37342v1)
  - 17 reported value — Such splits can make parties strongly complementary: on CIFAR-100, four quadrants give 17 to 22 accuracy points more than one with frozen encoders. (source: https://arxiv.org/abs/2612.37342v1)
  - 22 reported value — Such splits can make parties strongly complementary: on CIFAR-100, four quadrants give 17 to 22 accuracy points more than one with frozen encoders. (source: https://arxiv.org/abs/2612.37342v1)
  - 4.3 reported value — No tested method without a foundation encoder beats it on the primary metric; on VertiBench Satellite, it leads the reproduced split learning by 4.3 accuracy points. (source: https://arxiv.org/abs/2612.37342v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We curate three natural benchmarks from existing datasets, in which parties hold different observations of each entity (satellite revisits, two satellite sensors, and a clinical and a dermoscopic photograph of each skin ; On these benchmarks, we compare the main VFL methods with FedOnce-FM, in which each party uploads frozen features of a public foundation model once.; No tested method without a foundation encoder beats it on the primary metric; on VertiBench Satellite, it leads the reproduced split learning by 4.3 accuracy points.; Adapting the foundation encoder by split learning, about a thousand messages with every party online, brought at most a small gain on the satellite benchmarks (under 2 points on VertiBench Satellite, uncertain on WorldSt
- Inputs: paper abstract and metadata; dataset: CIFAR-10; dataset: CIFAR-100
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
