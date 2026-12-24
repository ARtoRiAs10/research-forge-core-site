# S$^3$C-GS: Shadow-Coded Solar Self-Calibration for Relightable Gaussian Splatting of Multi-Time UAV Scenes

- Paper: [2612.39461](https://arxiv.org/abs/2612.39461v1)
- Authors: Kang Du, Teng Yan, Chaozheng Guo, Junpeng Xia, Yihan Liu, Zhe Xin, Bingzhuo Zhong, Zeyu Wang
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Drones routinely survey the same area at different times of day. We aim to reconstruct such a scene once and re-render it at any time within the captured span, with cast shadows that follow the sun. This requires an albedo with minimal cast-shadow contamination and a sun direction determined by time rather than fitted to the pixels: methods that absorb changing light into a flexible sky or a per-image appearance code can reproduce the inputs while leaving the sun non-physical, so relighting to a new time can fail. Our key idea is that this variation is itself the signal: because a surface keeps one albedo across flights, factoring out its time-invariant contribution leaves a shadow trace that reveals the sun through its motion over time. Matching this trace to the shadows predicted by the geometry recovers a time-indexed solar trajectory without GPS or provided sun-direction metadata, while a fit-quality diagnostic flags potentially unreliable calibrations. S$^3$C-GS then fixes this sun and uses 2D Gaussian Splatting to jointly recover geometry, materials, and per-session lighting. On a synthetic multi-time benchmark we build with ground-truth materials and lighting and on real UAV scenes, S$^3$C-GS recovers accurate solar directions and relights fully unseen times, where the timestamp determines the physical solar direction and non-solar illumination is interpolated from temporally adjacent observations, outperforming the evaluated baselines on decomposition and timestamp-conditioned relighting.

## Summary (pipeline, original wording)

_No summary generated._
