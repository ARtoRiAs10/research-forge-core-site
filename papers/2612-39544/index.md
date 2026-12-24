# When Where Obscures What: Positional Shortcuts in Masked Image Modeling

- Paper: [2612.39544](https://arxiv.org/abs/2612.39544v1)
- Authors: Gabriel Y. Arteaga, Marius Aasan, Athinoulla Konstantinou, Martine Hjelkrem-Tan, Thalles Silva, Michael Kampffmeyer, Adín Ramírez Rivera
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Masked image modeling trains visual representations by predicting teacher features at hidden patch locations, but absolute position offers a shortcut that does not require visual content. We show that this shortcut shapes prototype assignments in state-of-the-art self-supervised learning paradigms and influences how the prototype vocabulary is learned. To address this, we introduce a training-time intervention that learns a low-dimensional positional subspace and suppresses its contribution to teacher targets. This reduces positional shortcut learning without restricting the model's access to spatial information. The resulting representations improve semantic and geometric correspondence across viewpoint changes, avoiding the tradeoff observed with post-hoc positional suppression. Controlled translation experiments further reveal that post-hoc suppression leaves correspondences sensitive to absolute position, whereas our approach substantially improves robustness.

## Summary (pipeline, original wording)

_No summary generated._
