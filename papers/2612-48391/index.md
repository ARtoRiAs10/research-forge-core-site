# JOEP: Joint Observation-Extrapolation Planning for Diffusion Caching

- Paper: [2612.48391](https://arxiv.org/abs/2612.48391v1)
- Authors: Yixin Wang, Wenjie Chen, Dewei Zuo, Evgeny Burnaev, Jie Sun, Jinqiao Duan, Ting Gao
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Diffusion caching lets one denoiser evaluation guide several later steps. Forecasts can carry an outdated guidance correction beyond the next refresh. We introduce Joint Observation-Extrapolation Planning (JOEP) to allocate a call budget between observations and guidance refreshes. Over a reuse interval, the difference between two endpoint responses captures the cumulative effect of a shared guidance error. JOEP uses this identity to minimize a propagation bound by exact dynamic programming across error scales. We compare candidates on shared inputs and deploy one fixed schedule. JOEP achieves the lowest mean LPIPS to full sampling in nine matched-latency comparisons across Wan, Klein and SANA. Near $2\times$ speedup, it reduces mean LPIPS by 50.3% on Wan and 52.9% on Klein relative to DPCache adaptations.

## Summary (pipeline, original wording)

_No summary generated._
