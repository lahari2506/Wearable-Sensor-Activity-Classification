# Wearable Sensor Activity Classification

A machine learning project focused on classifying human activities using wearable sensor data.

## Project Overview

This project uses time-series data collected from wearable sensors to classify 12 different human activities. The dataset consists of sensor signals with 250 time samples and 23 channels per sample.

The objective is to extract meaningful features from sensor signals and build a classification model capable of identifying activities accurately.

## Repository Contents

- `train/` – Training dataset
- `test/` – Test dataset
- `final_code` – Final model implementation
- `submission.csv` – Predictions submitted to the Kaggle competition

## Methodology

1. Data loading and preprocessing
2. Missing-value handling and noise reduction
3. Statistical and frequency-domain feature extraction
4. Sensor magnitude and correlation-based feature engineering
5. Feature standardization
6. Random Forest-based classification
7. Prediction generation and Kaggle submission

## Results

- **Training Accuracy:** 98%
- **Kaggle Leaderboard Score:** 100%
- **Leaderboard Rank:** 6th Place 🏆

## Technologies Used

- Python
- NumPy
- Pandas
- SciPy
- Machine Learning
- Random Forest

## Kaggle Submission

The final predictions are available in [`submission.csv`](submission.csv).

## Author

**Lahari Yella**  
ECE Undergraduate, IIT Jodhpur

[GitHub Profile](https://github.com/lahari2506)
