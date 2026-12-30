# Correct, but All the Same: Reward-Tuned Image Models Lose Variety They Don't Have to Lose

- Paper: [2612.44956](https://arxiv.org/abs/2612.44956v1)
- Authors: Imad Eddine Marouf
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #18 · Score: 0.3631
- Topics: Alignment & Safety, Computer Vision, Reinforcement Learning

## Abstract

Text-to-image users ask for grids of options that are both correct and different. Reward tuning raises accuracy, yet correct images collapse: eight boats from a tuned model are all correct, only two distinct. Accuracy and pass@$k$ miss this loss. Yet for flat correctness rewards under marginal image KL, the optimum preserves base variety among correct images (online GRPO decays effective KL weight toward zero near accuracy 1; no-KL takes a normative $β{\to}0$ reference; preference rewards grade correct images and reference base variety). A model's equal-accuracy shortfall is its \emph{variety debt}. Across 12 public models, 5/12 lose distinct correct images at $k{=}8$ (4/12 Holm; 6/12 at $k{\le}16$) vs.\ 0/12 pass@8 after Holm, and debt reaches 39\%. We introduce \portfolio, a training-free calibration protocol over an architecture-adapted menu ($|\mathcal{J}|{=}15\text{--}23$, or compact 7--8) at 1$\times$ compute. On accuracy-only targets across six models, \portfolio gains 9--76\% over tuned (93\% no-KL debt repaid, beating 8$\times$ best-of-$N$), matching the best reference; under ${\ge}75\%$ preference retention, single rewrites fail the floor and \portfolio's mixes significantly beat every feasible single setting ($+1.25$ FLUX PickScore, $+0.26\text{--}0.29$ SDXL DPO). \ifdefined\isarxiv Code: https://github.com/IemProg/MOSAIC

## Summary (pipeline, original wording)

- **Problem:** Text-to-image users ask for grids of options that are both correct and different.
- **Method:** We introduce \portfolio, a training-free calibration protocol over an architecture-adapted menu ($|\mathcal{J}|{=}15\text{--}23$, or compact 7--8) at 1$\times$ compute.
- **Key result:** Yet for flat correctness rewards under marginal image KL, the optimum preserves base variety among correct images (online GRPO decays effective KL weight toward zero near accuracy 1; no-KL takes a normative $β{\to}0$ reference; preference rewards grade correct images and reference base variety).
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** On accuracy-only targets across six models, \portfolio gains 9--76\% over tuned (93\% no-KL debt repaid, beating 8$\times$ best-of-$N$), matching the best reference; under ${\ge}75\%$ preference retention, single rewrites fail the floor and \portfolio's mixes significantly beat every feasible single setting ($+1.25$ FLUX PickScore, $+0.26\text{--}0.29$ SDXL DPO).
- **Limitations:** On accuracy-only targets across six models, \portfolio gains 9--76\% over tuned (93\% no-KL debt repaid, beating 8$\times$ best-of-$N$), matching the best reference; under ${\ge}75\%$ preference retention, single rewrites fail the floor and \portfolio's mixes significantly beat every feasible single setting ($+1.25$ FLUX PickScore, $+0.26\text{--}0.29$ SDXL DPO).
- **Datasets:** MATH
- **Equations (LaTeX):** $β{\to}0$; $k{=}8$; $k{\le}16$
- **Source:** https://arxiv.org/abs/2612.44956v1
- **Key numbers:**
  - 12 reported value — Across 12 public models, 5/12 lose distinct correct images at $k{=}8$ (4/12 Holm; 6/12 at $k{\le}16$) vs.\ 0/12 pass@8 after Holm, and debt reaches 39\%. (source: https://arxiv.org/abs/2612.44956v1)
  - 12 reported value — Across 12 public models, 5/12 lose distinct correct images at $k{=}8$ (4/12 Holm; 6/12 at $k{\le}16$) vs.\ 0/12 pass@8 after Holm, and debt reaches 39\%. (source: https://arxiv.org/abs/2612.44956v1)
  - 12 reported value — Across 12 public models, 5/12 lose distinct correct images at $k{=}8$ (4/12 Holm; 6/12 at $k{\le}16$) vs.\ 0/12 pass@8 after Holm, and debt reaches 39\%. (source: https://arxiv.org/abs/2612.44956v1)
  - 12 reported value — Across 12 public models, 5/12 lose distinct correct images at $k{=}8$ (4/12 Holm; 6/12 at $k{\le}16$) vs.\ 0/12 pass@8 after Holm, and debt reaches 39\%. (source: https://arxiv.org/abs/2612.44956v1)
  - 16 reported value — Across 12 public models, 5/12 lose distinct correct images at $k{=}8$ (4/12 Holm; 6/12 at $k{\le}16$) vs.\ 0/12 pass@8 after Holm, and debt reaches 39\%. (source: https://arxiv.org/abs/2612.44956v1)
  - 12 reported value — Across 12 public models, 5/12 lose distinct correct images at $k{=}8$ (4/12 Holm; 6/12 at $k{\le}16$) vs.\ 0/12 pass@8 after Holm, and debt reaches 39\%. (source: https://arxiv.org/abs/2612.44956v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce \portfolio, a training-free calibration protocol over an architecture-adapted menu ($|\mathcal{J}|{=}15\text{--}23$, or compact 7--8) at 1$\times$ compute.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
