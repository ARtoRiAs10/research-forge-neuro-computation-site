# A Competitive Mean Absolute Error Does Not Demonstrate Localization: Control Protocol and Benchmarks for Sensor-Agnostic Underwater Acoustic Localization With Prior-Data Fitted Networks

- Paper: [2612.31029](https://arxiv.org/abs/2612.31029v1)
- Authors: Fernando Fernández Salvador, Philipp Dahlinger, Juan Parras, Gerhard Neumann
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Learned underwater acoustic localizers are usually compared by their mean absolute error (MAE). On a simulated benchmark, however, a competitive MAE does not show that a model localizes from the acoustics: it can also be reached through shortcuts the generator leaves open, such as recognizing source trajectories seen in training or extrapolating a track. We exhibit two models whose MAEs differ by only 11% but whose mechanisms are opposite. Replacing the acoustic signal with noise multiplies the error of the first by 24 and leaves the second unchanged, whereas shuffling the context multiplies the error of the second by ten. We propose a control protocol that separates such models. Input-side controls test whether a trained model uses its acoustic features and the order of its context. A data-side control retrains it with the repeated trajectories removed. Two benchmarks give every deployment its own trajectories and hold out one factor each, the hydrophone layout and the propagation environment. We apply the protocol to Neural Processes with and without a spatial front end that makes them agnostic to the number and order of hydrophones. Trained on the same data, a recurrent model ignores the acoustics without this front end and uses them with it. A Prior-Data Fitted Network with the same front end uses the acoustics and generalizes to unseen deployments and environments. It matches the error of the strongest recurrent model, but does not depend on the order of its context: breaking that order multiplies the recurrent model's error by more than six while leaving the PFN's unchanged.

## Summary (pipeline, original wording)

_No summary generated._
