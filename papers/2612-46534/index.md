# Seeing the Unseen: Harnessing the Contextual Potential of SAM3 for Infrared Small Target Detection via Attribute Evidence

- Paper: [2612.46534](https://arxiv.org/abs/2612.46534v1)
- Authors: Wen Guo, Fulong Cai, Wuzhou Quan, Mingqiang Wei
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Infrared small target detection remains challenging due to the limited appearance cues of weak and spatially compact targets, making contextual discrimination essential for distinguishing targets from complex backgrounds. Large-scale vision foundation models, such as Segment Anything Model (SAM), offer rich pretrained representations that may capture transferable scene structures and contextual relationships. However, their broad visual perception capabilities do not directly translate into effective infrared small target localization. In this work, we explore how task-specific infrared evidence can harness the contextual potential of frozen SAM3 representations for small target detection. Specifically, we develop three attribute-oriented pathways to model local contrast, background-relative deviation, and scale-dependent responses, providing complementary evidence for target discrimination. Their fused evidence representation modulates the frozen scene context extracted by SAM3, while a progressive coarse-to-fine decoder propagates the modulated context and incorporates infrared features and evidence across resolutions for pixel-level prediction. Experiments on IRSTD-1K and SIRST-UAVB demonstrate that attribute-evidence conditioning enables effective utilization of frozen SAM3 representations and achieves competitive performance on infrared small target segmentation. Code will be released.

## Summary (pipeline, original wording)

_No summary generated._
