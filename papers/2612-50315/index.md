# Words as Prototypes: Learning, Localizing, and Explaining Named Visual Concepts

- Paper: [2612.50315](https://arxiv.org/abs/2612.50315v1)
- Authors: Andrzej Bedychaj, Piotr Wójcik, Kacper Jurek, Marcin Przewięźlikowski, Jacek Tabor, Marek Śmieja
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

No existing family of interpretable vision models combines three properties, namely localizing its evidence, explaining in words, and accepting any text as a query. Prototype networks point to the image regions behind a decision, but their prototypes are unnamed. Concept bottlenecks explain in words, but rarely say where a concept is. Grounding models localize any text, but do not explain their output in words. We introduce ProtoLang, a model whose prototypes are words. A learned grounding function maps the CLIP embedding of each word into the patch space of a DINOv2 backbone, so every word gets its own activation map and any text, up to a whole referring expression, can be queried in the same way. ProtoLang learns from caption words alone, with no boxes, masks, class labels or curated concept lists. Since each word is scored by its few most activated patches, the model can raise the words of an image's captions only by finding the patches that show them, so localization emerges from training. On zero-shot referring segmentation, ProtoLang matches a point-supervised grounder, and on Broden its maps localize named concepts better than concept-explanation methods built on CLIP. On CUB-200, its words form a concept bottleneck that is more accurate than a spatial one on the same backbone and relies on the regions its maps highlight. ProtoLang thus offers a single representation that names what an image contains, shows where each name applies, and accepts any text as a query.

## Summary (pipeline, original wording)

_No summary generated._
