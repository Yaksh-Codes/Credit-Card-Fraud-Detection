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


## 📊 Dataset
The dataset used for this project is the standard Credit Card Fraud Detection dataset. Due to file size constraints, the .csv file is not included in this repository.

You can download the dataset from Kaggle.

Place the creditcard.csv file in the same directory as the notebook to run the code.

⚙️ Installation & Setup
Clone the repository:

Bash
git clone [https://github.com/your-username/Credit-Card-Fraud-Detection.git](https://github.com/your-username/Credit-Card-Fraud-Detection.git)
cd Credit-Card-Fraud-Detection
Install the required dependencies:

Bash
pip install -r requirements.txt
Launch Jupyter Notebook:

Bash
jupyter notebook

* **Important:** In the README template above, find the URL under "Installation & Setup" and change `your-username` to your actual GitHub username.
* Click the green **Commit changes...** button at the top right.

---

### Phase 5: Ignore the Local CSV File
If you ever clone this repository back to your local computer and start using Git through the command line, you want to make sure Git ignores the large CSV file.
* On your GitHub repo page, click on the `.gitignore` file.
* Click the pencil icon to edit it.
* Scroll to the very bottom of the file, add a new line, and type:
  ```text
  # Ignore large dataset
  creditcard.csv

## 📂 Repository Structure
```text
├── notebooks/
│   └── Credit_card_Fraud_Detection.ipynb  # Main analysis and modeling notebook
├── .gitignore                             # Git ignore rules
├── requirements.txt                       # Environment dependencies
└── README.md                              # Project documentation
