# Proxy-Robust Training-free Detection of LLM-Generated Text via Calibrated Neuron-Level Evidence

- Paper: [2612.40944](https://arxiv.org/abs/2612.40944v1)
- Authors: Jinghao An, Yihuai Xu, Yongwei Wang, Yu Zhao, Xin Ding, Jianfeng Dong, Fei Wu
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Reliable detection of LLM-generated text is increasingly important for mitigating misinformation, academic misconduct, and other integrity risks. In black-box settings, training-free detectors typically adopt an accessible LLM as a proxy to score a text with its probability sequence or representations derived from the proxy. However, probability-based evidence can vary sharply with selected proxy LLMs, while existing representation-based methods aggregate entire hidden layers and thereby entangle generation-related evidence with content- and domain-dependent variations. This work introduces Neurons-Detect, a training-free detector that localizes detection evidence from a sparse set of neurons in the gate pre-activation space of a proxy LLM. Without specifically optimizing a detector, we leverage a small labeled calibration set of human-LLM text pairs to identify human-sensitive and LLM-sensitive neurons through pairwise contrast and cross-pair consensus. It then constructs class-conditional activation prototypes and scores a test text by its relative distance to the two prototypes. The same calibration procedure can be applied to different accessible proxy models, allowing the detector to exploit model-specific representations while maintaining a general detection pipeline. Experiments over multiple domains, source LLMs, proxy-model families, input lengths, paraphrasing attacks, and languages demonstrate that Neurons-Detect consistently outperforms representative training-based and training-free detectors by a large margin, establishing a new state-of-the-art benchmark in LLM-generated text detection.

## Summary (pipeline, original wording)

_No summary generated._
