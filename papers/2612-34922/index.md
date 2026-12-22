# Beyond Content and Style: Partially Preserved Factors in Self-Supervised Learning from Augmentations

- Paper: [2612.34922](https://arxiv.org/abs/2612.34922v1)
- Authors: Ciarán M. Gilligan-Lee, Beata Zjawin, Ana Belén Sainz
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Identifiability results for self-supervised learning from augmentations recover the factors that every augmentation preserves and discard the rest, but only for encoders that align augmented views perfectly. Practical objectives such as InfoNCE deliberately stop short of perfect alignment to avoid collapse, and many well-used augmentation policies preserve many factors only some of the time: SimCLR's crops move an object on some draws and not on others, and its colour jitter changes the hues on most draws but not all. We study what happens to such partially preserved factors when the representations of augmented views are not perfectly aligned. For any representation, the expected distance between augmented views sharply bounds how differently a factor can be encoded in views that preserve and change it, so these factors are neither kept nor discarded but "rationed" by the distance between views and by how often they are preserved. If the factor is stored locally, in its own block, as would be desired in a causal representation, exact alignment of augmented views is impossible, and we give a sharp lower bound on the misalignment between augmentations required to read such factors from their block. Experiments on Causal3DIdent confirm both bounds: trained encoders retain partially preserved factors, and once a factor is stored locally it increases the distance between views. Learning causal factors from augmentations is therefore limited unless the causal structure is known in advance.

## Summary (pipeline, original wording)

_No summary generated._
