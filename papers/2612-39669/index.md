# TriCycleJEPA: Committing Skeleton Tokens to a Recurrent Tri-Modal Human State

- Paper: [2612.39669](https://arxiv.org/abs/2612.39669v1)
- Authors: Xinshun Wang, Yangting Lin, Jincheng Li, Zhichao Deng, Jingcai Guo, Bin Ren, Radu Timofte, Mengyuan Liu
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Autoregressive skeleton models unify 3-D pose estimation, forecasting and in-betweening through discrete code generation. We present TriCycleJEPA, which couples code commitment with a recurrent human state trained by tri-modal joint-embedding prediction. Frame-level transitions advance the state, and joint-level corrections incorporate selected codes. Two training-only cycles across motion, pose-indexed appearance and language predict frozen target representations. At inference, state readouts and candidate-conditioned one-step predictions score alternatives in a joint video-motion codebook. Each selected code updates both the autoregressive prefix and the state used to evaluate later candidates. Across five training seeds, TriCycleJEPA achieves $49.728 \pm 0.184$ mm MPJPE on Human3.6M pose estimation, improving over a matched Superman Qwen3 baseline by 1.674 mm. Controlled comparisons establish a 0.563 mm gain from code feedback beyond energy-guided selection and a 0.675 mm gain from recurrent state over a prefix-based reranker under the same cycle supervision. A factorial analysis shows that composed cross-modal prediction strengthens the benefit of recurrence. The complete model also improves forecasting and in-betweening on Human3.6M and zero-shot transfer to 3DPW.

## Summary (pipeline, original wording)

_No summary generated._
