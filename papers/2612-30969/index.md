# hudini: Recovering da Vinci Xi System State from the Heads-Up Display in Surgical Video

- Paper: [2612.30969](https://arxiv.org/abs/2612.30969v1)
- Authors: Claas de Boer, Gregor Just, Alexander C. Jenke, Simon L. Crämer, Johanna Brandenburg, Antonia Kraneis, André Schulze, Rosa Klotz, Martin Wagner, Sebastian Bodenstedt, Stefanie Speidel
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Video from robot-assisted surgery can capture more than the endoscopic scene. Da Vinci Xi recordings may include the heads-up display, an optional overlay showing the robotic system state, including mounted instruments, arms under surgeon control, energy-pedal activation, and instrument location relative to the endoscope. Proprietary robot logs are often unavailable, yet these recordings already hold this state in their pixels. We present hudini, an open-source framework that recovers this state from archived video alone. It localizes and reads the interface elements, including per-arm status pods, popups, banners, and detached indicators. We developed hudini on 44 private cases from two European university hospitals and evaluated it on public datasets (DSAD, hSDB-instrument, and SurgVU), for which we provide interface annotations. On these datasets, hudini localized interface elements with border F1 scores of at least 95.3% and read pod-level signals with at least 99% accuracy. It recovered 97.7-98.5% of off-screen indicators with the correct arm digit. It detected tool-association indicators with F1 scores of 85.8-97.2% and assigned the correct arm digit to at least 99.2% of them. It also flags popups that may reveal account names for redaction. hudini enriches existing surgical video with system-state metadata for retrospective analysis, curation, and privacy-preserving sharing.

## Summary (pipeline, original wording)

_No summary generated._
