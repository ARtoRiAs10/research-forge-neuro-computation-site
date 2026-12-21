# Semi-automated phenotyping of the gastropod shell from the geometry of the conchospiral

- Paper: [10-64898-2026-12-04-771344](https://www.biorxiv.org/content/10.64898/2026.12.04.771344v2)
- Authors: Gerber, S., Allexandre, I., Zaharias, P.
- Published: 2026-12-18 · Venue: bioRxiv
- Citations: 0 (0 influential)
- Rank: #50 · Score: 0.2701
- Topics: Connectomics

## Abstract

We describe a protocol for the semi-automated phenotyping of gastropod shells. From a 3D model of a shell reconstructed from computed tomography (CT) data, the digitized spiral suture allows placing the model in standard orientation based on the differential geometric properties of the conchospiral. Within this standard reference frame, virtual shell sections containing the coiling axis are obtained and the inner and outer surface outlines of the shell are automatically landmarked at high-density using a radius-based neighborhood search applied to a specified subset of the mesh vertices. Configurations of landmarks and semi-landmarks can then be processed with the tools of geometric morphometrics to provide detailed, longitudinal information on size and shape ontogenetic variation. While the overall approach rests on the geometry of the conchospiral, it is shown to be robust to allometric variation in the rates of shell expansion and translation, as well as to the presence of ornamentation and lateral shell 'compression'. The protocol is therefore applicable, in principle, to a broad range of gastropod and other mollusc shell shapes.

## Summary (pipeline, original wording)

- **Problem:** We describe a protocol for the semi-automated phenotyping of gastropod shells.
- **Method:** From a 3D model of a shell reconstructed from computed tomography (CT) data, the digitized spiral suture allows placing the model in standard orientation based on the differential geometric properties of the conchospiral.
- **Key result:** From a 3D model of a shell reconstructed from computed tomography (CT) data, the digitized spiral suture allows placing the model in standard orientation based on the differential geometric properties of the conchospiral.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://www.biorxiv.org/content/10.64898/2026.12.04.771344v2

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We describe a protocol for the semi-automated phenotyping of gastropod shells.; Configurations of landmarks and semi-landmarks can then be processed with the tools of geometric morphometrics to provide detailed, longitudinal information on size and shape ontogenetic variation.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
