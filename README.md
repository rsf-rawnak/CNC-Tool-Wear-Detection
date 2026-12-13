# CNC Tool Wear Detection

### Unsupervised Anomaly Detection and Label-Free Per-Tool Threshold Calibration

A machine-learning research project on unsupervised CNC milling tool-wear detection. It looks at cross-tool generalisation, inter-tool domain shift, and how to calibrate the anomaly threshold when a detector meets a tool it has never seen.

---

## Overview

Tool wear affects machining quality, process reliability, and production efficiency. Unsupervised anomaly detection can monitor tool condition by learning what normal machining looks like from healthy data, so you don't need labelled examples of every wear condition.

The catch: a model trained on one set of tools often doesn't hold up on a different physical tool. Even nominally identical tools differ enough to shift anomaly scores and break decision thresholds.

This project tests that problem on a public multivariate milling dataset. It trains anomaly detectors on healthy data from two tools and checks whether they can find wear in a third, unseen tool. It also asks why a training-derived threshold fails to transfer, and tests label-free ways to fix deployment without retraining the detector.

## Research Objectives

- Build a reproducible signal-processing and feature-extraction pipeline for CNC milling data.
- Compare unsupervised anomaly detectors trained only on healthy tool data.
- Evaluate generalisation with a tool-wise train/test split.
- Measure the gap between oracle and deployable detection performance.
- Diagnose inter-tool distribution shift with statistical analysis.
- Test label-free feature-alignment techniques.
- Develop a per-tool threshold calibration strategy that needs no labelled target data and no model retraining.

## Dataset

The experiments use the public multivariate milling dataset by Denkena et al. (2023), recorded at the Institute of Production Engineering and Machine Tools (IFW), Leibniz Universität Hannover.

The study uses machine M1 and three end mills of identical specification: T1, T2, and T3.

### Experimental Data

| Tool | Milling passes | Role |
|---|---:|---|
| T1 | 141 | Training source |
| T2 | 139 | Training source |
| T3 | 145 | Unseen test tool |
| **Total** | **425** | |

The training set is 44 healthy passes from T1 and T2.

T3 is held out completely. Its 145 passes split into:

- 85 normal passes for the heavy-wear evaluation.
- 60 heavily worn passes, defined as flank wear VB ≥ 80 µm.

T3 is never used for feature selection, scaler fitting, or detector training.

### Signals

Six measured channels:

- Cutting force along X, Y, and Z.
- Spindle torque.
- X-axis torque.
- Y-axis torque.

Cutting forces are sampled at 25 kHz. Torque signals are sampled at 500 Hz.

**Dataset source:**
Denkena, B., Klemme, H., and Stiehl, T. H. (2023). *Multivariate time series data of milling processes with varying tool wear and machine tools*. Data in Brief, 50, 109574.
https://doi.org/10.1016/j.dib.2023.109574

The raw dataset is not included in this repository. Get it from the original source and follow its terms.

## Research Methodology

![Research Methodology](results/figures/methodology_pipeline.png)

## Methodology

The pipeline is leakage-free and tool-wise.

### 1. Signal Preprocessing

The first and last 15% of each milling signal are discarded to remove entry and exit transients. The central 70% (the steady cutting phase) is kept.

### 2. Feature Extraction

30 candidate features are extracted from each milling pass:

- Time-domain force features
- Frequency-domain force features
- Torque-based statistical features
- Composite force features

### 3. Feature Selection

Selection uses only the 44 healthy training passes from T1 and T2, with two filters:

- Variance threshold: 0.01
- Pearson correlation threshold: |r| ≤ 0.95

The final set is 14 cutting-force features.

### 4. Unsupervised Anomaly Detection

| Algorithm | Configuration |
|---|---|
| Local Outlier Factor (LOF) | 20 neighbours, novelty mode |
| One-Class SVM | Polynomial kernel |
| One-Class SVM | RBF kernel |
| Isolation Forest | 100 trees |

Every detector is trained on healthy passes from T1 and T2 only.

### 5. Oracle vs. Deployable Threshold Evaluation

Two threshold strategies are compared:

- **Oracle threshold:** picked using labelled test data. It shows the best separation possible, so it's an analytical upper bound and can't be deployed.
- **Deployable threshold:** derived from training data and applied to the unseen tool with no wear labels.

This split is the core of the project. It answers whether anomaly detection can work under realistic deployment conditions.

### 6. Inter-Tool Domain Shift Analysis

Differences between the training tools and the normal passes of T3 are measured with:

- Two-sample Kolmogorov–Smirnov (KS) tests
- Out-of-range feature counts
- Mean displacement
- Standard-deviation ratios

### 7. Label-Free Feature Adaptation

Three feature-level corrections are tested:

- CORAL (Correlation Alignment)
- Mean normalisation
- Z-score normalisation

### 8. Per-Tool Threshold Calibration

When a new tool is installed, only the anomaly threshold is updated. The detector is not retrained.

The first 5 or 10 passes of T3 act as an unlabelled warm-up window. The threshold is estimated from the warm-up anomaly scores using either a 99th-percentile rule or the margin-based calibration strategy evaluated in this project.

## Key Results

All numbers come from the final thesis experiments.

### Oracle vs. Deployable Performance

| Evaluation | LOF F1-score |
|---|---:|
| Oracle threshold | **0.9836** |
| Training-derived deployable threshold | **0.5854** |

LOF separates healthy and worn passes on the unseen tool almost perfectly. Its training-derived threshold still fails to transfer.

