# CoastWM: Cross-Modal Outage-Aware Spatiotemporal World Model for Visible-Thermal Tracking

- Paper: [2612.39117](https://arxiv.org/abs/2612.39117v1)
- Authors: Hongrui Liang, Yunfeng Yan
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Dual-modality tracking over visible and thermal infrared imagery relies on current-frame appearance matching and therefore loses targets during prolonged simultaneous outages. To bridge such outages, we propose CoastWM, a 17.69M-parameter Cross-Modal Outage-Aware Spatiotemporal World Model pairing a frozen dual-modality observer with a learnable dynamics module. From a short observation history, CoastWM sequentially predicts optical flow, warps observer features via forward splatting to estimate relative 3D point maps, and generates future latent features. Differential template readout decodes these latent features into multi-step motion priors, followed by damped velocity extrapolation beyond the rollout horizon. During online inference, pixel-level self-detection, on-demand rollout, and anti-deadlock gating coordinate tracking, coasting, and relocking without external outage flags. Evaluations on LasHeR, zero-shot VTUAV sequences, and real-world unmanned aerial vehicle clips show that CoastWM outperforms larger Transformer trackers under dual-modality outages while preserving clean-sequence accuracy at low rollout overhead. The project page, code, and pretrained models are available at https://liang208263769-bit.github.io/CoastWM.

## Summary (pipeline, original wording)

_No summary generated._
