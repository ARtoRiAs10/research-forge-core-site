# VividWorld: Agentic Generation of Explorable and Dynamic 3D Worlds

- Paper: [2612.46643](https://arxiv.org/abs/2612.46643v1)
- Authors: Zhengyuan Lin, Xiaojie Xu, Zhen Li, Yufei Zheng, Runyi Li, Yonghao Yu, Gongxuan Wang, Zian Meng, Yuanyang Yin, Chuanhao Li, Kaipeng Zhang
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Generating freely explorable dynamic worlds from text requires long-term spatiotemporal consistency. Video world models directly synthesize visual observations, making such consistency difficult to maintain during prolonged exploration and repeated revisits. Explicit 3D representations naturally support consistency across viewpoints and time through persistent geometry and motion, while remaining editable and extensible. Although spatial layout, asset modeling, and animation traditionally require substantial manual effort, recent advances in large multimodal models enable agents to automate these processes by operating 3D tools and inspecting rendered results. In this paper, we present VividWorld, a multi-agent framework for constructing freely explorable dynamic 3D worlds from a single text prompt. A planner agent first conducts subject-specific research and develops a shared world specification encompassing scene composition, navigable regions, visual quality requirements, and dynamic behaviors. To promote visual completeness throughout the navigable space, the framework allocates modeling detail according to asset visibility from reachable viewpoints. Guided by this specification and predefined reference designs, builder agents model and animate assets to promote spatial and temporal coherence. Independent reviewer agents evaluate rendered views, traversal sequences, and motion clips sampled throughout the navigable space, while a supervisor agent oversees the construction process and directs revisions based on their feedback. The resulting worlds can be freely explored, edited, and extended.

## Summary (pipeline, original wording)

_No summary generated._
