# Disease Foundation

- Paper: [2612.41372](https://arxiv.org/abs/2612.41372v1)
- Authors: Pedro R. A. S. Bassi, Szymon Płotka, Wenxuan Li, Fabian Ozga, Ignacy Kolton, Timing Yang, Feng Wang, Arkadiusz Sitek, Ulas Bagci, Jiancheng Yang, Kang Wang, Yang Yang, Alan L. Yuille, Zongwei Zhou
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Vision-language models (VLMs) for medical imaging are predominantly trained to match images with radiology reports using contrastive learning. However, this objective encourages coarse image-text alignment, while diseases may occupy only a few voxels in a 3D CT scan and a few words in a report. As a result, VLMs often miss diseases. We argue that medical foundation models should instead learn fine-grained disease detection and localization, two core tasks of clinical imaging. We introduce Disease Foundation, a foundation model trained with a new pretraining method that learns disease detection and segmentation directly from radiology reports, without requiring scarce disease segmentation masks. Our new loss functions turn disease descriptions in reports into constraints on disease presence, location, and extent, providing scalable supervision for learning voxel-level alignment between 3D image features and disease language embeddings. Trained on up to 186k 3D CT scans and reports, Disease Foundation surpassed alternative foundation models in disease detection (direct inference) and downstream disease segmentation, classification, and report generation. Disease Foundation surpassed the best alternative foundation model, RADAR (trained on a dataset an order of magnitude bigger than ours), by +6% average AUC in detecting 113 diseases. These results establish Disease Foundation as a state-of-the-art foundation model for abdominal CT and support report-supervised disease segmentation as an effective alternative to standard contrastive pretraining. Open code and model weights: https://github.com/MrGiovanni/DiseaseFoundation

## Summary (pipeline, original wording)

_No summary generated._
