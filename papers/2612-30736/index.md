# Bayesian Inference for Block-Regularized Cross-Validation: Model Evaluation and Selection in Text Learning

- Paper: [2612.30736](https://arxiv.org/abs/2612.30736v1)
- Authors: Jihong Li, Yan Xue, Ruibo Wang, Xingli Yang, Xuefei Cao, Yu Wang
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Model evaluation and selection in supervised learning on text data are usually carried out by hold-out (HO) or $K$-fold cross-validation. Since annotated units attach to sentences or documents, the smallest split unit is a sentence or paragraph; random splitting readily yields inconsistent class-label distributions between the two sets, conclusions depend on a single split, reproducibility is low, and the modeling process lacks quantitative statistical inference. This paper treats data splitting as a problem of experimental design and data analysis, proposes a block-regularized cross-validation ($m{\times}2$ BCV) approach, and builds a unified Bayesian inferential framework for the whole modeling process. A Dirichlet--multinomial model gives the posterior of the class-label frequencies, the KL divergence measures the consistency between the two sets, and the minimum sample size $n$ under each splitting proportion is characterized. Under $m{\times}2$ BCV we derive the sampling distribution of the confusion matrix and the posteriors of the simple-average and vote-aggregated estimators of accuracy, precision, recall and $F_1$, proving vote aggregation superior; Bayesian tests cover model significance, two-model comparison, and feature and hyperparameter importance; the final model is built by incremental vote aggregation. On English semantic role labeling (SRL) with FrameNet 1.7, and in reproducibility experiments on English NER and Chinese chunking, selection under $m{\times}2$ BCV is more reproducible and the final model performs better than under the conventional 8:2 split; the vote-aggregated model attains $F_1=0.7579$ on the FrameNet 1.7 open test set, above the $0.7473$ of the baseline AGED model. The framework applies equally to fine-tuning and hyperparameter tuning of pre-trained large models on small annotated corpora.

## Summary (pipeline, original wording)

_No summary generated._
