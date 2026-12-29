# Demystifying Spatiotemporal Scaling Laws of Multimodal Video Embeddings

- Paper: [2612.44878](https://arxiv.org/abs/2612.44878v1)
- Authors: Zhuoning Guo, Tingyu Song, Mingxin Li, Yanzhao Zhang, Dingkun Long, Pengjun Xie, Xiaowen Chu
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Long-video retrieval encompasses a wide spectrum of queries, from broad thematic summaries to fleeting moments. Yet video embedding models typically operate on sparsely sampled observations, making the allocation of visual tokens central to the quality of a representation. We introduce MG-LVR, a benchmark of multi-granular queries over 4,844 long videos, constructed via a sparse-to-dense, semantics-aware pipeline. Across 23 multimodal embedding models, fine-grained R@1 at eight sampled frames is on average 80.0% lower than coarse-grained R@1. We investigate spatiotemporal scaling and reveal how the value of spatial resolution depends on temporal density, how the preferred token allocation varies with query granularity and model, and how training density shapes the resulting representation. Motivated by the sensitivity to frame-count mismatch, we introduce Video Embedding Waterfall (VEterfall), a progressive self-distillation framework that treats the model's own dense-observation embeddings as privileged supervision for its sparse-observation counterpart. At the 4F-100T target density, VEterfall improves GVE-3B fine-grained R@1 from 0.132 to 0.158 (19.7% relative). Beyond the specific video setting, this approach suggests a perspective on embedding self-improvement: scaling the observation budget during training can provide supervision for a more economical representation at inference.

## Summary (pipeline, original wording)

_No summary generated._
