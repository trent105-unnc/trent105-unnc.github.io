---
_hidden: false
title: A collaborative evolutionary reinforcement learning approach to dynamic pickup and delivery challenges
authors:
  - Yang, Xiaoying
  - Li, Yiran
  - Cui, Tianxiang
  - Bai, Ruibin
authors_orcid:
  - 0000-0003-1776-2469
  - 0000-0002-1632-4531
  - 0000-0002-0102-2581
  - 0000-0003-1722-568X
year: 2026
doi: https://doi.org/10.1016/j.tre.2026.104885
openalex_id: W7160557531
venue: "Transportation Research Part E: Logistics and Transportation Review"
abstract_screenshot: 
keywords:
  - dynamic pickup and delivery problem
  - evolutionary reinforcement learning
  - genetic algorithm
  - reward sparsity
  - air cargo
  - vehicle routing
  - spatiotemporal dependencies
---

In the contemporary landscape of global logistics, the efficient delivery of commodities at scale has become imperative. Central to this challenge is the Dynamic Pickup and Delivery Problem (DPDP). While DPDP is inherently complex due to stochastic orders and real-time requirements, it becomes particularly formidable in specific supply chain variants constrained by strict loading protocols, such as the Last-In-First-Out (LIFO) requirement found in air cargo and side-loading fleets. Traditional heuristics often struggle to escape local optima under such rigid constraints, while standard Reinforcement Learning (RL) faces difficulties with reward sparsity and high-dimensional action spaces. To address these challenges, we propose Evo-RL, a holistic evolutionary reinforcement learning framework. Unlike disjointed hybrid methods, Evo-RL establishes a synergistic closed loop: the RL agent acts as a strategic planner to capture latent spatiotemporal dependencies and generate feasible initial assignments, while a population-based Genetic Algorithm (GA) serves as an optimization engine to refine sequences and provide dense feedback signals. This collaborative mechanism allows the RL agent to overcome reward sparsity by learning from the diverse evolutionary population. We evaluate our approach on the real-world, large-scale DPDP benchmark from the ICAPS 2021 competition. Empirical results demonstrate that Evo-RL significantly outperforms state-of-the-art heuristics and deep RL baselines in terms of solution quality and convergence speed, proving its efficacy in handling dynamic constraints and large-scale complexities.
