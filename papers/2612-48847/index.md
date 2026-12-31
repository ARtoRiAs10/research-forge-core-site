# What Improves a Native Vector Illustration Generator? An Empirical Study of a Set-Flow Model Developed under 43 Blind Pairwise Tests

- Paper: [2612.48847](https://arxiv.org/abs/2612.48847v1)
- Authors: Bo-Kai Liao
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We present DreamDraw v40, an open text-to-vector generator that produces layered, editable colour SVG illustrations natively: a 420M-parameter transformer generates an unordered set of path tokens by rectified flow, with no raster model, tracing or templates at generation time. Its training data are flat illustrations drawn offline by an openly licensed raster teacher, then vectorized and filtered. On MMSVG-Bench a vision-language judge finds 32% of its drawings clear, against 15% for OmniSVG-8B, a 20 times larger network ($p<.001$). In a blind study with 12 independent raters and 200 prompts, raters who chose between the two systems took our drawing in 86-89% of the cases on illustrations, general prompts and everyday objects, and showed no clear preference on icons (54%). We also report what improved the model, based on 43 blind pairwise tests judged during development by one rater, the developer. Most gains came from the data: a better teacher, the removal of poor sources (30:14) and pictures of concepts that had almost none (30:14 and 25:7 in the last two rounds). A larger model paid off only after the data were cleaned, and a clean retrain beat a model continued across many data versions (30:12). Descriptive captions kept long prompts clear (29% vs. 18%). A held-out loss resolved by noise level showed gains from longer training that the average loss hid. Changes to the architecture, the loss terms and the path codec did not help, and automatic metrics were useful for filtering data but not for choosing between models. Weights and inference code are public.

## Summary (pipeline, original wording)

_No summary generated._
