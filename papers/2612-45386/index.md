# CodePlot-CoT-R1: Reinforced Mathematical Visual Reasoning By Thinking with Code-Driven Images

- Paper: [2612.45386](https://arxiv.org/abs/2612.45386v1)
- Authors: Chengqi Duan, Kaiyue Sun, Rongyao Fang, Ke Wang, Zhekai Chen, Ruichuan An, Yueman Feng, Hongsheng Li, Yi Ma, Manyuan Zhang, Xihui Liu
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Mathematical reasoning often requires visual constructions, such as auxiliary lines or function plots. Text-only reasoning cannot directly inspect these constructions, while generating images in pixel space offers limited control over geometric relationships. We present CodePlot-CoT-R1, a framework that interleaves mathematical reasoning with executable plotting code. The model observes each rendered figure before continuing its derivation. We construct Math-VR, a bilingual dataset and benchmark with 89,075 distinct problems, and develop MatplotCode to convert diagrams into plotting scripts for supervised fine-tuning. Supervised models tend to reproduce the plotting habits of their training examples, even when a diagram is unnecessary. To encourage exploration without compromising code reliability, we introduce Decoupled Group Relative Policy Optimization. It assigns separate gradient weights and regularization strengths to reasoning and code, and uses figure quality to guide code generation alongside mathematical correctness. On Math-VR, overall answer accuracy rises from 22.1% for the supervised model to 26.3% for CodePlot-CoT-R1. On the text-only subset, CodePlot-CoT-R1 outperforms the base model by 25.8 percentage points. It also improves accuracy on MathVision-mini and GSM8K while plotting less often.

## Summary (pipeline, original wording)

_No summary generated._
