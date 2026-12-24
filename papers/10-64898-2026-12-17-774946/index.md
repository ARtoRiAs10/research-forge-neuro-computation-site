# Pandia: rotating and orienting circular genomes for multiple sequence alignment by progressive variation-graph alignment

- Paper: [10-64898-2026-12-17-774946](https://www.biorxiv.org/content/10.64898/2026.12.17.774946v1)
- Authors: Balicki, A., Jorgensen, A., Vogel, N., Rubin, J., Sackett, P. W., Renaud, G.
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #42 · Score: 0.3595
- Topics: Connectomics

## Abstract

Circular genomes, such as mitochondrial genomes, are stored as linear sequences that start at an arbitrary position and are given on an arbitrary strand. A multiple sequence alignment (MSA) of downloaded records therefore combines sequences that differ in rotation and strand, lowering its quality. General-purpose MSA programs can reverse-complement a sequence but cannot rotate it, whereas MARS, a dedicated tool for rotating circular sequences, does not change their orientation. This study presents Pandia, which rotates and reverse-complements a set of circular genomes into a common frame before MSA. Pandia orders the sequences along a neighbor-joining tree built from strand- and rotation-invariant k-mer distances, grows a variation graph by aligning the sequences in this order with vg giraffe, and cuts every sequence at the position homologous to a common start, in a common orientation. Because of this order, each sequence is aligned to a graph that usually already contains close relatives. Pandia was compared with MARS on 142 benchmark cases, comprising 80 simulated sets and 62 manipulated empirical sets of 6 to 136 animal mitogenomes. Pandia oriented every sequence correctly in every case. The two tools were ranked by orientation accuracy first and then by the weighted column entropy of the MAFFT alignment of the output. By this ranking, Pandia was better than MARS in 76 cases and tied in 66; MARS was better in none. On sets in which about half of the sequences had been reverse-complemented, MARS left the input orientation unchanged. As a result, 10 to 50% of the sequences in each set remained on the strand opposite to the rest. In terms of run time, Pandia was a median of 6.5 times faster than MARS (3.4 h versus 24.7 h over all cases). Pandia is implemented in Python, uses vg v1.79.0 and is available at https://github.com/grenaud/pandia.

## Summary (pipeline, original wording)

- **Problem:** Circular genomes, such as mitochondrial genomes, are stored as linear sequences that start at an arbitrary position and are given on an arbitrary strand.
- **Method:** A multiple sequence alignment (MSA) of downloaded records therefore combines sequences that differ in rotation and strand, lowering its quality.
- **Key result:** Pandia was compared with MARS on 142 benchmark cases, comprising 80 simulated sets and 62 manipulated empirical sets of 6 to 136 animal mitogenomes.
- **Claimed novelty:** The two tools were ranked by orientation accuracy first and then by the weighted column entropy of the MAFFT alignment of the output.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** As a result, 10 to 50% of the sequences in each set remained on the strand opposite to the rest.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://www.biorxiv.org/content/10.64898/2026.12.17.774946v1
- **Key numbers:**
  - 142 reported value — Pandia was compared with MARS on 142 benchmark cases, comprising 80 simulated sets and 62 manipulated empirical sets of 6 to 136 animal mitogenomes. (source: https://www.biorxiv.org/content/10.64898/2026.12.17.774946v1)
  - 80 reported value — Pandia was compared with MARS on 142 benchmark cases, comprising 80 simulated sets and 62 manipulated empirical sets of 6 to 136 animal mitogenomes. (source: https://www.biorxiv.org/content/10.64898/2026.12.17.774946v1)
  - 62 reported value — Pandia was compared with MARS on 142 benchmark cases, comprising 80 simulated sets and 62 manipulated empirical sets of 6 to 136 animal mitogenomes. (source: https://www.biorxiv.org/content/10.64898/2026.12.17.774946v1)
  - 136 reported value — Pandia was compared with MARS on 142 benchmark cases, comprising 80 simulated sets and 62 manipulated empirical sets of 6 to 136 animal mitogenomes. (source: https://www.biorxiv.org/content/10.64898/2026.12.17.774946v1)
  - 76 reported value — By this ranking, Pandia was better than MARS in 76 cases and tied in 66; MARS was better in none. (source: https://www.biorxiv.org/content/10.64898/2026.12.17.774946v1)
  - 66 reported value — By this ranking, Pandia was better than MARS in 76 cases and tied in 66; MARS was better in none. (source: https://www.biorxiv.org/content/10.64898/2026.12.17.774946v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: benchmark, fast
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Pandia orders the sequences along a neighbor-joining tree built from strand- and rotation-invariant k-mer distances, grows a variation graph by aligning the sequences in this order with vg giraffe, and cuts every sequenc; The two tools were ranked by orientation accuracy first and then by the weighted column entropy of the MAFFT alignment of the output.; By this ranking, Pandia was better than MARS in 76 cases and tied in 66; MARS was better in none.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
