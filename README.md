# Bank Marketing Campaign Prediction

## Project Overview
This project uses Machine Learning to predict whether a customer will subscribe to a bank's term deposit based on customer information, campaign details, and economic indicators.

## Problem Statement
Banks conduct marketing campaigns to attract customers. Identifying customers who are more likely to subscribe can help improve campaign efficiency.

## Dataset
- Source: UCI Machine Learning Repository
- Dataset: Bank Marketing
- Target Variable: `y`
- Classes: `yes` and `no`

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib
- Jupyter Notebook

## Machine Learning Algorithm
Gradient Boosting Classifier

## Project Workflow
1. Data Loading
2. Exploratory Data Analysis
3. Data Preprocessing
4. Feature Encoding and Scaling
5. Train-Test Split
6. Model Training
7. Model Prediction
8. Model Evaluation
9. Handling Class Imbalance
10. Feature Importance Analysis

## Model Performance

| Metric | Original Model | Weighted Model |
|---|---:|---:|
| Accuracy | 90% | 84% |
| YES Precision | 67% | 37% |
| YES Recall | 23% | 66% |
| YES F1-score | 0.35 | 0.48 |
| ROC-AUC | 0.809 | 0.813 |

## Key Findings
- The weighted model improved recall for the minority YES class.
- Sample weighting helped the model identify more potential subscribers.
- Economic indicators were among the most influential features.

## Model Limitations
- The dataset contains imbalanced target classes.
- The weighted model produces false positives.
- Feature importance does not establish causation.
- Further validation and hyperparameter tuning are needed.

## Project Files
- `bank-marketing-prediction.ipynb` – Complete project notebook.
- `bank_marketing_model.pkl` – Trained weighted model.

## Conclusion
This project demonstrates how Gradient Boosting and class balancing can be used to predict customer subscription behaviour. The weighted model achieved better recall for potential subscribers, making it a useful alternative when identifying more potential customers is the priority.

## Author
Sahithi Sankoji