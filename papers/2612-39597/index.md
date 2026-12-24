# On the Transmission of Image Quality Cues in Vision Encoders

- Paper: [2612.39597](https://arxiv.org/abs/2612.39597v1)
- Authors: Jiangcan Jia, Zihan Gu, Anran Ding, Lulu Zhao, Hua Zhang, Haichuan Song
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

No-reference image quality assessment relies on localized perceptual cues that recognition encoders discard. We study how intermediate quality representations reach a pretrained encoder's output and how quality supervision alters that transmission. Through counterfactual weight transplants between CLIP and its quality-adapted counterpart under a fixed output pipeline, we uncover a transfer reversal: localized updates that improve external quality ranking in the frozen backbone degrade transfer when completing the adapted encoder, whereas source-domain ranking rarely reverses. Probing frozen CLIP reveals linearly accessible intermediate cues that attenuate toward the output; across objectives, fine-tuning realigns late residual writes with this axis while impairing recognition. Because token handoffs show that frozen late blocks convey quality, we introduce residual protection, an orthogonal projection holding a compact quality subspace invariant across later updates with frozen weights, raising external ranking across encoder families while largely retaining recognition. In multimodal scorers, anchored spatial and convolution-free token relays show complementary cross-domain transfer against matched-budget LoRA, with the token relay better retaining visual-interface recognition.

## Summary (pipeline, original wording)

_No summary generated._
