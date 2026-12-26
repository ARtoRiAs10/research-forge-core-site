# Reference-guided Video Camouflaged Object Detection

- Paper: [2612.40792](https://arxiv.org/abs/2612.40792v1)
- Authors: Xin Zhang, Keren Fu, Qijun Zhao
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #15 · Score: 0.3730
- Topics: Computer Vision, Evaluation & Benchmarks, Efficient LLMs, Systems & Efficiency

## Abstract

Video camouflaged object detection (VCOD) is severely challenged by the extreme similarity between targets and background, where existing methods relying solely on appearance and motion cues often suffer from ambiguous target definition and limited discriminability. To explicitly address this issue, we formulate a new task termed Reference-guided Video Camouflaged Object Detection (Ref-VCOD), which aims to segment a specified camouflaged object with the aid of a small set of referring images providing explicit target semantics. To support this task, we construct a large-scale benchmark dataset RVC5K, comprising 129 video sequences across 42 object categories in real-world scenes. Moreover, we propose a unified and efficient framework, named RMNet, which tightly integrates referring information, motion modeling, and appearance segmentation. Specifically, a referring information generation module produces target-aware guidance features, a reference-guided motion modeling module captures cross-frame motion dependencies under referring supervision, and a reference-motion guided appearance segmentation module jointly exploits both cues for accurate segmentation. Extensive experiments demonstrate that the proposed Ref-VCOD framework consistently outperforms existing VCOD methods in segmenting specified camouflaged objects and preserving complete target structures, proving that reference information may still be needed beyond existing VCOD methods. Meanwhile, our method maintains fast inference speed, making it well-suited for real-world deployment. The dataset and source code will be publicly available at https://github.com/zhangxin06/RefVCOD.

## Summary (pipeline, original wording)

- **Problem:** Video camouflaged object detection (VCOD) is severely challenged by the extreme similarity between targets and background, where existing methods relying solely on appearance and motion cues often suffer from ambiguous target definition and limited discriminability.
- **Method:** Moreover, we propose a unified and efficient framework, named RMNet, which tightly integrates referring information, motion modeling, and appearance segmentation.
- **Key result:** To support this task, we construct a large-scale benchmark dataset RVC5K, comprising 129 video sequences across 42 object categories in real-world scenes.
- **Claimed novelty:** To explicitly address this issue, we formulate a new task termed Reference-guided Video Camouflaged Object Detection (Ref-VCOD), which aims to segment a specified camouflaged object with the aid of a small set of referring images providing explicit target semantics.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** The
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.40792v1
- **Key numbers:**
  - 129 reported value — To support this task, we construct a large-scale benchmark dataset RVC5K, comprising 129 video sequences across 42 object categories in real-world scenes. (source: https://arxiv.org/abs/2612.40792v1)
  - 42 reported value — To support this task, we construct a large-scale benchmark dataset RVC5K, comprising 129 video sequences across 42 object categories in real-world scenes. (source: https://arxiv.org/abs/2612.40792v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: efficient, benchmark, deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Video camouflaged object detection (VCOD) is severely challenged by the extreme similarity between targets and background, where existing methods relying solely on appearance and motion cues often suffer from ambiguous t; To explicitly address this issue, we formulate a new task termed Reference-guided Video Camouflaged Object Detection (Ref-VCOD), which aims to segment a specified camouflaged object with the aid of a small set of referri; To support this task, we construct a large-scale benchmark dataset RVC5K, comprising 129 video sequences across 42 object categories in real-world scenes.; Moreover, we propose a unified and efficient framework, named RMNet, which tightly integrates referring information, motion modeling, and appearance segmentation.
- Inputs: paper abstract and metadata; dataset: The
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
