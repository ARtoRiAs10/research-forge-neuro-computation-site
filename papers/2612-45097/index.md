# Fire and Forget: Simulating a Spiking GPT-2 Spread Across Unreliable Volunteers

- Paper: [2612.45097](https://arxiv.org/abs/2612.45097v1)
- Authors: Vova Zakharov
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #19 · Score: 0.3899
- Topics: Spiking Neural Networks

## Abstract

Could a language model too large for any one home computer run on a swarm of volunteers, each hosting a bunch of its neurons and exchanging nothing but spikes? We test the idea in simulation on GPT-2 small, cut into 720 pieces, with machines that die, machines that lie, and messages that get lost. With ordinary activations, three copies and 30% of machines dead, the result depends on what the receiver knows. If it adds what it hears and divides by three, next-token accuracy falls from 35.3% to 17.1%. If we tell it which copies survived, averaging them gives 34.1%. A receiver that knows only how loud each neuron used to be can adjust the volume locally and reach 33.4%. In the spiking version, silence can also mean that nothing has changed. Losing an increment can throw off a receiver's count for good. With three copies and 10% message loss, sending running totals raises accuracy from 12.0% to 32.2% on short passages. Copies of a neuron then report the same number, so a receiver can keep the newest one from any of them and never ask who survived. With 30% of machines dead as well, that gives 30.4%, the same as averaging a known list of survivors. These are simulations of a small model, with no real network underneath.

## Summary (pipeline, original wording)

- **Problem:** Could a language model too large for any one home computer run on a swarm of volunteers, each hosting a bunch of its neurons and exchanging nothing but spikes?
- **Method:** We test the idea in simulation on GPT-2 small, cut into 720 pieces, with machines that die, machines that lie, and messages that get lost.
- **Key result:** We test the idea in simulation on GPT-2 small, cut into 720 pieces, with machines that die, machines that lie, and messages that get lost.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.45097v1
- **Key numbers:**
  - 720 reported value — We test the idea in simulation on GPT-2 small, cut into 720 pieces, with machines that die, machines that lie, and messages that get lost. (source: https://arxiv.org/abs/2612.45097v1)
  - 30 reported value (%) — With ordinary activations, three copies and 30% of machines dead, the result depends on what the receiver knows. (source: https://arxiv.org/abs/2612.45097v1)
  - 35.3 reported value (%) — If it adds what it hears and divides by three, next-token accuracy falls from 35.3% to 17.1%. (source: https://arxiv.org/abs/2612.45097v1)
  - 17.1 reported value (%) — If it adds what it hears and divides by three, next-token accuracy falls from 35.3% to 17.1%. (source: https://arxiv.org/abs/2612.45097v1)
  - 34.1 reported value (%) — If we tell it which copies survived, averaging them gives 34.1%. (source: https://arxiv.org/abs/2612.45097v1)
  - 33.4 reported value (%) — A receiver that knows only how loud each neuron used to be can adjust the volume locally and reach 33.4%. (source: https://arxiv.org/abs/2612.45097v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We test the idea in simulation on GPT-2 small, cut into 720 pieces, with machines that die, machines that lie, and messages that get lost.; If it adds what it hears and divides by three, next-token accuracy falls from 35.3% to 17.1%.; If we tell it which copies survived, averaging them gives 34.1%.; Copies of a neuron then report the same number, so a receiver can keep the newest one from any of them and never ask who survived.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
