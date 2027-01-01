# ShadowFiend: HDR Lighting Tokens for Shadow-Consistent Vehicle Insertion in Driving Videos

- Paper: [2612.50313](https://arxiv.org/abs/2612.50313v1)
- Authors: Yuhan Ai, Rui Huang, Yaqi Chen, Xizhe Zhang, Yiyuan Liang, Yang Xiao, Honglin Li, Tao Chen, Zhennan Wu, Ziteng Cui
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Inserting vehicles into real driving videos offers a controllable way to create test scenarios, yet an inserted vehicle looks real only if it is lit like its surroundings and casts a shadow that agrees with the scene. A cast shadow is determined by three factors: the light, the occluder, and the surface that receives it. A video generation model already observes the receiving surface in the source video, and a reconstructed 3D asset supplies the occluder, but the light is never given explicitly. We present ShadowFiend, which supplies this missing factor. Given a vehicle rendered into the scene along a 3D trajectory, ShadowFiend conditions a video diffusion model on HDR lighting tokens estimated from the video, so that the vehicle is shaded and casts shadows as the scene's light dictates. We learn this from pairs of re-inserted vehicles, which lack shadows, and the corresponding real footage, while preserving the identity of the inserted vehicle. We further introduce ShadowFiend-Bench for evaluating lighting and shadow harmonization in driving videos across sunny, cloudy, and nighttime conditions. ShadowFiend outperforms seven baselines in vehicle appearance and cast-shadow quality, and its edited videos yield the highest downstream detection accuracy. We would release our source code.

## Summary (pipeline, original wording)

_No summary generated._
