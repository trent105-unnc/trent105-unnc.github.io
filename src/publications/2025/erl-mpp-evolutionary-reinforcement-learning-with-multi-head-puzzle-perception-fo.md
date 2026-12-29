---
_hidden: false
title: "ERL-MPP: Evolutionary Reinforcement Learning with Multi-head Puzzle Perception for Solving Large-scale Jigsaw Puzzles of Eroded Gaps"
authors:
  - Song, Xingke
  - Yang, Xiaoying
  - Yao, Chenglin
  - Ren, Jianfeng
  - Bai, Ruibin
  - Chen, Xin
  - Jiang, Xudong
authors_orcid:
  - 0000-0003-1022-6823
  - 0000-0002-4062-6724
  - 0000-0003-3056-8265
  - 0000-0003-4619-6590
  - 0000-0003-1722-568X
  - 0000-0002-3685-0854
  - 0000-0002-9104-2315
year: 2025
doi: https://doi.org/10.1609/aaai.v39i7.32748
openalex_id: W4409366830
venue: Proceedings of the AAAI Conference on Artificial Intelligence
abstract_screenshot: erl-mpp-evolutionary-reinforcement-learning-with-multi-head-puzzle-perception-fo.png
keywords:
  - jigsaw puzzle solving
  - evolutionary reinforcement learning
  - combinatorial optimization
  - shared encoder
---

Solving jigsaw puzzles has been extensively studied. While most existing models focus on solving either small-scale puzzles or puzzles with no gap between fragments, solving large-scale puzzles with gaps presents distinctive challenges in both image understanding and combinatorial optimization. To tackle these challenges, we propose a framework of Evolutionary Reinforcement Learning with Multi-head Puzzle Perception (ERL-MPP) to derive a better set of swapping actions for solving the puzzles. Specifically, to tackle the challenges of perceiving the puzzle with gaps, a Multi-head Puzzle Perception Network (MPPN) with a shared encoder is designed, where multiple puzzlet heads comprehensively perceive the local assembly status, and a discriminator head provides a global assessment of the puzzle. To explore the large swapping action space efficiently, an Evolutionary Reinforcement Learning (EvoRL) agent is designed, where an actor recommends a set of suitable swapping actions from a large action space based on the perceived puzzle status, a critic updates the actor using the estimated rewards and the puzzle status, and an evaluator coupled with evolutionary strategies evolves the actions aligning with the historical assembly experience. The proposed ERL-MPP is comprehensively evaluated on the JPLEG-5 dataset with large gaps and the MIT dataset with large-scale puzzles. It significantly outperforms all state-of-the-art models on both datasets.
