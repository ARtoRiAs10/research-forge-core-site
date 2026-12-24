# Coding Agents Can Write Code. Can They Delete It?

- Paper: [2612.39207](https://arxiv.org/abs/2612.39207v1)
- Authors: Bowen Qin, Yi Xie
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Coding agents are increasingly capable of writing code. But do they know what code to delete? As software evolves, some code outlives its original purpose, while other seemingly obsolete code continues to serve users in ways that are difficult to observe within the repository. Deciding what to remove requires a form of engineering judgment that we refer to as code taste. We introduce RepoDiet, a benchmark built from historical cleanups in Python repositories. Given only a general cleanup request, agents must independently identify what to remove. RepoDiet checks for regressions and allows deletions beyond the maintainer's patch when repository evidence supports them. Overall, 56.8% of first-round patches removed every required target. Even among those that also passed the safety gate, 81.6% contained additional deletions that the scorer flagged as excess. A separate audit found both legitimate cleanups and changes that broke public APIs. Finding obsolete code and knowing when to stop are distinct skills. Even full credit can hide useful work beyond the reference patch.

## Summary (pipeline, original wording)

_No summary generated._
