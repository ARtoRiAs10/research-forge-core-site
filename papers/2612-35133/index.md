# Comparing Prompting Strategies for User-Defined Multi-Issue Classification of Legal Documents with Large Language Models

- Paper: [2612.35133](https://arxiv.org/abs/2612.35133v1)
- Authors: Qiang Mao, Jianping Zhang, Fusheng Wei, Han Qin
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Legal document review often requires classifying documents against a small, user-defined set of issues that varies by matter, making fixed-label supervised classifiers impractical. Large language models (LLMs) offer a flexible alternative, but the optimal prompting strategy remains unclear. We compare three strategies, each producing classification scores and written reasoning: (S1) a single multi-label prompt returning scores for all issues, selected labels, and an overall analysis; (S2) independent binary prompts for each issue, returning individual decisions, scores, and analyses; and (S3) a single structured prompt returning binary decisions, scores, and analyses for all issues. We evaluate these strategies on the full test splits of four public legal-domain datasets covering contract fairness, data privacy, human rights, and pandemic policy. Our evaluation considers classification accuracy, cost, latency, complete issue recovery for multi-label documents, performance on documents with no applicable issues, and score reliability. Results reveal clear trade-offs. S1 achieves the best overall classification performance and confidence calibration but is least effective at recovering all applicable issues in multi-label documents. S2 provides the most complete issue recovery but incurs substantially higher costs and produces less reliable scores. S3 offers a compromise, with performance generally between S1 and S2 while maintaining the same per-call cost as S1. These findings provide practical guidance for selecting LLM prompting strategies in legal issue-classification systems.

## Summary (pipeline, original wording)

_No summary generated._
