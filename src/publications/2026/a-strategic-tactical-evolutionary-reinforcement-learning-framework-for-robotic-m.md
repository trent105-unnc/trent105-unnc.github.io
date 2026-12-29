---
_hidden: false
title: A Strategic-Tactical Evolutionary Reinforcement Learning Framework for Robotic Mobile Fulfillment Systems
authors:
  - Yang, Xiaoying
  - Jia, Fuhua
  - Cui, Tianxiang
  - Ren, Jianfeng
  - Bai, Ruibin
authors_orcid:
  - 0000-0002-4062-6724
  - 0009-0002-6693-9371
  - 0000-0002-0102-2581
  - null
  - 0000-0003-1722-568X
year: 2026
doi: https://doi.org/10.1109/tevc.2026.3740457
openalex_id: W7220709850
venue: IEEE Transactions on Evolutionary Computation
abstract_screenshot: 
keywords:
  - robotic mobile fulfillment systems
  - autonomous mobile robots
  - warehouse automation
  - resource reallocation
  - dual-agent reinforcement learning
  - evolutionary reinforcement learning
  - e-commerce warehouses
  - non-stationary demand
---

Robotic Mobile Fulfillment Systems (RMFS) are widely deployed in e-commerce warehouses, where fleets of autonomous mobile robots transport inventory pods to picking and replenishment workstations. Reliable large-scale RMFS control remains difficult because workstation-role configurations, pod availability, AMR traffic, and time-varying orders are tightly coupled, and workstation role reconfiguration forms a sparse-reward combinatorial decision problem over long strategic horizons. To address these challenges, we propose a Strategic-Tactical Evolutionary Reinforcement Learning framework (STERL) for joint long-term resource reallocation and short-term task execution. The framework formulates RMFS operation as a hierarchical semi-Markov game with two cooperative agents on asynchronous timescales: a strategic agent reallocates workstation roles over long horizons, and a tactical agent performs real-time AMR dispatching, picking- and replenishment-station selection, and pod repositioning under the current strategic configuration. To efficiently train this complex dual-agent system, STERL builds a bidirectional closed loop: the tactical policy and critic provide fast surrogate evaluations through feasibility-aware execution signals for evolutionary strategic search, while the evolutionary population returns diverse elite configurations and marginal pseudo-rewards that densify strategic feedback and broaden tactical training coverage. The pseudo-reward is used as a training-time shaping signal with an annealed weight, and the theoretical analysis provides explicit error terms for surrogate evaluation, rolling-buffer approximation, tactical augmentation, and strategic–tactical coupling. Experiments on public RMFS benchmarks and the RAWSim-O simulator across multiple warehouse scales and nonstationary demand patterns demonstrate superior cost efficiency, scalability across tested layouts, and robustness compared with rule-based policies, analytical baselines, and representative learning-based methods.
