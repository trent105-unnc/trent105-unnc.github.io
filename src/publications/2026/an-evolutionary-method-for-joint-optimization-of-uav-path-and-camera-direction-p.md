---
_hidden: false
title: An Evolutionary Method for Joint Optimization of UAV Path and Camera Direction Planning with Optional Viewpoints
authors:
  - Sheng, Yifeng
  - Xue, Ning
  - Jiayi, Dong
  - Hong, Libin
  - Bai, Ruibin
  - Du, Heshan
authors_orcid:
  - 0009-0003-5755-7504
  - 0000-0003-1449-9933
  - 0009-0000-9081-1955
  - 0000-0003-2579-0523
  - 0000-0003-1722-568X
  - 0000-0002-6300-3503
year: 2026
doi: https://doi.org/10.1109/cec69861.2026.11727143
openalex_id: W7223945208
venue: IEEE Congress on Evolutionary Computation (CEC)
abstract_screenshot: 
keywords:
  - UAV path planning
  - viewpoint selection
  - joint optimization
  - surface coverage
  - genetic algorithm
  - chromosome encoding
  - combinatorial optimization
---

This paper addresses the Unmanned Aerial Vehicle (UAV) path planning problem with optional viewpoints, formulated as a joint optimization that considers surface coverage quality and flight energy consumption. The problem involves strong interdependence among viewpoint selection, path sequencing, and camera orientation, resulting in a large-scale combinatorial challenge that cannot be efficiently solved by off-the-shelf linear programming solvers. To tackle this, we develop a dual-layer chromosome genetic algorithm (GA) that encodes both UAV paths and camera directions. The GA employs adjacency-preserving edge-recombination crossover, feasibility-aware node replacement mutation, and a coverage repair operator, enabling constraint-preserving search while satisfying the sample point coverage requirement. Experiments on urban 3D scenes confirm that the GA consistently produces feasible solutions, achieving near-optimal quality on the majority of instances and solving large-scale problems intractable for Gurobi with a 94% time reduction, thereby demonstrating superior scalability and efficiency for UAV photogrammetric planning.
