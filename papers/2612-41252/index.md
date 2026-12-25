# Mixture of Earths: A Layer-Selection Framework for Fusing Geospatial Foundation Models

- Paper: [2612.41252](https://arxiv.org/abs/2612.41252v1)
- Authors: Georgios Athanasiou, Carmen Oliver Huidobro, Christian Lange, Choukouriyah Arinloye, Ioannis Papoutsis, Oscar J Pellicier, Gustau Camps Valls, Nikolaos Ioannis Bountos, Shruti Nath, Kai Hendrik Cohrs
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Geospatial foundation models (GFMs) capture different aspects of Earth observation data, yet fusing them is fragile: a poorly chosen strategy can perform worse than a single model. We treat every layer of every frozen GFM as one pool of candidate members and propose Mixture of Earths (MoEarths), a framework in which the downstream task decides which members to fuse and how many, by ranking members with the task's labels and choosing their number on validation. We compare its task-driven instances with fixed fusion and with selection by predefined rules or representation similarity, on Tessera, CopernicusFM and DINOv3-SAT, five GEO-Bench-2 tasks and a linear probe. The only family whose methods is not outperformed beyond seed noise by any single-model or concatenation baseline is the task-driven selection. Its best instance, a top-k router with learned gates, improves on it by up to 7.6 mIoU over the best single layer chosen on validation, matches or exceeds every single-model and concatenation baseline on all five tasks, and keeps only the dominant model when one suffices.

## Summary (pipeline, original wording)

_No summary generated._
