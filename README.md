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

- **Dataset**: Credit Card Transactions (*Kaggle*)
- **Rows**: 284,807 transactions
- **Fraud cases**: 492 (~0.17%)
- **Features**:
  - PCA-transformed behavioral features (`V1`–`V28`)
  - Transaction `Amount`
  - Target variable `Class` (0 = Normal, 1 = Fraud)

> Dataset not included due to GitHub size limits. Download from [Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)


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
- Coefficient-level understanding
- Alignment between EDA insights and model behavior

---

## Modeling Strategy

A **Logistic Regression** model is used as a strong, interpretable baseline.

### Why Logistic Regression?

- Transparent coefficient interpretation
- Stable under extreme class imbalance
- Well-suited for risk-sensitive decision systems
- Enables threshold-based control over recall and precision

### Key Modeling Choices

- Stratified train–test split
- Feature scaling via `StandardScaler`
- `class_weight='balanced'` to address imbalance
- Evaluation based on **precision–recall trade-offs**, not accuracy

---

## Threshold Analysis & Evaluation

Several values of the probability threshold were considered in an attempt to strike a balance between precision and recall.

| Threshold | Recall | Precision |
|---------|--------|-----------|
| 0.1 | Very High | Very Low |
| 0.2 | High | Low |
| 0.3–0.5 | Moderate | Improving |

The selected threshold of **0.2** allows for prioritizing recall, accepting false positives to minimize the likelihood of fraud cases being missed.

This reflects real-world fraud systems, where:
> It is safer to investigate valid transactions than to miss fraudulent ones.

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
- Logistic Regression is still a strong baseline model when combined with good EDA
- Fraud detection is fundamentally a **risk management problem**, not a pure prediction task

---

## Project Status

✅ Exploratory Data Analysis completed  
✅ Feature behavior understood  
✅ Model trained and interpreted  
✅ Threshold trade-offs analyzed  

This project is considered complete for its current scope.

---

## Future Improvements

- Advanced resampling techniques (SMOTE, undersampling)
- Cost-sensitive learning approaches
- Tree-based or ensemble models
- Temporal and sequential fraud modeling
- Deployment-oriented threshold optimization

---

## Key Skills Demonstrated

- Imbalanced classification
- Risk-aware model evaluation
- Interpretability-focused modeling
- Business-aligned decision making
- End-to-end ML workflow design

📌 Note

*This project is part of my learning journey in data analysis and machine learning. Feedback and suggestions are always welcome*.

— **Ghost**