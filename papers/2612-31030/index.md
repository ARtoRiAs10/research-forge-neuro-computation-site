# Syxplain: A language-model agent system for interpretable equation discovery with symbolic regression

- Paper: [2612.31030](https://arxiv.org/abs/2612.31030v1)
- Authors: Patrik P. Süli, Gergő Szabó, György Eigner, Nándor Fodor, Roland Hollós
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #37 · Score: 0.3683
- Topics: EEG/fMRI Analysis

## Abstract

Usually, finding a numerical relationship in tabular data means discovering the structure and the parameters of an equation at the same time, while minimising the misfit between the model and the data. Symbolic regression performs this search, but it needs expert configuration, a low error alone can favour an equation that fits for the wrong reason, and a formula is not interpretable on its own. Syxplain is an open-source web application that finds candidate equations and selects among them using the scientific context. A large language model (LLM) agent configures and steers PySR and sparse identification of nonlinear dynamics (SINDy) searches without access to known equations, and these searches only propose candidates. Numerical code fits each candidate, excludes those that conflict with the context or with the literature (retrieved by an LLM web search or supplied by the user), and ranks the rest by cross-validated error. The recommended equation is scored on a holdout, checked against a noise ceiling and known equations, and explained by an LLM with reference to the literature. The searches run locally or as jobs on a Slurm high-performance computing cluster, and users work through a web interface or a REST API. Through the Model Context Protocol (MCP) endpoint, any MCP-capable assistant or agent system can call Syxplain as a tool. Three use cases, started through this endpoint, on synthetic coating-line data, soil chemistry data and a river-temperature time series, show the Syxplain workflow.

## Summary (pipeline, original wording)

- **Problem:** Usually, finding a numerical relationship in tabular data means discovering the structure and the parameters of an equation at the same time, while minimising the misfit between the model and the data.
- **Method:** Symbolic regression performs this search, but it needs expert configuration, a low error alone can favour an equation that fits for the wrong reason, and a formula is not interpretable on its own.
- **Key result:** Three use cases, started through this endpoint, on synthetic coating-line data, soil chemistry data and a river-temperature time series, show the Syxplain workflow.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31030v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: application, open-source
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Numerical code fits each candidate, excludes those that conflict with the context or with the literature (retrieved by an LLM web search or supplied by the user), and ranks the rest by cross-validated error.; The recommended equation is scored on a holdout, checked against a noise ceiling and known equations, and explained by an LLM with reference to the literature.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
