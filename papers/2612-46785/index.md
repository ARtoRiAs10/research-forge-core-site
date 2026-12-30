# REDKNOT-MLA: Cross-Prefix Deep-State Reuse for Multi-Agent Systems on DeepSeek-V4.1-Flash

- Paper: [2612.46785](https://arxiv.org/abs/2612.46785v1)
- Authors: Yang Liu, Junhao Hu, Hongyan Chen, Huayi Jin, Canhui Chen, Guanjie Chen, Ruozhou He, Chenchen Hong, Tiancheng Hu, Nianqi Li, Anmin Liu, Yifei Liu, Yilong Luo, Mingxiao Ma, Bing Tian, Boyu Wang, Yuzheng Wang, Zhiyong Wang, Biao Zhang, Zhaokai Luo, Tao Xie
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Multi-agent LLM workflows-spanning autonomous software engineering (OpenCode, Claude Code, Pi Agent, ChatDev), repository localization (RepoQA), multi-hop reasoning (AutoGen, Society-of-Mind), deep web research (GPT-Researcher), and collaborative evaluation (ChatEval, CAMEL)-execute as directed acyclic graphs (DAGs) of specialized subagents that repeatedly consume identical source files, tool outputs, and retrieved documents behind distinct role prompts. Conventional exact-prefix caching misses this cross-prefix sharing (44%-69% of uncached prefill tokens overall; 54%-87% along the DAG critical path), driving per-task inference costs on frontier commercial APIs to $0.88-$5.12 per coding task. We present REDKNOT-MLA, a non-invasive cross-prefix deep-state reuse runtime for DeepSeek-V4.1-Flash built atop DeepInfer and deployed on 8x Huawei Ascend 950DT NPU clusters to achieve ultra-low multi-agent inference cost without sacrificing accuracy.

## Summary (pipeline, original wording)

_No summary generated._
