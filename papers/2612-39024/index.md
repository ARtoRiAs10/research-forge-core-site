# Continuous Authentication via Keystroke Biometrics with TempCharBERT

- Paper: [2612.39024](https://arxiv.org/abs/2612.39024v1)
- Authors: Miguel Carvalho Susano, Charles Carrington, José Ribeiro, Leonel Santos
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

TempCharBERT combines a pre-trained language model with keystroke timing to verify users from natural free text, making it a strong candidate for continuous authentication. Deploying it requires both an evaluation protocol representative of a user population and a path from model scores to access decisions. We evaluate TempCharBERT across a 30-user cohort under a training regime with no duplicated or synthetic samples. A longer training budget reduces the average Equal Error Rate from 17% to 15%, and validation-based checkpointing and multi-objective hyperparameter optimisation then reduce it to 12%, with AUC improving for both tuning and held-out users. DET-curve and matched-FAR analyses confirm that these gains reflect improved score separation rather than threshold shifts. We then embed each per-user verifier in a continuous-authentication architecture in which successive typing windows produce genuine-user scores and a policy translates them into coordinated revocation across Keycloak and SAML applications. In a 100-trial benchmark, every impostor decision removed the user's Keycloak and Rocket.Chat sessions, with sub-second latency from scoring to logout. The result is a reproducible path from keystroke scoring to enforced access decisions.

## Summary (pipeline, original wording)

_No summary generated._
