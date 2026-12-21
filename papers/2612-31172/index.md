# Decision Certificates Without a Shared Snapshot: Budgeted Evidence Planning for Tool-Using Agents

- Paper: [2612.31172](https://arxiv.org/abs/2612.31172v1)
- Authors: K. Bhargavi, Muralidhar Kurni
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Tool-using agents often face a decision after reading independent systems at different times. When those systems expose only aggregates, the agent must decide which additional counts to request and when the available evidence cannot justify a verdict. We introduce a certificate for threshold rules over a matched roster and an evidence planner with a fixed observation budget. Two local revision fences bound the observation window at each source. A dynamic program computes the strongest bounds the verifier could obtain by refining selected group counts optimistically. If even those bounds cannot settle the threshold, the agent can abstain without losing a verdict the interval verifier could issue within budget. Across 6,435 procurement and county replay scenarios, adding this stopping rule to a greedy observation policy preserved its verdict on every task. At a budget of four, the rule reduced additional group requests by 26.8% in procurement and 37.9% in the county replay. Every issued verdict agreed with the reference. Controlled PostgreSQL and SQLite fixtures demonstrate independent checks of two decisions using only the source-wide and requested group receipts. We release the planner, replay fixtures, and verifiers.

## Summary (pipeline, original wording)

_No summary generated._
