# Fraud-Detection-Lightgbm
Fraud-Detection-Lightgbm using ML: This project builds a fraud detection system using LightGBM to identify suspicious transactions. Includes data cleaning, handling imbalance, ROC/PR evaluation, and SHAP explainability. Helps financial institutions proactively reduce losses and improve trust.
 The system handles class imbalance, identifies key fraud patterns, and provides explainable insights via SHAP values.

---

## Table of Contents

* [Overview](#overview)
* [Features](#features)
* [Dataset](#dataset)
* [Installation](#installation)
* [Usage](#usage)
* [Model](#model)
* [Results](#results)
* [Contributing](#contributing)
* [License](#license)

---

## Overview

Financial fraud detection is critical for banking security. This project uses machine learning to classify transactions as fraudulent or legitimate. LightGBM is used for modeling due to its efficiency on large datasets and its ability to handle non-linear patterns. SHAP explainability is applied to understand feature influence and support decision-making.

---

## Features

* Detects fraudulent transactions in banking data.
* Handles highly imbalanced datasets with `scale_pos_weight`.
* Uses LightGBM for fast, accurate modeling.
* Provides feature importance and SHAP-based interpretability.
* Visualizations include ROC, PR curves, and feature influence plots.

---

## Dataset

* **File:** `Fraud.csv`
* **Shape:** 3,762,997 rows × 11 columns
* **Target Column:** `isFraud`
* **Columns:**

  * `step`, `type`, `amount`, `nameOrig`, `oldbalanceOrg`, `newbalanceOrig`,
    `nameDest`, `oldbalanceDest`, `newbalanceDest`, `isFraud`, `isFlaggedFraud`
* Place dataset in `/content/Fraud.csv` (or modify `DATA_PATH` accordingly).

---

## Installation

### Prerequisites

Make sure you have installed:

* Python 3.x
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* LightGBM
* SHAP

Install dependencies:

```bash
pip install lightgbm shap scikit-learn pandas numpy matplotlib
```

---

## Usage

Clone the repository:

```bash
git clone https://github.com/your-username/Fraud-Detection-LightGBM.git
cd Fraud-Detection-LightGBM
```

Run the main notebook/script:

```bash
# Example for Colab or Jupyter
!python main.py
```

Outputs:

* Dataset summary and cleaning logs
* Model training progress (LightGBM eval metrics)
* ROC-AUC, PR-AUC, Precision, Recall, F1-score
* Feature importance and SHAP plots

---

## Model

* **Model:** LightGBM Classifier
* **Training:**

  * Drop ID-like columns (`nameOrig`, `nameDest`)
  * Convert categorical columns to `category` dtype
  * Train/validation split (80/20 stratified)
  * Handle class imbalance via `scale_pos_weight`
* **Evaluation:** ROC-AUC, PR-AUC, classification metrics, and visualizations

---

## Results

* **ROC-AUC:** 0.914
* **PR-AUC:** 0.0056
* **Precision & Recall:** Optimizable via threshold
* Feature importance highlights top predictors (transaction amount, type, balance changes)
* SHAP summary plots reveal how features influence fraud likelihood
* Visualizations help understand model behavior and support domain decisions

---


