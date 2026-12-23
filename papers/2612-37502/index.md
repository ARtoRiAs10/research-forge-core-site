# Which Weights Should Change, and by How Much? Machine Unlearning with Language Agents

- Paper: [2612.37502](https://arxiv.org/abs/2612.37502v1)
- Authors: Fabio Giampaolo, Stefano Izzo, Sara Amitrano, Francesco Piccialli
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

How precisely can a language agent control a learned association once it has identified the relevant weights? In weight-space programming (WSP), language agents inspect and directly modify the parameters of neural networks to alter their behavior. While identifying which weights to change is central to this process, less is known about how agents determine the strength of an intervention. Machine unlearning offers a natural setting for studying this question, since removing the influence of some training examples may require preserving an association supported by others. By varying the removal request for the same network, we can examine how agents adapt their edits to the evidence that remains for the association, using retraining on the retained data as a behavioral reference. We trained six small MNIST classifiers to associate a visual pattern on handwritten threes with the label eight and asked four open-weight language models to remove the influence of either all or half of the mislabeled examples. Although all four agents independently identified the connections carrying the signal from the pattern, their edits brought predictions on marked threes closer to retraining in 46 of 47 cases for full removal but only 14 of 47 for partial removal in the initial study. Reconstructing the intermediate networks revealed that agents sometimes discarded better interventions as validation accuracy improved. In a separate experiment, calibrating the strength of the intervention using the retained training labels improved agreement with the matched retrained classifiers in all six networks, yet reproduced little of the difference in predictions between retained and excluded examples. Our findings suggest that locating the weights underlying a learned association and controlling how strongly it is expressed pose distinct challenges for language agents operating in weight space.

## Summary (pipeline, original wording)

_No summary generated._
