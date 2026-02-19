# Telco Customer Churn Prediction 📡

This repository contains a Machine Learning project focused on predicting customer churn for a telecommunications company. By identifying customers likely to cancel their service, the company can take proactive steps to improve retention.

## 📌 Project Overview
Customer churn is a major problem in the telecom industry. This project utilizes the **Telco Customer Churn dataset** to build a predictive model that classifies whether a customer will churn based on various demographic, account, and service attributes.

## 📊 Dataset Features
The dataset includes information about:
- **Demographics:** Gender, senior citizen status, partner, and dependents.
- **Services:** Phone service, multiple lines, internet service (DSL, Fiber optic), online security, backup, device protection, and tech support.
- **Account Info:** Tenure, contract type, payment method, paperless billing, monthly charges, and total charges.
- **Target:** `Churn` (Yes/No).

## 🛠️ Tech Stack
- **Language:** Python
- **Libraries:** - `Pandas` & `NumPy` for data manipulation.
  - `Matplotlib` & `Seaborn` for data visualization (EDA).
  - `Scikit-learn` for preprocessing and model building.
  - `XGBoost` for gradient boosting.
  - `Imbalanced-learn (SMOTE)` for handling class imbalance.
  - `Pickle` for model serialization.

## 🚀 Key Steps in the Project
1. **Data Cleaning:** Handling missing values in `TotalCharges` and dropping irrelevant columns like `customerID`.
2. **Exploratory Data Analysis (EDA):** Visualizing distributions and correlations to understand churn drivers.
3. **Feature Engineering:** Using `LabelEncoder` to transform categorical text data into numerical format.
4. **Handling Imbalance:** Applying **SMOTE** to balance the dataset, ensuring the model doesn't ignore the minority (churn) class.
5. **Model Building:** - Decision Tree Classifier
   - Random Forest Classifier
   - XGBoost Classifier
6. **Evaluation:** Assessing performance using Accuracy, Classification Reports, and Confusion Matrices.

## 📈 Results
The models were evaluated to find the best balance between precision and recall.
- **Final Prediction:** The project includes a prediction script that takes customer data and outputs the probability of churn.

## 📂 Repository Structure
```text
├── Untitled0.ipynb        # Main Jupyter Notebook with code and analysis
├── README.md              # Project documentation
└── [Dataset].csv          # The Telco dataset used for training
