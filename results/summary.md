# Project Summary

## CNC Tool-Wear Detection Using Unsupervised Anomaly Detection

This thesis investigates whether unsupervised anomaly-detection models trained using healthy CNC milling data from two tools can identify tool-wear-related anomalies on a third, previously unseen tool.

The central engineering question is not only whether an anomaly detector can distinguish healthy and worn observations under favourable evaluation conditions, but whether a decision threshold learned from other tools transfers reliably to a new tool.

## Dataset and experimental setting

The study uses the KIT Karlsruhe multivariate milling tool-wear dataset and focuses on one cross-tool experiment:

- **Training tools:** T1 and T2.
- **Training data:** 44 healthy passes, selected using the thesis criterion of flank wear below 30 µm.
- **Held-out test tool:** T3, containing 145 passes.
- **T3 evaluation groups:** 85 normal passes under the study's 80 µm criterion and 60 heavy-wear passes at or above 80 µm.

The held-out tool is used to study generalisation to a tool not used to fit the detector.

## Method

The workflow includes signal preprocessing, extraction of 30 candidate features, selection of 14 features, unsupervised anomaly detection, and evaluation under different thresholding and calibration strategies.

The evaluated model families include:

- Local Outlier Factor (LOF)
- One-Class Support Vector Machine (OCSVM), including polynomial and RBF kernels
- Isolation Forest

The analysis also examines cross-tool feature-distribution shift, feature normalisation/correction, and threshold calibration using a short, unlabelled warm-up period from the target tool.

## Selected findings

The thesis reports the following results for the relevant experiments:

| Measure | Result |
|---|---:|
| LOF oracle F1 | 0.9836 |
| LOF deployable F1 without target-tool calibration | 0.5854 |
| Mean feature KS statistic | 0.774 |
| Features with statistically significant distribution shift | 14/14 |
| Features with complete empirical separation | 3/14 |
| Mean-normalisation deployable F1 | 0.6557 |
| Wear-onset margin calibration F1, 5-pass warm-up | 0.8978 |
| Wear-onset margin calibration F1, 10-pass warm-up | 0.9536 |

**Interpretation:** strong oracle discrimination does not by itself guarantee reliable deployment with a threshold transferred from other tools. The analysis identifies substantial cross-tool distribution shift. Target-tool calibration can improve performance, but it relies on access to an initial unlabelled warm-up period and should not be interpreted as zero-calibration deployment.

## Scope

This repository is intended to document and support the thesis experiments. It is a research implementation and evaluation, not a validated production monitoring system. See [limitations.md](limitations.md) for the assumptions and boundaries of the study.

## Dataset and citation

Consult the thesis and the original dataset provider's documentation for the authoritative dataset citation, access conditions, and redistribution terms. The raw dataset is not included in this repository unless its licence explicitly permits redistribution.
