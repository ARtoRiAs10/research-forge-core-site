# Learning What to Improve: Group-Level Gap Detection for Self-Evolving Agents

- Paper: [2612.50973](https://arxiv.org/abs/2612.50973v1)
- Authors: Florin Cuconasu, Kwei-Herng Lai, Mohammad Alqudah
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Self-evolving agents update themselves from experience, but doing so presupposes a signal (e.g., a reward, test, or evaluator) that already states what the agent should improve. This signal is harder to obtain when an agent serves a group rather than a single user: evidence for a shortfall is often distributed across several people and conversations, so no single turn or complaint reveals it in full. We study the resulting problem of discovering this target from a group's activity itself, which we call group-level gap detection. We address it by learning a gap definition, a readable, revisable criterion for what counts as an agent-addressable shortfall, directly from group activity: an insight extractor and refiner revise the definition from conversations and any available feedback, under an update policy that decides when a revision is proposed and whether it is adopted. We evaluate the framework on a controlled synthetic corpus with gold-labeled gaps and on real production conversations with only weak supervision. Across four detector models, learning the definition increases mean recall by 14.8% on synthetic data and by 38.2% on production data. These results suggest that learning what counts as a gap makes unmet group needs substantially easier to detect.

## Summary (pipeline, original wording)

_No summary generated._
