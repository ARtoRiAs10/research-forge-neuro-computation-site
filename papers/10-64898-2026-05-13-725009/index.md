# MIMoSA: A Tool for Model-Independent Comparison of Transcription Factor Binding Motifs

- Paper: [10-64898-2026-05-13-725009](https://www.biorxiv.org/content/10.64898/2026.05.13.725009v3)
- Authors: Tsukanov, A. V., Levitsky, V. G.
- Published: 2026-12-27 · Venue: bioRxiv
- Citations: 0 (0 influential)
- Rank: #46 · Score: 0.3614
- Topics: EEG/fMRI Analysis

## Abstract

Transcription factors (TFs) can share nucleotide preferences at individual binding site positions yet recognize different nucleotide sequences. Position weight matrices (PWMs) treat each position independently of others. Alternative models capture dependencies between positions, but converting their motifs to PWMs for comparison discards this information. We developed MIMoSA (Model-Independent Motif Similarity Assessment) to compare binding motifs directly through their recognition profiles on common DNA sequences, without converting alternative motifs to PWMs. MIMoSA puts motif scores on a uniform scale and compares aligned recognition profiles where at least one motif reaches the recognition threshold. In the HOCOMOCO database, MIMoSA did not differ significantly from TomTom or MACRO-APE in finding PWM motifs of the same TF. Using 408 human and mouse Bayesian Markov model (BaMM) motifs from the BaMM collection, we assessed how well MIMoSA and TomTom distinguished motifs of TFs in the same family from those of TFs in other classes. MIMoSA with 0th-order and 4th-order BaMM motifs had a slightly higher mean area under the balanced precision-recall curve (AUPRC) than TomTom with 0th-order BaMM motifs; both differences were significant. The increase in mean AUPRC from 0th-order to 4th-order BaMM motifs was small and not significant for MIMoSA. Between the Jun- and CREB-related basic leucine zipper (bZIP) families, MIMoSA with 4th-order BaMM motifs detected significant similarity in 30 of 33 motif pairs, compared with 1 of 33 for TomTom with 0th-order BaMM motifs. For human Jun, the two tools detected significant similarity for different sets of partner motifs. At fixed alignments, including positional dependencies increased motif similarity for all 12 partner motifs detected only by MIMoSA and decreased it for all 4 partner motifs detected only by TomTom. MIMoSA is available at https://github.com/ubercomrade/mimosa.

## Summary (pipeline, original wording)

- **Problem:** Transcription factors (TFs) can share nucleotide preferences at individual binding site positions yet recognize different nucleotide sequences.
- **Method:** We developed MIMoSA (Model-Independent Motif Similarity Assessment) to compare binding motifs directly through their recognition profiles on common DNA sequences, without converting alternative motifs to PWMs.
- **Key result:** Using 408 human and mouse Bayesian Markov model (BaMM) motifs from the BaMM collection, we assessed how well MIMoSA and TomTom distinguished motifs of TFs in the same family from those of TFs in other classes.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://www.biorxiv.org/content/10.64898/2026.05.13.725009v3
- **Key numbers:**
  - 408 reported value — Using 408 human and mouse Bayesian Markov model (BaMM) motifs from the BaMM collection, we assessed how well MIMoSA and TomTom distinguished motifs of TFs in the same family from those of TFs in other (source: https://www.biorxiv.org/content/10.64898/2026.05.13.725009v3)
  - 30 reported value — Between the Jun- and CREB-related basic leucine zipper (bZIP) families, MIMoSA with 4th-order BaMM motifs detected significant similarity in 30 of 33 motif pairs, compared with 1 of 33 for TomTom with (source: https://www.biorxiv.org/content/10.64898/2026.05.13.725009v3)
  - 33 reported value — Between the Jun- and CREB-related basic leucine zipper (bZIP) families, MIMoSA with 4th-order BaMM motifs detected significant similarity in 30 of 33 motif pairs, compared with 1 of 33 for TomTom with (source: https://www.biorxiv.org/content/10.64898/2026.05.13.725009v3)
  - 33 reported value — Between the Jun- and CREB-related basic leucine zipper (bZIP) families, MIMoSA with 4th-order BaMM motifs detected significant similarity in 30 of 33 motif pairs, compared with 1 of 33 for TomTom with (source: https://www.biorxiv.org/content/10.64898/2026.05.13.725009v3)
  - 12 reported value — At fixed alignments, including positional dependencies increased motif similarity for all 12 partner motifs detected only by MIMoSA and decreased it for all 4 partner motifs detected only by TomTom. (source: https://www.biorxiv.org/content/10.64898/2026.05.13.725009v3)

## Buildability

- Method family: eeg_decoding
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (eeg_decoding)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (eeg_decoding)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We developed MIMoSA (Model-Independent Motif Similarity Assessment) to compare binding motifs directly through their recognition profiles on common DNA sequences, without converting alternative motifs to PWMs.; Using 408 human and mouse Bayesian Markov model (BaMM) motifs from the BaMM collection, we assessed how well MIMoSA and TomTom distinguished motifs of TFs in the same family from those of TFs in other classes.; At fixed alignments, including positional dependencies increased motif similarity for all 12 partner motifs detected only by MIMoSA and decreased it for all 4 partner motifs detected only by TomTom.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template eeg_decoding
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
