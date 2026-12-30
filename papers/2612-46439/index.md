# Query-Based Flow Matching for Text-Guided Crowd Velocity Field Generation

- Paper: [2612.46439](https://arxiv.org/abs/2612.46439v1)
- Authors: Ziyi Chang, Julien Pettre
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Animating crowds requires tools that allow designers to specify collective behavior quickly when given different scene layouts. Natural language is a promising control interface for this setting because it can express route-level intent at different granularities, from moving between regions to passing landmarks or changing flow near local scene structures. We study language-guided generation of group-level crowd velocity fields, which provide compact simulator-ready control signals. Existing text-driven methods commonly optimize such fields as dense two-channel images, but the dense objective does not explicitly prioritize spatially informative locations such as turns, bottlenecks, and obstacle-adjacent transitions. Our empirical analysis reveals that crowd velocity fields are locally coherent but spatially heterogeneous. Motivated by such findings, we present complexity-aware local flow matching, a query-based generative framework that predicts the velocity at each grid position from a textual description. A target-derived complexity-aware query distribution allocates additional training queries to spatially informative locations. Experiments show that our method achieves superior performance over other methods. Specifically, its ATD reductions reach $62.9\%$ in obstacle-rich scenes and $13.1\%$ in multi-group scenes, respectively, demonstrating particularly strong overall performance in these challenging settings.

## Summary (pipeline, original wording)

_No summary generated._
