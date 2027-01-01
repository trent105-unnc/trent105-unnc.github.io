---
_hidden: false
title: "EAST: Embodied AI Safety Testing via Systematic Fault Injection in Digital Twins"
authors:
  - Tian, Ye
  - Li, Tao
  - Zhou, Ling
  - Towey, Dave
  - Fan, Zhaoxin
  - Wu, Wenjun
  - Huang, Rubing
  - Chen, Tsong Yueh
authors_orcid:
  - 0000-0002-5495-6492
  - 0009-0001-7413-9692
  - null
  - 0000-0003-0877-4353
  - null
  - null
  - 0000-0002-1769-6126
  - 0000-0003-3578-0994
year: 2026
doi: https://doi.org/10.48550/arxiv.2610.34358
openalex_id: W7223841044
venue: arXiv
abstract_screenshot: east-embodied-ai-safety-testing-via-systematic-fault-injection-in-digital-twins.png
keywords:
  - fault injection
  - digital twin
  - reproducibility
  - execution traces
  - RoboTwin
  - manipulation tasks
  - safety violations
---

Task success is not a sufficient measure of safety for embodied artificial intelligence (AI), because robots may complete objectives while violating safety requirements. Existing evaluations often emphasize performance and robustness, but lack a systematic route from documented safety hazards to executable, verifiable tests. We present EAST (Embodied AI Safety Testing), a digital-twin framework that converts literature-grounded safety evidence into fault-injection tests across perception, instructions, environments, actions, and timing. EAST combines an expert-reviewed safety-fault taxonomy and eight executable operators with applicability and validity constraints. Its three-stage workflow generates test specifications, verifies fault realization during simulated execution, and independently assesses safety challenges, violations, task outcomes, and behavioral signatures using simulator-state evidence. The framework preserves execution traces and replayable records, supporting attribution and reproducibility across experiments. We evaluate EAST on six RoboTwin manipulation tasks and two policy architectures, ACT and RDT, against alternative testing strategies under matched budgets. Across five comparative campaigns, EAST targets all 74 admissible task-policy-operator combinations and obtains valid evidence for 63, while achieving safety-challenge exposure rates close to Random-Legal and Rule-Based. Moreover, 82 valid EAST executions complete their tasks despite safety violations, revealing risks concealed by success-oriented evaluation. These findings support systematic, validity-aware, reproducible safety testing beyond task-completion metrics.
