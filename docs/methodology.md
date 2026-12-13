# Methodology

## 1. Research objective

The study evaluates unsupervised anomaly detection for CNC milling tool-wear monitoring, with particular attention to cross-tool generalisation.

The main question is:

> Can an anomaly detector trained only on healthy data from two tools detect wear on a third, previously unseen tool, and how does cross-tool distribution shift affect the transfer of its decision threshold?

The experiment distinguishes model discrimination from threshold transfer. These are related but different properties: a model may assign higher anomaly scores to worn observations while a threshold selected using source-tool data still produces poor target-tool decisions.

## 2. Dataset and split

The experiments use the KIT Karlsruhe multivariate milling tool-wear dataset.

The principal M1 cross-tool setup is:

- T1 and T2 provide the source/training data.
- Training uses 44 healthy passes meeting the thesis's flank-wear criterion of VB < 30 µm.
- T3 is held out as the target/test tool and contains 145 passes.
- For the reported T3 grouping, 85 passes are normal under the VB < 80 µm criterion and 60 passes are heavy wear at VB ≥ 80 µm.

The held-out tool is intended to represent a tool not used to fit the anomaly detector. Any preprocessing, feature selection, or model fitting step must respect this separation to avoid using target-test information during training.

## 3. Signal processing and feature engineering

The workflow starts from the dataset's multivariate milling signals. The notebook preprocesses the signals and computes 30 candidate features. A feature-selection stage retains 14 features for the subsequent analysis.

The exact channel definitions, windowing choices, feature equations, and selection procedure are specified by the executable thesis notebook. The notebook is the implementation authority; this document intentionally does not replace those details with assumptions.

## 4. Unsupervised anomaly-detection models

The study evaluates the following model families:

- **Local Outlier Factor (LOF):** estimates local density deviation relative to neighbouring observations.
- **One-Class Support Vector Machine (OCSVM):** learns a boundary around the source data; polynomial and radial-basis-function (RBF) kernels are considered.
- **Isolation Forest:** identifies observations that are easier to isolate through random partitioning.

The models are fitted using the source-tool healthy training data according to the notebook's experiment configuration.

## 5. Evaluation and threshold strategies

The analysis compares oracle-style discrimination with deployable thresholding.

- **Oracle evaluation** uses target labels to assess the best attainable separation under the evaluation procedure. It is a diagnostic upper-bound-style comparison, not a deployable operating procedure.
- **Deployable evaluation** uses a threshold strategy that does not use target-test labels.
- **Feature correction/normalisation** investigates whether reducing source-to-target feature mismatch improves transfer.
- **Warm-up calibration** investigates adapting the target-tool decision threshold using a small initial set of unlabelled target observations.

The thesis also analyses feature-distribution shift using the Kolmogorov–Smirnov (KS) statistic and related empirical comparisons.

## 6. Interpretation

A high oracle F1 alongside a substantially lower deployable F1 indicates that score separation and threshold transfer are not equivalent. The observed shift across the selected features provides evidence that the source and target tools do not share identical feature distributions.

Warm-up calibration improves some reported results, but it changes the deployment assumption: the system is allowed to observe an initial unlabelled portion of the target tool's operation before making subsequent decisions.
