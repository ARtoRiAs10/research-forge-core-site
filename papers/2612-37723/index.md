# CompSteer: Controllable Video Compositing via Spatiotemporal Interaction Maps

- Paper: [2612.37723](https://arxiv.org/abs/2612.37723v1)
- Authors: Peiqing Yang, Yijun Li, Qing Liu, Soo Ye Kim, Tianyu Wang, Yuqian Zhou, Shaoteng Liu, Zhe Lin, Shangchen Zhou, Chen Change Loy
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Video compositing aims to seamlessly integrate foreground (FG) and background (BG) footage captured under different conditions. Achieving realistic composites requires modeling bidirectional FG-BG photometric interactions: the BG lighting determines how different parts of the FG appear, while the FG induces effects such as shadows and reflections on the BG. Existing methods often focus on one direction or implicitly rely on generative priors, without explicitly modeling or controlling these interactions. We propose CompSteer, a unified framework for temporally coherent video compositing that learns and controls these interactions through a shared representation, the spatiotemporal interaction map (SIM). This continuous-valued map characterizes where and how much a rough composite should change, spanning both the FG and its effect regions. SIM serves two complementary roles: (i) it provides auxiliary supervision to guide interaction learning while preserving unrelated content, and (ii) enables fine-grained editing by allowing users to locally adjust interaction strengths after generation. We construct bidirectional training pairs from real videos and establish a real-world benchmark covering both directions, coupled with an evidence-based, ground-truth-free evaluation protocol. Extensive experiments show that CompSteer outperforms general-purpose video editing models and specialized compositing methods, while enabling fine-grained control over compositing results.

## Summary (pipeline, original wording)

_No summary generated._
