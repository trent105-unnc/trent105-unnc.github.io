---
_hidden: false
title: Optimized and Adaptive Intelligent Routing Using Reinforcement Learning and Graph Neural Networks
authors:
  - Xu, Yancai
  - Khan, Fazlullah
  - Lin, Qiao
  - Aurangzeb, Khursheed
authors_orcid:
  - 0000-0002-6953-0670
  - 0000-0002-6002-7024
  - 0009-0002-6759-9807
  - 0000-0003-3647-8578
year: 2026
doi: https://doi.org/10.1109/tits.2026.3735690
openalex_id: W7223215774
venue: IEEE Transactions on Intelligent Transportation Systems
abstract_screenshot: 
keywords:
  - vehicle routing
  - electric vehicles
  - multi-agent reinforcement learning
  - MAPPO
  - graph attention networks
  - curiosity-driven exploration
  - dynamic traffic conditions
  - energy efficiency
  - green logistics
  - transportation networks
  - centralized training decentralized execution
  - real-time routing
---

Efficient vehicle routing in intelligent transportation systems and green logistics remains challenging due to large-scale network structures, dynamic traffic conditions, and the energy constraints of electric vehicles. Existing optimization and learning-based approaches often struggle to scale to real-time settings, adapt to non-stationary environments, or fully exploit the relational structure of transportation networks. In this paper, we propose a scalable multi-agent reinforcement learning framework for intelligent routing that integrates Multi-Agent Proximal Policy Optimization (MAPPO), Graph Attention Networks (GATs), and a curiosity-driven exploration mechanism. MAPPO enables coordinated decision-making through centralized training with decentralized execution, while GATs explicitly model the transportation network and prioritize nodes and edges based on their relevance to routing decisions. The curiosity-driven module improves exploration in the presence of sparse and non-stationary reward signals, enabling adaptation to changing traffic patterns and energy availability. The proposed framework was evaluated using a large-scale real-world transportation network from Cologne under both static and dynamic conditions. Experimental results showed that the framework consistently outperformed classical optimization methods and existing reinforcement learning baselines, achieving up to 15% more successful deliveries, a 25% reduction in travel distance, representing a 10% improvement over the strongest learning baseline, and a 12% improvement in energy efficiency, while maintaining scalability and real-time applicability.
