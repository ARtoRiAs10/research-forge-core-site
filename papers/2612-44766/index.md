# The Confidence Trap in Diffusion MLLMs: How Unmasking Order Shapes Visual Hallucination

- Paper: [2612.44766](https://arxiv.org/abs/2612.44766v1)
- Authors: Yuxuan Fu, Ruiqing Wang, Xiaoyu Tan, Teqi Hao, Shaojie Shi, Xihe Qiu
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Diffusion Multimodal Large Language Models (dMLLMs) break left-to-right decoding by unmasking tokens in arbitrary order, typically guided by model confidence. Intuitively, unmasking high-confidence tokens first should anchor reliable visual facts. Across three heterogeneous dMLLMs (LLaDA-V, Dream-VL, and MMaDA), however, we identify a Confidence Trap: local confidence is misaligned with visual faithfulness because it conflates linguistic predictability with image-specific support. Under confidence ordering, late object hallucination rates reach 15x-23x early levels as Visual Pointwise Mutual Information (Visual-PMI) decays, and local confidence separates grounded objects from hallucinations far worse than Visual-PMI or unmasking progress. To resolve this mismatch directly, we separate what to predict from when to commit it: Visual-PMI Ordering (VPO) keeps argmax tokens fixed with 0% flips and aligns unmasking priority with Visual-PMI via a lightweight drop-image contrast. VPO commits matched ground-truth objects earlier on LLaDA-V and Dream-VL, lowers Dream-VL hallucinations while lifting recall, leads LLaDA-V CHAIR-500 at 71.59 F1, boosts AMBER-Relation by +6.7%, and composes with VRCD for top Dream-VL F1, while mapping its neutral boundaries.

## Summary (pipeline, original wording)

_No summary generated._
