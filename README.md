# Early machine learning notebooks

Three notebooks from when I was first learning machine learning. I keep them public as a record of where I started. My current work is in the pinned projects on [my profile](https://github.com/khushu-cs) and on [my portfolio](https://khushu-cs.github.io).

| Notebook | Data | Model | Result |
|---|---|---|---|
| [Bank customer churn](Bank_Customer_Churn_Model.ipynb) | 10,000 bank customers, 20% of whom left | Support vector machine, with under- and over-sampling for the imbalance | 83% accuracy, but it found only 23% of the customers who left; class weighting raised that to 43% |
| [Insurance premium](INSURANCE_PREMIUM_PREDICTION_.ipynb) | 1,338 insurance customers | Random forest regression | R² of 0.83, average error about $2,900 per premium |
| [Credit card fraud](Credit_Card_Fraud_Prediction.ipynb) | A 299-row sample of the European card fraud data, 22 frauds | Logistic regression on a balanced sample | 56% on a 9-row test set, too small to mean much |

## What I'd do differently now

Looking back, these taught me more through their mistakes than their scores:

- **Accuracy hides the real question.** The churn model was 83% accurate mostly by predicting that nobody leaves. The useful number was recall on the customers who did leave, and it was 23%.
- **The split was backwards.** `train_size=0.3` trained on 30% of the data and tested on 70%. It should have been the other way round.
- **Resampling has to happen after the split.** The under- and over-sampled datasets were built but then never actually used for training, so all three churn models trained on the same data.
- **The scaler was fitted on the test set too**, which leaks information from the test data into the model.
- **299 rows isn't enough for fraud.** With 22 frauds and a 9-row test set, any score is mostly luck. The full dataset has 284,807 transactions.

My [credit card default risk project](https://github.com/khushu-cs/credit-card-default-risk-analytics) is the version of this work I'd show today: a proper train and test split, cross-validation, and metrics a bank would actually use (AUC, Gini, KS and calibration by risk tier).

Data: YBI Foundation sample datasets and a sample of the ULB Credit Card Fraud dataset.
