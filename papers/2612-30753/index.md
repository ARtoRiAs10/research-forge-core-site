# Benchmarking and Developing Optimized Agentic AI Workflows for Enterprise Customer Service in Dual-Control Environments

- Paper: [2612.30753](https://arxiv.org/abs/2612.30753v1)
- Authors: Ahmad Rizki, Fadhlan Nazhif Azizy, Ayu Purwarianti, Muhammad Fadhil Amri, Ganjar Widiatmansyah, Evan Purnama
- Published: 2026-12-18 · Venue: 2026 13th International Conference on Advanced Informatics: Concepts, Theory and Applications (ICAICTA), Kampar, Malaysia, 2026, pp. 1-6
- Citations: 0 (0 influential)
- Rank: #7 · Score: 0.3491
- Topics: Language Models, Evaluation & Benchmarks, Reinforcement Learning, Reasoning & Agents

## Abstract

In online Customer Service Automation, the evaluation of Large Language Models (LLMs)-based Agentic AI systems remains a critical challenge due to the lack of interactive environments that capture real-world stateful constraints. This paper presents an interactive evaluation platform built upon the $τ^2$-Bench Dual-Control Environment framework. We construct 87 unique multi-turn evaluation scenarios by masking sensitive data from historical customer service logs of PT Qiscus Tekno Indonesia and extracting recurring interaction patterns through an automated generation pipeline. Under this platform, we conduct a comprehensive comparative analysis of four state-of-the-art agentic workflows implemented with the LangGraph framework: ReAct, Reflexion, Plan-Execute-Verify (PEV), and Tree of Thoughts (ToT). Based on empirical insights regarding the trade-offs of these baselines, we propose AURA (Adaptive Unified Routing Agent), a hybrid workflow that leverages a model-based route classifier to dynamically route queries. Simple queries are handled by a lightweight ReAct route, policy constraints are audited by a Reflexion route with a dedicated quality judge, and transactional sequences are executed by a modified PEV route using batch tool calls. Our experimental results across 174 simulations demonstrate that AURA outperforms all baselines, achieving a 73.0% Pass^1 rate and 69.0% Pass^2 rate while maintaining a highly cost-effective average operational cost of USD 0.0160 per task, achieving an optimal balance between performance and operational efficiency. We also provide a detailed qualitative failure analysis of edge cases, revealing critical insights into context retention and recovery behavior.

## Summary (pipeline, original wording)

- **Problem:** In online Customer Service Automation, the evaluation of Large Language Models (LLMs)-based Agentic AI systems remains a critical challenge due to the lack of interactive environments that capture real-world stateful constraints.
- **Method:** This paper presents an interactive evaluation platform built upon the $τ^2$-Bench Dual-Control Environment framework.
- **Key result:** This paper presents an interactive evaluation platform built upon the $τ^2$-Bench Dual-Control Environment framework.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** In online Customer Service Automation, the evaluation of Large Language Models (LLMs)-based Agentic AI systems remains a critical challenge due to the lack of interactive environments that capture real-world stateful constraints.; We also provide a detailed qualitative failure analysis of edge cases, revealing critical insights into context retention and recovery behavior.
- **Datasets:** none
- **Equations (LaTeX):** $τ^2$
- **Source:** https://arxiv.org/abs/2612.30753v1
- **Key numbers:**
  - 87 reported value — We construct 87 unique multi-turn evaluation scenarios by masking sensitive data from historical customer service logs of PT Qiscus Tekno Indonesia and extracting recurring interaction patterns throug (source: https://arxiv.org/abs/2612.30753v1)
  - 174 reported value — Our experimental results across 174 simulations demonstrate that AURA outperforms all baselines, achieving a 73.0% Pass^1 rate and 69.0% Pass^2 rate while maintaining a highly cost-effective average o (source: https://arxiv.org/abs/2612.30753v1)
  - 73.0 reported value (%) — Our experimental results across 174 simulations demonstrate that AURA outperforms all baselines, achieving a 73.0% Pass^1 rate and 69.0% Pass^2 rate while maintaining a highly cost-effective average o (source: https://arxiv.org/abs/2612.30753v1)
  - 69.0 reported value (%) — Our experimental results across 174 simulations demonstrate that AURA outperforms all baselines, achieving a 73.0% Pass^1 rate and 69.0% Pass^2 rate while maintaining a highly cost-effective average o (source: https://arxiv.org/abs/2612.30753v1)
  - 0.016 reported value — Our experimental results across 174 simulations demonstrate that AURA outperforms all baselines, achieving a 73.0% Pass^1 rate and 69.0% Pass^2 rate while maintaining a highly cost-effective average o (source: https://arxiv.org/abs/2612.30753v1)

## Buildability

- Method family: retrieval
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control, benchmark, application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We construct 87 unique multi-turn evaluation scenarios by masking sensitive data from historical customer service logs of PT Qiscus Tekno Indonesia and extracting recurring interaction patterns through an automated gener; Under this platform, we conduct a comprehensive comparative analysis of four state-of-the-art agentic workflows implemented with the LangGraph framework: ReAct, Reflexion, Plan-Execute-Verify (PEV), and Tree of Thoughts ; Based on empirical insights regarding the trade-offs of these baselines, we propose AURA (Adaptive Unified Routing Agent), a hybrid workflow that leverages a model-based route classifier to dynamically route queries.; Simple queries are handled by a lightweight ReAct route, policy constraints are audited by a Reflexion route with a dedicated quality judge, and transactional sequences are executed by a modified PEV route using batch to; We also provide a detailed qualitative failure analysis of edge cases, revealing critical insights into context retention and recovery behavior.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
