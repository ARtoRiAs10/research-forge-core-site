# FactorLLM1.0 Technical Report

- Paper: [2612.41077](https://arxiv.org/abs/2612.41077v1)
- Authors: Yuehan Jin, Ziyang Xu, Kaiqi Zhong, Xiyuan Zhang, Gaochen Wu, Junhui Liu, Dingbin Huang, Hengyu Zhang, Yu Lei, Ze Gong, Dongting Xie, Zixiao Zhao, Junqing He, Yi Pang, Zhiyi Chen, Min Yang
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We introduce FactorLLM1.0, an effort to build a high-performing large language model for the specialized task of quantitative factor mining. We construct diverse reasoning-oriented training data from three complementary sources: financial research reports, public factor libraries with operator documentation, and backtest-screened distillation from strong language models. We use supervised fine-tuning (SFT) to adapt Qwen3.8-27B. To evaluate both factor-mining knowledge and the quality of generated factors, we present FactorLLM-Benchmark, built from our data and our Alpha-Kernel backtesting engine. The benchmark measures basic knowledge, answer completeness and explainability, and factor performance under full, incremental, and standalone evaluation. Small-data experiments show that several 200-example variants improve over the base model on important benchmark dimensions, although the strongest API model remains ahead on the reported aggregate metrics. These results motivate broader controlled experiments on data composition and post-training. We release the fine-tuned model weights and FactorLLM-Benchmark.

## Summary (pipeline, original wording)

_No summary generated._
