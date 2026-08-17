# AnyFusion

**Train Once, Fuse Anywhere — Universal Unsupervised Hyperspectral–Multispectral Image Fusion via Wavelength-Aware Spectral Set Transformer**

This repository will host the official implementation of **AnyFusion**, submitted to *IEEE Transactions on Geoscience and Remote Sensing (TGRS)*.

## Overview

AnyFusion is a universal unsupervised framework for fusing a low-resolution hyperspectral image (LrHSI) with a high-resolution multispectral image (HrMSI) — without any high-resolution hyperspectral supervision, and without retraining from scratch for every sensor.

Key ideas:

- **Jointly learned degradation** — an INR-based PSF and a wavelength-conditional SRF are estimated directly from the observation pair, requiring no prior knowledge of the sensors.
- **Wavelength-aware band-agnostic backbone (SST)** — bands are treated as a set of tokens embedded by their *physical wavelengths*, so one network handles arbitrary band counts, wavelength layouts, and SRFs.
- **Arbitrary-scale decoding** — a wavelength-query decoder reconstructs at any spatial scale.
- **Universal pretraining + per-scene unsupervised adaptation** — one set of weights pretrained across heterogeneous sensors with purely unsupervised losses, then adapted to a new scene in a few thousand iterations (2.0–3.3× fewer than from-scratch), with consistent quality gains on both simulated benchmarks and real ZY1-02D satellite data.

## Code Release

The full code, pretrained weights, and data-preparation scripts will be released **upon acceptance of the paper**. Planned contents:

- Two-stage unsupervised training (degradation learning + merged fusion adaptation)
- Universal pretraining across heterogeneous sensor pools
- Evaluation on PaviaU, Houston18, Chikusei, TG, and real ZY1-02D pairs
- Baseline suite and metric scripts for reproducing all tables

## Citation

Citation information will be added upon acceptance.

## Contact

Please open an issue for questions about the paper.
