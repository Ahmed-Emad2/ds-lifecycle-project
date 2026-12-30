# End-to-End Data Science Project: Medical Insurance Cost Prediction

## Problem
Predict annual individual medical insurance charges (`charges`) based on demographic and health factors using a complete Data Science Lifecycle (Regression task).

## Dataset Source
* **Name:** Medical Cost Personal Datasets
* **Link:** https://www.kaggle.com/datasets/mirichoi0218/insurance
* **License:** DbCL v1.0

## Key Findings
* Smoking status is the primary driver of medical costs, followed by age and BMI interaction with smoking.
* Welch's t-test confirmed a statistically and practically significant cost difference between smokers and non-smokers.
* Models (Linear Regression vs. Random Forest) were trained using leakage-safe `Pipeline` and `ColumnTransformer` after splitting the data.

## How to Run the Notebook
1. Clone or download this repository.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
