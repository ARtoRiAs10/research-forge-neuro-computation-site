# CaliciTyper: a command-line tool for dual genotyping and genomic surveillance of noroviruses and sapoviruses

- Paper: [10-64898-2026-12-16-774617](https://www.biorxiv.org/content/10.64898/2026.12.16.774617v1)
- Authors: Fitzpatrick, A. H., Rupnik, A., Crispie, F., Keaveney, S., Cotter, P. D.
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #28 · Score: 0.2809
- Topics: EEG/fMRI Analysis

## Abstract

Norovirus causes approximately 18% of acute gastroenteritis worldwide, while sapovirus causes 4 to 7% of cases, particularly in young children. Both viruses evolve rapidly due to an error prone polymerase and frequent recombination between the polymerase and capsid genes. Emerging variants evade temporal population immunity, necessitating dual typing of both regions during surveillance and outbreaks. Many laboratories rely on web portals or pipelines restricted to norovirus, limiting throughput and reproducibility in routine surveillance. Therefore, there is a need for software to type both genera reproducibly at scale. Here we present CaliciTyper, the first open source containerised command line tool for dual typing of norovirus and sapovirus under current nomenclature. Separate analysis modules assign norovirus immunotypes, screen for novel genotypes or recombination and optionally annotate antigenic sites strictly on norovirus GII.4 capsids. Performance was evaluated on 5,986 GenBank Caliciviridae sequences (5,658 non reference), held out reference viruses, in silico or simulated amplicons and independent panels of post 2024 genomes and full length recombination controls. Concordance with NoroNet was 99.5% for norovirus capsid, 99.8% for norovirus polymerase and 95.7% for sapovirus capsid. Leave one out analysis recovered 99.3% of human norovirus and 94.7% of dual region sapovirus references with zero misassignments, and synthetic consensus perturbations yielded zero misassignments across 3,283 evaluations. Sapovirus polymerase yield was lower (44.9%), reflecting capsid only GenBank entries and incomplete reference coverage. All post 2024 genomes received the correct genotype, with divergent norovirus GII.4 variants withheld or flagged. In total, 38 of 44 amplified assays reached 98.8 to 100.0% precision and simulated capsid amplicons reached 99.9% precision. Recombination screening achieved 87.5% sensitivity and 77.8% specificity on the full length controls. The full set of 5,986 sequences was typed in 20.8 minutes using 426 megabytes of memory. Overall, CaliciTyper provides a reliable and reproducible offline workflow for routine dual typing, and its recombination screening offers a tractable entry point for phylogenetic confirmation of candidate events.

## Summary (pipeline, original wording)

- **Problem:** Norovirus causes approximately 18% of acute gastroenteritis worldwide, while sapovirus causes 4 to 7% of cases, particularly in young children.
- **Method:** Here we present CaliciTyper, the first open source containerised command line tool for dual typing of norovirus and sapovirus under current nomenclature.
- **Key result:** Norovirus causes approximately 18% of acute gastroenteritis worldwide, while sapovirus causes 4 to 7% of cases, particularly in young children.
- **Claimed novelty:** Here we present CaliciTyper, the first open source containerised command line tool for dual typing of norovirus and sapovirus under current nomenclature.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://www.biorxiv.org/content/10.64898/2026.12.16.774617v1
- **Key numbers:**
  - 18 reported value (%) — Norovirus causes approximately 18% of acute gastroenteritis worldwide, while sapovirus causes 4 to 7% of cases, particularly in young children. (source: https://www.biorxiv.org/content/10.64898/2026.12.16.774617v1)
  - 7 reported value (%) — Norovirus causes approximately 18% of acute gastroenteritis worldwide, while sapovirus causes 4 to 7% of cases, particularly in young children. (source: https://www.biorxiv.org/content/10.64898/2026.12.16.774617v1)
  - 986 reported value — Performance was evaluated on 5,986 GenBank Caliciviridae sequences (5,658 non reference), held out reference viruses, in silico or simulated amplicons and independent panels of post 2024 genomes and f (source: https://www.biorxiv.org/content/10.64898/2026.12.16.774617v1)
  - 658 reported value — Performance was evaluated on 5,986 GenBank Caliciviridae sequences (5,658 non reference), held out reference viruses, in silico or simulated amplicons and independent panels of post 2024 genomes and f (source: https://www.biorxiv.org/content/10.64898/2026.12.16.774617v1)
  - 2024 reported value — Performance was evaluated on 5,986 GenBank Caliciviridae sequences (5,658 non reference), held out reference viruses, in silico or simulated amplicons and independent panels of post 2024 genomes and f (source: https://www.biorxiv.org/content/10.64898/2026.12.16.774617v1)
  - 99.5 reported value (%) — Concordance with NoroNet was 99.5% for norovirus capsid, 99.8% for norovirus polymerase and 95.7% for sapovirus capsid. (source: https://www.biorxiv.org/content/10.64898/2026.12.16.774617v1)

## Buildability

- Method family: eeg_decoding
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (eeg_decoding)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (eeg_decoding); +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here we present CaliciTyper, the first open source containerised command line tool for dual typing of norovirus and sapovirus under current nomenclature.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template eeg_decoding
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
