# Time-Series Anomaly Detection Pipeline

## Overview
This project implements an anomaly detection pipeline on real-world server metrics to mimic the behavior of industrial sensor data (SCADA/historian streams). The goal is to predict equipment failures or abnormal behavior by identifying rare events that deviate from normal operations.

## Dataset
The project uses the [Numenta Anomaly Benchmark (NAB)](https://github.com/numenta/NAB) dataset, specifically AWS EC2 CPU utilization data. The dataset contains 4,032 data points recorded at 5-minute intervals, characterized by several flat, constant values.

![Dataset Overview](dataset_plot.png)

## Models Evaluated
1. **Robust Z-Score (MAD):** Tested as a baseline statistical method.
2. **Isolation Forest:** An unsupervised tree-based algorithm.
3. **Local Outlier Factor (LOF):** An unsupervised density-based algorithm.

## Methodology & Experiment Setup
To test novelty detection, the data was split into a training set (containing one known anomaly) and a test set (containing one unseen anomaly). The `contamination` parameter was set to `1 / len(train)` to reflect the known proportion of outliers in the training data. 

## Key Findings
*   **Robust Z-Score:** Failed as a reliable detector due to the high frequency of constant values in the dataset, which forced the Median Absolute Deviation (MAD) close to zero, resulting in massive false positives.
*   **Isolation Forest:** Failed to identify the unseen anomaly in the test set, predicting all points as normal.
*   **Local Outlier Factor (LOF):** Successfully identified the unseen anomaly in the test set, achieving a perfect confusion matrix for the novelty detection task.

## Model Results (LOF)
The confusion matrix below demonstrates the Local Outlier Factor (LOF) model successfully identifying the unseen anomaly in the test set with zero false positives.

![LOF Results](lof_results.png)

## Conclusion
The experiment highlights that while Isolation Forest is a popular general-purpose anomaly detector, density-based methods like LOF can be significantly more effective for time-series novelty detection, especially when data contains irregular flat-lines or skewness.
