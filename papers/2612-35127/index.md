# Dance Like Nobody's Listening: Wrong-Music Controls for the Beat Alignment Score

- Paper: [2612.35127](https://arxiv.org/abs/2612.35127v1)
- Authors: Mateusz Modrzejewski, Łukasz Neumann
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Beat alignment is widely used to evaluate music-to-dance generation. However, we find that high scores can be obtained from the tempo and a phase estimated from other recordings: on AIST++, a periodic motion that never receives the test music scores 2.5 times as high as recorded dances under a standard protocol. We trace this effect to a shared beat grid: another song at the same tempo scores as high as a dance's own music, and delaying each song and its dances by a different offset restores the correct music's advantage. We therefore propose two simple measures that test whether generated dances follow their input music. The first measures alignment above tempo-matched metronomes on delayed music, removing credit for shared phase. The second tests whether delaying the music shifts the generated dance's timing accordingly. We validate both measures on four released generators using AIST++ test songs and 100 external tracks. We show that our measures correctly reject the music-blind periodic motion despite its high conventional score. We find that only one of the four generators, EDGE, passes both tests: its dances align better with the music than with metronomes and adjust their timing to follow the delayed music. Together, the measures enable more robust evaluation by testing whether dances align with the input music and adjust when its timing changes.

## Summary (pipeline, original wording)

_No summary generated._
