# Thaw: A Continuous-Time World for Cooperative AI Research

- Paper: [2612.31169](https://arxiv.org/abs/2612.31169v1)
- Authors: Jeffrey Kent, Robert Ronan, Gerasimos Lampouras
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #44 · Score: 0.3546
- Topics: Computational Neuroscience Models

## Abstract

While a language model on a team is reasoning, its teammates keep acting and the world keeps changing. Existing environments either pause the world while an agent thinks or are built for trained policies acting at a fixed rate, so the cost of deliberation and the demands of cooperation are rarely studied together, and seldom with humans on the same team. We introduce Thaw, an open, deterministic, continuous-time world in which a team of scientists keeps a remote outpost supplied. A scenario file sets the world, and a clock mode sets how much time passes while each agent decides. Task modifiers include limited sight, messaging, a changing economy, threats that require joint action and a covertly harmful teammate; each can be compared with a reference scenario. Each seat on the team can be held by a language model, a trained policy, a scripted program or a person. In experiments with six language models, behavior measures show that models can survive threats without repelling them jointly, a distinction survival scores alone miss. On a fast supply task, longer delays reduce survival even when drawn independently of the current decision. The simulator, scenarios, adapters and run records are open source.

## Summary (pipeline, original wording)

- **Problem:** While a language model on a team is reasoning, its teammates keep acting and the world keeps changing.
- **Method:** We introduce Thaw, an open, deterministic, continuous-time world in which a team of scientists keeps a remote outpost supplied.
- **Key result:** On a fast supply task, longer delays reduce survival even when drawn independently of the current decision.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31169v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce Thaw, an open, deterministic, continuous-time world in which a team of scientists keeps a remote outpost supplied.; Each seat on the team can be held by a language model, a trained policy, a scripted program or a person.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
