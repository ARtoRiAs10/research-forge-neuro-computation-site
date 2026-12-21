# Time-series foundation models for monthly lake water-quality forecasting

- Paper: [10-64898-2026-09-13-751332](https://www.biorxiv.org/content/10.64898/2026.09.13.751332v2)
- Authors: Matsushita, A., Doi, H., Tsuchiya, K.
- Published: 2026-12-18 · Venue: bioRxiv
- Citations: 0 (0 influential)
- Rank: #34 · Score: 0.2775
- Topics: Computational Neuroscience Models

## Abstract

Time-series foundation models pretrained on large and diverse corpora promise accurate forecasts without building a model for each record, but their value for long-term ecological monitoring data remains poorly understood. We provide the first leakage-free, multi-origin benchmark of current zero-shot and fine-tuned foundation models against a broad set of established methods and seasonal benchmarks for monthly lake water quality. We benchmarked two foundation models, Chronos-2 and Lag-Llama, each used zero-shot and after fine-tuning, against 15 statistical, machine learning, and deep learning methods and two seasonal reference forecasts, using 27-30 years of monthly water-quality records from six sites in two contrasting Japanese lakes: deep, stratified Lake Biwa and shallow, eutrophic Lake Kasumigaura. Each model issued 12-month forecasts of seven variables (chlorophyll-a, water temperature, dissolved oxygen, pH, and three dissolved nutrients) from five successive forecast origins (hold-out years 2019-2023), giving 186 eligible series-year cases. Among the 22 forecasting configurations, zero-shot Chronos-2 had the highest mean skill relative to a seasonal-naive forecast (0.25, i.e., a 25% lower root-mean-square error on average; positive in 89% of cases) and, together with its fine-tuned versions, the best mean rank. Its advantage over k-nearest neighbors, ARIMA, and monthly climatology was supported by year-block bootstrap intervals, but its difference from Prophet was small and uncertain (skill difference 0.05; 95% interval -0.005 to 0.10), and the best model for individual series and years varied widely; Chronos-2 was chosen as the main model after a comparison that included these test years, and an ensemble of current foundation models scored slightly higher. Fine-tuning did not improve Chronos-2. High coefficients of determination for water temperature largely reflected seasonality, which a seasonal-naive forecast reproduced (median R2 0.92-0.97), and annual chlorophyll-a peaks were underestimated in most site-years. For fine-tuned Chronos-2, skill increased with training-record length and was highest or joint-highest with the full record. Pretrained foundation models are thus a competitive, tuning-free option for monthly water-quality forecasting, provided that they are evaluated against seasonal benchmarks over multiple forecast years.

## Summary (pipeline, original wording)

- **Problem:** Time-series foundation models pretrained on large and diverse corpora promise accurate forecasts without building a model for each record, but their value for long-term ecological monitoring data remains poorly understood.
- **Method:** We provide the first leakage-free, multi-origin benchmark of current zero-shot and fine-tuned foundation models against a broad set of established methods and seasonal benchmarks for monthly lake water quality.
- **Key result:** We benchmarked two foundation models, Chronos-2 and Lag-Llama, each used zero-shot and after fine-tuning, against 15 statistical, machine learning, and deep learning methods and two seasonal reference forecasts, using 27-30 years of monthly water-quality records from six sites in two contrasting Japanese lakes: deep, stratified Lake Biwa and shallow, eutrophic Lake Kasumigaura.
- **Claimed novelty:** We provide the first leakage-free, multi-origin benchmark of current zero-shot and fine-tuned foundation models against a broad set of established methods and seasonal benchmarks for monthly lake water quality.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Time-series foundation models pretrained on large and diverse corpora promise accurate forecasts without building a model for each record, but their value for long-term ecological monitoring data remains poorly understood.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://www.biorxiv.org/content/10.64898/2026.09.13.751332v2
- **Key numbers:**
  - 15 reported value — We benchmarked two foundation models, Chronos-2 and Lag-Llama, each used zero-shot and after fine-tuning, against 15 statistical, machine learning, and deep learning methods and two seasonal reference (source: https://www.biorxiv.org/content/10.64898/2026.09.13.751332v2)
  - 27 reported value — We benchmarked two foundation models, Chronos-2 and Lag-Llama, each used zero-shot and after fine-tuning, against 15 statistical, machine learning, and deep learning methods and two seasonal reference (source: https://www.biorxiv.org/content/10.64898/2026.09.13.751332v2)
  - 30 reported value — We benchmarked two foundation models, Chronos-2 and Lag-Llama, each used zero-shot and after fine-tuning, against 15 statistical, machine learning, and deep learning methods and two seasonal reference (source: https://www.biorxiv.org/content/10.64898/2026.09.13.751332v2)
  - 12 reported value — Each model issued 12-month forecasts of seven variables (chlorophyll-a, water temperature, dissolved oxygen, pH, and three dissolved nutrients) from five successive forecast origins (hold-out years 20 (source: https://www.biorxiv.org/content/10.64898/2026.09.13.751332v2)
  - 2019 reported value — Each model issued 12-month forecasts of seven variables (chlorophyll-a, water temperature, dissolved oxygen, pH, and three dissolved nutrients) from five successive forecast origins (hold-out years 20 (source: https://www.biorxiv.org/content/10.64898/2026.09.13.751332v2)
  - 2023 reported value — Each model issued 12-month forecasts of seven variables (chlorophyll-a, water temperature, dissolved oxygen, pH, and three dissolved nutrients) from five successive forecast origins (hold-out years 20 (source: https://www.biorxiv.org/content/10.64898/2026.09.13.751332v2)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We provide the first leakage-free, multi-origin benchmark of current zero-shot and fine-tuned foundation models against a broad set of established methods and seasonal benchmarks for monthly lake water quality.; We benchmarked two foundation models, Chronos-2 and Lag-Llama, each used zero-shot and after fine-tuning, against 15 statistical, machine learning, and deep learning methods and two seasonal reference forecasts, using 27; Its advantage over k-nearest neighbors, ARIMA, and monthly climatology was supported by year-block bootstrap intervals, but its difference from Prophet was small and uncertain (skill difference 0.05; 95% interval -0.005 
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
