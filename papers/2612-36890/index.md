# RAPID: Relaxed Acceptance for KL-Bounded Speculative Decoding with Target-Trajectory Distillation in Text-to-Speech

- Paper: [2612.36890](https://arxiv.org/abs/2612.36890v1)
- Authors: Seungbeom Kim, Junwon Moon, Hoseong Ahn, Yoonji Park, Kyuhong Shim
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Speculative decoding (SD) accelerates autoregressive inference by verifying multiple tokens proposed by a lightweight draft model, but strict verification yields low acceptance rates in LLM-based text-to-speech (TTS), limiting the achievable speedup. Existing SD relaxation methods increase draft-token acceptance but may cause the output distribution to deviate substantially from the target distribution, degrading generation quality. We propose RAPID, which formulates relaxed SD as a KL-constrained acceptance-maximization problem and derives the optimal acceptance criterion within a KL divergence budget. We further train the draft model through distillation on target-generated trajectories to align the model under inference-time contexts. Experiments show that RAPID achieves up to 1.96x speedup over target-only inference and a better speed-quality trade-off than prior relaxation methods. We release our code for the research community at https://github.com/slpr-lab/RAPID.

## Summary (pipeline, original wording)

_No summary generated._
