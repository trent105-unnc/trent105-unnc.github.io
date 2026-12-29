---
_hidden: false
title: SMT-Guided Low-Rank Defense Against Data Poisoning in Vertical Federated Learning
authors:
  - Zhu, Qingchong
  - Xue, Mingyang
  - Li, Sirui
  - Bai, Ruibin
  - Mao, Yanwen
authors_orcid:
  - null
  - null
  - null
  - 0000-0003-1722-568X
  - null
year: 2026
doi: https://doi.org/10.48550/arxiv.2612.38117
openalex_id: W7254218479
venue: arXiv
abstract_screenshot: smt-guided-low-rank-defense-against-data-poisoning-in-vertical-federated-learnin.png
keywords:
  - vertical federated learning
  - data poisoning
  - backdoor attacks
  - SMT solvers
  - Gaussian perturbation
  - gradient masking
  - support recovery
---

Vertical federated learning (VFL) enables organi zations holding disjoint feature sets for common samples to train a joint model without exposing raw features. This feature partitioned protocol also creates a distinctive attack surface: a malicious client can poison its uploaded embeddings while preserving clean-test accuracy, implanting a backdoor in the server model. We propose SMT-LRGuard, an algorithm that detects and repairs poisoned client-sample embeddings during VFL training. Its premise is that a batch of benign embeddings has low effective rank, while the attacks considered here create sparse row outliers with components outside the benign subspace. SMT-LRGuard formulates poisoned-row selection as a bounded Boolean search problem solved with a Satisfiability Modulo Theory (SMT) solver, scores each candidate by a cardinality penalized residual singular-value tail, and repairs detected rows by Gaussian perturbation followed by projection onto the recov ered low-rank subspace. We prove exact support recovery under bounded noise and an explicit separation margin, bound subspace and repair errors, and characterize the protection provided by gradient masking. In the reported MNIST and Human Activity runs, SMT-LRGuard reduces final attack success rate from 95.89% to 43.44% and from 62.02% to 39.78%, respectively, while final cumulative poisoned-row recall reaches 93.67% and 86.93%.
