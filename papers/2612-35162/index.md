# What Dice Misses: Small-Lesion Loss in Compressed Whole-Body PET/CT Segmentation

- Paper: [2612.35162](https://arxiv.org/abs/2612.35162v1)
- Authors: Marouane Tliba, Taifour Yousra, Mohammed Oussama Benyahia, Mohamed Amine Kerkouri, Nour Aburaed, Alessandro Bruno, Azeddine Beghdadi, Aladine Chetouani
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #17 · Score: 0.3503
- Topics: Efficient LLMs, Evaluation & Benchmarks, Reinforcement Learning, Theory

## Abstract

Compressed segmentation networks are judged by a global overlap metric and a theoretical compute count, yet in oncologic PET/CT the error that matters clinically is a missed small lesion, which a volume-weighted score barely registers. We compressed a leakage-controlled ResEnc-L nnU-Net teacher to 50% and 30% of its multiply--accumulate operations (MACs) by structured pruning or by compact students trained from scratch, recovered every student with knowledge distillation (KD) under one protocol, and evaluated all models once on a sealed cohort of 304 FDG and PSMA studies (5,309 lesions) under an analysis frozen before the test set was opened. Pruning left Dice essentially unchanged (+0.004, -0.017) while recall for lesions below 1 mL fell by -0.045 and -0.084 (Holm p=0.0055, <0.001); larger lesions were unchanged. We prove that the Dice change caused by missed lesions is bounded by their share of tumour volume, which is 1.8% here although they are 38% of all lesions. Under the short recovery schedule, inherited teacher weights had a far larger effect on small-lesion preservation than the channel-selection criterion (+0.232 vs. -0.003), whereas the same compact architecture trained for the full schedule without KD matched the teacher at half the MACs. Halving the MACs sped the GPU up 1.28 times but a whole study only 1.07 times; peak memory fell by 33%. Compressed PET/CT segmenters should be reported beyond Dice and MACs: by lesion size, error volume, and measured runtime and memory. Code available at: https://github.com/mtliba/beyond-dice-petct.git

## Summary (pipeline, original wording)

- **Problem:** Compressed segmentation networks are judged by a global overlap metric and a theoretical compute count, yet in oncologic PET/CT the error that matters clinically is a missed small lesion, which a volume-weighted score barely registers.
- **Method:** We compressed a leakage-controlled ResEnc-L nnU-Net teacher to 50% and 30% of its multiply--accumulate operations (MACs) by structured pruning or by compact students trained from scratch, recovered every student with knowledge distillation (KD) under one protocol, and evaluated all models once on a sealed cohort of 304 FDG and PSMA studies (5,309 lesions) under an analysis frozen before the test set was opened.
- **Key result:** We compressed a leakage-controlled ResEnc-L nnU-Net teacher to 50% and 30% of its multiply--accumulate operations (MACs) by structured pruning or by compact students trained from scratch, recovered every student with knowledge distillation (KD) under one protocol, and evaluated all models once on a sealed cohort of 304 FDG and PSMA studies (5,309 lesions) under an analysis frozen before the test set was opened.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35162v1
- **Key numbers:**
  - 50 reported value (%) — We compressed a leakage-controlled ResEnc-L nnU-Net teacher to 50% and 30% of its multiply--accumulate operations (MACs) by structured pruning or by compact students trained from scratch, recovered ev (source: https://arxiv.org/abs/2612.35162v1)
  - 30 reported value (%) — We compressed a leakage-controlled ResEnc-L nnU-Net teacher to 50% and 30% of its multiply--accumulate operations (MACs) by structured pruning or by compact students trained from scratch, recovered ev (source: https://arxiv.org/abs/2612.35162v1)
  - 304 reported value — We compressed a leakage-controlled ResEnc-L nnU-Net teacher to 50% and 30% of its multiply--accumulate operations (MACs) by structured pruning or by compact students trained from scratch, recovered ev (source: https://arxiv.org/abs/2612.35162v1)
  - 309 reported value — We compressed a leakage-controlled ResEnc-L nnU-Net teacher to 50% and 30% of its multiply--accumulate operations (MACs) by structured pruning or by compact students trained from scratch, recovered ev (source: https://arxiv.org/abs/2612.35162v1)
  - 0.004 reported value — Pruning left Dice essentially unchanged (+0.004, -0.017) while recall for lesions below 1 mL fell by -0.045 and -0.084 (Holm p=0.0055, <0.001); larger lesions were unchanged. (source: https://arxiv.org/abs/2612.35162v1)
  - 0.017 reported value — Pruning left Dice essentially unchanged (+0.004, -0.017) while recall for lesions below 1 mL fell by -0.045 and -0.084 (Holm p=0.0055, <0.001); larger lesions were unchanged. (source: https://arxiv.org/abs/2612.35162v1)

## Buildability

- Method family: distillation
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Compressed segmentation networks are judged by a global overlap metric and a theoretical compute count, yet in oncologic PET/CT the error that matters clinically is a missed small lesion, which a volume-weighted score ba; We compressed a leakage-controlled ResEnc-L nnU-Net teacher to 50% and 30% of its multiply--accumulate operations (MACs) by structured pruning or by compact students trained from scratch, recovered every student with kno; Pruning left Dice essentially unchanged (+0.004, -0.017) while recall for lesions below 1 mL fell by -0.045 and -0.084 (Holm p=0.0055, <0.001); larger lesions were unchanged.; We prove that the Dice change caused by missed lesions is bounded by their share of tumour volume, which is 1.8% here although they are 38% of all lesions.; Halving the MACs sped the GPU up 1.28 times but a whole study only 1.07 times; peak memory fell by 33%.; Compressed PET/CT segmenters should be reported beyond Dice and MACs: by lesion size, error volume, and measured runtime and memory.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
