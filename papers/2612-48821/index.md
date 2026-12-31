# SkyCUA: Towards Real-Time Computer-Use Agents

- Paper: [2612.48821](https://arxiv.org/abs/2612.48821v1)
- Authors: Yuhan Guo, Pengfei Wang, Qiankun Shi, Feng Ji, Wang Qi, Yidong He, Sicong Xie, Guannan Zhang, Xin Jin, Wenjun Zeng
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Computer-use agents rely on vision-language models to map screenshots to actions. Generating a reasoning trace before every click delays execution. We introduce SkyCUA, a dual-speed framework that learns direct action prediction while preserving explicit reasoning on a shared frozen backbone. First, learned thinking slots and structured heads let a fast policy predict clicks in one forward pass. Second, we distill a slow teacher's pre-action hidden state into the fast action slot so the fast policy can act without generating a rationale. Third, fast-slow collaboration routes difficult steps to the frozen model to act and leave a short plan for subsequent fast steps. SkyCUA reduces response times on reactive tasks and in real-time games. Across desktop, web, and mobile web tasks, it consistently reduces inference time and outperforms native reasoning on most multi-step benchmarks.

## Summary (pipeline, original wording)

_No summary generated._
