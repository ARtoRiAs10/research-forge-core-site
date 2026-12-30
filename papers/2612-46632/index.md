# FlashLVSM: A Constant-Time View-Synthesis Transformer

- Paper: [2612.46632](https://arxiv.org/abs/2612.46632v1)
- Authors: Younggeun Lee, Byeonghyeon Lee, Seungtae Nam, Seungryong Lee, Jungwoo Kim, Woonho Ko, Solgil Oh, Jiaolong Yang, Eunbyung Park
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Latent scene representations have emerged as a promising alternative for novel view synthesis, encoding multi-view observations into learned features without relying on predefined geometric primitives or rendering operations. Despite their promise, realizing them with modern neural architectures, such as transformers, often incurs substantial rendering cost. As the number and resolution of source views increase, every target token repeatedly attends to a growing set of source tokens through a deep neural renderer, causing the rendering cost to grow rapidly. We present FlashLVSM, a constant-time view-synthesis transformer co-designed around four complementary principles. A richer, more 3D-expressive latent representation enables us to use a lightweight decoder without sacrificing rendering quality. We independently encode spatially coherent groups of source views and select the most relevant group for each target, improving both encoding efficiency and rendering quality in many-view settings. Target-aware token pruning further reduces the number of source tokens, while mixed-precision inference accelerates the remaining decoder computation. Together, these designs keep the computational cost of the neural renderer independent of the number of source views after group retrieval. FlashLVSM renders $256\times256$ images at 188 FPS on a single consumer-grade GPU, maintaining its speed from 32 to 256 input views, and is over $100\times$ faster than LagerNVS at 256 views. Despite these computational savings, FlashLVSM consistently outperforms LagerNVS in rendering quality, achieving up to 7.84 dB higher PSNR.

## Summary (pipeline, original wording)

_No summary generated._
