# vFedBench: An Auditable Manipulation-Resistant Leaderboard for Image-to-Video Models

- Paper: [2612.37224](https://arxiv.org/abs/2612.37224v1)
- Authors: Shashank Agnihotri, João Alves Ribeiro, Christian Nielsen-Garcia, Ada Görgün, Tong Liu, Mahmoud Al-Zaitoun, Jiahao Wang, Zaiqian Chen, Ruchika Gupta, Gerard de Melo, Marco Cipriano, Jonas Fischer, Umut Kaan Kavaklı, Luchao Qi, Amr Ramadan Aly, Matthaeus Wolff, Mohammadreza Salehi, Kai Wittenmayer, Gengyuan Zhang, Mohamed Ashfaq Anwerdeen, Dhimitrios Duka, Yimu Wang, Yilun Liu, Emad Bahrami, Rita Torres Sousa, Andreea Iana, Lorena Stracke, Steffen Jung, Zerui Cheng, Janis Keuper, Micah Goldblum, Margret Keuper, Ruben Wolff
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Image-to-video generation is now a commercial product category, yet the leaderboards that rank these models remain easy to game and hard to interpret: public prompt suites leak into training data, and centralized human arenas can be cherry-picked or quietly steered. We introduce vFedBench, a federated, auditable image-to-video benchmark, in which independent institutions generate private test items from a shared seeded prompt template, collect blind pairwise votes alongside an eight-item failure checklist covering prompt following, consistency, stability, and physical plausibility, and commit to every scored item before public randomness selects a subset for audit. From 4,457 pairwise votes and 9,010 checklist ratings, we find that a single preference ranking hides what matters when choosing a model. The ranking tracks the average failure rate, but not general failures: all models fail a majority of rigid-body collisions (57%-94%), and collisions, clipping, and impossible body motion do not correlate with rank. The leader, minimax h3-max, fails to preserve the subject's appearance in 28% of clips, more than five times as often as gemini omni flash (5%), so a user in need of stable identities ought to choose a different model. Raters often disagree on individual checks, yet the ranking remains stable across random rater splits and across institutions. vFedBench thus turns a leaderboard into one that can be audited and that shows where human observers believe each model failed.

## Summary (pipeline, original wording)

_No summary generated._
