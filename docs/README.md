# Explainable Anomaly Detection on ECG5000

A reproducible machine-learning project that compares **Isolation Forest** and **Local Outlier Factor (LOF)** for anomaly detection on the ECG5000 time-series dataset, then studies how the two detectors explain their anomaly scores.

## Project objectives

1. Train unsupervised anomaly detectors using normal ECG examples.
2. Compare detector performance on the held-out ECG5000 test set.
3. Examine where the detectors agree and disagree.
4. Study model-score explanations using global score sensitivity, local feature ablation, and SHAP.
5. Measure explanation agreement, ranking stability, and computational runtime.

## Dataset

The project uses ECG5000, a univariate time-series dataset containing 5,000 ECG sequences. Each sequence contains 140 time-point values and has one of five original class labels (1–5). The supplied split contains 500 training examples and 4,500 test examples.

For this project's binary anomaly-detection protocol, **class 1 is treated as the normal reference class and classes 2–5 are grouped as abnormal**. This is a benchmark-label mapping for the experiment; it is not a clinical diagnosis and the model outputs must not be used for medical decisions.

The notebook downloads the two `.ts` files and checks their MD5 checksums before parsing them. If automatic download fails, follow the fallback instructions printed by the notebook and place both files in `ecg5000_data/`.

## Methods at a glance

- **Detectors:** Isolation Forest and novelty-mode Local Outlier Factor.
- **Training protocol:** models are fitted on a normal-only fitting subset; a separate normal calibration subset is used to set score thresholds. The same fitted models are retained when scoring the test set so the calibration thresholds remain aligned with the fitted detectors.
- **Score direction:** scores are oriented so that a larger value means more anomalous.
- **Explanation methods:** global permutation-based score sensitivity, local feature ablation, and SHAP permutation explanations.
- **Explanation analysis:** top-feature overlap / rank agreement, stability across repeated seeds, and runtime.

Permutation sensitivity and ablation describe how a model's anomaly score responds to input perturbations. They are not causal explanations. The 140 input features represent positions in the ECG sequence, not independently validated clinical biomarkers.

