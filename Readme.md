# kaggle 2026年4月赛 rubbish pipeline

## Evaluation
Submissions are evaluated on balanced accuracy between the predicted class and observed target.

## Submission File
For each id in the test set, you must predict a class label (Low, Medium, High) for the Irrigation_Need target. The file should contain a header and have the following format:
```context

id,Irrigation_Need
630000,Low
630001,High
630002,Low
etc.

```

## Data Description

The dataset for this competition (both train and test) was generated from a deep learning model trained on the Irrigation Prediction dataset. Feature distributions are close to, but not exactly the same, as the original. Feel free to use the original dataset as part of this competition, both to explore differences as well as to see whether incorporating the original in training improves model performance.

Files
train.csv - the training set, with Irrigation_Need as target
test.csv - the test set, used to predict the category for Irrigation_Need
sample_submission.csv - a sample submission file in the correct format

