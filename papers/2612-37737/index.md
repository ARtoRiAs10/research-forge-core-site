# VOVR: Effective Vision-Only Video Restoration

- Paper: [2612.37737](https://arxiv.org/abs/2612.37737v1)
- Authors: Yujing Sun, Rongyuan Wu, Lingchen Sun, Shuaizheng Liu, Zhengqiang Zhang, Lei Zhang
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #20 · Score: 0.3574
- Topics: Computer Vision, Generative Models, Efficient LLMs

## Abstract

Most existing generative video super-resolution (VSR) or video restoration (VR) methods are adapted from text-to-image (T2I) or text-to-video (T2V) diffusion models pretrained on large-scale text-visual data. However, these models often suffer from issues of temporal consistency (e.g., T2I-based methods) or detail synthesis (e.g., T2V-based methods). In addition, the synthesis-oriented nature of the T2I or T2V backbones, even finetuned on low-quality (LQ) and high-quality (HQ) paired data, can make it difficult to keep generated details faithfully constrained by the observed input. We investigate whether training a generative VR model purely on visual data offers an effective alternative to adapting these T2I/T2V backbones, and propose VOVR, a native Vision-Only Video Restoration model. We first train a bidirectional video autoencoder (AE) to capture temporal context, reducing latent ambiguity and improving fine-detail reconstruction. Then, we extract visual features and motion cues from LQ videos using pretrained vision encoders (e.g., DINOv2) and optical flow networks, and use them as visually grounded conditions to guide the diffusion transformer (DiT), anchoring the generation to the LQ input for detail-rich and temporally coherent restoration. Extensive experiments demonstrate that VOVR achieves strong video quality compared with state-of-the-art generative VSR/VR methods, restoring rich spatial details with temporal coherence, all with one-step inference. Code can be found at https://github.com/PolyU-VCLab/VOVR.

## Summary (pipeline, original wording)

- **Problem:** However, these models often suffer from issues of temporal consistency (e.g., T2I-based methods) or detail synthesis (e.g., T2V-based methods).
- **Method:** However, these models often suffer from issues of temporal consistency (e.g., T2I-based methods) or detail synthesis (e.g., T2V-based methods).
- **Key result:** Most existing generative video super-resolution (VSR) or video restoration (VR) methods are adapted from text-to-image (T2I) or text-to-video (T2V) diffusion models pretrained on large-scale text-visual data.
- **Claimed novelty:** We first train a bidirectional video autoencoder (AE) to capture temporal context, reducing latent ambiguity and improving fine-detail reconstruction.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, these models often suffer from issues of temporal consistency (e.g., T2I-based methods) or detail synthesis (e.g., T2V-based methods).
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37737v1

## Buildability

- Method family: attention
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In addition, the synthesis-oriented nature of the T2I or T2V backbones, even finetuned on low-quality (LQ) and high-quality (HQ) paired data, can make it difficult to keep generated details faithfully constrained by the ; We investigate whether training a generative VR model purely on visual data offers an effective alternative to adapting these T2I/T2V backbones, and propose VOVR, a native Vision-Only Video Restoration model.; We first train a bidirectional video autoencoder (AE) to capture temporal context, reducing latent ambiguity and improving fine-detail reconstruction.; Then, we extract visual features and motion cues from LQ videos using pretrained vision encoders (e.g., DINOv2) and optical flow networks, and use them as visually grounded conditions to guide the diffusion transformer (; Extensive experiments demonstrate that VOVR achieves strong video quality compared with state-of-the-art generative VSR/VR methods, restoring rich spatial details with temporal coherence, all with one-step inference.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
