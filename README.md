# CODrone-C: A Condition-Aware Benchmark for Corruption Robustness Diagnosis in UAV-Based Oriented Object Detection

**Ao Gong · Chenlin Fu · Hao Yu · Yingying Zhu**

College of Computer Science and Software Engineering, Shenzhen University

**Accepted at AAAI 2027 (Main Technical Track)**

## Overview

CODrone-C is a condition-aware benchmark for controlled corruption robustness diagnosis in UAV-based oriented object detection (UAV-OOD). It builds on CODrone, preserves the original rotated-box annotations and day/night scene attributes, and uses Scene-Conditioned Calibration for Weather corruptions to suppress visually implausible nighttime artifacts.

<p align="center">  <img src="figs/pipeline.png" width="100%" alt="CODrone-C benchmark overview"></p>

## Benchmark suite

| Evaluation set | Scope | Purpose | Approximate evaluation cost |
| --- | --- | --- | --- |
| **CODrone-C** | 255,170 corrupted images (3,002 source images × 17 corruption types × 5 severity levels) | Corruption- and severity-specific diagnosis | 160 GPU hours |
| **CODrone-C-L** | 15,010 evaluation slots with a fixed assignment (seed 123) | Low-cost aggregate screening | 10 GPU hours |

The lightweight set is designed for aggregate screening, not as a substitute for the full benchmark when exact detector rankings or fine-grained diagnosis are needed. Each source image appears five times, and each of the 85 corruption–severity combinations occurs 176 or 177 times.

### Corruption space

| Family | Corruption types |
| --- | --- |
| Weather | Snow, Frost, Fog, Spatter |
| Blur | Defocus, Condensation, Vibration, Zoom |
| Noise | Gaussian, Shot, Impulse, Speckle |
| ISP & Transmission | Overexposure, Contrast, Pixelation, Compression, Saturation |

## Evaluation and findings

We evaluate twelve representative detectors using Relative Corruption Error (RCE) and rank correlations. RCE measures the performance loss under corruption relative to the corresponding clean baseline. Our experiments show that aggregate scores can conceal corruption-specific differences, that CODrone-C-L captures broad RCE ranking trends at substantially lower cost, and that Noise and Blur exhibit different vulnerability shifts between the daytime and nighttime subsets. The day/night comparison uses the 13 parameter-matched non-Weather corruptions.

<p align="center">  <img src="figs/rank_correlation.png" width="100%" alt="Pairwise Spearman correlations across the 17 corruption types at AP50"></p>

<p align="center">  <img src="figs/daynight.png" width="80%" alt="Night-minus-day RCE differences at AP50 for twelve detectors"></p>

A qualitative visual comparison and a limited quantitative ranking experiment on HazyDet provide complementary evidence of real-world relevance. CODrone-C is a controlled diagnostic benchmark rather than a physical simulator of the UAV imaging process.

## Data, code and supplementary material

The release of benchmark images, annotations, generation scripts, evaluation resources, and the updated technical appendix is being prepared for the AAAI 2027 version. Download links and usage instructions will be added here after verification.

The benchmark uses source imagery and annotations from CODrone. Access to and redistribution of the data must comply with the applicable source dataset terms.

## Citation

If you use CODrone-C or CODrone-C-L, please cite our paper:

    @inproceedings{gong2027codronec,
      title     = {{CODrone-C}: A Condition-Aware Benchmark for Corruption Robustness Diagnosis in UAV-Based Oriented Object Detection},
      author    = {Gong, Ao and Fu, Chenlin and Yu, Hao and Zhu, Yingying},
      booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
      year      = {2027}
    }

## Contact

For questions about the benchmark, please use the repository's issue tracker or contact the authors.
