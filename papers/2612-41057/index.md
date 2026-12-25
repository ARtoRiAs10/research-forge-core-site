# Nesterov Policy Optimization

- Paper: [2612.41057](https://arxiv.org/abs/2612.41057v1)
- Authors: Yuzhong Zhao, Lingjie Jiang, Yilin Jia, Xun Wu, Daixuan Cheng, Tengchao Lv, Zhiliang Peng, Shaohan Huang, Li Dong, Lei Cui, Furu Wei
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Reinforcement learning (RL) with verifiable rewards substantially improves the reasoning ability of large language models (LLMs), yet realistic off-policy training, characterized by asynchronous rollouts, policy staleness, and training-inference mismatch, exposes a sharp trade-off between advancing task-specific capability and preserving general capability (measured by perplexity on general pre-training text). In this regime, widely used algorithms such as GRPO and Score Centering variants suffer severe instability: task accuracy collapses while general-text perplexity drifts substantially. To maximize task-specific gains while keeping general capability intact, we propose Nesterov Policy Optimization (NPO), an off-policy RL algorithm derived from Policy Mirror Descent with a Nesterov-updated anchor policy. This anchor uses slow parameter averaging to damp short-term drift and lookahead to track the current policy. By regularizing updates toward this moving anchor, our ratio-free mirror-descent objective stabilizes learning from stale, mismatched rollouts. Across reasoning and multi-environment agentic RL benchmarks under FP4 asynchronous training, NPO prevents collapse, substantially improves task accuracy over strong off-policy baselines, and keeps general-text perplexity close to the base model, offering a simple, principled path to high-reward, low-forgetting LLM RL in realistic off-policy settings. Code is available at https://github.com/callsys/NPO.

## Summary (pipeline, original wording)

_No summary generated._
