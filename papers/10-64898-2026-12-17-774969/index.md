# Beyond per-plate QC: tracking assay stability and cell line health across longitudinal screening campaigns with CORAL

- Paper: [10-64898-2026-12-17-774969](https://www.biorxiv.org/content/10.64898/2026.12.17.774969v1)
- Authors: Ubale, M., Singhera, F. U., Coleman, A., Huang, M., Coban, S., Bagsic, R., Lee, J. S. H., Chen, X.
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #43 · Score: 0.2737
- Topics: EEG/fMRI Analysis

## Abstract

Cell-based high-throughput screening is used for systematic evaluation of cellular responses to perturbations and conventionally relies on per-experiment quality control (QC) metrics to assess assay performance. This approach may overlook biological (cell line heterogeneity and drift) and technical (changes in instruments or experimental procedures) variability that can alter assay performance across longitudinal campaigns. These changes may remain undetected when examining experimental data in isolation and highlight the necessity for quality assurance (QA) through proactive, longitudinal system-level monitoring and process control. We developed Cell Line Outlier Reporting and Analysis (CORAL), an R Shiny application that combines conventional QC metrics with longitudinal QA. CORAL integrates experimental measurements with laboratory information management system (LIMS)-derived metadata to continuously track assay performance by both cell line and experimental contexts. It generates longitudinal views and flags deviations from user-defined acceptance criteria, supporting the development of QA protocols, control charting and triggers for corrective action. CORAL performance was evaluated using three simulated viability-screening campaigns (PC3 and LNCaP cells) informed by experimental data. In campaign 1, CORAL flagged a plate within an experiment that met Z'-factor acceptance criterion (Z' > 0.5) but fell below the historical average with Z' = 0.56 due to the failed plate with Z' = 0.24 and an average coefficient of variation (CV) of 21.7%. In campaign 2, increased variability in treatment wells was identified despite all experimental Z' factors remaining above the criterion based upon longitudinal deviations and coincided with an experimental modification. In campaign 3, vehicle control signals in LNCaP cells progressively declined accompanied by a decrease in Z'-factor from 0.90 to 0.33 across 16 experiments, while PC3 assay performance remained stable. These simulations demonstrate CORAL's ability to identify both isolated (QC) and systematic failures (QA). By integrating longitudinal QC metrics with pharmacological responses and experimental metadata, CORAL provides a framework for investigating potential sources of variability, especially in small- to mid-sized screening organizations.

## Summary (pipeline, original wording)

- **Problem:** Cell-based high-throughput screening is used for systematic evaluation of cellular responses to perturbations and conventionally relies on per-experiment quality control (QC) metrics to assess assay performance.
- **Method:** We developed Cell Line Outlier Reporting and Analysis (CORAL), an R Shiny application that combines conventional QC metrics with longitudinal QA.
- **Key result:** CORAL performance was evaluated using three simulated viability-screening campaigns (PC3 and LNCaP cells) informed by experimental data.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** These changes may remain undetected when examining experimental data in isolation and highlight the necessity for quality assurance (QA) through proactive, longitudinal system-level monitoring and process control.; In campaign 1, CORAL flagged a plate within an experiment that met Z'-factor acceptance criterion (Z' > 0.5) but fell below the historical average with Z' = 0.56 due to the failed plate with Z' = 0.24 and an average coefficient of variation (CV) of 21.7%.; In campaign 2, increased variability in treatment wells was identified despite all experimental Z' factors remaining above the criterion based upon longitudinal deviations and coincided with an experimental modification.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://www.biorxiv.org/content/10.64898/2026.12.17.774969v1
- **Key numbers:**
  - 0.5 reported value — In campaign 1, CORAL flagged a plate within an experiment that met Z'-factor acceptance criterion (Z' > 0.5) but fell below the historical average with Z' = 0.56 due to the failed plate with Z' = 0.24 (source: https://www.biorxiv.org/content/10.64898/2026.12.17.774969v1)
  - 0.56 reported value — In campaign 1, CORAL flagged a plate within an experiment that met Z'-factor acceptance criterion (Z' > 0.5) but fell below the historical average with Z' = 0.56 due to the failed plate with Z' = 0.24 (source: https://www.biorxiv.org/content/10.64898/2026.12.17.774969v1)
  - 0.24 reported value — In campaign 1, CORAL flagged a plate within an experiment that met Z'-factor acceptance criterion (Z' > 0.5) but fell below the historical average with Z' = 0.56 due to the failed plate with Z' = 0.24 (source: https://www.biorxiv.org/content/10.64898/2026.12.17.774969v1)
  - 21.7 reported value (%) — In campaign 1, CORAL flagged a plate within an experiment that met Z'-factor acceptance criterion (Z' > 0.5) but fell below the historical average with Z' = 0.56 due to the failed plate with Z' = 0.24 (source: https://www.biorxiv.org/content/10.64898/2026.12.17.774969v1)
  - 0.9 reported value — In campaign 3, vehicle control signals in LNCaP cells progressively declined accompanied by a decrease in Z'-factor from 0.90 to 0.33 across 16 experiments, while PC3 assay performance remained stable (source: https://www.biorxiv.org/content/10.64898/2026.12.17.774969v1)
  - 0.33 reported value — In campaign 3, vehicle control signals in LNCaP cells progressively declined accompanied by a decrease in Z'-factor from 0.90 to 0.33 across 16 experiments, while PC3 assay performance remained stable (source: https://www.biorxiv.org/content/10.64898/2026.12.17.774969v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, control, application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We developed Cell Line Outlier Reporting and Analysis (CORAL), an R Shiny application that combines conventional QC metrics with longitudinal QA.; CORAL integrates experimental measurements with laboratory information management system (LIMS)-derived metadata to continuously track assay performance by both cell line and experimental contexts.; CORAL performance was evaluated using three simulated viability-screening campaigns (PC3 and LNCaP cells) informed by experimental data.; In campaign 3, vehicle control signals in LNCaP cells progressively declined accompanied by a decrease in Z'-factor from 0.90 to 0.33 across 16 experiments, while PC3 assay performance remained stable.; By integrating longitudinal QC metrics with pharmacological responses and experimental metadata, CORAL provides a framework for investigating potential sources of variability, especially in small- to mid-sized screening 
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
