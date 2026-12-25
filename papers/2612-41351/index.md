# Allo3DLM: Video-Free Motion Captioning in the Context of Environment

- Paper: [2612.41351](https://arxiv.org/abs/2612.41351v1)
- Authors: Dominik Hollidt, Christian Holz
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Understanding user motion in its environmental context is essential for wearable assistants that guide users through tasks or detect mistakes. Recognizing what a user is doing requires understanding their motion in relation to the environment to distinguish, for example, raising an arm from opening a cabinet. We introduce the task of environment-aware motion captioning using motion data situated in a pre-scanned, static 3D environment, without egocentric video at inference time. Our method Allo3DLM takes motion and a static environmental point cloud as input and answers questions about the user's movements and interactions. A motion-environment encoder models the spatial and semantic coupling between user motion and the surrounding environment. Our claim-accounted pair selection in judge-based direct preference optimization improves caption correctness and reduces hallucinations. It prefers sampled captions that contain claims that are supported by other sampled captions. Despite operating without egocentric video, Allo3DLM performs comparably or better, outperforming video-based baselines on language metrics by up to 5.9% on BERT-F1, 5.3% on CIDEr, and achieving the highest LLM judge scores. A human evaluation further demonstrates a 4.8% improvement in human annotator ratings over competing baselines.

## Summary (pipeline, original wording)

_No summary generated._
