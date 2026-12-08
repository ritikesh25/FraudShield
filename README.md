# FraudShield 💳

A machine learning web application for real-time credit card fraud and anomaly detection, built with **Scikit-Learn**, **XGBoost**, and **Streamlit**.

**Author:** [ritikesh25](https://github.com/ritikesh25)

## Overview

FraudShield evaluates multiple supervised classification algorithms on transaction timing, PCA-transformed behavioral features (`V1`–`V5`), and transaction amount to classify whether a transaction is legitimate or potentially fraudulent, complete with risk-level indicators and prediction confidence scores.

## Features

- **Real-Time Inference UI**: Streamlit dashboard with intuitive domain labels for transaction parameters, risk level classification (`Low Risk` / `High Risk`), and model confidence scores.
- **Fault-Tolerant Asset Loading**: Graceful handling of dependency checks, scaler loading, and model inference via `joblib`.
- **Multi-Model Benchmarking**: Compares 7 classifiers in `model.ipynb` using an 80/20 train-test split after `StandardScaler` preprocessing.

## Model Benchmarks

| Classifier | Accuracy |
| :--- | :---: |
| **Random Forest** *(Selected)* | **98.0%** |
| Extra Trees | 98.0% |
| K-Nearest Neighbors | 98.0% |
| XGBoost | 98.0% |
| AdaBoost | 97.5% |
| Decision Tree | 97.0% |
| Gradient Boosting | 97.0% |

## Input Features

| Feature | Description |
| :--- | :--- |
| `Time` | Seconds elapsed since the first recorded transaction |
| `V1`–`V5` | PCA-transformed behavioral, activity, security, and context vectors |
| `Amount` | Transaction amount (`$`) |
| `Class` | Target label (`0` = Legitimate, `1` = Fraudulent) |

## Project Structure

```text
FraudShield/
├── app.py                              # Streamlit web application
├── model.ipynb                         # EDA, preprocessing, training & export
├── credit_card_fraud_synthetic.csv     # Transaction dataset
├── final_model.pkl                     # Trained Random Forest classifier
├── scaler.pkl                          # Fitted StandardScaler
├── columns.pkl                         # Feature column names
├── requirements.txt                    # Python dependencies
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/ritikesh25/FraudShield.git
cd FraudShield
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Streamlit app

```bash
streamlit run app.py
```

## Tech Stack

- **ML & Data**: `scikit-learn`, `xgboost`, `numpy`, `pandas`, `joblib`
- **Web App**: `streamlit`
