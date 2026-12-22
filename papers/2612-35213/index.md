# UniRL: A Unified Framework for Generative Reinforcement Learning

- Paper: [2612.35213](https://arxiv.org/abs/2612.35213v1)
- Authors: UniRL Team
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We present UniRL, a unified programming model and distributed runtime for reinforcement learning across single-stage and composed multimodal generative workflows. UniRL organizes trajectories into stage layers that record decoded outputs, conditioning inputs, rewards, and modality-specific replay states, while tracking parent--child lineage across stages for reward propagation and group-relative credit assignment; explicit stage contracts decouple model adapters from RL algorithms and training stacks for reuse across compatible architectures. Evaluating UniRL across language reasoning, image generation and editing, audio--video diffusion, and composed autoregressive-to-diffusion pipelines demonstrates three unified capabilities. First, under shared execution roles and stage contracts, UniRL improves autoregressive math reasoning via divergence-regularized RL, raises held-out text-to-image preference and compositional alignment, and reuses a single FlowGRPO stack across high-resolution image and joint audio--video models. Second, in composed prompt-rewrite-to-image RL behind a frozen rewriter, lineage-based root and rewrite credit groupings both substantially improve original-prompt preference over the base model and reproduce the group advantages of an explicit ID join without manual table joins. Finally, in distributed execution, reference transport eliminates coordinator payload serialization and colocated memory duplication with millisecond-scale overhead, while microbatched scoring accelerates image-editing rollouts with remote vision--language judges. On native colocated diffusion benchmarks, UniRL further achieves $1.71\times$ the throughput of VeRL-Omni.

## Summary (pipeline, original wording)

_No summary generated._
