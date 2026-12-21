# Iterative Structure-Guided Design of Small Molecules That Disrupt a Pathogenic RNA-Protein Interaction

- Paper: [10-64898-2026-12-17-774848](https://www.biorxiv.org/content/10.64898/2026.12.17.774848v1)
- Authors: Shan, J., Taghavi, A., Choudhary, S., Chen, J. L., Sung, K., Benhamou, R. I., Fountain, M. A., Childs-Disney, J. L., Disney, M. D.
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #38 · Score: 0.2761
- Topics: EEG/fMRI Analysis

## Abstract

Structure-guided medicinal chemistry has transformed the discovery of small molecules targeting proteins, yet its application to RNA remains limited by conformational dynamics and a scarcity of experimentally characterized RNA-ligand complexes. Here, we demonstrate that successive rounds of NMR-guided medicinal chemistry can transform a weak RNA-binding screening hit into a potent modulator of a disease-causing RNA. Targeting the expanded r(CUG) repeat responsible for myotonic dystrophy type 1, we identified a quinazoline scaffold that selectively recognizes repeating U/U internal loops. NMR-restrained structural models of three successive RNA-ligand complexes revealed conserved recognition elements and chemically accessible growth vectors that guided iterative ligand optimization. Integration of these structural insights with high-throughput synthesis afforded a monovalent small molecule with a greater than 150-fold improvement in biochemical potency over the initial hit. Remarkably, the final round of optimization enhanced inhibition of the RNA-protein interaction by over 60-fold without a corresponding increase in apparent RNA-binding affinity, accompanied by more extensive perturbations of neighboring base pairs involved in protein recognition. The optimized compound inhibited the pathogenic RNA-protein interaction in vitro and in cells with IC50 values of 0.6 M and 3 M, respectively, and rescued multiple alternative splicing defects in patient-derived myoblasts. These findings establish a framework for iterative structure-guided medicinal chemistry of RNA and highlight the potential to optimize biological activity through modulation of the local RNA environment beyond improvements in binding affinity.

## Summary (pipeline, original wording)

- **Problem:** Structure-guided medicinal chemistry has transformed the discovery of small molecules targeting proteins, yet its application to RNA remains limited by conformational dynamics and a scarcity of experimentally characterized RNA-ligand complexes.
- **Method:** Here, we demonstrate that successive rounds of NMR-guided medicinal chemistry can transform a weak RNA-binding screening hit into a potent modulator of a disease-causing RNA.
- **Key result:** Targeting the expanded r(CUG) repeat responsible for myotonic dystrophy type 1, we identified a quinazoline scaffold that selectively recognizes repeating U/U internal loops.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Structure-guided medicinal chemistry has transformed the discovery of small molecules targeting proteins, yet its application to RNA remains limited by conformational dynamics and a scarcity of experimentally characterized RNA-ligand complexes.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://www.biorxiv.org/content/10.64898/2026.12.17.774848v1
- **Key numbers:**
  - 150 reported value — Integration of these structural insights with high-throughput synthesis afforded a monovalent small molecule with a greater than 150-fold improvement in biochemical potency over the initial hit. (source: https://www.biorxiv.org/content/10.64898/2026.12.17.774848v1)
  - 60 reported value — Remarkably, the final round of optimization enhanced inhibition of the RNA-protein interaction by over 60-fold without a corresponding increase in apparent RNA-binding affinity, accompanied by more ex (source: https://www.biorxiv.org/content/10.64898/2026.12.17.774848v1)
  - 0.6 reported value (M) — The optimized compound inhibited the pathogenic RNA-protein interaction in vitro and in cells with IC50 values of 0.6 M and 3 M, respectively, and rescued multiple alternative splicing defects in pati (source: https://www.biorxiv.org/content/10.64898/2026.12.17.774848v1)
  - 3 reported value (M) — The optimized compound inhibited the pathogenic RNA-protein interaction in vitro and in cells with IC50 values of 0.6 M and 3 M, respectively, and rescued multiple alternative splicing defects in pati (source: https://www.biorxiv.org/content/10.64898/2026.12.17.774848v1)

## Buildability

- Method family: eeg_decoding
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (eeg_decoding)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (eeg_decoding); +1: practical cues: design, optimization, application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Structure-guided medicinal chemistry has transformed the discovery of small molecules targeting proteins, yet its application to RNA remains limited by conformational dynamics and a scarcity of experimentally characteriz; Here, we demonstrate that successive rounds of NMR-guided medicinal chemistry can transform a weak RNA-binding screening hit into a potent modulator of a disease-causing RNA.; Targeting the expanded r(CUG) repeat responsible for myotonic dystrophy type 1, we identified a quinazoline scaffold that selectively recognizes repeating U/U internal loops.; Remarkably, the final round of optimization enhanced inhibition of the RNA-protein interaction by over 60-fold without a corresponding increase in apparent RNA-binding affinity, accompanied by more extensive perturbation
- Inputs: paper abstract and metadata; toy/synthetic inputs per template eeg_decoding
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
