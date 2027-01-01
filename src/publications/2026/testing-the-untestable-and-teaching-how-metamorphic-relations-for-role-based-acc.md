---
_hidden: false
title: "Testing the Untestable and Teaching How: Metamorphic Relations for Role-Based Access Control Security"
authors:
  - Adwin, Julienne
  - Wang, Hongyu
  - Zhang, Ge
  - Towey, Dave
  - Xu, Jing
authors_orcid:
  - null
  - null
  - null
  - 0000-0003-0877-4353
  - null
year: 2026
doi: https://doi.org/10.1109/compsac69091.2026.00366
openalex_id: W7203841082
venue: IEEE Annual International Computer Software and Applications Conference (COMPSAC)
abstract_screenshot: 
keywords:
  - metamorphic testing
  - role-based access control
  - role hierarchy
  - oracle problem
  - Spring Security
  - property-based testing
  - concurrency bugs
  - equivalence relations
  - inheritance relations
  - security testing
  - open educational resources
---

Role hierarchy bugs often go undetected, producing neither errors nor warnings. In role-based access control (RBAC), an incorrect hierarchy may lead to privilege leakage and permission loss, without any indication that there is a fault within the system. Testing these systems is necessary, and it is difficult for two reasons. Role hierarchies often involve multiple inheritance paths, and verifying whether thousands of permissions have been resolved correctly is not straightforward. Traditional testing requires knowing the expected output in advance, which is rarely obvious for RBAC systems. This is the oracle problem. Metamorphic testing (MT) alleviates it by specifying necessary relationships between a source test and a follow-up test, rather than a known correct output. In this paper, we report on research into Spring Security's RoleHierarchyImpl (a widely used role hierarchy engine for Java) and focus on investigating which categories (inheritance, monotonicity, and equivalence) are best at finding bugs in role hierarchy implementations across different bug types, hierarchy complexity, and computational costs. There are a total of 39 metamorphic relations (MRs) developed with the integration of jqwik (a property-based testing library for Java) to generate tests using random inputs. The equivalence category has been shown to perform better than the others, achieving the highest detection rate and identifying a threadsafety vulnerability in RoleHierarchyImpl. The study also explores concurrency behaviour, where MT identified a threadsafety fault affecting runtime correctness under concurrent access. An open educational resource (OER) is also included alongside this research to provide openly licensed resources for those who are seeking to apply MT to security testing.
