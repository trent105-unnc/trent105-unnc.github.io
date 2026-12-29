---
_hidden: false
title: "DIRCR: Dual-Inference Rule-Contrastive Reasoning for Solving Ravens"
authors:
  - Zhang, Jiachen
  - Li, Chengtai
  - Ren, Jianfeng
  - Shen, Linlin
  - Lu, Zheng
  - Bai, Ruibin
authors_orcid:
  - null
  - null
  - 0000-0003-4619-6590
  - 0000-0003-1420-0815
  - 0000-0003-4098-2486
  - 0000-0003-1722-568X
year: 2026
doi: https://doi.org/10.1109/icassp55912.2026.11461283
openalex_id: W7155094944
venue: IEEE International Conference on Acoustics Speech and Signal Processing
abstract_screenshot: dircr-dual-inference-rule-contrastive-reasoning-for-solving-ravens.png
keywords:
  - visual reasoning
  - analogical reasoning
  - rule induction
  - contrastive learning
  - pseudo-labeling
  - gated attention
  - global context
  - reasoning robustness
---

Abstract visual reasoning remains challenging as existing methods often prioritize either global context or local row-wise relations, failing to integrate both, and lack intermediate feature constraints, leading to incomplete rule capture and en-tangled representations. To address these issues, we propose the Dual-Inference Rule-Contrastive Reasoning (DIRCR) model. Its core component, the Dual-Inference Reasoning Module, combines a local path for row-wise analogical reasoning and a global path for holistic inference, integrated via a gated attention mechanism. Additionally, a Rule-Contrastive Learning Module introduces pseudo-labels to construct positive and negative rule samples, applying contrastive learning to enhance feature separability and promote abstract, transferable rule learning. Experimental results on three RAVEN datasets demonstrate that DIRCR significantly enhances reasoning robustness and generalization. Codes are available at https://github.com/csZack-Zhang/DIRCR.
