# SpliceVarMech: A causal generative framework for mechanistic interpretation of non-canonical splicing variants

- Paper: [10-64898-2026-11-19-767866](https://www.biorxiv.org/content/10.64898/2026.11.19.767866v2)
- Authors: Zein, M., Hassanien, A. E.
- Published: 2026-12-26 · Venue: bioRxiv
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Background: Non-canonical splicing variants occur beyond the conserved dinucleotides flanking splice junctions and are difficult to interpret because disruption scores alone do not explain splice outcomes or quantify uncertainty. Methods: We developed SpliceVarMech, a causal generative framework in which a dual-stream encoder compares the wild-type and mutant sequences and conditional discrete sequence diffusion generates candidate splice outcomes. We then apply Bayesian causal inference to estimate posterior disruption probabilities with 95% credible intervals. The framework reports the predicted splice mechanism together with sequence attribution maps. Results: On a gold-standard cohort of experimentally validated variants from male infertility genes, Bayesian leave-one-out cross-validation on 31 variants yielded an area under the receiver operating characteristic curve of 1.000. We benchmarked 16 individual splice prediction tools on the same cohort, where the highest-performing tool, SpliceAI, achieved 0.619 on its 30 scored variants. Ablation experiments showed that removing individual components reduced discrimination, and a separate evaluation on 54 variants supported the contribution of fine-tuning. In a cross-domain assessment, fine-tuning on BRCA1 saturation genome editing data increased discrimination from 0.722 to 0.840 on 203 held-out variants without architectural modification. Conclusions: SpliceVarMech offers a mechanistic basis for interpreting non-canonical variants and formulating testable hypotheses about their biological consequences. The findings support disease-specific adaptation of the framework for variant analysis across distinct clinical contexts.

## Summary (pipeline, original wording)

_No summary generated._
