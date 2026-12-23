# ProMoA-VPO: Progressive Multi-Objective Alignment for Video Prompt Optimization

- Paper: [2612.37096](https://arxiv.org/abs/2612.37096v1)
- Authors: Ji-Hye Oh, Hyun Jung Lee, Eunjung Jo, Tae-Eui Kam
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Recent Text-to-Video (T2V) models are highly prompt-sensitive, motivating video prompt optimization. However, video prompt optimization is inherently multi-objective, because optimizing a prompt for one quality dimension can degrade performance on another. Existing methods follow a two-phase pipeline of supervised fine-tuning (SFT) and preference-based alignment, yet neither phase is designed for this multi-objective structure. The SFT phase applies a uniform refinement instruction to every prompt, making it difficult to explore diverse refinement directions for different quality dimensions. The alignment phase then optimizes all objectives in a single-stage, where objectives with stronger signals bias updates, increasing the risk of reward hacking. To address this, we propose Progressive Multi-Objective Alignment for Video Prompt Optimization (ProMoA-VPO), which redesigns both phases for multi-objective prompt refinement. In the SFT phase, Context-aware Dynamic Instruction conditions instruction generation on the original prompt and a target quality objective, broadening the prompt search space along multiple quality dimensions. In the alignment phase, ProMoA decomposes alignment into progressive stages over objective groups, re-anchoring each stage to the previously aligned policy to incorporate new objectives while stabilizing improvements accumulated in earlier stages. Extensive experiments across multiple T2V backbones demonstrate that ProMoA-VPO achieves more balanced quality improvements than existing baselines, is preferred in human evaluations, and generalizes to unseen backbones in zero-shot settings.

## Summary (pipeline, original wording)

_No summary generated._
