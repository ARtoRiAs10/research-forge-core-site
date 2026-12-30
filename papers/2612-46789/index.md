# AoG: Uncertainty-Guided Adaptive Reasoning over Knowledge Graphs

- Paper: [2612.46789](https://arxiv.org/abs/2612.46789v1)
- Authors: Jiujiu Chen, Yazheng Liu, Sihong Xie, Hui Xiong
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

The strong reasoning capabilities of large language models (LLMs) enable LLM-based agents to solve complex reasoning tasks through interactions with external tools and knowledge base. These interactions incur token and latency costs, but their benefits vary across decisions. In knowledge graph reasoning under a limited action budget, uniform exploration effort can waste actions on clear relation choices while leaving ambiguous ones insufficiently inspected. Reusing execution feedback poses another challenge: agents must avoid repeating verified failures without excluding actions that may be valid in a changed context. To address these challenges, we introduce \method, a training-free reasoning agent over knowledge graphs that couples on-demand evidence acquisition with retry-scoped exact traversal exclusions. It uses uncertainty to switch relation exploration policy and bounded graph inspection. Verified local failures are retained in the current retry state as exact traversal exclusions. The key is scoped to the current query and chain fingerprint and does not encode all semantic context fields. Evaluation across three KGQA benchmarks shows that \method achieves a favorable balance of answer quality and inference cost when compared with training-free agents under the reported inference settings.

## Summary (pipeline, original wording)

_No summary generated._
