# Credit Assignment When Rollouts Share a Prefix

- Paper: [2612.50673](https://arxiv.org/abs/2612.50673v1)
- Authors: Hyunsung Lee
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Sampling several endings for one beginning changes what a policy learns from that beginning. We study group relative policy optimization (GRPO) on fixed rollout trees. After subtracting the group mean, a draw shared by $n$ of $G$ answers retains $(G-n)/(G-1)$ of its expected credit under independent sampling. Excluding its descendants from the baseline restores the missing credit if any other answers remain. Dividing by the group standard deviation changes the problem: even for binary rewards, the corrected update need not be a gradient. We derive an objective that keeps the standardized credit on every unshared token. In a frozen language model, changing only how we weight two starts moves a projected update from $0.424$ to $0.584$ of the independent reference, close to the predictions $3/7$ and $4/7$. In training, the correction changes how far the policy moves without establishing an accuracy gain.

## Summary (pipeline, original wording)

_No summary generated._
