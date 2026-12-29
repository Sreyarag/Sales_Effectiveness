# Sales Effectiveness Prediction

## Project Overview

This project focuses on analyzing sales lead data and developing a Machine Learning model to classify leads into **High Potential** and **Low Potential** categories.

The project was carried out as part of the DataMites client project for **FicZon Inc.**, an IT solutions provider. The objective is to help the sales team prioritize leads and improve sales effectiveness through data-driven insights.

## Problem Statement

FicZon Inc. generates leads through various digital platforms and its website. Manually categorizing a large number of leads can be time-consuming and may result in inconsistent prioritization.

This project uses machine learning techniques to analyze historical sales data and predict lead potential, supporting better sales follow-up decisions.

## Objectives

- Perform Exploratory Data Analysis (EDA) to understand sales lead patterns.
- Clean and preprocess the sales dataset.
- Identify important features influencing lead classification.
- Build and evaluate multiple classification models.
- Perform hyperparameter tuning to improve model performance.
- Select the best-performing model based on evaluation metrics.
- Predict the potential categories of Open leads.

## Dataset Description

The dataset was retrieved from a MySQL database and initially contained **7,422 records and 9 columns**.

| Column | Description |
|---|---|
| Created | Lead creation date and time |
| Product_ID | Product identifier |
| Source | Lead generation source |
| Mobile | Customer mobile information |
| EMAIL | Customer email information |
| Sales_Agent | Assigned sales agent |
| Location | Geographical location |
| Delivery_Mode | Delivery mode |
| Status | Lead status |

### Target Variable

The target variable was created from the existing Status column.

- **High Potential (1):** Potential, In Progress Positive, Converted.
- **Low Potential (0):** Junk Lead, Not Responding, In Progress Negative, Lost, Just Enquiry, Long Term.

Records with Open status were excluded from model training because their outcomes were unknown and retained for prediction.

After duplicate removal and target preparation:
- Labeled records: 7,340
- Open leads reserved for prediction: 80

## Technologies Used

- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- MySQL
- SQLAlchemy

## Project Workflow

1. Data Collection using MySQL.
2. Data Understanding and Exploration.
3. Data Cleaning and Preprocessing.
4. Exploratory Data Analysis.
5. Feature Engineering.
6. Categorical Encoding and Feature Scaling.
7. Model Building.
8. Model Evaluation.
9. Hyperparameter Tuning.
10. Feature Importance Analysis.
11. Final Model Selection.
12. Prediction on Open Leads.

## Machine Learning Algorithms

The following classification algorithms were implemented:

- Logistic Regression
- Decision Tree
- Random Forest
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Gradient Boosting

GridSearchCV was used for hyperparameter tuning of Logistic Regression and SVM.

## Model Performance

The tuned SVM model was selected as the final model based on its F1 score and recall for the High Potential class.

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 71.39% |
| Precision | 51.70% |
| Recall | 72.56% |
| F1 Score | 60.38% |
| ROC-AUC | 79.79% |

## Prediction Results

The final tuned SVM model was applied to 80 Open leads.

| Predicted Category | Number of Leads |
|---|---:|
| High Potential | 7 |
| Low Potential | 73 |
| **Total** | **80** |

These are model-generated predictions and have not been verified against actual lead outcomes.

## Key Findings

- Product ID and Month were among the most influential individual features according to permutation importance.
- Delivery Mode, Location, Sales Agent, and Lead Source also contributed to model predictions.
- The tuned SVM model achieved a recall of 72.56% for High Potential leads.
- The model can support sales teams in prioritizing leads for further follow-up.

## Limitations

- The dataset contains an imbalance between High Potential and Low Potential leads.
- Missing values were present in several categorical features.
- Some potentially useful customer engagement information was unavailable.
- The model's performance can be improved further.
- Predictions for Open leads cannot be evaluated until their actual outcomes are known.

## Future Scope

- Explore advanced algorithms such as XGBoost and LightGBM.
- Incorporate customer interaction and engagement data.
- Improve model performance through feature selection and threshold optimization.
- Develop an interactive dashboard using Power BI.
- Integrate the model into a web application for real-time lead classification.
- Retrain the model periodically using updated sales data.

## Conclusion

This project demonstrates the application of machine learning in sales lead classification. By analyzing historical sales data and developing a classification model, the project provides a data-driven approach to identifying potential leads.

The selected SVM model can assist the sales team in organizing follow-up priorities and making more informed decisions.

---

**Project Category:** Data Science / Machine Learning

**Client:** FicZon Inc.

**Project Reference:** PRCL-0019 – Sales Effectiveness
