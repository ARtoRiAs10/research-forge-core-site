# Learning Dynamics for Feedback-Aware Recursive Self-Improvement

- Paper: [2612.30693](https://arxiv.org/abs/2612.30693v1)
- Authors: Xinrui Chen, Feihu Che, Ou Wu, Yi Du
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Language models can improve by repeatedly generating and learning from verified solutions. In this parameter-level recursive self-improvement (RSI) loop, each updated learner generates the next round's supervision. Budgeted update selection must account for feedback between learners and their material: immediate or shared material evaluation can miss it, while exhaustive evaluation duplicates training. We introduce PRELUDE, which uses learning dynamics to propagate learner and material effects along one shared reference continuation, predict future performance, and continue at most one alternative. We prove first-order ranking reversals with entirely correct solutions and derive error bounds certifying optimal selection in an explicit softmax self-training family. A cost criterion characterizes savings over exhaustive evaluation. At matched total compute budgets across seven mathematical reasoning benchmarks on Qwen3-4B-Base and OLMo-3-7B-Base, PRELUDE-RFT improves cumulative accuracy gain ($\sumΔ$) over Iterative RFT by $28.37$ and $21.98$ percentage points, while PRELUDE-GRPO improves $\sumΔ$ over GRPO by $34.99$ and $31.28$ percentage points.

## Summary (pipeline, original wording)

_No summary generated._
