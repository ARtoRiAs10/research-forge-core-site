# Beyond the Cover: Motion Alignment Meets Reference-Guided Refinement for Live Photo Enhancement

- Paper: [2612.35101](https://arxiv.org/abs/2612.35101v1)
- Authors: Wenrui Li, Zitong Hu, Boyun Li, Yeyu Chai, Jiantao Zhou, Xiaopeng Fan
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #10 · Score: 0.3728
- Topics: Computer Vision, Evaluation & Benchmarks, Systems & Efficiency, Alignment & Safety

## Abstract

A Live Photo captures both a high-quality cover photo and a short video clip, preserving fleeting moments and allowing users to select their preferred frame as the cover. However, real-time processing constraints and compression often degrade the spatial details and color quality of video frames. Restoring a reselected frame as a high-quality cover therefore requires both texture reconstruction and photometric enhancement. This task faces two major challenges. First, inter-frame motion and spatial discrepancies between the reference image and target frame hinder the effective aggregation of complementary details. Second, photometric differences between the original cover and target frame complicate intensity adjustment and color correction. To address these challenges, we propose a Motion-aware Reference Refinement Network (LiveMoRe) for Live Photo enhancement. Specifically, a multi-scale temporal alignment and fusion module aligns neighboring frames through coarse-to-fine motion estimation and deformable sampling. A reference texture aggregation module refines local correspondences for detail transfer, followed by HVI-based dual-branch modulation for intensity and color correction. Furthermore, we construct LiveSpectrum-1.6K, a real-world Live Photo dataset comprising 1,605 Live Photos captured across multiple smartphone models, diverse scenes, camera and object motions, and varying lighting conditions from daytime to nighttime. Extensive comparisons with existing super-resolution methods demonstrate the effectiveness of LiveMoRe in restoring high-quality cover frames under real-world capture conditions. Code is available at https://github.com/huzit123/LiveMoRe/.

## Summary (pipeline, original wording)

- **Problem:** However, real-time processing constraints and compression often degrade the spatial details and color quality of video frames.
- **Method:** To address these challenges, we propose a Motion-aware Reference Refinement Network (LiveMoRe) for Live Photo enhancement.
- **Key result:** Furthermore, we construct LiveSpectrum-1.6K, a real-world Live Photo dataset comprising 1,605 Live Photos captured across multiple smartphone models, diverse scenes, camera and object motions, and varying lighting conditions from daytime to nighttime.
- **Claimed novelty:** First, inter-frame motion and spatial discrepancies between the reference image and target frame hinder the effective aggregation of complementary details.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, real-time processing constraints and compression often degrade the spatial details and color quality of video frames.
- **Datasets:** Photo
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35101v1
- **Key numbers:**
  - 1.6 reported value (K) — Furthermore, we construct LiveSpectrum-1.6K, a real-world Live Photo dataset comprising 1,605 Live Photos captured across multiple smartphone models, diverse scenes, camera and object motions, and var (source: https://arxiv.org/abs/2612.35101v1)
  - 605 reported value — Furthermore, we construct LiveSpectrum-1.6K, a real-world Live Photo dataset comprising 1,605 Live Photos captured across multiple smartphone models, diverse scenes, camera and object motions, and var (source: https://arxiv.org/abs/2612.35101v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: real-time
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: First, inter-frame motion and spatial discrepancies between the reference image and target frame hinder the effective aggregation of complementary details.; To address these challenges, we propose a Motion-aware Reference Refinement Network (LiveMoRe) for Live Photo enhancement.; A reference texture aggregation module refines local correspondences for detail transfer, followed by HVI-based dual-branch modulation for intensity and color correction.; Furthermore, we construct LiveSpectrum-1.6K, a real-world Live Photo dataset comprising 1,605 Live Photos captured across multiple smartphone models, diverse scenes, camera and object motions, and varying lighting condit
- Inputs: paper abstract and metadata; dataset: Photo
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
