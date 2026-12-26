# A phylogeny-aware sequence model captures site-specific conservation and dependencies in bacterial codon choice

- Paper: [10-64898-2026-12-06-771670](https://www.biorxiv.org/content/10.64898/2026.12.06.771670v2)
- Authors: Froehlich, P., Engel, A. J., Kelvin, D., Koeppl, H.
- Published: 2026-12-23 · Venue: bioRxiv
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Beyond strain-specific codon usage bias, evolutionary constraints on translation, transcript structure and cotranslational folding give rise to site-specific conservation and dependencies between codons across a gene. To model these constraints, we train PhyloCodon, a 2.2-billion-parameter model, on unaligned coding sequences from 82,349 bacterial strains to predict codons from proteins and phylogenies. Without explicit conservation supervision, model confidence tracks site-specific conservation of synonymous codon choice in held-out genes. Codon accuracy rises with conservation (58.4-84.5%), reaching maximal error reduction relative to the most-frequent-codon baseline at the most conserved sites. PhyloCodon captures codon ramps and local and long-range dependencies consistent with predicted transcript secondary structure. It generalises to held-out clades up to 0.63 substitutions per site from nearest training relatives and, within training strains, to unseen genes below 10% codon identity to training matches. Here, we show that PhyloCodon learns signatures of evolutionary constraints, using a phylogenetic inductive bias towards homologues' preferred codons.

## Summary (pipeline, original wording)

_No summary generated._
