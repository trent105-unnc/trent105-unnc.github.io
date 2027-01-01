---
_hidden: false
title: Prioritization of Abstract Test Cases by Weighting Covered Value Combinations
authors:
  - Cui, Chenhui
  - Li, Tao
  - Huang, Rubing
  - Towey, Dave
authors_orcid:
  - 0009-0004-8746-316X
  - 0000-0001-6114-8461
  - 0000-0002-1769-6126
  - 0000-0003-0877-4353
year: 2025
doi: https://doi.org/10.26599/tst.2024.9010078
openalex_id: W4412947671
venue: Tsinghua Science & Technology
abstract_screenshot: 
keywords:
  - test case prioritization
  - combinatorial testing
---

Test Cases (ATCs) have been widely used in practical scenarios such as combinatorial testing. When the set of ATCs is constructed, Test Case Prioritization (TCP) is applied to improve the testing quality. Among the many TCP approaches for ATCs, one intuitive and well-studied approach is Interaction Coverage Based Prioritization (ICBP), which greedily identifies one element as the next ATC such that it covers the largest number of uncovered -wise parameter-value combinations. When a -wise value combination, vc, has been covered by the already-selected ATCs, it is generally believed that it may have no further role to play in the ICBP process. However, each already-covered vc may provide some potential contributions for the interaction coverage of the strength higher than . Motivated by this, we propose a new TCP approach to prioritize ATCs, Weighted Interaction Coverage Based Prioritization (WICBP). WICBP attempts to assign a weight to each -wise value combination that has already been covered. The experimental results show that when using the same prioritization strength, WICBP is more effective than ICBP but maintains comparable testing efficiency. In addition, WICBP with lower prioritization strengths achieves surprisingly competitive (even better) performance compared with ICBP with higher prioritization strengths.
