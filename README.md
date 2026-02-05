# Credit Risk Modelling

## Project Context
This project was developed during a project/internship engagement with Techneplus Software Pvt. Ltd. It focuses on building and evaluating machine learning models for credit risk prediction. Only non-proprietary and sanitized components are included in this repository.

---

## Overview
This project focuses on building a **credit risk classification model** using real-world LendingClub loan data.  
The objective is to predict whether a loan will **default** or be **fully repaid**, and to understand how different modelling approaches affect performance.

---

## Project Files

- **Initial.ipynb**  
  Initial modelling attempt.  
  Contains basic preprocessing, feature selection, and a baseline model to understand the dataset and establish a reference point.

- **ROCAttempt.ipynb**  
  Improved modelling attempt with a focus on **ROC-AUC** as the primary evaluation metric.  
  Includes better feature handling, encoding, and model tuning compared to the initial attempt.

---

## Dataset

- **Source:** LendingClub Loan Data  
- **Link:** https://www.kaggle.com/datasets/wordsforthewise/lending-club/data  
- **File used:** `accepted_2007_to_2018Q4.csv`

The dataset contains historical loan records along with borrower, loan, and credit-related features.

---

## Problem Statement
Given loan application and credit information, classify loans as:
- **GOOD:** Fully Paid  
- **BAD:** Defaulted or Delinquent

This is treated as a **binary classification problem**.

---

## Evaluation
- The primary focus is on **ROC-AUC**, as it measures how well the model separates risky loans from safe ones.
- Classification reports are also used to observe precision, recall, and F1-score.

---

## Author
Aryaman Roy
