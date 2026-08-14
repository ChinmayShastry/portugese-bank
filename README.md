# Bank Marketing — Term Deposit Prediction

Predicting which customers will subscribe to a term deposit, from a
Portuguese bank's direct marketing campaign data.

## Overview

Banks calling every customer wastes budget; this model ranks who's actually
likely to subscribe. 41,188 records (39,404 after dedup), only 11.3%
positive class.

Deliberately dropped the `duration` feature — it's the length of the sales
call, which is only known *after* the call happens, so keeping it would be
data leakage even though it's the single strongest predictor in the raw
data.

Compared six models; CatBoost won without requiring manual encoding of
categorical features.

## Results

| Model | ROC-AUC |
|---|---|
| Logistic Regression | lower — high recall, poor precision |
| **CatBoost** | **0.804** |
| XGBoost (tuned) | 0.803 |

At a tuned decision threshold of 0.20, CatBoost catches ~59% of actual
subscribers while keeping wasted outreach manageable.

## Tech Stack

CatBoost · XGBoost · scikit-learn · pandas

## How to Run

Place `bank-additional-full.csv` in the working directory and run all cells
top to bottom.
