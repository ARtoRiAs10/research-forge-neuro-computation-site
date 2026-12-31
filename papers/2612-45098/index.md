# There's Something Inside Me: Racing Through a Spiking Language Model

- Paper: [2612.45098](https://arxiv.org/abs/2612.45098v1)
- Authors: Vova Zakharov
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #45 · Score: 0.3672
- Topics: Spiking Neural Networks

## Abstract

The idea is a game in which playing changes the weights of a neural network, while the network resists. The network is a small language model, Gemma 3 270M, converted so that its artificial neurons signal in spikes, short pulses like a brain's. Each player is an intruder, one extra spike racing through the model's layers, and the first across picks the next word of a sentence that starts "There's something inside me". Every finished run then teaches the model the word it arrived at, by one step of ordinary training. What pushes back is the model's own traffic: running into one of its spikes slows a racer down. We test in simulation how much traffic there is, how far intruders can change what the model says, and how much of that it withstands. A word takes about 107,000 spikes, half of them canceling the other half. A median of 3.5 well-aimed extra ones makes the model say its second-choice word instead, while 10,000 placed at random change the word in only 38 of 120 trials. Ruining the model takes many lessons that lean the same way. After 160 words of 300 racers who arrive at words as often as the model finds them likely, it still writes sentences. If the same racers pick evenly from the four likeliest words, as many lessons ruin it, but when only the winner of each word teaches, even picking leaves it healthy. A team steering the model towards words of its choosing does harm with an eighth of the crowd's lessons, or has it repeating the team's favorite words. The neurons on the way to a word hardly get busier as the model learns the word, even after a hundred lessons. If every spike in the way costs a racer time, a crowd teaches less and does less harm, and so does a team that cannot see the traffic. A team that sees it goes around. In our playable demo, on neurons and lessons recorded from the model, every word redraws part of the road ahead. No person has raced the whole model yet.

## Summary (pipeline, original wording)

- **Problem:** The idea is a game in which playing changes the weights of a neural network, while the network resists.
- **Method:** The network is a small language model, Gemma 3 270M, converted so that its artificial neurons signal in spikes, short pulses like a brain's.
- **Key result:** The network is a small language model, Gemma 3 270M, converted so that its artificial neurons signal in spikes, short pulses like a brain's.
- **Claimed novelty:** Each player is an intruder, one extra spike racing through the model's layers, and the first across picks the next word of a sentence that starts "There's something inside me".
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.45098v1
- **Key numbers:**
  - 270 reported value (M) — The network is a small language model, Gemma 3 270M, converted so that its artificial neurons signal in spikes, short pulses like a brain's. (source: https://arxiv.org/abs/2612.45098v1)
  - 107 reported value — A word takes about 107,000 spikes, half of them canceling the other half. (source: https://arxiv.org/abs/2612.45098v1)
  - 000 reported value — A word takes about 107,000 spikes, half of them canceling the other half. (source: https://arxiv.org/abs/2612.45098v1)
  - 3.5 reported value — A median of 3.5 well-aimed extra ones makes the model say its second-choice word instead, while 10,000 placed at random change the word in only 38 of 120 trials. (source: https://arxiv.org/abs/2612.45098v1)
  - 10 reported value — A median of 3.5 well-aimed extra ones makes the model say its second-choice word instead, while 10,000 placed at random change the word in only 38 of 120 trials. (source: https://arxiv.org/abs/2612.45098v1)
  - 000 reported value — A median of 3.5 well-aimed extra ones makes the model say its second-choice word instead, while 10,000 placed at random change the word in only 38 of 120 trials. (source: https://arxiv.org/abs/2612.45098v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Each player is an intruder, one extra spike racing through the model's layers, and the first across picks the next word of a sentence that starts "There's something inside me".; Every finished run then teaches the model the word it arrived at, by one step of ordinary training.; We test in simulation how much traffic there is, how far intruders can change what the model says, and how much of that it withstands.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
