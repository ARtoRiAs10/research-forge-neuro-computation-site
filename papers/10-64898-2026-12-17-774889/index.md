# Ultrasound-to-CT Skull Registration for Transcranial Focused Ultrasound Using a Low-Frequency Imaging Probe

- Paper: [10-64898-2026-12-17-774889](https://www.biorxiv.org/content/10.64898/2026.12.17.774889v1)
- Authors: Lubel, E., Choi, J. J., Pouliopoulos, A. N.
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Accurate focusing of ultrasound through the human skull relies on computed tomography (CT)-based acoustic modelling and precise knowledge of the transducer's position and orientation relative to the skull. Current approaches use magnetic resonance imaging-based guidance or optical tracking, requiring additional complex hardware, and introducing millimetre-scale calibration errors. Here, we investigated whether a low-frequency ultrasound imaging probe could determine its own position relative to the skull by imaging the skull surface without external tracking. A phased-array probe (3 MHz) captured B-mode image planes while being rotated 360 degrees; about its axis by a robotic arm. Skull surface traces extracted from these images were reconstructed into a three-dimensional surface patch and registered to the CT-derived skull surface using point-to-plane iterative closest point (ICP). To address the sensitivity ICP has to the initial guess, registration was performed from multiple initial poses across the entire skull or a known quadrant, retaining the best fit. In simulation, reliable registration required a patch diameter >=40 mm, image planes <10 degrees; apart and surface detection accurate to ~0.5 mm. With a 40 mm patch and 5 degree spacing, 90% of simulated registrations were within 3 mm and 3 degrees (median errors 0.3 mm, 0.2 degrees), and a quadrant-restricted search took <1 s. On an ex vivo human skullcap, registration succeeded at 21 of 28 positions (median discrepancy from optical tracking 4.4 mm, 2.0 degrees, reference spread 1.9 mm, 0.35 degrees). This first marker-free self-localisation of an imaging probe on the skull enables ultrasound-based neuronavigation with a single device that both images and treats.

## Summary (pipeline, original wording)

_No summary generated._
