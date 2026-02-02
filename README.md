# IoMT Intrusion Detection with an Artificial Immune System (AIS)

## Overview
This project implements an Artificial Immune System (AIS) / negative-selection approach to detect attacks in IoMT network traffic. Benign traffic is treated as the “self” set, and detectors are generated to identify out-of-distribution (attack) behavior based on distance thresholds.

A PCA-based visualization is included to show benign vs attack samples alongside learned detectors in 2D.

## Method
- Load IoMT train/test traffic data (WiFi + MQTT)
- Encode labels: Benign = 0, Attack = 1
- Build a benign “self set” from training data
- Generate negative-selection detectors outside the self set
- Classify test samples as Attack if close to any detector
- Evaluate with confusion matrix + classification report
- Visualize in PCA space (standardize → PCA(2))

## Notebook
All preprocessing, training, evaluation, and plots are contained in:
- `notebooks/AIS_v5_with_IoMT_visualizations.ipynb`

## Data
The notebook expects parquet files at:
- `./data/cic_iomt_2024_wifi_mqtt_train.parquet`
- `./data/cic_iomt_2024_wifi_mqtt_test.parquet`

Raw data is not included in this repo (size/licensing). Update the paths in the notebook to match your environment.

## Tech Stack
Python, NumPy, pandas, scikit-learn, SciPy, matplotlib

## Next Steps
- Replace fixed thresholds with calibration (e.g., percentile-based)
- Compare to baselines (logistic regression / random forest / one-class SVM)
- Add ROC/AUC and precision-recall curves
