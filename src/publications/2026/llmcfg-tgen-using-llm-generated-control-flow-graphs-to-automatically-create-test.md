---
_hidden: false
title: "LLMCFG-TGen: Using LLM-Generated Control Flow Graphs to Automatically Create Test Cases from Use Cases"
authors:
  - Yang, Zhenzhen
  - Cui, Chenhui
  - Li, Tao
  - Huang, Rubing
  - Niu, Nan
  - Towey, Dave
  - Guo, Shikai
authors_orcid:
  - 0009-0009-9358-7675
  - 0009-0004-8746-316X
  - 0009-0001-7413-9692
  - 0000-0002-1769-6126
  - 0000-0001-5566-2368
  - 0000-0003-0877-4353
  - 0000-0002-8554-6365
year: 2026
doi: https://doi.org/10.1145/3872275
openalex_id: W7110838927
venue: ACM Transactions on Software Engineering and Methodology
abstract_screenshot: llmcfg-tgen-using-llm-generated-control-flow-graphs-to-automatically-create-test.png
keywords:
  - test case generation
  - use case descriptions
  - control flow graph
  - large language models
  - natural language requirements
  - execution paths
---

Appropriate test-case generation is critical in software testing and significantly impacts testing quality. Requirements-Based Test Generation (RBTG) derives test cases from software requirements to verify whether or not the system's behavior aligns with user needs and expectations. Requirements are often documented in Natural Language (NL), with use-case descriptions being a popular method for capturing functional behaviors and interaction flows in a structured, readable form. Recently, Large Language Models (LLMs) have shown strong potential for automating test generation directly from NL requirements (including use-case descriptions). However, current LLM-based approaches may not provide comprehensive, non-redundant coverage. They may also fail to capture complex conditional logic in requirements, resulting in incomplete test cases. To address these limitations, we propose a new end-to-end approach that automatically generates test cases from NL use-case descriptions, called Test Generation based on LLM-generated Control Flow Graphs (LLMCFG-TGen). LLMCFG-TGen comprises the following three main steps: (1) CFG Generation: An LLM transforms a use case into a structured, JSON-based Control Flow Graph (CFG) that encapsulates all potential branches; (2) Test-Path Extraction: The generated CFG is traversed to extract a finite set of execution paths; and (3) Test-Case Creation: Finally, the execution paths are used to generate the test cases. To evaluate the proposed approach, we conducted experiments on six use-case datasets covering diverse application domains. The results show that LLMs can effectively construct well-structured CFGs from NL use cases. Compared with two baseline approaches, LLMCFG-TGen generates more complete and structurally consistent test cases by more effectively capturing requirement behaviors and execution flows. Both LLM-based and practitioner-based evaluations further confirm that LLMCFG-TGen produces more comprehensive and logically coherent test cases while reducing manual effort. The findings suggest that combining LLM-based semantic reasoning with structured modeling effectively bridges the gap between NL requirements and systematic test generation.
