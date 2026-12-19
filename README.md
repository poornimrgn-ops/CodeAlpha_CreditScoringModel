# CodeAlpha_CreditScoringModel
Machine Learning Credit Scoring Model
# CodeAlpha Credit Scoring Model

Machine Learning model to predict whether a customer has Lower or Higher Credit Risk. Built as part of the CodeAlpha Machine Learning internship.

## Model
- Algorithm: Random Forest Classifier (scikit-learn)
- Task: Binary classification (1 = Lower Credit Risk, 0 = Higher Credit Risk)

## Dataset
Synthetic dataset of 500 customers generated with NumPy.

| Feature | Description |
|---|---|
| income | Annual income |
| debt | Total debt |
| payment_history | Score from 1 to 10 |
| credit_utilization | Percentage, 10 to 100 |

Risk labels are created using rules on these features.

## Results
- Accuracy: 92%
- Higher Risk (0): precision 0.91, recall 1.00
- Lower Risk (1): precision 1.00, recall 0.53

Note: The dataset is imbalanced (more Higher Risk customers), so recall for Lower Risk is lower.

## Features
- Train and evaluate the model
- Predict credit risk from user input (income, debt, payment history, utilization)
- Credit risk distribution bar chart

## How to Run
1. Open `CodeAlpha_Credit_Scoring_Model.ipynb` in Google Colab or Jupyter
2. Run all cells
3. Enter customer details when prompted

## Libraries
pandas, numpy, scikit-learn, matplotlib

## Limitations
Data is synthetic, so results show the workflow, not real-world performance. Future work: use a real dataset, handle class imbalance, try other models.
