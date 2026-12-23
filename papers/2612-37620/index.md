# Quality- and Difficulty-Aware Data Selection for Multilingual Extraction

- Paper: [2612.37620](https://arxiv.org/abs/2612.37620v1)
- Authors: Duong Minh Le, Wei Xu, Alan Ritter
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Training on translated data is widely used to improve multilingual capabilities, particularly for low-resource languages. However, translated data can contain noise, making effective data selection crucial. While data quality can help identify noisy instances, it does not indicate how informative an instance is for learning. We therefore propose selecting translated data by jointly considering data quality and example difficulty. We study this approach in extraction tasks, where predictions are made over words or phrases and must be precisely grounded in the input text. Such tasks pose a particular challenge for translation: label annotations may become invalid after translation even when sentence-level translation quality is high. We find that standard machine translation metrics fail to capture such errors, motivating the use of label transfer accuracy, which we assess using an LLM-as-a-judge. We evaluate our selection strategies by fine-tuning an LLM on English extraction tasks and their translations into 20 languages. Our results show that selection based on quality alone generally outperforms random selection, while additionally prioritizing high-quality instances within a target difficulty range yields further improvements on 8 evaluation datasets. Finally, fine-tuning on translated data remains beneficial even for LLMs with strong multilingual capabilities, outperforming few-shot prompting on 6 of 8 datasets.

## Summary (pipeline, original wording)

_No summary generated._
