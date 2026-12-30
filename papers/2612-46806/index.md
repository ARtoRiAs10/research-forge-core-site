# Tropical Cyclone Recurving Detection Using Deep Learning

- Paper: [2612.46806](https://arxiv.org/abs/2612.46806v1)
- Authors: Niladri B. Puhan, Hemant Kumar, P. S. Raghava Reddy, Sandeep Pattnaik, Smarth Bansal
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

This study investigates a deep learning-based temporal anomaly detection framework for identifying tropical cyclone recurving events from cyclone-centred infrared satellite imagery. A shared ImageNet-pretrained ResNet50 backbone extracts features from image pairs separated by three hours. The extracted features are concatenated, projected into a 2048-dimensional embedding space and $L_2$-normalized. Feature adaptation combines a compactness objective with an Elastic Weight Consolidation (EWC)-inspired regularizer to learn a normal-reference representation. Anomaly scores are then computed using the mean Euclidean distance to the two nearest reference embeddings. The framework is evaluated on twelve tropical cyclones, with four used for normal-reference training and eight for testing. For each test sequence, the maximum anomaly score is selected as a candidate temporal anchor and compared with the available reference recurving annotations. Exact temporal alignment is obtained for four cyclones, while seven exhibit a discrepancy of no more than three hours. These results indicate the potential of satellite-based temporal anomaly analysis using deep learning for retrospective recurving localization.

## Summary (pipeline, original wording)

_No summary generated._
