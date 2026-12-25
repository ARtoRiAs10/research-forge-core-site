# $S^2$-POEM: Spiking Sparse Networks with Polarity-Encoded Motion Learning for Event-Based Small Object Detection

- Paper: [2612.41171](https://arxiv.org/abs/2612.41171v1)
- Authors: Rongsheng Xie, Shiman He, Shun Zhao, Changan Li, Miao Li, Nuo Chen
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Event-based small object detection (EVSOD) is crucial for scenarios involving high-speed motion and complex backgrounds, such as anti-UAV applications. Since small objects lack appearance cues, existing methods formulate detection as spatiotemporal segmentation. However, they treat polarity merely as a binary input, overlooking the motion cues it encodes. To address this limitation, we propose $S^2$-POEM, a novel spiking sparse convolutional framework for EVSOD. At its core is a POlarity-Encoded Motion learning module (POEM), which decouples positive and negative polarities and leverages spiking neural dynamics to model their asynchronous interactions, thereby enhancing motion-consistent target responses. Moreover, we introduce an Adaptive Integer Leaky Integrate-and-Fire (AI-LIF) neuron, which adapts its leakage dynamics based on event features to accommodate heterogeneous motion patterns. By integrating polarity-encoded motion learning with sparse spike-driven computation, our framework significantly improves feature discrimination while preserving event sparsity, temporal acuity, and inference efficiency. Experiments on the EV-UAV dataset demonstrate that $S^2$-POEM consistently outperforms state-of-the-art methods, achieving improvements of 15.03% in IoU and 9.45% in accuracy while delivering superior computational efficiency. These results further validate the effectiveness of spiking neural dynamics as a native and parameter-efficient mechanism for polarity-encoded motion learning.

## Summary (pipeline, original wording)

_No summary generated._
