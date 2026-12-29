---
_hidden: false
title: "CARI: Chain-Aware Recursive Induction Towards Coherent Multi-Step Visual Reasoning"
authors:
  - Li, Chengtai
  - Chen, Huiwen
  - Ren, Jianfeng
  - Bai, Ruibin
  - Zhao, Yitian
  - Jiang, Xudong
authors_orcid:
  - null
  - 0000-0001-5269-2334
  - null
  - 0000-0003-1722-568X
  - null
  - null
year: 2026
doi: https://doi.org/10.48550/arxiv.2612.27114
openalex_id: W7252724479
venue: arXiv
abstract_screenshot: cari-chain-aware-recursive-induction-towards-coherent-multi-step-visual-reasonin.png
keywords:
  - abstract visual reasoning
  - multi-step reasoning
  - chain-of-thought reasoning
  - recursive reasoning
  - error propagation
---

Prevailing Abstract Visual Reasoning (AVR) benchmarks rely on single-step dependencies, often reducing to superficial pattern matching. To address this, we introduce Chain-of-Abstract Visual Reasoning (CAVR), a new benchmark structuring AVR problems into interdependent chains requiring rule propagation across steps, including masked suffixes without ground-truth. Correspondingly, we propose Chain-Aware Recursive Induction (CARI), an end-to-end framework that reuses the same reasoning model across all steps via shared-parameter recurrent reasoning, operating within a learned rule space. The recursion is instantiated by a Gated Attentional Recurrent Induction (GARI) block, which activates the step-appropriate rule operator via contrastive matching that suppresses appearance shortcuts, and verifies predictions via a step-adaptive gate that filters residuals to prevent error propagation. Experiments demonstrate that CAVR substantially challenges existing AVR models, while CARI excels on CAVR and matches or surpasses state-of-the-art performance on standard AVR benchmarks, establishing coherence-guided recursive rule induction as a new paradigm for multi-step abstract reasoning.
