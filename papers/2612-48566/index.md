# GaIR-Agent: Gaussian Inverse Rendering via Closed-Loop Reasoning and Physical Refinement

- Paper: [2612.48566](https://arxiv.org/abs/2612.48566v1)
- Authors: Siming Li, Renkai Luo, Cheng Dai, Guanfeng Tang
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Recovering editable materials and illumination from 3D Gaussian scenes is challenging because photometric fitting can entangle these factors, while dense material supervision incurs substantial generation costs. We propose GaIR-Agent, the first agentic framework for Gaussian inverse rendering, which couples visual reasoning with physically based optimization to adapt supervision and fitting to scene evidence. A Scene Analysis Agent initializes illumination and groups related views for joint material-target generation. An Evaluator Agent diagnoses attribute-specific defects through explicit scoring rules, while a Planner Agent integrates visual evidence, optimization feedback, and fitting priors to select group-attribute supervision and configure the optimization strategy for each round. Emitter-Aware Physical Optimization (EAPO) further improves material-lighting separation through source calibration and scene-specific light transport under accumulated material constraints. On FIPT-Synthetic and NeuSky Synthetic, GaIR-Agent achieves state-of-the-art relighting, outperforming the external baselines in PSNR, LPIPS, and MAE on both benchmarks. Compared with the corresponding non-agentic pipeline, GaIR-Agent further improves relighting quality and simultaneously reduces measured material-target generation time by 85.6% indoors and 90.2% outdoors, substantially lowering the overall runtime. Time- and step-matched ablations show that EAPO improves material recovery and relighting beyond the gains from additional fitting alone.

## Summary (pipeline, original wording)

_No summary generated._
