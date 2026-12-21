# Polynomial-Time Handovers from Strict and Degenerate Saddles to Local Polyak-Lojasiewicz Basins in Deep Learning

- Paper: [2612.31290](https://arxiv.org/abs/2612.31290v1)
- Authors: Arunselvan Ramaswamy, Parav Solanki
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Training deep neural networks requires navigating complex non-convex loss landscapes shaped by the geometry of the mountain pass theorem. While extensive literature addresses escaping strict saddle points via first- and second-order methods, Anandkumar and Ge established that deterministic lower-order information is fundamentally insufficient to escape higher-order degenerate saddles. Furthermore, existing escape guarantees rarely address the risk of sliding back into unstable saddle regions post-escape. In this paper, we provide an end-to-end theoretical analysis of stochastic gradient descent driven by Fischer Information Matrix--scaled anisotropic additive noise. We prove expected polynomial-time escape from both strict and degenerate saddle points. We formalize a structural \textit{handoff radius} $r$, establishing that the exit boundary of a saddle neighborhood directly overlaps with a local Polyak-Lojasiewicz or local Kurdyka-Lojasiewicz region. Specifically, we demonstrate how the degree of saddle degeneracy $p$ explicitly governs the handoff radius and dictates the subsequent sub-linear or linear convergence rates. Leveraging Freidlin-Wentzell large deviation theory (via Azizian et al.) and Borkar's stochastic approximation lock-in framework, we prove that post-handover iterates remain locked inside the local minimum basin with high probability, avoiding slidebacks.

## Summary (pipeline, original wording)

_No summary generated._
