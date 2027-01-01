# Towards Regional Solar Power Modelling with High-Resolution Cloud Mapping from Satellite and All-Sky Imagery

- Paper: [2612.50450](https://arxiv.org/abs/2612.50450v1)
- Authors: Quentin Paletta, Max Aragon, Peter Naylor, Michael Eisinger
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

All-sky cameras and geostationary (GEO) satellites are essential measurement means for monitoring changing cloud conditions, on which solar power nowcasting heavily relies. However, georeferencing clouds from distorted sky images is difficult, and the spatiotemporal resolution of weather satellites (5-15 min, 1-5 km) limits practical applications such as hyperlocal solar nowcasting. While low Earth orbit (LEO) satellites offer superior imaging capabilities, their low revisit times (hours to days) restrict their use in short-term regional cloud models. To address these challenges, we introduce BlueMirror, a neural network trained to predict LEO satellite-like cloud field views from ground-based sky camera images. Supervised using Sentinel-2 reflectance images, which characterise cloud optical properties, and cloud masks, which locate clouds and cloud shadows, BlueMirror effectively handles complex cloud patterns and lens distortion, enabling local atmospheric monitoring with resolutions of seconds and, at native input resolution, decametres, far exceeding the properties of GEO satellites. On an independent, year-long test set, BlueMirror reconstructs reflectance with a correlation of 0.85 and cloud masks with an F1 score of 0.90, with an error that increases approximately linearly with distance from the camera system up to 8-9 km. By integrating data from sky camera networks into a single, coherent view, this approach may enable real-time, high-resolution cloud monitoring across large areas. The predicted cloud fields could serve as inputs to surface solar irradiance retrieval algorithms, or the model could be adapted to predict resulting irradiance maps directly from sky camera images, opening two complementary pathways towards regional solar nowcasting and improved monitoring of distributed solar energy production.

## Summary (pipeline, original wording)

_No summary generated._
