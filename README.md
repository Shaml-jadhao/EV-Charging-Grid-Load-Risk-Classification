# EV Charging Station Usage & Grid Load Risk Classification

A Machine Learning project that analyzes EV charging station usage and classifies grid-load risk into Low, Medium, and High categories.

## Project Overview

The increasing adoption of Electric Vehicles (EVs) creates additional electricity demand. Understanding charging patterns and grid-load conditions can help identify periods of higher electricity demand.

This project uses machine learning classification algorithms to analyze synthetic EV charging station data and identify grid-load risk levels.

## Problem Statement

To develop a multiclass classification model that identifies grid-load risk based on EV charging activity, energy demand, and renewable energy usage.

## Dataset

- **Records:** 2,800 hourly observations
- **Data Type:** Synthetic dataset
- **Target Variable:** `peak_load_risk`
- **Classes:** Low, Medium, High

### Key Features

- Station Type
- Vehicles Charged
- Average Charging Duration
- Energy Dispensed
- Grid Load
- Renewable Energy Usage
- Date and Time Features

## Exploratory Data Analysis

Performed:
- Distribution analysis
- Boxplots and outlier detection
- Correlation analysis
- Feature relationships using scatterplots
- Risk class distribution analysis
- Group-wise analysis by station type

## Machine Learning Models

The following classification algorithms were trained and compared:

1. Logistic Regression
2. Decision Tree
3. Random Forest

Permutation Importance was used for feature selection, followed by hyperparameter tuning using GridSearchCV.

## Final Model Performance

The tuned Logistic Regression model achieved:

| Metric | Score |
|---|---:|
| Accuracy | 83.57% |
| Macro Precision | 81% |
| Macro Recall | 82% |
| Macro F1-Score | 82% |
| Macro ROC-AUC (OvR) | 95.37% |

### Class-wise F1 Scores

| Risk Category | F1-Score |
|---|---:|
| High | 0.81 |
| Low | 0.91 |
| Medium | 0.73 |

## Key Findings

- Grid load and energy demand were among the most important features.
- The model performed best in identifying Low-risk observations.
- Medium-risk observations were comparatively more challenging to classify.
- Renewable energy usage showed a negative relationship with the encoded risk category in the exploratory analysis.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Jupyter Notebook

## Project Structure

```text
EV-Charging-Grid-Load-Risk-Classification/
│
├── EV_Charging_Risk_Classification.ipynb
├── ev_charging_station_usage_grid_load.csv
├── README.md
└── requirements.txt
```

## Limitations

- The dataset is synthetic and does not represent validated real-world EV charging station operations.
- The model classifies observed grid-load risk conditions; it is not a future grid-load forecasting system.
- Performance on real-world data may differ from the reported results.

## Future Improvements

- Validate the model using real-world EV charging data.
- Explore time-series forecasting for future grid-load prediction.
- Develop an interactive dashboard for visualizing charging demand and risk levels.
