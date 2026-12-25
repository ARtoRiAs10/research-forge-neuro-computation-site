# What Does Domain Knowledge Add to a Small Protein Language Model?

- Paper: [2612.39698](https://arxiv.org/abs/2612.39698v1)
- Authors: Ramayanam Naga Achyuth, Hitaeshi Sehgal, Tirtharaj Dash, Nilanjana Maji
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #27 · Score: 0.3751
- Topics: Connectomics

## Abstract

Protein language models (pLMs) learn from sequences alone, while much of what is known about proteins is held in curated resources such as the Gene Ontology (GO) and UniProt. Adding such knowledge is common; what it adds is often unclear. We give a formal account that separates knowledge computed from the sequence, knowledge from independent evidence and knowledge that shares its source with the labels, and that predicts a different pattern of gains for each. We tested these patterns on ESM-2 (8M parameters) and a k-mer encoder, with three knowledge sources (a GO graph, UniProt sequence features and biophysical descriptors) and four tasks (membrane versus soluble localisation, enzyme commission (EC) numbers, protein abundance and secondary structure). With ESM-2, no source gave a gain larger than the variation between random seeds on EC numbers, abundance or secondary structure, and GO did not help localisation. On EC numbers the same GO branch multiplied the k-mer encoder's area under the precision-recall curve by 3.6, yet left it far below ESM-2. On localisation, UniProt features raised the weighted F1 score from 92.5 to 96.9 with ESM-2 and from 78.3 to 98.8 with the k-mer encoder. Removing the curated subcellular location, the field the labels were derived from, and keeping every other input took ESM-2 to 91.8, below the sequence-only model, and the k-mer encoder to 87.7, still 9.4 points above sequence alone, a gain from inputs we did not remove one at a time. An untrained rule on one UniProt annotation reached 91.3% accuracy, against 92.5% for sequence alone. What knowledge adds therefore depends on its provenance and on what the encoder can already compute. We recommend knowledge-only baselines, removal of label-derived fields and a statement of provenance for every input.

## Summary (pipeline, original wording)

- **Problem:** Protein language models (pLMs) learn from sequences alone, while much of what is known about proteins is held in curated resources such as the Gene Ontology (GO) and UniProt.
- **Method:** Adding such knowledge is common; what it adds is often unclear.
- **Key result:** We tested these patterns on ESM-2 (8M parameters) and a k-mer encoder, with three knowledge sources (a GO graph, UniProt sequence features and biophysical descriptors) and four tasks (membrane versus soluble localisation, enzyme commission (EC) numbers, protein abundance and secondary structure).
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39698v1
- **Key numbers:**
  - 8 reported value (M) — We tested these patterns on ESM-2 (8M parameters) and a k-mer encoder, with three knowledge sources (a GO graph, UniProt sequence features and biophysical descriptors) and four tasks (membrane versus  (source: https://arxiv.org/abs/2612.39698v1)
  - 3.6 reported value — On EC numbers the same GO branch multiplied the k-mer encoder's area under the precision-recall curve by 3.6, yet left it far below ESM-2. (source: https://arxiv.org/abs/2612.39698v1)
  - 92.5 reported value — On localisation, UniProt features raised the weighted F1 score from 92.5 to 96.9 with ESM-2 and from 78.3 to 98.8 with the k-mer encoder. (source: https://arxiv.org/abs/2612.39698v1)
  - 96.9 reported value — On localisation, UniProt features raised the weighted F1 score from 92.5 to 96.9 with ESM-2 and from 78.3 to 98.8 with the k-mer encoder. (source: https://arxiv.org/abs/2612.39698v1)
  - 78.3 reported value — On localisation, UniProt features raised the weighted F1 score from 92.5 to 96.9 with ESM-2 and from 78.3 to 98.8 with the k-mer encoder. (source: https://arxiv.org/abs/2612.39698v1)
  - 98.8 reported value — On localisation, UniProt features raised the weighted F1 score from 92.5 to 96.9 with ESM-2 and from 78.3 to 98.8 with the k-mer encoder. (source: https://arxiv.org/abs/2612.39698v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We give a formal account that separates knowledge computed from the sequence, knowledge from independent evidence and knowledge that shares its source with the labels, and that predicts a different pattern of gains for e; We tested these patterns on ESM-2 (8M parameters) and a k-mer encoder, with three knowledge sources (a GO graph, UniProt sequence features and biophysical descriptors) and four tasks (membrane versus soluble localisation; On EC numbers the same GO branch multiplied the k-mer encoder's area under the precision-recall curve by 3.6, yet left it far below ESM-2.; Removing the curated subcellular location, the field the labels were derived from, and keeping every other input took ESM-2 to 91.8, below the sequence-only model, and the k-mer encoder to 87.7, still 9.4 points above se; We recommend knowledge-only baselines, removal of label-derived fields and a statement of provenance for every input.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
