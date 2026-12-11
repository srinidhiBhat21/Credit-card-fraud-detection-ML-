# Credit Card Fraud Detection 💳

## Project Overview

Credit card fraud detection is an important application of data analytics and machine learning in the financial industry.

The objective of this project is to analyze credit card transaction data, identify patterns associated with fraudulent activities, and build a machine learning classification model to detect potentially fraudulent transactions.

This project covers Exploratory Data Analysis (EDA), feature engineering, handling imbalanced datasets, Logistic Regression and model evaluation.

## Objectives

- Understand transaction patterns and fraudulent activities.
- Perform data cleaning and exploratory data analysis.
- Identify factors associated with fraudulent transactions.
- Engineer meaningful features from transaction timestamps and customer information.
- Understand and handle class imbalance.
- Build a Logistic Regression classification model.
- Evaluate model performance using appropriate classification metrics.

## Dataset

**Source:** [Credit Card Fraud Detection Dataset – Kaggle](https://www.kaggle.com/datasets/kartik2112/fraud-detection)

The dataset contains simulated credit card transactions, including legitimate and fraudulent transactions.

The dataset is divided into:
- `fraudTrain.csv` – Training dataset.
- `fraudTest.csv` – Testing dataset.

### Important Features

| Feature | Description |
|---|---|
| trans_date_trans_time | Transaction date and time |
| cc_num | Credit card number |
| merchant | Merchant involved in the transaction |
| category | Transaction category |
| amt | Transaction amount |
| gender | Customer gender |
| city | Customer city |
| state | Customer state |
| city_pop | Population of the transaction location |
| job | Customer occupation |
| dob | Customer date of birth |
| is_fraud | Target variable (0 = Non-Fraud, 1 = Fraud) |

## Tools & Technologies

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib & Seaborn** – Data visualization
- **Scikit-learn** – Machine learning and evaluation
- **Imbalanced-learn** – Handling imbalanced datasets
- **Jupyter Notebook** – Development environment

## Project Workflow

### 1. Data Loading & Inspection

- Loaded training and testing datasets.
- Examined dataset dimensions and data types.
- Checked missing values and duplicate records.
- Reviewed numerical and categorical variables.

### 2. Exploratory Data Analysis (EDA)

Performed analysis to understand fraudulent transaction patterns.

The analysis included:

- Fraud vs non-fraud transaction distribution.
- Transaction amount distribution.
- Transaction frequency by credit card.
- Fraud patterns across gender and transaction categories.
- Category-wise fraudulent transaction percentages.
- Age group-wise fraud analysis.
- Fraudulent activities across transaction hours.
- Monthly and weekday-wise fraud analysis.
- State-wise and city-wise fraud patterns.
- Merchant-wise and occupation-wise fraud analysis.
- Transaction amount and city population grouping.

### 3. Feature Engineering

Created additional features to improve the model's ability to identify transaction patterns.

- `age` – Customer age calculated using date of birth and transaction year.
- `hrs` – Hour of the transaction.
- `month` – Transaction month.
- `weekday` – Day of the week.
- `amt_log` – Log-transformed transaction amount using `log1p()`.

### 4. Handling Imbalanced Data

The training dataset contains a significant class imbalance.

Initial training distribution:

| Class | Transactions | Percentage |
|---|---:|---:|
| Non-Fraud | 1,289,169 | 99.42% |
| Fraud | 7,506 | 0.58% |

To address this imbalance, RandomOverSampler from Imbalanced-learn was incorporated into the training pipeline.

Oversampling was applied only to training data, keeping the test dataset unchanged.

### 5. Model Building

Implemented **Logistic Regression** using Scikit-learn.

The model pipeline includes:

- StandardScaler for numerical features.
- OneHotEncoder for categorical features.
- RandomOverSampler for class balancing.
- Logistic Regression for binary classification.

Selected input features:

- Transaction amount (log-transformed)
- City population
- Customer age
- Transaction hour
- Transaction month
- Weekday
- Transaction category
- Gender
- State

Target variable: `is_fraud`

### 6. Model Evaluation

Evaluated the model using the following metrics:

| Metric | Purpose |
|---|---|
| Accuracy | Measures overall prediction correctness |
| Precision | Measures how many predicted fraud cases are actually fraudulent |
| Recall | Measures how many actual fraud cases are detected |
| F1 Score | Balances precision and recall |
| ROC-AUC | Measures the model's ability to distinguish between classes |
| PR-AUC | Evaluates precision-recall performance, particularly useful for imbalanced datasets |

## Model Performance

### Logistic Regression – Initial Results

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 80.87% |
| Precision | 1.42% |
| Recall | 71.05% |
| F1 Score | 2.79% |
| ROC-AUC | 84.27% |
| PR-AUC | 11.11% |

**Observations:**

- The model achieved 80.87% accuracy.
- It detected approximately 71% of actual fraudulent transactions.
- Precision was relatively low, indicating a high number of false positive predictions.
- The difference between recall and precision highlights the challenges of fraud detection with highly imbalanced data.

These results provide a baseline for further model improvement.

## Key Learnings

- Understanding highly imbalanced datasets.
- Performing exploratory analysis on large transaction datasets.
- Extracting useful features from date and time variables.
- Applying encoding and feature scaling.
- Implementing oversampling techniques.
- Building machine learning pipelines.
- Understanding the importance of precision, recall and F1-score in fraud detection.
- Evaluating machine learning models beyond accuracy.

## Future Improvements

- Experiment with Random Forest Classifier.
- Implement XGBoost Classifier.
- Compare different sampling techniques.
- Perform hyperparameter tuning.
- Optimize the classification threshold.
- Reduce false positive predictions while maintaining good fraud detection recall.
- Compare model performance using ROC-AUC and PR-AUC.

*Note: The dataset files are not included in this repository. Download them from the Kaggle source.*

## Conclusion

This project provided practical experience in applying data analytics and machine learning to a real-world financial problem.

The initial Logistic Regression model established a baseline and highlighted why accuracy alone is not sufficient for evaluating fraud detection systems.

Further experimentation with classification algorithms and threshold optimization can help improve the model's performance.

---

**Author:** Srinidhi Bhat

**GitHub:** [github.com/srinidhiBhat21](https://github.com/srinidhiBhat21)

**Technologies:** Python | Pandas | NumPy | Seaborn | Matplotlib | Scikit-learn | Imbalanced-learn
