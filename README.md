# Credit Card Fraud Detection — Interpretable, Risk-Aware Modeling

This project centers around the analysis of fraud detection in a large imbalanced dataset of real-world transactions where fraud is rare but incredibly expensive.

Rather than focusing on accuracy, the analysis emphasizes **"recall, interpretability, and threshold behavior"** aligning the modeling approach with real business constraints in fraud detection systems.

---

## Project Objectives

- Understand how fraudulent transactions differ from genuine ones
- Determine whether fraud is based upon the value of the transactions or anomalies in behavior
- Build an interpretable baseline model suitable for imbalanced data
- Analyze precision–recall trade-offs using probability thresholds
- Interpret model behavior through coefficients, not black-box predictions

---

## Dataset Overview

- **Dataset**: Credit Card Transactions ([*Kaggle*](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud))
- **Rows**: 284,807 transactions
- **Fraud cases**: 492 (~0.17%)
- **Features**:
  - PCA-transformed behavioral features (`V1`–`V28`)
  - Transaction `Amount`
  - Target variable `Class` (0 = Normal, 1 = Fraud)

> Dataset not included due to GitHub size limits.


---

## Exploratory Data Analysis (EDA)

The EDA phase focuses on identifying **where fraud actually manifests** in the data.

### Key Findings

- The dataset is **severely imbalanced**, making accuracy a misleading metric.
- The fraud transactions do **not involve high amounts**.
  - Despite log transformation, the amount of transaction has considerable overlap among classes.
- Certain PCA features show **extreme distributional shifts** for fraudulent transactions:
  - **V14**, **V12**, **V10**, and **V17**
- Fraud is marked by **unusual transaction behavior**, and not the transaction amount.

These insights directly inform feature selection and modeling strategy.

---

## Feature Selection & Preprocessing

Instead of utilizing all features, the approach purposefully limits the input features to a minimal set that has been found using EDA.

### Selected Features

- **V10, V12, V14, V17** — behavioral anomaly indicators
- **log_amount** — contextual transaction value

This constrained feature set prioritizes:
- Interpretability
- Transparency
- Alignment between EDA and model

---

## Modeling Strategy

A **Logistic Regression** model is used as a strong, interpretable baseline.

### Why Logistic Regression?

- Transparent coefficient interpretation
- Stable under extreme class imbalance
- Well-suited for risk-sensitive decision systems
- Enables **threshold-based decision control**

### Key Modeling Choices

- Stratified train–test split
- Feature scaling via `StandardScaler`
- `class_weight='balanced'` to address imbalance
- Evaluation based on **precision–recall trade-offs**, not accuracy

Accuracy was intentionally avoided.

Primary metrics used:

- **Recall (Fraud)** → ability to catch fraud  
- **Precision (Fraud)** → operational cost of false alarms  
- **Average Precision (PR-AUC)** → ranking quality under imbalance  
- **ROC-AUC** → class separability validation  
- **Confusion Matrix @ custom threshold** → business impact

---

## Threshold Analysis & Evaluation

Several values of the probability threshold were considered in an attempt to strike a balance between precision and recall.

| Threshold | Recall | Precision |
|---------|--------|-----------|
| 0.10 | Extremely High | Very Low |
| **0.20 (Chosen)**| **Very High** | Low |
| 0.30–0.50 | Moderate | Higher Precision |

### Why 0.20?
The chosen threshold priortizes catching fraud:

> It is safer to investigate valid transactions than to miss fraudulent ones.

This reflects real-world fraud detection policy.

---

## ROC-AUC & PR Curve Interpretation

- **ROC-AUC:** Confirms strong class separability  
- **Average Precision:** Confirms effective fraud ranking  
- **Precision–Recall Curve:** Used to guide deployment decisions

Key insight:

The model performs best as a **risk scoring system**, not a strict binary classifier.

---

## Model Interpretation

Coefficient analysis confirms strong alignment with EDA findings:

| Feature | Effect | Interpretation |
|------|------|------|
| **V14** | Strong negative | Primary fraud signal |
| **V12** | Strong negative | Secondary abnormal behavior |
| **V10** | Moderate negative | Supporting indicator |
| **V17** | Mild positive | Contextual signal |
| **log_amount** | Weak positive | Transaction value is not decisive |

This reinforces that **fraud detection is driven by behavioral anomalies**, not transaction size.

---

## Final Takeaways

- Accuracy is not a meaningful metric for fraud detection
- Recall and decision thresholds are more important than the complexity of model
- Logistic Regression remains strong baseline with proper evaluation.
- Fraud detection is fundamentally a **risk management problem**

---

## Project Status

- [x] Exploratory Data Analysis completed  
- [x] Feature selection validated  
- [x] Model trained and interpreted  
- [x] Threshold optimized
- [x] PR & ROC evaluation completed

This project is considered complete for its current scope.

---

## Future Improvements

- Advanced resampling techniques (SMOTE, undersampling)
- Cost-sensitive learning approaches
- Tree-based or ensemble models
- Temporal fraud modeling

---

## Key Skills Demonstrated

- Imbalanced classification
- Threshold optimization
- Precision-Recall evaluation
- Model interptability
- Business-aligned decision making
- End-to-end ML workflow design

📌 Note

*This project is part of my machine learning journey. Feedback are always welcome*.

— **Ghost**