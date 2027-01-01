# Houston, We Have a Maybe: Reliable And Resource-Aware Uncertainty In Orbit

- Paper: [2612.51007](https://arxiv.org/abs/2612.51007v1)
- Authors: Alexis Apostolakis, Georgios Athanasiou, Simon Vellas, Vasileios Botsos, Matthias Rötzer, Niklas Wölki, Pavlos Demetriou, Ioannis Papoutsis
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Satellites increasingly run deep networks onboard, yet these models cannot tell when their own predictions are wrong. Uncertainty quantification (UQ) can flag such errors, but most methods multiply inference cost, while onboard compute, energy, and processing time are constrained by the mission. We introduce a deployment-oriented framework that evaluates UQ methods jointly on uncertainty quality and measured onboard cost, and retains those that preserve task performance within a mission budget. We apply it to cloud segmentation of thermal infrared imagery from a commercial satellite constellation, comparing eight UQ methods on a Jetson Xavier NX across PyTorch and TensorRT FP32/FP16 backends. Within this framework, we adapt the evidential transformation network (ETN) to dense prediction and find that it gives the best error detection of all methods (AUROC 0.88, against 0.83 for the next best) at less than half the latency of that runner-up. Finally, we demonstrate that selected UQ methods can identify difficult samples for active fine-tuning, with gains over random selection. In our cloud segmentation use case, these include samples with low surface-cloud radiance contrast or from cold regions. Our findings show that trustworthy uncertainty is affordable on flight-class hardware, paving the way for more autonomous and reliable Earth-observation missions.

## Summary (pipeline, original wording)

_No summary generated._
