# Continual In-Domain Pre-training of Transformers to solve domain-specific NLP Tasks

- Paper: [2612.48396](https://arxiv.org/abs/2612.48396v1)
- Authors: Abhilash Nandy
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

In this thesis, we hypothesize that optimal performance on domain-specific NLP tasks requires tailored domain-adaptation techniques rather than simple fine-tuning. While standard domain adaptation addresses domain shift, it falls short in Customer Support, Scientific Papers, and Law due to scarce annotated data and the need for structured domain knowledge. This thesis develops novel in-domain pre-training techniques for these settings. First, we build EMQAP, an automated question answering system for E-Manuals (technical manuals) handling non-contiguous multi-section answers and hierarchical dependencies. We pre-train RoBERTa on over 300,000 curated E-Manuals and propose a multi-task framework jointly performing section retrieval and answer extraction. Evaluated on expert-annotated QA datasets and real consumer queries, EMQAP achieves substantial gains over baselines. Second, we improve procedural text understanding using step-order supervision (Permutation Classification, Skip-Clip, and Embedding Regression) and ClMsm, a multi-task framework combining hard-triplet contrastive learning on metadata with masked step modeling. On NPN-Cooking, ARA, and ProPara, our methods outperform baselines and LLMs on entity tracking and action alignment. Third, we introduce FastDoc, replacing local MLM/NSP objectives with document-level similarity and hierarchical classification using domain metadata and taxonomies. Its hierarchical encoder (frozen sBERT/sRoBERTa below BERT/RoBERTa) enables longer contexts and matches or outperforms baselines across customer support QA, scientific papers, and legal contracts with atleast 500x lower compute, while generalizing across model sizes and resisting catastrophic forgetting.

## Summary (pipeline, original wording)

_No summary generated._
