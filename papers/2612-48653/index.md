# Applications and Extensions of Heuristic Learning: Joint Optimization and Incremental Module Replacement in Robotics and Computer Vision

- Paper: [2612.48653](https://arxiv.org/abs/2612.48653v1)
- Authors: Jiachen Zeng, Xiaoxiao Long
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A solver may need a different solution for every input even when the rules for finding one stay the same. In Heuristic Learning, proposed by Jiayi Weng, a coding agent studies execution traces and encodes what it learns from feedback in the solver itself. We study this approach in motion retargeting, robot arm planning, multi-object tracking, and camera motion estimation. We introduce two extensions. Joint optimization across modules evaluates combinations of programs by task outcome without passing gradients between modules. Incremental module replacement compares implementations on identical inputs to identify which decisions a simple rule can take over and which capabilities it must preserve. We include both extensions in a reusable agent Skill that pairs recurring failures with experiments to diagnose them. We also test rapid adaptation and generalization across robots. A large language model (LLM) adapted the retargeter to a new robot in one revision. On held-out layouts, the planner's mean solve time was lower after five LLM revisions than after one. On 17 indoor videos, we re-evaluated a 758-line geometric camera motion solver on two CPU cores against WildPose, a 1.045-billion-parameter network on an A10 GPU and four CPU cores. The solver achieved 34.25% lower mean absolute trajectory error at 6.42 times the inference speed of WildPose.

## Summary (pipeline, original wording)

_No summary generated._
