# Do Language Models Read Earnings News Correctly? Ranking Reversals in Financial Sentiment Scores

- Paper: [2612.48760](https://arxiv.org/abs/2612.48760v1)
- Authors: Haonan Xia
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Reported earnings were higher than forecast. Equivalently, the forecast was lower than reported earnings. Does a language model rank this beat above a miss under both descriptions? We evaluate six models on 3,600 synthetic sentences. When the subject changes from reported earnings to the forecast, the ranking under a news prompt reverses in 152 of 160 short comparisons for ChronoBERT and all 160 for ChronoGPT. Yet a model can respond correctly to which quantity is higher and still reverse the ranking. Gemma 2 9B ranks 314 of 320 pairs correctly when the comparative word is held fixed. An exact decomposition shows how a stronger preference for words such as higher can outweigh this response. In an exploratory test, one estimated offset restores both rankings for Gemma's news prompt in 157 of 160 cases with the name and template jointly held out. On a separate numerical panel, the unadjusted score ranks all 100 earnings-per-share comparisons correctly in both orders. The results expose a risk in using sentiment scores to measure earnings surprises. A high portfolio Sharpe ratio alone cannot establish that a model understands earnings news.

## Summary (pipeline, original wording)

_No summary generated._
