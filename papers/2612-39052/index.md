# ShiKuang: Autoregressive in Time, Parallel in Polyphony

- Paper: [2612.39052](https://arxiv.org/abs/2612.39052v1)
- Authors: Zesheng Li, Chengchang Pan, Honggang Qi
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Doubling a melody in unison doubles the number of note-wise decoding steps without adding an onset. We introduce ShiKuang, which plans each onset autoregressively and generates simultaneous notes in parallel by masked diffusion. A supplied melody or bass guides the first pass, and later passes let sampled notes guide one another. Across four corpora, one pass yields 89.5 notes per second, 4.9x the throughput of REMI with higher mean histogram overlap. With the same temporal backbone, one pass improves consonance over a parallel Transformer by 9.4 percentage points for a supplied melody and 9.6 for a supplied bass. On 500 paired MidiCaps captions, one-pass Text-ShiKuang includes every requested instrument in 70.2% of arrangements, compared with 26.0% for Amadeus-S in eight passes. Code and audio demos are available at https://github.com/LIZESHENG13/ShiKuang and https://lizesheng13.github.io/ShiKuang/.

## Summary (pipeline, original wording)

_No summary generated._
