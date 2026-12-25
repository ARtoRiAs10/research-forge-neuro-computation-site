# Reinforcement Learning from Outcomes Underpays Checking Evidence and Withholding Rare Forbidden Actions in Tool-Using Agents

- Paper: [2612.40924](https://arxiv.org/abs/2612.40924v1)
- Authors: Yannick Limmer
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #28 · Score: 0.3745
- Topics: Neuromorphic Hardware

## Abstract

Motivated by reports of tool-using agents acting without permission, we study why such failures can persist even when training rewards only compliant outcomes. In paired simulations where one record determines whether to act or seek approval, we prove that the violation rate on denied requests is at least the fraction of authorized requests completed successfully without checking. Yet a correct guess earns as much as a decision based on evidence, and rare denials give the agent few opportunities to learn when to stop. Replaying the same tool calls under both conditions identifies informative checks that we can reward or insert into other training episodes. On DojoGrant, 8/32 runs of tuned Group Relative Policy Optimization (GRPO) failed to check consistently, compared with none when we inserted checks from peer episodes. Reducing the share of denied training requests from half to 0.05 raised violation risk in all 5 settings across 4 model families, mainly because agents acted despite evidence of denial. Giving denied requests more weight in GRPO partially reversed this increase.

## Summary (pipeline, original wording)

- **Problem:** Motivated by reports of tool-using agents acting without permission, we study why such failures can persist even when training rewards only compliant outcomes.
- **Method:** In paired simulations where one record determines whether to act or seek approval, we prove that the violation rate on denied requests is at least the fraction of authorized requests completed successfully without checking.
- **Key result:** On DojoGrant, 8/32 runs of tuned Group Relative Policy Optimization (GRPO) failed to check consistently, compared with none when we inserted checks from peer episodes.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Reducing the share of denied training requests from half to 0.05 raised violation risk in all 5 settings across 4 model families, mainly because agents acted despite evidence of denial.
- **Limitations:** Motivated by reports of tool-using agents acting without permission, we study why such failures can persist even when training rewards only compliant outcomes.; On DojoGrant, 8/32 runs of tuned Group Relative Policy Optimization (GRPO) failed to check consistently, compared with none when we inserted checks from peer episodes.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.40924v1
- **Key numbers:**
  - 32 reported value — On DojoGrant, 8/32 runs of tuned Group Relative Policy Optimization (GRPO) failed to check consistently, compared with none when we inserted checks from peer episodes. (source: https://arxiv.org/abs/2612.40924v1)
  - 0.05 reported value — Reducing the share of denied training requests from half to 0.05 raised violation risk in all 5 settings across 4 model families, mainly because agents acted despite evidence of denial. (source: https://arxiv.org/abs/2612.40924v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Motivated by reports of tool-using agents acting without permission, we study why such failures can persist even when training rewards only compliant outcomes.; In paired simulations where one record determines whether to act or seek approval, we prove that the violation rate on denied requests is at least the fraction of authorized requests completed successfully without checki; Replaying the same tool calls under both conditions identifies informative checks that we can reward or insert into other training episodes.; On DojoGrant, 8/32 runs of tuned Group Relative Policy Optimization (GRPO) failed to check consistently, compared with none when we inserted checks from peer episodes.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
