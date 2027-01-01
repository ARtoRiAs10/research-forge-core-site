# SnakeVLA: A Vision-Language-Action Model for Snake Robots

- Paper: [2612.50583](https://arxiv.org/abs/2612.50583v1)
- Authors: Yongdong Wang, Yuya Shimizu, Yusheng Wang, Jiaxu Wu, Tetsushi Kamegawa, Yuichiro Toda, Wei Wu, Shengbo Eben Li, Hajime Asama, Atsushi Yamashita, Takayuki Matsuno
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Vision-Language-Action (VLA) models for wheeled, legged and aerial robots generally assume a base that carries the camera and follows a velocity command. Snake robots, which can enter narrow spaces in collapsed buildings, have no such base, and their joints swing the camera during locomotion. In this paper, we present SnakeVLA, the first VLA model for snake robots. A vision-language model trained from the low viewpoint of the snake robot finds the target of a natural language instruction in the image of the head camera. The target is expressed with respect to the axis of the whole body, which compensates for the swing of the camera, and a single whole-body policy moves all joints toward it. We also present RubbleRoom, a dataset of 7,198 intact and collapsed indoor scenes with people. In held-out houses of RubbleRoom, SnakeVLA reaches the target person in 64.8% of the trials, compared with 35.1% when the vision-language model is not fine-tuned and 2.9% for the best of four existing vision-language navigation models. SnakeVLA is trained entirely in simulation and is successfully transferred zero-shot to a real snake robot.

## Summary (pipeline, original wording)

_No summary generated._
