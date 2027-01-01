# From Pixels to Features: Rethinking Visual Compression for Multimodal Embeddings

- Paper: [2612.50987](https://arxiv.org/abs/2612.50987v1)
- Authors: Hongli Wen, Zhinan Xie, Xing Lan, Qinghao Hu, Jian Cheng, Peisong Wang
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Multimodal embedding models encode images, text, and documents into a shared space, but long visual sequences impose substantial encoding costs. Pruning methods that require attention maps, class tokens, or a paired retrieval query restrict compression to particular architectures or input configurations. We analyze visual redundancy across pixel and feature spaces and show that local token structure and cross-layer information transfer shape embedding stability. These findings motivate DuaCE, a training-free method that combines adaptive image resolution with local feature summaries and complementary token selection under one final visual-token budget. The pixel stage adjusts resolution to image detail before contextual encoding, so redundancy is reduced before visual information mixes across regions. The feature stage weights regional features along their leading local direction and retains complementary original tokens to preserve details that aggregation can obscure. Both stages operate on the current input and frozen features, without attention maps, class-token scores, or access to the opposite retrieval input. Experiments on MMEBv2 subsets demonstrate a better balance between token reduction and embedding accuracy across visual retrieval, localization, question answering, and document tasks.

## Summary (pipeline, original wording)

_No summary generated._
