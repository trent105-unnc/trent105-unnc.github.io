---
_hidden: false
title: Millimeter Wave Radar-based Human Activity Recognition for Healthcare Monitoring Robot
authors:
  - Gu, Zhanzhong
  - He, Xiangjian
  - Fang, Gengfa
  - Chengpei, Xu,
  - Feng, Xia
  - Jia, Wenjing
authors_orcid:
  - 0000-0002-0628-5575
  - 0000-0001-8962-540X
  - 0000-0003-0845-6718
  - null
  - 0000-0001-8182-9803
  - 0000-0002-0940-3338
year: 2024
doi: https://doi.org/10.48550/arxiv.2405.01882
openalex_id: W4396779621
venue: arXiv
abstract_screenshot: millimeter-wave-radar-based-human-activity-recognition-for-healthcare-monitoring.png
keywords:
  - human activity recognition
  - millimeter-wave radar
  - elderly care
  - fall detection
  - sparse point clouds
  - bidirectional LSTM
  - hidden Markov models
  - connectionist temporal classification
  - edge computing
  - real-time monitoring
---

Healthcare monitoring is crucial, especially for the daily care of elderly individuals living alone. It can detect dangerous occurrences, such as falls, and provide timely alerts to save lives. Non-invasive millimeter wave (mmWave) radar-based healthcare monitoring systems using advanced human activity recognition (HAR) models have recently gained significant attention. However, they encounter challenges in handling sparse point clouds, achieving real-time continuous classification, and coping with limited monitoring ranges when statically mounted. To overcome these limitations, we propose RobHAR, a movable robot-mounted mmWave radar system with lightweight deep neural networks for real-time monitoring of human activities. Specifically, we first propose a sparse point cloud-based global embedding to learn the features of point clouds using the light-PointNet (LPN) backbone. Then, we learn the temporal pattern with a bidirectional lightweight LSTM model (BiLiLSTM). In addition, we implement a transition optimization strategy, integrating the Hidden Markov Model (HMM) with Connectionist Temporal Classification (CTC) to improve the accuracy and robustness of the continuous HAR. Our experiments on three datasets indicate that our method significantly outperforms the previous studies in both discrete and continuous HAR tasks. Finally, we deploy our system on a movable robot-mounted edge computing platform, achieving flexible healthcare monitoring in real-world scenarios.
