# ManiCycle: Closing the Loop on Policy Self-Improvement with Weight Editing

- Paper: [2612.30834](https://arxiv.org/abs/2612.30834v1)
- Authors: Guangqi Jiang, Guanxing Qu, Ningyue Wang, Mengyu Chen, Jia Jia, Huazhe Xu, Xueyan Zou
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Developing reliable manipulation policies requires human effort to collect demonstrations, reset scenes, and diagnose deployment failures. ManiCycle autonomously runs this cycle after task and workstation configuration. A coding agent develops task and reset programs, collects verified demonstrations, and trains an initial visuomotor policy. It uses rollout evidence to choose between fine-tuning on targeted demonstrations and direct weight editing, then evaluates the resulting policy in closed-loop trials. On held-out starts across 17 LIBERO tasks, success rises from 64.52% for initial ACT (R1) to 79.57% after one ManiCycle update (R2) and 84.68% after two (R3), compared with 74.19% for ACT with random-start demonstrations. On hardware, weight editing raises success from 15.4% to 76.9% for cup handover and from 69.2% to 84.6% for bowl placement. For coin insertion, success rises from 0% to 38.5% with 20 demonstrations, from 53.8% to 92.3% with 40, and from 92.3% to 100% with 60. Website is https://manicycle.github.io/.

## Summary (pipeline, original wording)

_No summary generated._
