---
_hidden: false
title: "Fractional Tensor Recurrent Unit (fTRU): A Stable Forecasting Model With Long Memory"
authors:
  - Qiu, Hejia
  - Li, Chao
  - Weng, Ying
  - Sun, Zhun
  - Zhao, Qibin
authors_orcid:
  - 0000-0002-0451-993X
  - null
  - 0000-0003-4338-713X
  - 0000-0001-9336-2841
  - 0000-0002-4442-3182
year: 2023
doi: https://doi.org/10.1109/tnnls.2023.3338696
openalex_id: W4389776634
venue: IEEE Transactions on Neural Networks and Learning Systems
abstract_screenshot: 
keywords:
  - long-range dependence
  - model stability
  - time series forecasting
  - recurrent neural networks
  - dynamical systems
  - saddle points
---

The tensor recurrent model is a family of nonlinear dynamical systems, of which the recurrence relation consists of a -fold (called degree- ) tensor product. Despite such models frequently appearing in advanced recurrent neural networks (RNNs), to this date, there are limited studies on their long memory properties and stability in sequence tasks. In this article, we propose a fractional tensor recurrent model, where the tensor degree is extended from the discrete domain to the continuous domain, so it is effectively learnable from various datasets. Theoretically, we prove that a large degree is essential to achieve the long memory effect in a tensor recurrent model, yet it could lead to unstable dynamical behaviors. Hence, our new model, named fractional tensor recurrent unit (fTRU), is expected to seek the saddle point between long memory property and model stability during the training. We experimentally show that the proposed model achieves competitive performance with a long memory and stable manners in several forecasting tasks compared to various advanced RNNs.
