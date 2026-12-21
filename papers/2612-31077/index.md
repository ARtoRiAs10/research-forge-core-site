# Multiple frozen encoders with language nuisance projection and supervised contrastive alignment for cross-lingual face-voice association

- Paper: [2612.31077](https://arxiv.org/abs/2612.31077v1)
- Authors: Mubashra Fayyaz, Rauf Ahmed Shams Malick
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

This paper describes the FAST-Fair submission to the FLAG 2027 face-voice association challenge. All pretrained encoders are kept frozen. Faces are represented by CLIP ViT-L/14 embeddings and voices by the concatenated embeddings of six pretrained speech models, from which a nuisance attribute projection removes eight directions related to language. A head with separate face and voice branches is trained with an identity classification loss, an orthogonal projection loss and a supervised contrastive loss between face and voice embeddings. Training uses the challenge data, MAV-Celeb v1 to v3 and up to 2,352 VoxCeleb2 identities, with clips detected as Bengali removed. The best evaluation submission, the equally weighted average of two systems, obtains a mean EER of 23.43%. Code and trained models are available at https://github.com/mubashrafayyaz-cs/flag2027

## Summary (pipeline, original wording)

_No summary generated._
