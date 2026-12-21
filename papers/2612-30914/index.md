# Toward LLM-PROMs: Reconstructing Standardized Vision Health Questionnaire Scores from Open-Ended Human-AI Dialogues

- Paper: [2612.30914](https://arxiv.org/abs/2612.30914v1)
- Authors: Tobias Schneider, Corinna Schmalohr, Lorenz Sparrenberg, Jan Henrik Terheyden, Rafet Sifa
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #30 · Score: 0.2780
- Topics: EEG/fMRI Analysis

## Abstract

Patient-reported outcome measures (PROMs) capture the patient's perspective on their health, but their repetitive, static questionnaire format burdens patients and limits compliance. We investigate LLM-PROMs, where an LLM conducts a free-form, personalized interview in place of fixed questionnaire items, and study whether standardized PROM scores can be reconstructed from the resulting dialogue. Focusing on the NEI VFQ-25 vision-related quality-of-life questionnaire, we collect a novel dataset of 522 chatbot interviews paired with the reference questionnaire, and train regression models on frozen text-embedding representations of the dialogue to predict the composite score. We systematically compare 15 embedding models, five task instruction configurations, two regression architectures, and varying training set sizes. The strongest embedding model reaches a Pearson correlation of 0.79 at a mean absolute error of 5.98 on the 0-100 scale, with well-scaled, unbiased predictions and near-optimal performance from as few as 100 training samples. Our component-wise analysis shows that the choice of embedding model matters most, that task instructions can substantially optimize the embedding space, and that simple mean pooling suffices for the regression model. These results provide first evidence that LLM-PROMs are feasible and offer practical guidance for extending the approach to other questionnaires and domains.

## Summary (pipeline, original wording)

- **Problem:** Patient-reported outcome measures (PROMs) capture the patient's perspective on their health, but their repetitive, static questionnaire format burdens patients and limits compliance.
- **Method:** We investigate LLM-PROMs, where an LLM conducts a free-form, personalized interview in place of fixed questionnaire items, and study whether standardized PROM scores can be reconstructed from the resulting dialogue.
- **Key result:** Focusing on the NEI VFQ-25 vision-related quality-of-life questionnaire, we collect a novel dataset of 522 chatbot interviews paired with the reference questionnaire, and train regression models on frozen text-embedding representations of the dialogue to predict the composite score.
- **Claimed novelty:** Focusing on the NEI VFQ-25 vision-related quality-of-life questionnaire, we collect a novel dataset of 522 chatbot interviews paired with the reference questionnaire, and train regression models on frozen text-embedding representations of the dialogue to predict the composite score.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30914v1
- **Key numbers:**
  - 25 reported value — Focusing on the NEI VFQ-25 vision-related quality-of-life questionnaire, we collect a novel dataset of 522 chatbot interviews paired with the reference questionnaire, and train regression models on fr (source: https://arxiv.org/abs/2612.30914v1)
  - 522 reported value — Focusing on the NEI VFQ-25 vision-related quality-of-life questionnaire, we collect a novel dataset of 522 chatbot interviews paired with the reference questionnaire, and train regression models on fr (source: https://arxiv.org/abs/2612.30914v1)
  - 15 reported value — We systematically compare 15 embedding models, five task instruction configurations, two regression architectures, and varying training set sizes. (source: https://arxiv.org/abs/2612.30914v1)
  - 0.79 reported value — The strongest embedding model reaches a Pearson correlation of 0.79 at a mean absolute error of 5.98 on the 0-100 scale, with well-scaled, unbiased predictions and near-optimal performance from as few (source: https://arxiv.org/abs/2612.30914v1)
  - 5.98 reported value — The strongest embedding model reaches a Pearson correlation of 0.79 at a mean absolute error of 5.98 on the 0-100 scale, with well-scaled, unbiased predictions and near-optimal performance from as few (source: https://arxiv.org/abs/2612.30914v1)
  - 100 reported value — The strongest embedding model reaches a Pearson correlation of 0.79 at a mean absolute error of 5.98 on the 0-100 scale, with well-scaled, unbiased predictions and near-optimal performance from as few (source: https://arxiv.org/abs/2612.30914v1)

## Buildability

- Method family: lif_hh_simulator
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: practical, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We investigate LLM-PROMs, where an LLM conducts a free-form, personalized interview in place of fixed questionnaire items, and study whether standardized PROM scores can be reconstructed from the resulting dialogue.; Focusing on the NEI VFQ-25 vision-related quality-of-life questionnaire, we collect a novel dataset of 522 chatbot interviews paired with the reference questionnaire, and train regression models on frozen text-embedding ; We systematically compare 15 embedding models, five task instruction configurations, two regression architectures, and varying training set sizes.; These results provide first evidence that LLM-PROMs are feasible and offer practical guidance for extending the approach to other questionnaires and domains.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
