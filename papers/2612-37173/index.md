# KV Thickets: Task Experts from Random Prefix-Cache Perturbations

- Paper: [2612.37173](https://arxiv.org/abs/2612.37173v1)
- Authors: Liyao Wu, Gutao Tao, Ruixuan Zhang, Daming Cao, Chonghan Liu, Jiahao Zheng, Chongyang Gao, Yiguo Qiao, Xu Yang
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #23 · Score: 0.3737
- Topics: Computational Neuroscience Models

## Abstract

Neural Thickets (NT) reveals dense populations of task experts (candidates that outperform the baseline on a given task) around model weights, but whether weight space is unique in this respect remains unknown. We therefore introduce KV Thickets, which searches the neighborhood of given key-value (KV) states by independently sampling perturbations, selecting candidates on labeled examples, and reusing them across inputs. Under a matched search protocol, KV achieves a higher mean expert density than NT (33.40% versus 21.00%), with an overall scaling trend toward denser expert populations in larger, more performant models, similar to that observed in NT. The resulting selected KV votes improve task scores over the unperturbed baseline by +3.45 points (versus +5.15 for NT). By supporting the evaluation of distinct experts in batches under shared model weights, KV avoids NT's candidate-specific weight loading and reduces total search time by 28.5% across seven models evaluated on the same seven tasks. These findings establish fixed-prefix KV states as another expert-rich space, with reusable experts and shared-weight batching providing a practical foundation for industrial language-model-as-a-service (LMaaS) systems.

## Summary (pipeline, original wording)

- **Problem:** Neural Thickets (NT) reveals dense populations of task experts (candidates that outperform the baseline on a given task) around model weights, but whether weight space is unique in this respect remains unknown.
- **Method:** We therefore introduce KV Thickets, which searches the neighborhood of given key-value (KV) states by independently sampling perturbations, selecting candidates on labeled examples, and reusing them across inputs.
- **Key result:** Neural Thickets (NT) reveals dense populations of task experts (candidates that outperform the baseline on a given task) around model weights, but whether weight space is unique in this respect remains unknown.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Neural Thickets (NT) reveals dense populations of task experts (candidates that outperform the baseline on a given task) around model weights, but whether weight space is unique in this respect remains unknown.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37173v1
- **Key numbers:**
  - 33.4 reported value (%) — Under a matched search protocol, KV achieves a higher mean expert density than NT (33.40% versus 21.00%), with an overall scaling trend toward denser expert populations in larger, more performant mode (source: https://arxiv.org/abs/2612.37173v1)
  - 21.0 reported value (%) — Under a matched search protocol, KV achieves a higher mean expert density than NT (33.40% versus 21.00%), with an overall scaling trend toward denser expert populations in larger, more performant mode (source: https://arxiv.org/abs/2612.37173v1)
  - 3.45 reported value — The resulting selected KV votes improve task scores over the unperturbed baseline by +3.45 points (versus +5.15 for NT). (source: https://arxiv.org/abs/2612.37173v1)
  - 5.15 reported value — The resulting selected KV votes improve task scores over the unperturbed baseline by +3.45 points (versus +5.15 for NT). (source: https://arxiv.org/abs/2612.37173v1)
  - 28.5 reported value (%) — By supporting the evaluation of distinct experts in batches under shared model weights, KV avoids NT's candidate-specific weight loading and reduces total search time by 28.5% across seven models eval (source: https://arxiv.org/abs/2612.37173v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: practical
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We therefore introduce KV Thickets, which searches the neighborhood of given key-value (KV) states by independently sampling perturbations, selecting candidates on labeled examples, and reusing them across inputs.; The resulting selected KV votes improve task scores over the unperturbed baseline by +3.45 points (versus +5.15 for NT).; By supporting the evaluation of distinct experts in batches under shared model weights, KV avoids NT's candidate-specific weight loading and reduces total search time by 28.5% across seven models evaluated on the same se
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
