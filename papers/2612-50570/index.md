# State Mamba: Spatiotemporal EEG State-Space Model with Dynamic Brain Alignment for Cross-Subject Representation

- Paper: [2612.50570](https://arxiv.org/abs/2612.50570v1)
- Authors: Weining Weng, Yang Gu, Yuan Ma, Yuchen Liu, Yingwei Zhang, Yiqiang Chen
- Published: 2026-12-31 · Venue: Proceedings of the AAAI Conference on Artificial Intelligence, 40(21), 17850-17858, 2026
- Citations: 1 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Cross-subject EEG decoding remains a fundamental challenge due to substantial inter-subject variability in brain activity, which hinders the development of subject-independent EEG models. Despite progress in extracting cross-subject invariant features, existing studies neglect the shared neural responses that arise under similar cognitive or emotional states across individuals, limiting their ability to learn generalized and consistent EEG representations. To address the challenges, we propose State Mamba, a novel spatiotemporal EEG state-space model that explicitly models neural responses and their spatiotemporal state transitions to learn consistent and generalized representations across subjects. Innovatively, State Mamba theoretically formulates a multi-channel Mamba architecture that jointly models and aligns spatial and temporal brain state transitions, supporting principled analysis of neural responses. To enhance spatiotemporal feature fusion, we introduce the LGANN module, which adopts global-local attention to integrate long- and short-term brain activity into a compact EEG representation. Furthermore, we design two self-supervised pretext tasks to extract consistent neural patterns across subjects: (1) representation alignment to align EEG representation, and (2) pattern alignment to align their transition rules under identical conditions, jointly promoting subject-invariant EEG representations. Extensive experiments on three benchmark datasets, FACED, DEAP, and ISRUC, demonstrate the superior performance of State Mamba in cross-subject emotion and sleep recognition tasks, validating its robust generalization capability.

## Summary (pipeline, original wording)

_No summary generated._
