# Temperature-Conditional GFlowNets via Convex Doob Potentials

- Paper: [2612.46556](https://arxiv.org/abs/2612.46556v1)
- Authors: Junyu Fan, Tiago da Silva, Salem Lahlou
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Generative Flow Networks (GFlowNets) are generative models that sample combinatorial objects with probability proportional to their reward. Tempering the reward, that is, raising it to a power controlled by a temperature parameter, induces a family of target distributions, and a temperature-conditioned GFlowNet aims to amortize sampling from all of them within a single model. Existing approaches either feed the temperature directly into the policy network, which can cause numerical scaling problems, or only rescale the action scores, which limits expressiveness. Both tend to extrapolate poorly beyond the range of temperatures seen during training. We show that a temperature-conditioned GFlowNet can be derived as a Doob $h$-transform of a temperature-independent measure over future reward. Building on this insight, we propose the Doob GFlowNet. Experiments show that it improves the model's response to temperature within the training range and improves it substantially outside that range. To the best of our knowledge, we also present the first application of GFlowNets to classical error-correcting code generation, where GFlowNets generate codes that outperform a profile-matched PEG construction and are more diverse than those found by PPO and a genetic algorithm. Code is available at https://github.com/FJY08/doob-gflownets

## Summary (pipeline, original wording)

_No summary generated._
