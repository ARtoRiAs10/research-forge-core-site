# THIRD-ARC: Diagnosing Perceptual Bottlenecks of LLM Agents in Interactive Games with Unknown Rules

- Paper: [2612.30616](https://arxiv.org/abs/2612.30616v1)
- Authors: Jin Nakamura, Naoki Takahashi, Yoshihide Sawada, Fumiya Uchiyama, Shota Takashiro, Masanori Koyama, Kohei Hayashi
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #17 · Score: 0.3308
- Topics: Language Models, Reasoning & Agents, Evaluation & Benchmarks, Reinforcement Learning

## Abstract

We introduce THIRD-ARC, a framework for evaluating LLM agents' perception via their action-selection reports, using textual integer-grid observations in ARC-AGI-3, which is a benchmark of interactive games with unknown rules, controls, and goals. It automatically labels screen changes and uses an LLM judge to compare them with agents' reports, identifying omissions, inaccurate descriptions, and unsupported claims; it evaluates what agents write, not their internal states. Across four models, errors vary by model and change type; even explicitly reported changes are sometimes misdescribed. To test whether detected errors hinder progress, we resume execution from identical states and histories, with and without a message describing a selected unreported or misreported change. The intervention improves reporting accuracy for the selected changes and increases aggregate level attainment in both Qwen3.8-Max and Opus5, consistent with the diagnosed errors having limited progress at some of the tested points. Code and data are available at https://github.com/third-intelligence/THIRD-ARC.

## Summary (pipeline, original wording)

- **Problem:** We introduce THIRD-ARC, a framework for evaluating LLM agents' perception via their action-selection reports, using textual integer-grid observations in ARC-AGI-3, which is a benchmark of interactive games with unknown rules, controls, and goals.
- **Method:** We introduce THIRD-ARC, a framework for evaluating LLM agents' perception via their action-selection reports, using textual integer-grid observations in ARC-AGI-3, which is a benchmark of interactive games with unknown rules, controls, and goals.
- **Key result:** We introduce THIRD-ARC, a framework for evaluating LLM agents' perception via their action-selection reports, using textual integer-grid observations in ARC-AGI-3, which is a benchmark of interactive games with unknown rules, controls, and goals.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30616v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce THIRD-ARC, a framework for evaluating LLM agents' perception via their action-selection reports, using textual integer-grid observations in ARC-AGI-3, which is a benchmark of interactive games with unknown r; Across four models, errors vary by model and change type; even explicitly reported changes are sometimes misdescribed.; To test whether detected errors hinder progress, we resume execution from identical states and histories, with and without a message describing a selected unreported or misreported change.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
