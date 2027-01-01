# PAREX: Gold-Free Answer-Preserving Early Exit for Reasoning Models

- Paper: [2612.50363](https://arxiv.org/abs/2612.50363v1)
- Authors: Ke Xiao, Qiyuan Wang, Christos Anagnostopoulos, Dongzhu Liu
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Large reasoning models often reach their eventual answer well before finishing long chain-of-thought traces, incurring substantial redundant computation during serving. Existing training-free early-exit heuristics rely on fixed thresholds on intermediate-answer confidence or cross-step answer consistency whose reliability drifts across models and tasks, while learning from service logs faces a partial-feedback asymmetry because early exits leave uninterrupted endpoints unobserved. We propose PAREX, a gold-free early-exit framework governed by a single predicted-disagreement target with frozen base-model weights. PAREX trains a compact trajectory predictor online from exact endpoint comparisons on completed traces and reusable proxy labels obtained by comparing earlier trial answers against the delivered early-exit answer, paired with a log-threshold controller offering distribution-free score regulation and fixed-threshold optimality. Across diverse reasoning models and benchmarks, PAREX substantially lowers serving computation while maintaining strong accuracy, low endpoint disagreement, and markedly tighter cross-workload stability than fixed-cutoff baselines. Controlled ablations confirm the distinct roles of online control, proxy feedback, and trajectory cues.

## Summary (pipeline, original wording)

_No summary generated._
