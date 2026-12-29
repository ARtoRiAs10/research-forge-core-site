# When Images Speak with Titles: Cooperative Diffusion and Autoregressive Models for Multimodal Advertisement Generation

- Paper: [2612.44930](https://arxiv.org/abs/2612.44930v1)
- Authors: Wenhong Huang, Shen Zhang, Jiahao Fan, Weizhen Wang, Ke Cao, Haohan Wang, Yexing Xu, Wei Feng, Yuxin Qin, Ao Ma, Yuhao Luo, Jinyuan Zhao, Zheng Zhang, Jingjing Lv, Changping Peng, Fangjun Huang
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Multimodal advertisement generation aims to synthesize coordinated and user-engaging advertisement image-title pairs. However, existing decoupled paradigms often suffer from limited multimodal synergy and unimodal reward bias. Motivated by the insight that images speak with titles, we propose CoDiA, the first Cooperative Diffusion-Autoregressive paradigm for generating high-CTR image-text advertisements. Within this paradigm, an autoregressive semantic planner (AR planner) jointly predicts advertisement titles and visual priors, organizing textual messages and visual semantics within a shared multimodal perception space. These semantic signals then condition a diffusion-based visual renderer (DM renderer) to synthesize semantically aligned, high-fidelity advertisement images. To enhance multimodal synergy, we introduce Self-Evaluation Coordination (SEC). It reuses the AR planner to self-assess the coordination quality of the generated title and visual priors, and revises suboptimal plans before image synthesis, thereby avoiding costly post-rendering correction. Furthermore, to mitigate unimodal reward bias, we directly model reduced-bias click-through rate (CTR) feedback from image-title pairs, and develop Multimodal Group Relative Policy Optimization (MGRPO) to jointly optimize the AR planner and DM renderer toward user preferences. Additionally, we construct MAd, a large-scale Multimodal Advertisement dataset tailored for high-CTR advertisements, covering over 3.27 million advertisement image-title pairs and 351 million real user interactions. Offline and online experiments show that CoDiA achieves state-of-the-art multimodal generation quality and real-world advertisement effectiveness.

## Summary (pipeline, original wording)

_No summary generated._
