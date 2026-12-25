# C$^3$Splat: Causal Cross-View Compression for Feed-Forward 3D Gaussian Splatting

- Paper: [2612.41138](https://arxiv.org/abs/2612.41138v1)
- Authors: Jiazhen Dong, Lei Liu
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Recent feed-forward 3D Gaussian Splatting (3DGS) compression methods achieve substantial rate-distortion gains over directly compressing large sets of unordered Gaussian primitives by coding multi-view intermediate features. However, these view-wise latent streams are still entropy-coded independently, underexploiting cross-view redundancy and its strong dependence on inter-view geometry. To address this, we introduce C$^3$Splat, a Causal Cross-view Compression framework for feed-forward 3DGS, in which each view's entropy model is conditioned on previously decoded views and decoder-available geometry. C$^3$Splat aligns decoded reference features to the current view using predicted depth and camera geometry, adaptively aggregates references according to spatial reliability, and combines the resulting cross-view condition with the existing single-view hierarchical prior to refine the probability distribution used for arithmetic coding. On the 8-view DL3DV-Benchmark, C$^3$Splat achieves a PSNR BD-rate of $-21.26\%$ over CodecSplat. We further find that bitrate savings are strongly correlated with geometric view overlap and increase with the number of input views. These results establish cross-view causal entropy modeling as an effective mechanism for exploiting cross-view redundancy toward more compact feed-forward 3DGS representations.

## Summary (pipeline, original wording)

_No summary generated._
