# Provenance-Verified Training Signals for Executable Table Reasoning

- Paper: [2612.37298](https://arxiv.org/abs/2612.37298v1)
- Authors: Qi Hao, Mingyu Lu, Pengyang
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Executable program generation provides a verifiable approach to table reasoning, where models produce programs whose executions yield final answers. However, existing answer-only supervision verifies only execution outcomes and treats all answer-correct programs equally, even when they rely on different table evidence. We argue that execution correctness alone does not fully characterize a successfully verified program and introduce execution provenance as an additional source of supervision. Based on this idea, we propose \textbf{Provenance-Grounded Preference (PGP)}, a provenance-aware supervision framework that traces cell-level accesses during program execution and compares them with reference supporting evidence. PGP combines answer correctness with evidence coverage to distinguish programs that would otherwise receive identical training signals. The resulting signal can be directly incorporated into existing optimization paradigms without changing their underlying objectives. Extensive experiments on multiple executable table reasoning datasets demonstrate consistent improvements in answer accuracy and support the empirical value of execution provenance as supervision beyond answer correctness.

## Summary (pipeline, original wording)

_No summary generated._
