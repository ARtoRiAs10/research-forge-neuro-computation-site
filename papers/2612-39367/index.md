# Cluster Structure Predicts and Improves Transfer Across Graphs

- Paper: [2612.39367](https://arxiv.org/abs/2612.39367v1)
- Authors: Ayan Chatterjee
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #25 · Score: 0.3767
- Topics: Connectomics

## Abstract

Graph foundation models (GFMs) must classify the nodes of graphs they were not trained on, from a few labels per class. We show that cluster structure helps them in two places, at test time and in pretraining, and that in both what counts is whether the clusters follow the new graph's classes. At test time, we treat the clusters of the target graph, found without labels, as domains under label shift. We prove that re-weighting a model's posterior by the class prior of its cluster is then at least as accurate as both the model and the purity of the clusters, with a gain bounded by how much the clusters depend on the classes. Cluster-prior inference (CPI), a training-free step built on this result, runs after any model that outputs class scores. With every confirmatory test registered before it was run, CPI raised the few-shot accuracy of GraphAny, a published GFM, by 1.9 points over 16 graphs with up to 2.4 million nodes (95% CI 0.8 to 3.1, better on 13; 7.5 points on ogbn-arxiv) and that of four simpler models by 1.7 to 3.7 points. The gain grew with the class dependence of the clusters, as the bound predicts. In pretraining, raising the weight of a prototype loss shared across source graphs raised accuracy on 12 held-out graphs by 4.5 points on average, but the change on each graph followed the change in agreement between its clusters and its classes (Spearman 0.82), not the change in how tight the clusters were (0.09). Shuffled clusters lowered every model's accuracy under CPI, and frozen encoders like ours still trail their own input features on average.

## Summary (pipeline, original wording)

- **Problem:** Graph foundation models (GFMs) must classify the nodes of graphs they were not trained on, from a few labels per class.
- **Method:** We show that cluster structure helps them in two places, at test time and in pretraining, and that in both what counts is whether the clusters follow the new graph's classes.
- **Key result:** With every confirmatory test registered before it was run, CPI raised the few-shot accuracy of GraphAny, a published GFM, by 1.9 points over 16 graphs with up to 2.4 million nodes (95% CI 0.8 to 3.1, better on 13; 7.5 points on ogbn-arxiv) and that of four simpler models by 1.7 to 3.7 points.
- **Claimed novelty:** We show that cluster structure helps them in two places, at test time and in pretraining, and that in both what counts is whether the clusters follow the new graph's classes.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39367v1
- **Key numbers:**
  - 1.9 reported value — With every confirmatory test registered before it was run, CPI raised the few-shot accuracy of GraphAny, a published GFM, by 1.9 points over 16 graphs with up to 2.4 million nodes (95% CI 0.8 to 3.1,  (source: https://arxiv.org/abs/2612.39367v1)
  - 16 reported value — With every confirmatory test registered before it was run, CPI raised the few-shot accuracy of GraphAny, a published GFM, by 1.9 points over 16 graphs with up to 2.4 million nodes (95% CI 0.8 to 3.1,  (source: https://arxiv.org/abs/2612.39367v1)
  - 2.4 reported value — With every confirmatory test registered before it was run, CPI raised the few-shot accuracy of GraphAny, a published GFM, by 1.9 points over 16 graphs with up to 2.4 million nodes (95% CI 0.8 to 3.1,  (source: https://arxiv.org/abs/2612.39367v1)
  - 95 reported value (%) — With every confirmatory test registered before it was run, CPI raised the few-shot accuracy of GraphAny, a published GFM, by 1.9 points over 16 graphs with up to 2.4 million nodes (95% CI 0.8 to 3.1,  (source: https://arxiv.org/abs/2612.39367v1)
  - 0.8 reported value — With every confirmatory test registered before it was run, CPI raised the few-shot accuracy of GraphAny, a published GFM, by 1.9 points over 16 graphs with up to 2.4 million nodes (95% CI 0.8 to 3.1,  (source: https://arxiv.org/abs/2612.39367v1)
  - 3.1 reported value — With every confirmatory test registered before it was run, CPI raised the few-shot accuracy of GraphAny, a published GFM, by 1.9 points over 16 graphs with up to 2.4 million nodes (95% CI 0.8 to 3.1,  (source: https://arxiv.org/abs/2612.39367v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We show that cluster structure helps them in two places, at test time and in pretraining, and that in both what counts is whether the clusters follow the new graph's classes.; At test time, we treat the clusters of the target graph, found without labels, as domains under label shift.; We prove that re-weighting a model's posterior by the class prior of its cluster is then at least as accurate as both the model and the purity of the clusters, with a gain bounded by how much the clusters depend on the c; Cluster-prior inference (CPI), a training-free step built on this result, runs after any model that outputs class scores.; With every confirmatory test registered before it was run, CPI raised the few-shot accuracy of GraphAny, a published GFM, by 1.9 points over 16 graphs with up to 2.4 million nodes (95% CI 0.8 to 3.1, better on 13; 7.5 po; In pretraining, raising the weight of a prototype loss shared across source graphs raised accuracy on 12 held-out graphs by 4.5 points on average, but the change on each graph followed the change in agreement between its
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
