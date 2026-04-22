# Credit Card Fraud Detection 💳

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Processing-green.svg)

## 📌 Project Overview
This project builds a machine learning classification model to detect fraudulent credit card transactions. Due to the highly imbalanced nature of fraud datasets (where legitimate transactions far outnumber fraudulent ones), this analysis focuses on robust data preparation and evaluating model performance using precision, recall, and F1-scores alongside standard accuracy.

## 🚀 Key Features
- **Data Preprocessing:** Dropped irrelevant features (e.g., the `Time` column) to streamline the model.
- **Predictive Modeling:** Implemented a **Logistic Regression** classifier using `scikit-learn` to identify fraudulent activity.
- **Model Evaluation:** Evaluated the model achieving a ~91.88% accuracy rate, with a detailed breakdown of precision and recall to understand the model's effectiveness on the minority class.

## 🛠️ Tech Stack
- **Data Manipulation:** `pandas`, `numpy`
- **Machine Learning:** `scikit-learn` (`LogisticRegression`, `train_test_split`, `classification_report`)

## 📂 Repository Structure
```text
├── notebooks/
│   └── Credit_card_Fraud_Detection.ipynb  # Main analysis and modeling notebook
├── .gitignore                             # Git ignore rules
├── requirements.txt                       # Environment dependencies
└── README.md                              # Project documentation
