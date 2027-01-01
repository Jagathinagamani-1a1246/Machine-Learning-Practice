# Email Spam Detection Using Logistic Regression

## Project Overview

This is my first Supervised Machine Learning project. I built an Email Spam Detection model using Logistic Regression.

The main goal of this project is to classify emails into two categories:

- Spam
- Not Spam

## Machine Learning Type

- **Learning Type:** Supervised Learning
- **Problem Type:** Classification
- **Algorithm:** Logistic Regression

## Technologies Used

- Python
- Pandas
- Scikit-learn
- Jupyter Notebook

## Dataset Description

The dataset contains 30 email records and 5 columns.

| Column | Description |
|---|---|
| Email_ID | Unique email identifier |
| Email_Message | Email text |
| Suspicious_Link | Indicates suspicious link (0 or 1) |
| Promotional_Words | Indicates promotional words (0 or 1) |
| Label | Target column (Spam / Not Spam) |

## Project Workflow

1. Imported the dataset using Pandas.
2. Inspected the dataset.
3. Separated input features (X) and target (y).
4. Split the dataset into training and testing sets.
5. Trained the Logistic Regression model.
6. Predicted email categories.
7. Evaluated model performance.
8. Predicted a new email.

## Train-Test Split

- Training data: 80% (24 records)
- Testing data: 20% (6 records)

## Model Evaluation

The model was evaluated using the following metrics:

- Accuracy
- Confusion Matrix
- Precision
- Recall
- F1-score

### Results

| Metric | Result |
|---|---:|
| Accuracy | 100% |
| Precision | 100% |
| Recall | 100% |
| F1-score | 100% |

**Confusion Matrix:**

```text
[[4 0]
 [0 2]]
```

All 6 test predictions were correct.

## New Email Prediction

I tested the trained model with a new input:

```python
new_email = [[1, 1]]
prediction = model.predict(new_email)
```

**Output:**

```text
New Email Prediction: Spam
```

## Learning Outcomes

Through this project, I learned:

- Basics of Supervised Machine Learning.
- Classification using Logistic Regression.
- Feature and target separation.
- Train-test splitting.
- Model training and prediction.
- Classification evaluation metrics.
- Predicting new data.

## Conclusion

I successfully built a basic Email Spam Detection model using Logistic Regression. This project helped me understand the practical workflow of a classification problem in Machine Learning.

**Note:** This dataset contains only 30 illustrative records. The 100% test accuracy does not guarantee performance on real-world emails. The model uses two manually provided numerical features rather than directly analyzing email text.
