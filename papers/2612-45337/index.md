# When a Phonological Deficit Becomes Dyslexia: Grain Size as Cost Minimization Across Orthographies

- Paper: [2612.45337](https://arxiv.org/abs/2612.45337v1)
- Authors: Adam Y. Shavit
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #38 · Score: 0.3673
- Topics: Connectomics

## Abstract

The same phonological deficit may lead to dyslexia in one writing system but not another. The granularity-and-transparency hypothesis predicts this from the size of written units and how consistently they map to sounds. We formalize this account as a cost readers minimize by choosing a grain size, the unit size used to pronounce every word. A grain's cost adds three parts: uncertainty about pronunciation, a cost per stored unit, and a cost per link that rises with deficit severity. A link joins two units when a word is sounded out, so smaller units need more links. Reading fails if every grain costs more than a threshold. For this cost we prove four results at any severity, threshold and cost per stored unit. A greater deficit never makes the best grain smaller. A reader who succeeds in one writing system succeeds in any system costing no more on every part at every grain. If no setting makes a grain best, it costs no less on every part than another grain or a weighted average of grains, which no reader can choose. A whole word needs no links, so if the whole-word grain costs at most the threshold, reading fails at no severity. At least four of the model's predictions are wrong, including that units shrink as skill grows (if severity falls with skill) and that Japanese readers never become dyslexic if they store kanji and read kanji words whole. Published dyslexia rates cannot test predicted differences between countries, because studies define dyslexia differently. An acquisition version adds one term: a reader with a greater deficit keeps less of the link saving that larger units offer. At our settings its readers keep the smallest units, whose many links make reading fail at high enough severity in every measured system, Japanese included. Published findings do not settle which version is right.

## Summary (pipeline, original wording)

- **Problem:** The same phonological deficit may lead to dyslexia in one writing system but not another.
- **Method:** The granularity-and-transparency hypothesis predicts this from the size of written units and how consistently they map to sounds.
- **Key result:** Published findings do not settle which version is right.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** If no setting makes a grain best, it costs no less on every part than another grain or a weighted average of grains, which no reader can choose.; At our settings its readers keep the smallest units, whose many links make reading fail at high enough severity in every measured system, Japanese included.
- **Limitations:** Reading fails if every grain costs more than a threshold.; A whole word needs no links, so if the whole-word grain costs at most the threshold, reading fails at no severity.; At our settings its readers keep the smallest units, whose many links make reading fail at high enough severity in every measured system, Japanese included.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.45337v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We formalize this account as a cost readers minimize by choosing a grain size, the unit size used to pronounce every word.; For this cost we prove four results at any severity, threshold and cost per stored unit.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
