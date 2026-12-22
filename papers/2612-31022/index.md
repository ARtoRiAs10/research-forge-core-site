# Underwater Uncertainty: A Multi-Annotator Image Dataset for Benthic Habitat Classification

- Paper: [2612.31022](https://arxiv.org/abs/2612.31022v1)
- Authors: Galadrielle Humblot-Renaux, Anders Skaarup Johansen, Jonathan Eichild Schmidt, Amanda Frederikke Irlind, Niels Madsen, Thomas B. Moeslund, Malte Pedersen
- Published: 2026-12-18 · Venue: Computer Vision -- ECCV 2024 Workshops. Springer, Lecture Notes in Computer Science, vol. 15624, pp. 87-104
- Citations: 1 (0 influential)
- Rank: #14 · Score: 0.3629
- Topics: Computer Vision, Systems & Efficiency, Theory, Evaluation & Benchmarks

## Abstract

Continuous inspection and mapping of the seabed allows for monitoring the impact of anthropogenic activities on benthic ecosystems. Compared to traditional manual assessment methods which are impractical at scale, computer vision holds great potential for widespread and long-term monitoring. We deploy an underwater remotely operated vehicle (ROV) in Jammer Bay, a heavily fished area in the Greater North Sea, and capture videos of the seabed for habitat classification. The collected JAMBO dataset is inherently ambiguous: water in the bay is typically turbid which degrades visibility and makes habitats more difficult to identify. To capture the uncertainties involved in manual visual inspection, we employ multiple annotators to classify the same set of images and analyze time spent per annotation, the extent to which annotators agree, and more. We then evaluate the potential of vision foundation models (DINO, OpenCLIP, BioCLIP) for automating image-based benthic habitat classification. We find that despite ambiguity in the dataset, a well chosen pre-trained feature extractor with linear probing can match the performance of manual annotators when evaluated in known locations. However, generalization across time and place is an important challenge. JAMBO dataset: https://huggingface.co/datasets/vapaau/jambo

## Summary (pipeline, original wording)

- **Problem:** However, generalization across time and place is an important challenge.
- **Method:** Compared to traditional manual assessment methods which are impractical at scale, computer vision holds great potential for widespread and long-term monitoring.
- **Key result:** JAMBO dataset: https://huggingface.co/datasets/vapaau/jambo
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, generalization across time and place is an important challenge.
- **Datasets:** JAMBO
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31022v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: deploy, practical
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We deploy an underwater remotely operated vehicle (ROV) in Jammer Bay, a heavily fished area in the Greater North Sea, and capture videos of the seabed for habitat classification.; To capture the uncertainties involved in manual visual inspection, we employ multiple annotators to classify the same set of images and analyze time spent per annotation, the extent to which annotators agree, and more.; We then evaluate the potential of vision foundation models (DINO, OpenCLIP, BioCLIP) for automating image-based benthic habitat classification.; We find that despite ambiguity in the dataset, a well chosen pre-trained feature extractor with linear probing can match the performance of manual annotators when evaluated in known locations.
- Inputs: paper abstract and metadata; dataset: JAMBO
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
