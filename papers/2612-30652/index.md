# Not All Fakes Are Equal: Grading AI-Generated Image Detection by Content Sensitivity

- Paper: [2612.30652](https://arxiv.org/abs/2612.30652v1)
- Authors: Simone Teglia, Davide Bazzana, Claudio Schiavella, Salma Bairat, Marco Angelini, Irene Amerini
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Not all fake images are equally dangerous: a fake landscape does little harm, while a fake disaster can move public opinion. The most harmful fakes show war, disasters, violence and injury, and such emotionally charged content is also the most likely to spread. Yet AI-generated image detection benchmarks treat all images as equally important. To address this gap, we introduce the Content Sensitivity Scale (CSS), a four-level scale from everyday to graphic content that draws on insights across disciplines and ranks images by the harm a wrong authenticity verdict would cause. On this scale we build GREVE (GRaded EValuation of dEepfakes), a dataset of 78K real and AI-generated images taken from 8 different public sources and generated with more than 70 generator variants. Real and fake images are balanced at every level, with JPEG quality matched to the real images. We also introduce two new metrics: content-aware accuracy and AUC (caAcc and caAUC), which weight each level by its sensitivity so that errors on graphic content count most. We benchmark 25 publicly available detectors and 7 vision-language models: only 8 detectors reach at least 70% mAUC and 60% accuracy, and most detectors degrade as content becomes more sensitive, showing the need for detectors that remain reliable where the truth of an image matters most.

## Summary (pipeline, original wording)

_No summary generated._
