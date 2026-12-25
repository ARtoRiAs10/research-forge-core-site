# SAR Pixel Transformation using Custom-Loss U-Net for Glacier Facies Segmentation

- Paper: [2612.41081](https://arxiv.org/abs/2612.41081v1)
- Authors: Bikash C. Mahato, Gulab Singh
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Glacier facies segmentation in Synthetic Aperture Radar (SAR) images is critical for monitoring glacier health in all-weather conditions and understanding their response to climate change. SAR image segmentation is difficult due to high levels of coherent speckle noise, large within-class and small between-class variance in backscattering from glacier facies. Though U-Net models have revolutionized image segmentation by automating feature extraction, its training still suffers from lack of massive labelled and balanced dataset from glaciated region due to tough terrain and harsh weather conditions. To address this, we proposed a segmentation framework that, firstly learns to transforms pixels to a new representation, followed by pixel classification using a shallow feed-forward network. Our innovative approach of pixel transformation consists of a specialized U-Net model which is trained using contrastive loss calculated on pair of similar/dissimilar pixels randomly selected from pair of activation maps in a batch, to ensures that it learns to predict similar pixels close by and dissimilar ones are far apart in representation space. The model exhibited superior performance with an average accuracy of 99.42% and F1-Score of 0.96, when trained on limited and highly imbalanced dataset containing background, debris-cover and clean-ice pixels in the ratio of 68:1:7.

## Summary (pipeline, original wording)

_No summary generated._
