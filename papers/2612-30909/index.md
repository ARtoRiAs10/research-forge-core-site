# SPA: A Structured Preference Attribution Framework for LLM-Based Explainable Recommendation

- Paper: [2612.30909](https://arxiv.org/abs/2612.30909v1)
- Authors: Yuxiang Li, Yixin Song, Dazhong Shen, Chao Wang
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Large language models (LLMs) provide a promising foundation for jointly performing recommendation and generating personalized explanations. However, fluent explanations do not necessarily reflect the preference evidence most relevant to a specific user--item interaction. Existing methods often aggregate multiple preference cues or select them based primarily on semantic relevance, without explicitly assessing how individual cues support the corresponding recommendation. To address this limitation, we propose SPA, a Structured Preference Attribution framework for LLM-based explainable recommendation. SPA first generates structured preference factors that preserve fine-grained aspect, opinion, polarity, and contextual information. It then employs a lightweight factor-conditioned scorer and Shapley attribution to quantify the interaction-specific support of each factor for the current prediction. Finally, SPA incorporates selected factors, signed attribution signals, and scorer-derived interaction representations into an LLM through continuous and textual conditioning, enabling joint recommendation and decision-aligned explanation generation. Experiments on two review-based datasets demonstrate that SPA improves both recommendation performance and explanation quality. Further ablation studies and attribution analyses validate the effectiveness of its main components and show that the generated explanations better capture interaction-relevant fine-grained preferences.

## Summary (pipeline, original wording)

_No summary generated._
