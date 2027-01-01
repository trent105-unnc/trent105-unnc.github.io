---
_hidden: false
title: "LRASGen: LLM-based RESTful API Specification Generation — RCR Report"
authors:
  - Deng, Sida
  - Huang, Rubing
  - Zhang, Man
  - Cui, Chenhui
  - Towey, Dave
  - Wang, Rongcun
authors_orcid:
  - 0009-0006-2819-3862
  - 0000-0002-1769-6126
  - 0000-0003-1204-9322
  - 0009-0004-8746-316X
  - 0000-0003-0877-4353
  - 0000-0002-9685-9893
year: 2026
doi: https://doi.org/10.1145/3862595
openalex_id: W7235165949
venue: ACM Transactions on Software Engineering and Methodology
abstract_screenshot: 
keywords:
  - OpenAPI
  - large language models
  - LLM hallucination mitigation
  - API documentation
---

This Replicated Computational Results (RCR) Report accompanies our TOSEM paper “LRASGen: LLM-based RESTful API Specification Generation”. LRASGen is the first framework to use Large Language Models (LLMs) for generating OpenAPI Specifications (OASs) directly from RESTful API source code, without requiring compilation or a runtime environment. The framework is organized as a six-step pipeline that includes endpoint entry file identification, endpoint entry code extraction and cleaning, endpoint method identification, parameter and response identification, parameter constraint identification, and OAS generation. To mitigate LLM hallucination, LRASGen employs three safeguards: structured-output enforcement, cross-validation across three LLMs, and a code-anchor mechanism. Evaluated on 53 real-world RESTful APIs spanning five programming languages and ten frameworks, LRASGen generated accurate specifications (e.g., 99.4% of endpoint methods) and covered, on average, 43.54% more entities than developer-provided specifications, outperforming the state-of-the-art technique, Respector, on all four identification tasks. To support replication, we released the source code, the enhanced ground truth (GT*), the generated specifications, and the experiment scripts. We also packaged the artifact as a Docker image, which needs no local Python installation. We archived the artifacts on Zenodo with a permanent DOI.
