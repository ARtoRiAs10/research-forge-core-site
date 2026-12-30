# GRAPE: Rethinking the Velocity Field and Integration for Inversion-Free Flow Editing

- Paper: [2612.46980](https://arxiv.org/abs/2612.46980v1)
- Authors: Useok Choi, Sunyoung Jung, Seong Jae Hwang
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Recent inversion-free image editing methods use velocity differences from pretrained flow models but often introduce changes beyond the requested attributes. We revisit how these editing velocities are constructed and integrated across noise levels. Evaluating source- and target-conditional velocities at distinct noisy states mixes the response to the condition change with a denoising response to the state difference, potentially altering content that should be preserved. We construct a gradient-aligned field by evaluating both conditions at a shared noisy observation of the current edit. Under population-optimal velocities, this field is proportional to the target-to-source log-density-ratio gradient. We further observe that standard integration concentrates editing progress in late, low-noise steps. To compensate for this mismatch between noise-schedule progression and clean-state progress, we introduce progress-adaptive integration. Our method, GRAPE (Gradient-Aligned, Progress-adaptive Editing), combines these two components for training-free and inversion-free editing. Across three flow backbones on PIE-Bench, GRAPE consistently improves the trade-off between target alignment and source preservation and retains this advantage under substantially reduced inference budgets. Project page: https://useok-choi.github.io/GRAPE/

## Summary (pipeline, original wording)

_No summary generated._
