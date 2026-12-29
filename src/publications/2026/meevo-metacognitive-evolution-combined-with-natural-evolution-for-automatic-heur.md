---
_hidden: false
title: "MeEvo: Metacognitive Evolution Combined with Natural Evolution for Automatic Heuristic Design"
authors:
  - Qiu, Zishang
  - Chen, Xinan
  - Qu, Rong
  - Bai, Ruibin
authors_orcid:
  - 0009-0000-5670-5171
  - null
  - null
  - 0000-0003-1722-568X
year: 2026
doi: https://doi.org/10.48550/arxiv.2606.14202
openalex_id: W7164817187
venue: arXiv
abstract_screenshot: meevo-metacognitive-evolution-combined-with-natural-evolution-for-automatic-heur.png
keywords:
  - large language models
  - natural evolution
  - crossover and mutation operators
  - reasoning traces
  - exploration-exploitation balance
  - constrained optimization
---

Large Language Models (LLMs) have advanced Automatic Heuristic Design (AHD) by enabling heuristic generation through reasoning and code synthesis. In LLM-based AHD, the LLM reasons about algorithm design and generates executable heuristic code. Existing architectures adopt two main paradigms: Natural Evolution applies crossover and mutation to this code to explore diverse strategies, but discards the reasoning traces behind the design decisions, weakening knowledge retention; Metacognitive Evolution retains these reasoning traces and refines them through reflection, but lacks population-level recombination, limiting exploration. These limitations reduce search efficiency, stability, and solution quality on complex problems. To address this gap, we propose MeEvo, an AHD framework that cyclically couples Natural Evolution and Metacognitive Evolution with operator balance that shifts from exploration to exploitation. Natural Evolution explores heuristic code while recording LLM-generated reasoning traces, fitness values, errors and best heuristic into a shared history; Metacognitive Evolution then reflects on this history to generate improved heuristics that feed into the next Natural Evolution cycle. This design enables population-driven exploration and reflection-driven refinement to reinforce each other. Experiments on five optimization problems show that MeEvo achieves stronger performance and lower variance than tested LLM-based AHD architectures, especially on complex constrained tasks.
