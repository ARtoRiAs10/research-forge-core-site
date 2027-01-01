# Reading CT Like a Radiologist: Agentic Discovery of Interpretable CT Findings

- Paper: [2612.50501](https://arxiv.org/abs/2612.50501v1)
- Authors: Shaohui Zhang, Pedro R. A. S. Bassi, Wenxuan Li, Xiaoxi Chen, Xinze Zhou, Chuntung Zhuang, Kang Wang, Yang Yang, Jiancheng Yang, Yaoyao Liu, Yingying Li, Jing Huang, Zongwei Zhou
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Abdominal CT diagnosis rests on visual signs that radiologists judge by eye and describe in words, such as a dilated duct or a nodular liver surface. These words are not measurements: an uncertain sign can only be called "suspicious", and a report states only what its writer chose to name. We ask whether guidelines, literature, and reports can inspire quantitative imaging features that clinicians can check. Deep networks output only a label or a report, and radiomics uses one generic feature table fixed before the task. We propose SignQUEST: LLM agents in separate roles write task-specific formulas over the 3D scan and its automatically generated masks. They quantify described signs, vary or combine them, or propose signs that no description states, and every formula is verified. On 13 pancreatic and liver tasks (UCSF, Merlin, CancerVerse), SignQUEST keeps 171 distinct measurements: 49 rediscover known findings, 118 express known findings with new formulas, and 4 describe 3 new findings. Added to radiomics, they raise the mean AUC by 2.5 internally and 3.1 and 1.8 externally, and added to deep-network features, by 3.5, 4.6, and 5.7. Compared with the findings in radiology reports, the formulas measure 88% (liver) and 59% (pancreas) of the findings reports state, averaged over three datasets, and 56 capture something no report states. Adding them to the findings written in reports improves disease classification by 8.0 AUC points on average. Interactive demo can be found at https://juniperzhang.github.io/reading-ct-like-a-radiologist-case-report-demo/

## Summary (pipeline, original wording)

_No summary generated._
