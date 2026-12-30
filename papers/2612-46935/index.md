# Diffusion Caching with Direct Displacement Calibration

- Paper: [2612.46935](https://arxiv.org/abs/2612.46935v1)
- Authors: Mingyu Liang, Dingkun Xu
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A cache can reproduce the full sampler's displacement exactly and still miss its next state. Any gap at the start survives the jump. We propose direct displacement calibration (DDC). Using 24 trajectory pairs per grid, we fit one coefficient per multi-step jump to approximate the displacement from the recorded sparse state to the next full-sampling state. At fixed student states on two Qwen-Image grids, fitting the teacher's displacement reproduces its motion more accurately in all 12 held-out scene-grid comparisons. Yet DDC lands closer to the teacher in all 12. With 11 or 12 model evaluations, DDC speeds up online generation by $2.65\times$ to $4.06\times$ over full sampling. Across three benchmarks, DDC retains 317 of 399 full-sampling text matches under blind transcription, compared with 256 for the strongest of three caches selected by retention in each setting.

## Summary (pipeline, original wording)

_No summary generated._
