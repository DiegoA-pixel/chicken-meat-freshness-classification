# Sensor-Based Chicken Meat Freshness Classification

## Overview

This project focuses on classifying chicken meat freshness using sensor-based data (Volatile Organic Compounds - VOC signals).
It simulates an electronic nose (e-nose) system that detects patterns related to meat degradation over time.

The project follows an end-to-end data science workflow, including SQL data processing, data analysis, and machine learning modeling.

---

## Project Pipeline

* SQL → Initial data loading and exploration
* Pandas → Data cleaning and preparation
* Machine Learning → Model training and evaluation

---

## Dataset

The dataset used in this project is publicly available on Kaggle:

https://www.kaggle.com/datasets/ziya07/chicken-meat-freshness-dataset

### Description

* 10 sensor features (`Sensor_1` to `Sensor_10`) representing simulated VOC signals
* Statistical features:

  * `Mean_Value`
  * `Variance`
* Target variable combining:

  * Meat condition: Fresh or Frozen-Thawed
  * Shelf-life stage: Day 0, 2, 4, 6, 8

### Example target classes:

* `Fresh_Day0`
* `FrozenThawed_Day6`

This is a multi-class classification problem (10 classes).

---

## Technologies Used

* Python
* Pandas
* NumPy
* SQLite
* Scikit-learn
* Matplotlib

---

## How to Run the Project

1. Download the dataset from Kaggle
2. Place the file `chicken_meat_freshness.csv` in the root directory of the project
3. Run the notebook or Python script

---

## Project Structure

project/
│
├── notebook.ipynb
├── README.md
├── requirements.txt
└── data/ (not included)

---

## Key Steps

### 1. Data Exploration (SQL)

* Class distribution analysis
* Category balance
* Sensor behavior trends

### 2. Data Preparation (Pandas)

* Feature selection
* Target encoding
* Train-test split

### 3. Modeling

#### Logistic Regression (Baseline)

* Captures linear relationships
* Performance: ~72% accuracy

#### Random Forest

* Captures non-linear relationships
* Performance: 100% accuracy

---

## Results

* Logistic Regression struggled with class separation
* Random Forest achieved perfect classification
* Feature importance shows strong contribution from sensor signals

---

## Feature Importance Insights

* `Mean_Value` is the most important feature
* Individual sensors also contribute significantly
* `Variance` has negligible importance

---

## Visualizations

* Feature importance plot
* Sensor trends across freshness levels
* Correlation matrix

---

## Key Insights

* Sensor data strongly correlates with meat freshness
* Clear patterns make classes highly separable
* Non-linear models perform significantly better

---

## Limitations

* Dataset is simulated
* Highly structured and clean
* Real-world data would include noise and variability

---

## Future Work

* Apply models to real-world food quality datasets
* Experiment with advanced models (e.g., XGBoost, Neural Networks)
* Feature engineering and dimensionality reduction

---

## Conclusion

This project demonstrates how sensor-based data can be used to classify food freshness using machine learning.
It highlights the importance of model selection and the impact of data quality on performance.

---

## Author

Diego Arevalo
