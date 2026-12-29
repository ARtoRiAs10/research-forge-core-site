# LoL-GPT: A Knowledge-Driven MLLM Framework for Teamfight Detection and Tactical Analysis in League of Legends

- Paper: [2612.45128](https://arxiv.org/abs/2612.45128v1)
- Authors: Grigor Grigoryan, Cesar O. Diaz, Jordi Sanchez-Riera
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Teamfights are a central aspect of League of Legends (LoL), governing coordinated engagements between teams and often determining match outcomes. Although Multimodal Large Language Models (MLLMs) have achieved strong performance in general video understanding, they lack the domain-specific knowledge required to model the complex interactions underlying competitive gameplay, limiting their usefulness for tactical esports analysis. We propose LoL-GPT, a framework that injects structured LoL knowledge into MLLMs to enhance their reasoning over gameplay dynamics. The approach is trained in incremental steps: first, the model learns to detect key in-game entities; second, it is aligned with semantic supervision to ground the notion of teamfights using curated textual annotations. Building on this domain adaptation, we perform downstream analysis of detected teamfights, including outcome prediction. Furthermore, we incorporate spatial positional information to identify meaningful formations and tactical patterns associated with successful engagements. We evaluate each component through comprehensive quantitative and qualitative experiments. Results show that LoL-GPT consistently outperforms state-of-the-art MLLMs on teamfight understanding and outcome prediction, yielding more accurate and interpretable analyses. These findings demonstrate the effectiveness of domain-adapted multimodal models for fine-grained esports analytics.

## Summary (pipeline, original wording)

_No summary generated._
