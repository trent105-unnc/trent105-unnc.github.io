---
_hidden: false
title: "WSI-Agents: A Collaborative Multi-Agent System for Multi-Modal Whole Slide Image Analysis"
authors:
  - Lyu, Xinheng
  - Liang, Yuci
  - Chen, Wenting
  - Ding, Meidan
  - Yang, Jiaqi
  - Huang, Guolin
  - Zhang, Daokun
  - He, Xiangjian
  - Shen, Linlin
authors_orcid:
  - 0009-0007-6057-6449
  - null
  - 0000-0002-7457-9540
  - 0009-0001-0520-020X
  - 0000-0002-7038-0913
  - 0009-0000-5525-4516
  - 0000-0002-1803-5768
  - 0000-0001-8962-540X
  - 0000-0003-1420-0815
year: 2025
doi: https://doi.org/10.48550/arxiv.2507.14680
openalex_id: W4417431382
venue: arXiv
abstract_screenshot: wsi-agents-a-collaborative-multi-agent-system-for-multi-modal-whole-slide-image.png
keywords:
  - whole slide images
  - multi-agent systems
  - multimodal large language models
  - digital pathology
  - task allocation
  - verification methods
---

Whole slide images (WSIs) are vital in digital pathology, enabling gigapixel tissue analysis across various pathological tasks. While recent advancements in multi-modal large language models (MLLMs) allow multi-task WSI analysis through natural language, they often underperform compared to task-specific models. Collaborative multi-agent systems have emerged as a promising solution to balance versatility and accuracy in healthcare, yet their potential remains underexplored in pathology-specific domains. To address these issues, we propose WSI-Agents, a novel collaborative multi-agent system for multi-modal WSI analysis. WSI-Agents integrates specialized functional agents with robust task allocation and verification mechanisms to enhance both task-specific accuracy and multi-task versatility through three components: (1) a task allocation module assigning tasks to expert agents using a model zoo of patch and WSI level MLLMs, (2) a verification mechanism ensuring accuracy through internal consistency checks and external validation using pathology knowledge bases and domain-specific models, and (3) a summary module synthesizing the final summary with visual interpretation maps. Extensive experiments on multi-modal WSI benchmarks show WSI-Agents's superiority to current WSI MLLMs and medical agent frameworks across diverse tasks.
