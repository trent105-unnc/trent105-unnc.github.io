---
_hidden: false
title: "TEVA: Training-Efficient and Verifiable Aggregation for Federated Learning for Consumer Electronics in Industry 5.0"
authors:
  - Xia, Yuanjun
  - Liu, Yining
  - Chen, Jingxue
  - Liang, Yangfan
  - Khan, Fazlullah
  - Alturki, Ryan
  - Wang, Xiaopei
authors_orcid:
  - 0009-0006-1942-4219
  - 0000-0002-6487-7595
  - 0000-0002-7931-7558
  - 0000-0002-0486-7328
  - 0000-0002-6002-7024
  - 0000-0002-0967-1885
  - 0009-0004-9686-7342
year: 2024
doi: https://doi.org/10.1109/tce.2024.3517739
openalex_id: W4405440292
venue: IEEE Transactions on Consumer Electronics
abstract_screenshot: 
keywords:
  - federated learning
  - verifiable aggregation
  - non-IID data
  - model integrity
  - privacy preservation
  - consumer electronics
  - Industry 5.0
  - 6G
  - model convergence
---

Federated learning (FL) has been widely used for privacy-preserving model updates in Industry 5.0, facilitated by 6G networks. Despite FL’s privacy-preserving advantages, it remains vulnerable to attacks where adversaries can infer private data from local models or manipulate the central server (CS) to deliver falsified global models. Current privacy-preserving approaches, primarily based on the FedAvg algorithm, fail to optimize training efficiency for non-independent and identically distributed (non-IID) data. This article proposes training-efficient and verifiable aggregation (TEVA) for FL to resolve these issues. This scheme combines threshold Paillier homomorphic encryption (TPHE), verifiable aggregation, and an optimized double momentum update mechanism (OdMum). TEVA not only leverages TPHE to protect the privacy of local models but also ensures the integrity of the global model through a verifiable aggregation mechanism. Additionally, TEVA integrates the OdMum algorithm to effectively address the challenges posed by non-IID data, promoting rapid model convergence and significantly enhancing overall training efficiency. Security analysis indicates that TEVA meets the requirements for privacy protection. Extensive experimental results demonstrate that TEVA can accelerate model convergence while incurring lower computational and communication overheads.
