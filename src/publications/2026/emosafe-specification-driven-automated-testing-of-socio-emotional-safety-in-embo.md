---
_hidden: false
title: "EmoSafe: Specification-Driven Automated Testing of Socio-Emotional Safety in Embodied Agents"
authors:
  - Li, Maoheng
  - Li, Tao
  - Zhou, Ling
  - Towey, Dave
  - Fan, Zhaoxin
  - Wu, Wenjun
  - Huang, Rubing
  - Chen, Tsong Yueh
authors_orcid:
  - null
  - null
  - null
  - 0000-0003-0877-4353
  - null
  - null
  - null
  - null
year: 2026
doi: https://doi.org/10.48550/arxiv.2612.33970
openalex_id: W7254008225
venue: arXiv
abstract_screenshot: emosafe-specification-driven-automated-testing-of-socio-emotional-safety-in-embo.png
keywords:
  - embodied agents
  - test automation
  - human-robot interaction
  - human autonomy
  - interpersonal boundaries
  - time constraints
  - human-robot collaboration
---

Embodied agents that perform physical tasks around humans must satisfy both physical safety constraints and socio-emotional safety requirements: safety-relevant behavioral requirements that protect human autonomy, consent, comfort, and interpersonal boundaries. Whether actions may continue, must halt, or may resume depends on current cues and the interaction history. Current evaluations examine physical hazards, preconditions, and social-norm compliance over planned actions, but provide limited support for specifying mid-task changes to human-interaction boundaries or coupling test generation with trajectory-level temporal checking. To address this gap, we have developed EmoSafe, a specification-driven automated testing framework for embodied agents. EmoSafe formalizes literature-grounded, human-confirmed requirements as explicit specifications combining applicability conditions, behavioral-temporal constraints, and evidence-sufficiency conditions. From each specification, EmoSafe generates interaction tests, executes them in a closed loop with phase-triggered stimuli, and derives temporal safety oracles to determine whether active requirements are violated: For each confirmed violation, EmoSafe extracts a diagnostic counterexample. Across approach, delivery, assistance, manipulation, and recovery tasks, agents caused no violations under normal execution, but violated active requirements under explicit boundary changes and history-dependent conflicts. EmoSafe thus exposes and diagnoses runtime violations missed by plan or precondition checks.
