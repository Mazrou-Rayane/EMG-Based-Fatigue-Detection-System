# EMG-Based Muscle Fatigue Detection for Embedded Systems

A machine-learning pipeline for classifying muscle fatigue states from surface electromyography (sEMG), designed with real-time deployment on ESP32-based wearable devices in mind.

## Overview

This project investigates computationally efficient fatigue detection for human–robot collaboration and rehabilitation. It uses classical machine-learning models and engineered signal features rather than relying on computationally expensive end-to-end deep learning.

Two classification tasks are considered:

- **Binary classification:** fatigue with load (FO) versus rest with load (RO).
- **Four-class classification:** fatigue without load (F), rest without load (R), fatigue with load (FO), and rest with load (RO).

## Dataset

The sEMG recordings were collected from the brachioradialis muscle of **15 participants aged 21–57** under controlled laboratory conditions.

The four acquisition conditions were:

| Label | Condition |
|---|---|
| F | Fatigue without load |
| R | Rest without load |
| FO | Fatigue with 1 kg load |
| RO | Rest with 1 kg load |

Signals were recorded using surface electrodes in a forearm armband. The report states that approximately 2,500 signal epochs were available per condition and participant. Only EMG signals were used in this study.

## Processing pipeline

1. Remove long constant segments associated with sensor saturation.
2. Apply a **20–450 Hz bandpass filter**.
3. Segment the signal into windows of 150, 300, and 500 samples (approximately 150, 300, and 500 ms).
4. Extract features from each window.
5. Select informative features and evaluate optional dimensionality-reduction methods.
6. Train and evaluate the classifiers.

### Feature extraction

**Time-domain features**
- Mean Absolute Value (MAV), Root Mean Square (RMS), variance
- Zero Crossing Rate (ZCR), Slope Sign Changes (SSC), Waveform Length (WL)
- Skewness and kurtosis

**Frequency-domain features**
- Median Frequency (MDF), Mean Power Frequency (MPF)
- Dominant frequency and spectral entropy
- Power in low (20–90 Hz), mid (90–150 Hz), and high (150–250 Hz) bands

**Nonlinear features**
- Sample Entropy and Fuzzy Entropy
- Detrended Fluctuation Analysis (DFA)
- Higuchi Fractal Dimension (HFD)

**Additional features**
- Burst count, average burst duration, and inter-burst intervals
- Participant-level activation statistics and fatigue-state context

## Feature selection and models

Mutual-information ranking with `SelectKBest` was used to retain informative features. The report also describes evaluating PCA, ICA, LDA, and Factor Analysis for dimensionality reduction.

Twelve models were evaluated, including:

- Ensemble models: Random Forest, Extra Trees, XGBoost, LightGBM, CatBoost, AdaBoost, and Gradient Boosting.
- Neural models: deep and wide Multi-Layer Perceptrons.
- Classical models: SVM with RBF and polynomial kernels, and Quadratic Discriminant Analysis.

## Evaluation strategy

The report describes a stratified, participant-aware split with 80% training and 20% testing. Metrics include accuracy, macro-F1, per-class precision and recall, per-class accuracy, and confusion matrices.

## Results

### Binary classification (FO vs. RO)

| Window size | Best model | Macro-F1 | Accuracy |
|---:|---|---:|---:|
| 150 samples | Extra Trees | 0.7742 | 77.3% |
| 300 samples | XGBoost | 0.7928 | 79.3% |
| 500 samples | XGBoost | 0.8619 | 86.21% |

The best binary configuration used XGBoost with 500-sample windows. The report gives a tuned configuration of 500 estimators, maximum depth 8, and learning rate 0.03.

### Four-class classification

| Window size | Best model | Macro-F1 | Accuracy |
|---:|---|---:|---:|
| 150 samples | Random Forest | 0.5693 | 56.6% |
| 300 samples | CatBoost | 0.6750 | 67.9% |
| 500 samples | Extra Trees | 0.7736 | 77.42% |

The strongest four-class result was obtained with Extra Trees and 500-sample windows.

## Embedded-system motivation

The target use case is an ESP32 microcontroller embedded in a forearm wearable. The wearable is intended to communicate detected fatigue states to robotic systems so that interaction can adapt to the user's condition.

The report presents the system as designed for resource-constrained real-time deployment; it does not provide a complete measured ESP32 latency or memory benchmark.

## Future work

The report recommends collecting more diverse participant data and testing generalization on participants not seen during training.

## Technologies and methods

- Python
- Surface EMG signal processing
- Classical machine learning and ensemble methods
- Feature engineering and selection
- PCA, ICA, LDA, and Factor Analysis
- ESP32 as the intended embedded target

## Project context

- **Institution:** Center of Advanced Technologies Research (CDTA)
- **Department:** Robotics
- **Supervisor:** Dr. Akli Isma
- **Academic year:** 2025/2026

Exact dependency versions and runnable installation commands are not included in the report.
