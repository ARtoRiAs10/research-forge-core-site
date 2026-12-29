# Help or Hinder? View Preselection in VLM-Based Zero-Shot 3D Grounding

- Paper: [2612.44750](https://arxiv.org/abs/2612.44750v1)
- Authors: Wenting Xu, Kanchana Thilakarathna, Viorela Ila, Luping Zhou, Craig T. Jin
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Zero-shot 3D visual grounding often restricts a scanned scene to a small set of query-relevant views before a vision-language model (VLM) makes its grounding decision. This reduces computation but also removes potentially valuable visual evidence before the grounding model can assess it. We investigate whether the effect of this restriction on grounding accuracy depends on the VLM being used. We introduce Observe-Then-Ground (OTG), a grounding method and controlled evaluation protocol in which the VLM, in a single call, selects an image and localizes the target in 2D, followed by a fixed downstream pathway for segmentation, RGB-D lifting, and 3D instance assignment. Only the observations supplied to the VLM are varied. Across the same nested CLIP-ranked Top-3/6/12/24 inputs, dense Qwen3-VL checkpoints become less accurate as the number of views increases beyond their best-performing compact configuration, whereas GPT-5.6 and Gemini improve up to Top-12 and remain broadly stable at Top-24. From Top-6 to Top-24, recovering previously unseen targets accounts for the net improvement for GPT and Gemini, whereas all dense Qwen checkpoints exhibit a decrease in mean final 3D accuracy on targets that were already visible. For Qwen 4B, 8B, and 32B, this degradation is primarily associated with less accurate 2D bounding-box localization rather than a failure to select an image containing the target. Their localization is more reliable when the selected image occupies one of the first three positions in the input sequence, while relevance ordering, which places the most query-relevant views first, mitigates this degradation. These findings support compact, relevance-ordered inputs for smaller VLMs and show that the influence of view preselection on grounding accuracy depends on the VLM being used.

## Summary (pipeline, original wording)

_No summary generated._
