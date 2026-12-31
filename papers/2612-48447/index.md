# CamDoctor: Benchmarking, Diagnosing, and Correcting Failures in Camera-Controlled Video Generation

- Paper: [2612.48447](https://arxiv.org/abs/2612.48447v1)
- Authors: Haoyu Tang, Lisheng Wen, Lei Zhang
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Camera-controlled video generation enables viewpoint control through prescribed camera trajectories, yet existing models remain susceptible to three typical failure modes: camera under-following (UF), background geometry drift (BG), and subject collapse (SC). Despite advances in camera-controlled video generation, video evaluation and video refinement, systematic diagnosis and targeted correction of these failures remain underexplored. To address this gap, we introduce CamDoctor, a training-free, plug-and-play framework that unifies failure diagnosis and targeted correction in a closed loop. For cross-generator evaluation, we introduce CamFailBench, a structured benchmark comprising 960 prompt-trajectory pairs formed by crossing 120 prompts balanced across five scene categories with eight camera-trajectory settings. CamDoctor first performs shared subject and background analysis on generated videos to diagnose failures. These diagnoses and the shared analysis further guide camera-response refinement, background repair, and subject restoration to produce candidate videos. These candidates are then re-diagnosed and accepted only when they resolve the target failures and pass all safeguards. Across seven camera-controlled generators, CamDoctor achieves a macro-averaged complete correction rate of 83.45% on initially flagged videos. Controlled validation and human annotations support diagnostic reliability, while human evaluation indicates that correction clearly improves visual quality.

## Summary (pipeline, original wording)

_No summary generated._