### Inter-Tool Domain Shift

| Finding | Result |
|---|---:|
| Features with significant distribution shift | 14/14 |
| Features with complete empirical separation | 3/14 |
| Mean KS statistic | 0.774 |
| Maximum mean displacement | ~10.2 training standard deviations |

The shift between the training tools and the unseen tool is large and mostly driven by the mean.

### Feature-Level Adaptation

| Strategy | Deployable F1-score |
|---|---:|
| No adaptation | 0.5854 |
| CORAL | 0.5854 |
| Mean normalisation | 0.6557 |
| Z-score normalisation | 0.6186 |

None of these fully fixes the threshold-transfer problem.

### Per-Tool Calibration

For wear-onset detection, the margin-based calibration strategy reached:

| Warm-up passes | Deployable F1-score |
|---|---:|
| 5 passes | **0.8978** |
| 10 passes | **0.9536** |

The matching oracle F1-score was 0.9799.

A short, unlabelled warm-up window is enough to recalibrate the threshold and recover most of the lost performance, with no retraining.

> **Note:** These results come from different evaluation settings and are not interchangeable. The wear-onset calibration results use a different wear definition from the heavy-wear evaluation.

## Feature Distribution Shift

![Feature Distribution Shift](results/figures/feature_distribution_shift.png)

## Calibration Results

![Warm-up Calibration](results/figures/warmup_calibration.png)

## Main Findings

1. **Good anomaly-score separation does not guarantee a working deployment.** A detector can tell healthy from worn passes on a new tool while its original threshold fails.
2. **Inter-tool distribution shift is large.** All 14 selected features shift significantly between the training tools and the unseen tool.
3. **Feature alignment is not the answer here.** The tested corrections don't fully solve the problem.
4. **Threshold calibration is more practical than retraining.** A short, unlabelled healthy warm-up gives enough information to update the threshold for a new tool.

The bottom line: treat the anomaly threshold as a tool-specific deployment parameter. Don't assume a threshold learned on reference tools carries over unchanged.

## Repository Structure

```text
CNC-Tool-Wear-Detection/
│
├── README.md
├── LICENSE
├── requirements.txt
│
├── notebooks/
│   └── Final_Thesis_BASE_CODE.ipynb
│
├── results/
│   ├── figures/
│   ├── tables/
│   └── summary.md
│
├── docs/
│   ├── methodology.md
│   ├── experimental_protocol.md
│   └── limitations.md
│
└── .gitignore
```

The structure may grow as reusable modules get split out of the research notebook.

## Technologies and Libraries

- Python 3
- NumPy
- Pandas
- SciPy
- Scikit-learn
- h5py
- Matplotlib
- Seaborn
- Jupyter Notebook
- Google Colab

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/rsf-rawnak/CNC-Tool-Wear-Detection.git
cd CNC-Tool-Wear-Detection
```

### 2. Install Dependencies

Optionally, create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

### 3. Obtain the Dataset

Download the original milling dataset from its published source:

https://doi.org/10.1016/j.dib.2023.109574

The raw dataset is not distributed in this repository.

### 4. Run the Notebook

Open:

```text
notebooks/Final_Thesis_BASE_CODE.ipynb
```

The notebook was developed in Google Colab. Set the dataset directory in the notebook before running the data-loading and feature-extraction steps, then run the cells in order to reproduce the workflow.

**Note:** Exact reproducibility depends on the dataset version, file organisation, package versions, and execution environment.

## Limitations

Read the conclusions within the scope of the experiment.

- One machine and three tools of one type.
- Only one unseen test tool.
- Flank wear is the only wear indicator.
- One workpiece material and one set of cutting parameters.
- Cross-machine generalisation is not tested.
- Calibration is evaluated offline on recorded data.
- Nothing has been validated in a live industrial production environment.
- Healthy-reference calibration struggles to tell moderate wear from heavy wear.

## Future Work

- Evaluate more tools and machines from the dataset.
- Investigate cross-machine domain adaptation.
- Study sequential and adaptive threshold estimation.
- Improve heavy-wear detection with wear-progression information.
- Try lower-cost sensing alternatives.
- Compare deep learning and multi-source unsupervised models.
- Validate the calibration workflow on a real CNC machine.

## Research Contribution

This work investigates the gap between oracle and deployable unsupervised tool-wear detection on an unseen CNC tool. It also presents a label-free, retraining-free per-tool threshold calibration strategy and tests it on recorded milling data.

Instead of reporting only the best possible anomaly-detection score, it looks at what it takes to make a detector useful after a tool change.

## Author

**Md Rawnak Shalahen Fahim**

Machine Learning | Data Science | Predictive Maintenance | Industrial AI

GitHub: https://github.com/rsf-rawnak

LinkedIn: https://www.linkedin.com/in/rsf-rawnak/

## Citation

If you use this research or its implementation, please cite the original dataset and acknowledge the project.

**Dataset reference:**

Denkena, B., Klemme, H., & Stiehl, T. H. (2023). *Multivariate time series data of milling processes with varying tool wear and machine tools*. Data in Brief, 50, 109574.
https://doi.org/10.1016/j.dib.2023.109574

## License

The original source code in this repository is licensed under the MIT License. See the `LICENSE` file for details.

Third-party datasets, publications, figures, and other externally sourced materials remain subject to their own copyright and licence terms.

---

*This is a research project for academic investigation and experimentation. It is not a certified industrial tool-monitoring system.*
