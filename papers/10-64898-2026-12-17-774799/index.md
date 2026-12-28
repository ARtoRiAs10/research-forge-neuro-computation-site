# CoVEvoAgent: linking a quantitative protein language model to traceable LLM reporting for SARS-CoV-2 genomic surveillance

- Paper: [10-64898-2026-12-17-774799](https://www.biorxiv.org/content/10.64898/2026.12.17.774799v1)
- Authors: Xu, X., Wang, Y., Shen, Y., Yang, S., Chen, Y., Zhang, X., Zhao, W., Zhou, B., Cao, J., Lou, Y., He, Q., Zhou, Z.
- Published: 2026-12-25 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Genomic surveillance of fast-evolving viruses generates sequences far faster than their functional consequences can be interpreted. Surveillance claims often lack traceable numerical support: protein language models (PLMs) predict mutation effects without report-level auditability, and reporting systems retrieve evidence without auditing numerical claims. We therefore propose CoVEvoAgent, a surveillance system for SARS-CoV-2 with three components: CoVEvo, a sequence-only PLM; an external evaluation layer; and a traceable reporting layer. Built on ESM2-650M, CoVEvo is trained in two stages: domain-adaptive pretraining (DAPT), then supervised fine-tuning (SFT). We collected 17.4 million spike sequences and 29,051 deep mutational scanning (DMS) labels. After DAPT, zero-shot ProteinGym binding correlation rose from -0.018 to 0.440. After SFT, CoVEvo achieved within-target Spearman correlations of 0.666 for receptor binding, 0.671 for protein expression and 0.165 for antibody escape. At the external evaluation layer, embedding distances correlated with titer-derived serological distances at 0.575 after SFT. At the reporting layer, the single agent retrieves numerical evidence and abstains when support is absent; 99.8% of numerical claims were tool-traced in the tool-guarded condition, and all 12 guarded briefs stated required abstentions. CoVEvoAgent is a trustworthy AI system and evaluation framework grounded in real-world genomic surveillance: it integrates sequence-based prediction, independent external validation and claim-level traceability into one workflow, and delivers a ranked, source-linked shortlist for phenotypic follow-up.

## Summary (pipeline, original wording)

_No summary generated._
