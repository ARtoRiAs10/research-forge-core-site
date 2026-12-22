# Do World Models Simulate Time Internally?

- Paper: [2612.35304](https://arxiv.org/abs/2612.35304v1)
- Authors: Mark Obozov
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A world model can predict the outcome of an entire plan in one call. Does it simulate the plan step by step? In transformers trained to predict the final orientation of a rotating object, we find evidence for temporal order but can rule out a simple form of simulation. If each layer passed on just the orientation at a particular step, two routes through that orientation at that step would be interchangeable. We test this by copying the activation at that layer from one run into another. Early layers best predict the effects of early changes of plan, and later layers work better for later changes. Yet two routes that agree at the start, at the best matching step and at the end can still give different predictions after the exchange. Even choosing the step separately for each plan and layer leaves about a third of the sensitivity to changes of route unexplained when the destination is fixed.

## Summary (pipeline, original wording)

_No summary generated._
