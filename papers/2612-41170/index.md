# Expanders meet expressivity -- universal approximation and depth separation in sparse ReLU networks

- Paper: [2612.41170](https://arxiv.org/abs/2612.41170v1)
- Authors: Arindam Biswas, Pabitra Mitra, Biswajit Basu
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

How sparse can a subnetwork be while preserving universal approximation at the minimum width of a dense ReLU network? Expanders are natural candidates for designing such sparse architectures because they allow every input to reach every output in logarithmic depth, even at constant degree. We repeat a fixed pattern of allowed connections, or mask, across layers and choose weights and biases independently at each layer. An affine readout uses two prescribed neurons in the last hidden layer. For $d$ inputs, regular expanders preserve the sharp width threshold $d+1$ for uniform approximation of continuous scalar functions on the unit cube, regardless of input placement. For arbitrarily large input dimensions, we construct subnetworks that attain this minimum width with a constant number of connections per neuron. We show that this sparsity is essentially optimal among regular expander families. More generally, we give a necessary and sufficient condition for universality under masks with a perfect matching, which assigns each neuron a distinct successor. In coordinates that follow the matching, universality holds exactly when a position with no assigned input can gather all inputs and reach a prescribed readout position. The constructed three-regular expander and a three-regular ring realize the same scalar functions on the cube given enough depth. However, the expander can approximate certain functions in substantially fewer layers. With any fixed number of readout positions, it computes the mean of $n$ inputs in $[0,1]$ exactly in $Θ(\log n)$ layers. The ring requires $Θ(n)$ layers even for a fixed uniform error tolerance below $1/2$.

## Summary (pipeline, original wording)

_No summary generated._
