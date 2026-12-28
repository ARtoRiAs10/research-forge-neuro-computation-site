# PLM-EditBench: Disentangling Where to Edit and How to Updatein LLM-Guided Parameter Modification of Protein Language Models

- Paper: [10-64898-2026-12-18-775061](https://www.biorxiv.org/content/10.64898/2026.12.18.775061v1)
- Authors: Liu, M., Chen, Z.
- Published: 2026-12-25 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A large language model (LLM) can choose which parameters of a protein language model to edit and how to update them. We introduce PLM-EditBench to measure the contribution of each decision across four protein language models and 20 non-generative prediction tasks comprising 25,236 test items. We compare updates at matched locations and vary location while holding the update rule fixed. Across 18 primary tasks, LLM-designed updates followed by 32 gradient steps improved the mean score by 2.248 percentage points over a fixed gradient protocol. Task-level differences were positive on all 18 tasks. Without gradients, the mean advantage was 1.582 points. On nine tasks, LLM selection changed mean scores by at most 0.214 points relative to always editing the output layer (readout). Keeping the readout location fixed and changing the update protocol yielded gains of 1.225 points without gradients and 2.724 points with gradients. On the same subset, updating the final attention layer and readout together outperformed 32-step full fine-tuning by 0.539 points but trailed ridge regression on frozen features by 0.785 points. The largest deficit occurred in fold classification. For the LLM and training budget tested here, the update protocol had a larger effect than the choice of edit location.

## Summary (pipeline, original wording)

_No summary generated._
