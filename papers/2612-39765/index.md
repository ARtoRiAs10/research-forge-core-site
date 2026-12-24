# SolarWM-Lite: Less Is More for Interactive World Models

- Paper: [2612.39765](https://arxiv.org/abs/2612.39765v1)
- Authors: Junchao Huang, Shengju Qian, Zixin Zhang, Zhuoran Zhao, Guian Fang, Dongyue Lu, Xinye Li, Yue Su, Xianghao Kong, Yihua Du, Zhuotao Tian, Xinting Hu, Shaoshuai Shi, Xin WANG, Li Jiang
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Interactive video world models are usually improved with more data and more training steps, and each new capability often requires re-running the full pipeline of bidirectional training, teacher-forced training, and DMD. We present SolarWM-Lite, a training framework, and SolarWM-H3-Lite, its 33B camera-controlled world model. For data, we curate 67k clips, under 5% of a 1.43M-clip corpus, balancing event-rich dynamics, aligned audio, and clean camera motion. This reduces FVD by 23% with one-fifth the bidirectional adaptation steps while preserving MiniMax-H3's native audio-video and text-prompted event generation capabilities. For capabilities, we train each LoRA once on the teacher-forced causal model and plug it directly into the distilled 4-step student, adding text-triggered events or scene memory without re-distillation. Experiments show that our bidirectional model ranks first on the short-clip WBench benchmark, and our 4-step student with Memory LoRA ranks first on the long-rollout Orbia benchmark while generating 768p video at 24.4 FPS.

## Summary (pipeline, original wording)

_No summary generated._
