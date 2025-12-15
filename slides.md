---
theme: seriph
title: ANN2 – CNN & CNN–LSTM for HAR on CAPTURE-24
author: Ogün Yilmaz
transition: fade

---

# CNN and CNN–LSTM for HAR

## CAPTURE-24 Dataset

**ANN2 Project Outline**  
Ogün Yilmaz

---

## Problem & Motivation

**Human Activity Recognition (HAR)** aims to classify short segments of wearable sensor data  
(e.g. wrist-worn accelerometers) into activities such as walking, standing, and sitting.

Free-living HAR is challenging due to:

- high inter-individual variability in movement
- sensor noise
- strong class imbalance
- frequent short activity transitions

**Goal:** analyse robust temporal modelling under realistic conditions.

---

## Dataset: CAPTURE-24

<br/>

- **151** adult participants
- **24h** free-living recordings
- wrist accelerometer at **100 Hz**
- **camera-verified activity annotations**

We follow the **official CAPTURE-24 pipeline**:

- preprocessing, windowing, label assignment
- participant-independent train/test splits
- official baseline models

Repo: https://github.com/OxWearables/capture24

(Chan et al., 2024)

---

## Intended Model Type / Architecture

<br/>

### Baseline: 1D-CNN

- fixed windows: **8–10 seconds**  
  (~800–1000 samples)
- learns **local temporal patterns**
- stacked convolution, activation, pooling layers

<br/>

### Extended: CNN–LSTM

- LSTM applied to CNN feature representations
- models **longer-range temporal dependencies**
- improves stability around activity transitions

(Ordóñez & Roggen, 2016)

---

## Evaluation Metrics & Baselines

<br/>

### Metrics

- Macro F1 score
- Balanced accuracy
- Cohen’s κ
- Matthews Correlation Coefficient (MCC)
- Class-wise confusion matrices

<br/>

### Baselines (official CAPTURE-24 repo)

- Random Forest
- XGBoost
- Recurrent Neural Network (RNN)

(Hossain et al. provide general HAR benchmarking context)

---

## Research Questions

<br/>

- **RQ1:** Can we construct a 1D-CNN architecture optimized for free-living accelerometer signals within the CAPTURE-24 preprocessing pipeline?
- **RQ2:** Does augmenting a CNN with an LSTM layer improve temporal modelling and overall HAR performance compared to a pure CNN?
- **RQ3:** Which activity classes benefit most from temporal modelling, particularly around transitions?
- **RQ4:** How does the CNN–LSTM model compare to classical ML baselines and the official RNN baseline under identical evaluation metrics?

---

## Analysis Focus

Beyond overall accuracy, we analyse:

- class-wise confusion patterns
- performance differences between CNN and CNN–LSTM
- robustness in **transition-heavy windows**
  (e.g. sit → stand, stand → walk)

**Aim:** understand _where_ temporal modelling helps in free-living HAR.

---

## Expected Contributions

<br/>

- robust CNN–LSTM HAR model for free-living wrist accelerometer data
- fair benchmarking using the official CAPTURE-24 pipeline
- insight into temporal structure and transition-related errors
- clear, interpretable class-specific error analysis

---

## References

<br/>

- Chan, S. et al. (2024). _CAPTURE-24: A large dataset of wrist-worn activity tracker data collected in the wild._ Scientific Data.
- OxWearables (2024). _CAPTURE-24 Dataset Repository._
- Ordóñez, F. J. & Roggen, D. (2016). _CNN–LSTM for wearable HAR._ Sensors.
- Hossain, M. M. et al. _Benchmarking Classical, Deep, and Generative Models for HAR._

---

# Thank You

Questions?
