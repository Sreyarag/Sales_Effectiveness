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

Records with Open status were excluded from model training because their
