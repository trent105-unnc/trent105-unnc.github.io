---
_hidden: false
title: "Toward Standardized Evaluation of Metamorphic Relations: A Structured Rubric and Human-LLM Comparison"
authors:
  - Zhang, Yifan
  - Towey, Dave
  - Pike, Matthew
  - Luu, Quang-Hung
  - liu, Huai
  - Chen, Tsong Yueh
authors_orcid:
  - null
  - 0000-0003-0877-4353
  - 0000-0002-1543-0148
  - 0000-0002-7771-9836
  - 0000-0003-3125-4399
  - 0000-0003-3578-0994
year: 2026
doi: https://doi.org/10.1109/compsac69091.2026.00027
openalex_id: W7203827278
venue: IEEE Annual International Computer Software and Applications Conference (COMPSAC)
abstract_screenshot: 
keywords:
  - metamorphic testing
  - metamorphic relations
  - assessment rubrics
  - large language models
  - ChatGPT
  - Gemini
  - test oracles
  - system complexity
---

Software testing often depends on a test oracle to determine whether or not an output is correct. However, many real-world systems lack reliable or affordable oracles. Metamorphic testing (MT) alleviates this problem by using metamorphic relations (MRs), which examine the correctness of relations between outputs produced from related inputs across multiple executions. While the effectiveness of MT depends heavily on the quality of MRs, existing MR evaluation is typically guided by informal or study-specific criteria, limiting standardization and repeatability, especially for complex and AI-integrated systems. This paper proposes a structured MR-evaluation rubric that operationalizes key criteria to support consistent and repeatable assessment. We conducted an empirical study on nine systems under test (SUTs) spanning three levels of complexity, using fresh sets of LLM-generated MRs for each SUT. We then compared evaluations from human experts against two widely used large language models (LLMs), namely ChatGPT and Gemini, by configuring these models as MR evaluators using the same rubric. The results show that human and LLM evaluators are more consistent when assessing simpler SUTs, but their judgments increasingly diverge as system complexity grows and evaluation criteria become more varied. The study further reveals clear differences in LLM-evaluation behaviors, indicating that evaluator choice can affect MR assessment outcomes in complex settings. Overall, the proposed rubric provides a standard framework for MR evaluation, and supports a systematic comparison between human and LLM evaluators, offering empirical evidence on when LLM-based MR evaluation is more reliable, and where additional care is needed as SUT complexity increases.
