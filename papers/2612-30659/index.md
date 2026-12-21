# Can Action-Free Vision Mislead World-Action Models?

- Paper: [2612.30659](https://arxiv.org/abs/2612.30659v1)
- Authors: Zihang Lyu, Rui Zhang, Feng Ye, Zhuoyuan Li, Rui Zhao, Hanwei Zhu, Wenrui Li, Kin-Man Lam, Cong Zhang
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

World-action models (WAMs) are trained to predict future observations alongside actions and can therefore leverage action-free videos to improve policy learning. Such videos may contain visual conditions absent from action-labelled demonstrations. In this work, we study whether future supervision alone can mislead a WAM. When fine-tuning a WAM in simulation, we add a visual marker to selected training examples, remove their action labels, and replace their future targets with a static scene, leaving all other action labels unchanged. Training on static rather than true future targets reduces success under the marker from 95.5% to 0.2%, while preserving clean-task success. Through this training, the failing model learns to associate the marker with a static future. To test whether this association necessarily leads to policy failure, we vary action-label placement. At a fixed label budget, labels on marked examples suppress the failure, whereas the same number of labels placed on unmarked examples does not. Yet the suppressed models still predict near-static futures under the marker. The failure and its suppression also recur across WAM architectures and in real-robot experiments. These findings show that future supervision alone can silently mislead WAM policies and that action-label placement determines whether the learned association is expressed in behaviour. Future prediction and policy reliability are therefore distinct dimensions of WAM evaluation. Code will be made publicly available.

## Summary (pipeline, original wording)

_No summary generated._
