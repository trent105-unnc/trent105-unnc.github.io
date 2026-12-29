---
_hidden: false
title: Adaptive Neuro-Evolution for Dynamic Multi-UAV Routing with Load-Dependent Constraints
authors:
  - Gong, Xiaoyan
  - Yang, Xiaoying
  - Wang, Zhenwei
  - Jia, Fuhua
  - He, Siyuan
  - Cui, Tianxiang
  - Bai, Ruibin
authors_orcid:
  - null
  - null
  - null
  - 0009-0002-6693-9371
  - null
  - 0000-0002-0102-2581
  - 0000-0003-1722-568X
year: 2026
doi: https://doi.org/10.1109/cec69861.2026.11727368
openalex_id: W7223914781
venue: IEEE Congress on Evolutionary Computation (CEC)
abstract_screenshot: 
keywords:
  - multi-UAV routing
  - dynamic demand
  - online routing
  - neuroevolution
  - reinforcement learning
---

Energy Capacitated Vehicle Routing Problems with Time Windows (ECVRPTW) are central to modern logistics, particularly UAV-based delivery, owing to the generality of their operational constraints. Existing methods predominantly assume static customer demands, yet real-world operations are inherently dynamic: new service requests emerge during route execution. Conventional static solvers accommodate such changes via customer insertion into ongoing routes—an approach that sacrifices flexibility and often yields suboptimal solutions. Although reinforcement learning (RL) offers rapid inference for dynamic settings, standard models struggle to scale or satisfy complex non-linear constraints. To bridge this gap, we propose a closed-loop neuro-evolutionary framework using a hierarchical manager–worker architecture. The manager (a deep RL agent) determines in real time when to trigger re-optimization. The worker then executes a dual-path process: a Transformer model constructs global route topologies, which are then refined by an evolutionary module to ensure all complex constraints are met. Experimental results demonstrate that our framework effectively adapts to uncertain demands, consistently outperforming static replanning strategies and setting a new state-of-the-art for online routing.
