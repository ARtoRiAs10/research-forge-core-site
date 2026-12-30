# Intrinsic Dimension of text embeddings as a criterion for LLM model benchmarking

- Paper: [2612.46511](https://arxiv.org/abs/2612.46511v1)
- Authors: Alexandre Caro, Spiros Georgakopoulos, Sotiris Tasoulis, Vassilis Plagianakos
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

The purpose of our work consists in providing a reliable new topological criterion for benchmarking LLMs' text embedding information content. We benchmark LLM text output by computing the Intrinsic Dimension (ID) of text embeddings and establish that there exists an order relation in the complexity of the output of LLMs, where we show that LLMs generating text with higher text embeddings' ID produce text that has a higher information content, the two information metrics being used are log-perplexity of a Qwen2.5-0.5B evaluator model and compression ratio of the given LLM's generated text. We show a linear relationship between the value of an LLM's text embedding PHD and the information metrics, showing that a text with higher ID contains more information. We use two ID estimation methods on text embeddings: Persistent Homology Dimension (PHD) and Maximum Likelihood Estimation (MLE) techniques. We show that PHD increases over model publication time, from 2023 to 2026, and that within the same family of models, an increasing model parameter count is associated with increasing PHD and MLE values. A reversal process of the findings of \cite{tulchinskii2023id_robust} is demonstrated: while past models have lower ID than humans, recent models have significantly higher ID. We show that the order relation between different models' ID is invariant to embedding encoder by computing ID values on three different encoders, RoBERTa-base being the main one. Lastly, we show that ID-based orderings of models generally align with the ordering established by classical SOTA benchmarks.

## Summary (pipeline, original wording)

_No summary generated._
