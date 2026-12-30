# US-Flexalign: a unified platform for flexible structure alignment of proteins and RNAs

- Paper: [10-64898-2026-12-20-775544](https://www.biorxiv.org/content/10.64898/2026.12.20.775544v1)
- Authors: Zhu, Y., Yan, S., Zhang, X., Zhang, Y., Zhang, C.
- Published: 2026-12-25 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #37 · Score: 0.3697
- Topics: Computational Neuroscience Models

## Abstract

The rapid expansion of structural data in the post-AlphaFold era, coupled with intrinsic macromolecular flexibility, poses significant challenges for conventional rigid-body alignment methods to detect remote homologs across conformational shifts. This issue is particularly pronounced for RNAs and RNA-protein complexes, which generally demonstrate a greater level of flexibility compared to proteins. Here, we present US-Flexalign, the first universal platform for the flexible structural alignment of proteins and RNAs within a unified TM-score framework. US-Flexalign integrates an incremental rigid-body alignment algorithm for recursive hinge identification, followed by fragment-level realignment and fine-grained fragment chaining. Compared to the best aligners for protein and RNA, US-Flexalign achieves 3.4% to 53.3% higher accuracy than FATCAT and ARTEMIS while reducing runtime by over 75%. Moreover, US-Flexalign effectively detects elusive remote homologs and accommodates structural discontinuities in experimental models. Available both as a standalone tool at https://github.com/huiwenke/USFlexalign and as a new component of the US-align webserver at https://zhanggroup.org/US-Flexalign/, US-Flexalign provides a scalable solution for high-throughput macromolecular comparison.

## Summary (pipeline, original wording)

- **Problem:** The rapid expansion of structural data in the post-AlphaFold era, coupled with intrinsic macromolecular flexibility, poses significant challenges for conventional rigid-body alignment methods to detect remote homologs across conformational shifts.
- **Method:** Here, we present US-Flexalign, the first universal platform for the flexible structural alignment of proteins and RNAs within a unified TM-score framework.
- **Key result:** Compared to the best aligners for protein and RNA, US-Flexalign achieves 3.4% to 53.3% higher accuracy than FATCAT and ARTEMIS while reducing runtime by over 75%.
- **Claimed novelty:** Here, we present US-Flexalign, the first universal platform for the flexible structural alignment of proteins and RNAs within a unified TM-score framework.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://www.biorxiv.org/content/10.64898/2026.12.20.775544v1
- **Key numbers:**
  - 3.4 reported value (%) — Compared to the best aligners for protein and RNA, US-Flexalign achieves 3.4% to 53.3% higher accuracy than FATCAT and ARTEMIS while reducing runtime by over 75%. (source: https://www.biorxiv.org/content/10.64898/2026.12.20.775544v1)
  - 53.3 reported value (%) — Compared to the best aligners for protein and RNA, US-Flexalign achieves 3.4% to 53.3% higher accuracy than FATCAT and ARTEMIS while reducing runtime by over 75%. (source: https://www.biorxiv.org/content/10.64898/2026.12.20.775544v1)
  - 75 reported value (%) — Compared to the best aligners for protein and RNA, US-Flexalign achieves 3.4% to 53.3% higher accuracy than FATCAT and ARTEMIS while reducing runtime by over 75%. (source: https://www.biorxiv.org/content/10.64898/2026.12.20.775544v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here, we present US-Flexalign, the first universal platform for the flexible structural alignment of proteins and RNAs within a unified TM-score framework.; US-Flexalign integrates an incremental rigid-body alignment algorithm for recursive hinge identification, followed by fragment-level realignment and fine-grained fragment chaining.; Compared to the best aligners for protein and RNA, US-Flexalign achieves 3.4% to 53.3% higher accuracy than FATCAT and ARTEMIS while reducing runtime by over 75%.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
