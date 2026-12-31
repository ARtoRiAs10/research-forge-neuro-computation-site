# FidOpt: A frictionless research exchange for biomedical imaging

- Paper: [2612.48856](https://arxiv.org/abs/2612.48856v1)
- Authors: Valentin Boussot, Matthew McCormick
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #25 · Score: 0.3854
- Topics: EEG/fMRI Analysis

## Abstract

To compare a new method with the state of the art in biomedical image analysis, researchers gather datasets, write a unique preprocessing pipeline, pick splits, reimplement metrics and generate baselines. Every paper does this again, and a little differently: of the 111 papers on image registration and synthesis at MICCAI 2024 and 2025, we found only eight that use even one dataset with the same split as another paper on the same task. Results produce more doubt than trust. Progress built from previous results is severely impaired. While code and data are now commonly shared, reproducibility is elusive in practice. Recent developments in empirical machine learning owe their pace to the opposite, which Donoho calls a frictionless research exchange: shared data, code that re-executes, and challenges with a public leaderboard. We present FidOpt, an AI agent-enabled dynamic benchmark built to be that exchange for biomedical image analysis. FidOpt puts the three practices in one place: a corpus built once from public datasets, every method is an application at a pinned version that anyone can run again, and challenges that do not close, with one scorer and public leaderboards. It takes the whole evaluation off a researcher's hands, or an agent's, and keeps scoring the same for everyone. An exchange that a field optimizes against has to be trusted: AI systems learn a task as easily as it can be verified, the verifier's law, and a measure made a target is exploited wherever it is wrong, Goodhart's law. FidOpt therefore holds ten rules, under which trust rests on execution, not on secrecy, and the measure can be improved as well as the methods. At release it holds 355 public datasets with 6,786 test cases, and 74 methods and published variants. This paper sets out the vision and the rules. Website: https://fidopt.io

## Summary (pipeline, original wording)

- **Problem:** Recent developments in empirical machine learning owe their pace to the opposite, which Donoho calls a frictionless research exchange: shared data, code that re-executes, and challenges with a public leaderboard.
- **Method:** We present FidOpt, an AI agent-enabled dynamic benchmark built to be that exchange for biomedical image analysis.
- **Key result:** Every paper does this again, and a little differently: of the 111 papers on image registration and synthesis at MICCAI 2024 and 2025, we found only eight that use even one dataset with the same split as another paper on the same task.
- **Claimed novelty:** To compare a new method with the state of the art in biomedical image analysis, researchers gather datasets, write a unique preprocessing pipeline, pick splits, reimplement metrics and generate baselines.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.48856v1
- **Key numbers:**
  - 111 reported value — Every paper does this again, and a little differently: of the 111 papers on image registration and synthesis at MICCAI 2024 and 2025, we found only eight that use even one dataset with the same split  (source: https://arxiv.org/abs/2612.48856v1)
  - 2024 reported value — Every paper does this again, and a little differently: of the 111 papers on image registration and synthesis at MICCAI 2024 and 2025, we found only eight that use even one dataset with the same split  (source: https://arxiv.org/abs/2612.48856v1)
  - 2025 reported value — Every paper does this again, and a little differently: of the 111 papers on image registration and synthesis at MICCAI 2024 and 2025, we found only eight that use even one dataset with the same split  (source: https://arxiv.org/abs/2612.48856v1)
  - 355 reported value — At release it holds 355 public datasets with 6,786 test cases, and 74 methods and published variants. (source: https://arxiv.org/abs/2612.48856v1)
  - 786 reported value — At release it holds 355 public datasets with 6,786 test cases, and 74 methods and published variants. (source: https://arxiv.org/abs/2612.48856v1)
  - 74 reported value — At release it holds 355 public datasets with 6,786 test cases, and 74 methods and published variants. (source: https://arxiv.org/abs/2612.48856v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: benchmark, application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Every paper does this again, and a little differently: of the 111 papers on image registration and synthesis at MICCAI 2024 and 2025, we found only eight that use even one dataset with the same split as another paper on ; Recent developments in empirical machine learning owe their pace to the opposite, which Donoho calls a frictionless research exchange: shared data, code that re-executes, and challenges with a public leaderboard.; We present FidOpt, an AI agent-enabled dynamic benchmark built to be that exchange for biomedical image analysis.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
