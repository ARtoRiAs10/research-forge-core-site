# SonoArena: Formulating and Benchmarking Agentic Decision-Making in Ultrasound Examination

- Paper: [2612.30897](https://arxiv.org/abs/2612.30897v1)
- Authors: Anjie Le, Zhiyuan Zhu, Can Peng, Jacques Souquet, Xin Yang, Cheng Ouyang, J. Alison Noble
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #13 · Score: 0.3407
- Topics: Language Models, Evaluation & Benchmarks, Reasoning & Agents, Reinforcement Learning

## Abstract

Ultrasound examination is a sequential decision-making process: a sonographer interprets the evidence acquired so far, decides where to scan next, and stops once the evidence is sufficient. Previous work on ultrasound AI has largely overlooked this decision loop. In this work, we formulate ultrasound examination as a partially observable Markov decision process (POMDP), in which diagnostic evidence is revealed only when the corresponding acquisition action is taken. Building on this formulation, we introduce SonoArena, an interactive benchmark in which ultrasound agents sequentially acquire diagnostic evidence and decide what to report. We theoretically characterize the operating regimes of different policy types, which is then supported by the empirical results. We benchmark 24 Large Language Model (LLM)-based policy configurations, spanning general-purpose and task-trained policies. The strongest task-trained policy outperforms the evaluated baselines overall, but remains below the reference, leaving room for more targeted training methods. These results demonstrate the necessity and feasibility of evaluating and training ultrasound agents not only by how well they interpret acquired observations, but also by whether they can make the right decision about what to acquire to support their conclusions. Code is available at https://github.com/ale256/SonoArena.

## Summary (pipeline, original wording)

- **Problem:** Ultrasound examination is a sequential decision-making process: a sonographer interprets the evidence acquired so far, decides where to scan next, and stops once the evidence is sufficient.
- **Method:** Building on this formulation, we introduce SonoArena, an interactive benchmark in which ultrasound agents sequentially acquire diagnostic evidence and decide what to report.
- **Key result:** We benchmark 24 Large Language Model (LLM)-based policy configurations, spanning general-purpose and task-trained policies.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** The strongest task-trained policy outperforms the evaluated baselines overall, but remains below the reference, leaving room for more targeted training methods.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30897v1
- **Key numbers:**
  - 24 reported value — We benchmark 24 Large Language Model (LLM)-based policy configurations, spanning general-purpose and task-trained policies. (source: https://arxiv.org/abs/2612.30897v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: benchmark, diagnostic
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Ultrasound examination is a sequential decision-making process: a sonographer interprets the evidence acquired so far, decides where to scan next, and stops once the evidence is sufficient.; In this work, we formulate ultrasound examination as a partially observable Markov decision process (POMDP), in which diagnostic evidence is revealed only when the corresponding acquisition action is taken.; Building on this formulation, we introduce SonoArena, an interactive benchmark in which ultrasound agents sequentially acquire diagnostic evidence and decide what to report.; We theoretically characterize the operating regimes of different policy types, which is then supported by the empirical results.; We benchmark 24 Large Language Model (LLM)-based policy configurations, spanning general-purpose and task-trained policies.; These results demonstrate the necessity and feasibility of evaluating and training ultrasound agents not only by how well they interpret acquired observations, but also by whether they can make the right decision about w
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
