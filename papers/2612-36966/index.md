# FinLean: Towards Autonomous Discovery and Formal Verification of Financial Theories

- Paper: [2612.36966](https://arxiv.org/abs/2612.36966v1)
- Authors: Wentao Zhang, Yilei Zhao, Guangyan Gan, Shuo Sun, Lin William Cong
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Financial theories predict how changes in market rules affect prices and incentives. Automated theorem provers can help researchers explore these predictions and verify their derivations. Translating a financial claim into formal language can erase a distinction that determines the answer. A record may preserve every holding and every risk tolerance yet omit which investor holds which position. Two markets consistent with that record can then disagree on whether a short-sale ban raises the price above a threshold. We introduce FinLean, a framework for discovering and verifying the conditions under which financial claims hold. FinLean-Bench links tasks to their sources in financial economics and classifies them by what a solver must discover. The FinLean language makes information, payment dates and trading constraints explicit in Lean. FinLean-Agent selects tests that distinguish a proposed rule from competing explanations. Lean checks a proof of the rule or a counterexample that guides its revision. In a market with quadratic utility, we derive the minimum number of holdings needed to resolve the price question. The agent recovers the rule within a supplied grammar, yet we show that any finite sample admits a rival that fails in a larger market. In a separate experiment using calculations from FinQA, a dataset of financial report questions, the agent matches a greedy policy's accuracy while asking fewer questions under the same budget.

## Summary (pipeline, original wording)

_No summary generated._
