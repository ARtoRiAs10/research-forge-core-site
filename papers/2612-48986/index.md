# Letting LLMs' Own Predictions Guide Context Compression through Attention Write Projections

- Paper: [2612.48986](https://arxiv.org/abs/2612.48986v1)
- Authors: Yong Zhang, Zhuochun Li, Kainan Liu, Zhigen Li, Ning Cheng, Yun Zhu, Yanmeng Wang, Shaojun Wang, Jing Xiao
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Context compression shortens the inputs of large language models (LLMs) while preserving task-relevant information. Attention weights indicate where a model attends but reveal little about what it writes into the residual stream or how these writes relate to its prediction. Among sentences with similarly strong attention writes, we find that those more aligned with the model's prediction are more likely to contain supporting evidence. We propose WriteAlign, a training-free compressor that projects each write onto the gradient of the most likely next token's log probability with respect to the LM-head input. Since projections of either sign can capture evidence, WriteAlign sums their absolute values across heads and layers to avoid cancellation. Scoring requires one prefill per context window without backpropagation or decoding. At a 1,500-token budget, WriteAlign-4B ranks first on LongBench with two of three readers. With Qwen2.5-7B-Instruct, it reduces mean end-to-end time to first token (TTFT) by 15% on 4K-32K inputs while scoring 37.23 versus 36.61 for full context.

## Summary (pipeline, original wording)

_No summary generated._
