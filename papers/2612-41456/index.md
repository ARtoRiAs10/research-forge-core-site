# One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction

- Paper: [2612.41456](https://arxiv.org/abs/2612.41456v1)
- Authors: Yiran Guan, Cheng Wang, Yuhan Liu, Pei Fu, Zhenbo Luo, Jian Luan, Dingkang Liang, Xiang Bai
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Answering spatial questions about a video stream requires understanding its geometry, and recovering depth and camera pose makes this understanding explicit. Yet 3D reconstruction models only recover geometry without reasoning, whereas multimodal large language models (MLLMs) output no or only partial geometry, or rely on a separate 3D module. We present Uspace, a native MLLM that unifies streaming spatial reasoning and 3D reconstruction. In a single causal pass over the incoming video, prediction heads decode per-frame dense depth and camera pose directly from the MLLM's hidden states, while the model draws on the same states to answer questions and decide when to respond as frames arrive. Uspace thus requires no external geometry module, as the MLLM itself serves as the online 3D reconstructor. Since online geometry relies on correspondence across frames while standard ViTs process frames independently, we introduce StreamLink, which adds early temporal modeling to the vision encoder and links each frame to past frames before its tokens enter the LLM. We train Uspace on a mixture of geometric and spatial instruction data, and find that geometric supervision in turn improves spatial reasoning. Uspace-4B matches the streaming reconstruction model CUT3R in Co3Dv2 pose and surpasses it in KITTI video depth, while the same weights reach 74.2 on VSI-Bench, the best among the compared spatial MLLMs. It further attains an answer-timing accuracy of 96.1% on Stream3D-Bench and processes each streamed frame in about 33 ms on a single GPU. These results suggest that 3D reconstruction and spatial reasoning, long handled by separate models, can be served by one simple MLLM.

## Summary (pipeline, original wording)

_No summary generated._
