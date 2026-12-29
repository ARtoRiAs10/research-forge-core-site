# ActSight: Viewing as Acting via Interleaved Perception and Action for Human Gaze Prediction

- Paper: [2612.44852](https://arxiv.org/abs/2612.44852v1)
- Authors: Zixun Gao, Yipeng Zhang, Xiao Zhang, Daolong Yang, Shizheng Zhou, Chengcai Wang
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Constrained by a narrow fovea, humans do not process a scene in a single glance, but instead sample and integrate evidence across saccades. To model this process, prevailing predictors either decode whole scanpaths jointly or predict fixations autoregressively over static features. In closed-loop rollouts, however, they struggle to balance accuracy with human variability, correct landing deviations, and calibrate long-horizon exploration. To address these limitations, we adopt a Viewing as Acting perspective that places visual observations and saccadic actions on equal footing in a closed loop. Building on this view, we propose ActSight, centered on a causal backbone interleaving saccadic actions and foveal observations, paired with two complementary modules: an in-place 2D spatial working memory with soft inhibition of return, and a shared-memory decoder for localization and stopping. Through coordinated temporal and spatial updates, ActSight dynamically revises routes as new foveal evidence arrives; moreover, switching or nullifying a residual intent condition unifies visual search and free viewing without architectural changes. On COCO-Search18 and COCO-FreeView, ActSight outperforms leading baselines in conditional density prediction and sampled closed-loop accuracy while exhibiting human-aligned variability, revisitation, and stopping dynamics.

## Summary (pipeline, original wording)

_No summary generated._
