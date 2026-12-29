---
_hidden: false
title: Long-Horizon Gait Trajectory Prediction via an Autoencoder-based Variate-Token Transformer
authors:
  - Xiang, Jiaheng
  - Zhang, Chi
  - Wan, Hongyu
  - Zhang, Hui
  - Li, Shupei
  - Bai, Ruibin
  - Guilin, Yang
authors_orcid:
  - null
  - null
  - 0000-0001-8577-6243
  - null
  - null
  - 0000-0003-1722-568X
  - null
year: 2026
doi: https://doi.org/10.1109/iciea69691.2026.11760492
openalex_id: W7225912940
venue: IEEE Conference on Industrial Electronics and Applications (ICIEA)
abstract_screenshot: 
keywords:
  - lower limb exoskeleton
  - long-term forecasting
  - inertial measurement unit
  - hip and knee joint angles
  - spatiotemporal dependencies
  - exoskeleton control
---

Accurate gait trajectory prediction is a prerequisite for high-performance control of the lower limb exoskeleton (LLE), particularly for compensating system latency and minimizing interaction impedance. However, existing methods suffer from severe performance deterioration in long-horizon forecasting (e.g., > 200 ms) due to recursive error accumulation and the inherent stochasticity of human motion. To overcome the trade-off between long-term stability and precision, this paper proposes a novel two-stage framework: the Autoencoder-based Variate-Token Transformer (AE-VTT). Specifically, a channel-mixing autoencoder is designed to project high-dimensional inertial measurement unit (IMU) signals into a compact latent manifold, effectively filtering noise while preserving kinematic features. Subsequently, a Variate-Token Transformer captures global spatiotemporal dependencies by treating input variates as tokens with embedded temporal history, thereby circumventing the drift associated with recursive strategies. Experimental results verify that AE-VTT consistently outperforms representative baselines, achieving Hip and Knee RMSEs of $\mathbf{0 . 6 8}^{\circ}$ and $\mathbf{1 . 0 3}^{\circ}$, respectively, at a 240 ms horizon, thus providing a robust solution for stable, long-term LLE operation.
