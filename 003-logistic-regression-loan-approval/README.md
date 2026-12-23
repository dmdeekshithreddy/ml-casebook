# 003 Loan approval prediction

## Problem

Predict whether a loan application is approved from the applicant's details and the loan's details.
The label `loan_status` is 1 for approved and 0 for rejected.
This is a binary classification problem.

## Data (source, size, license)

- Source: [Loan Approval Classification Dataset](https://www.kaggle.com/datasets/taweilo/loan-approval-classification-data) on Kaggle, by Ta-wei Lo. File: `loan_data.csv`.
- Size: 45,000 rows and 14 columns: 13 features and 1 target.
- License: Apache 2.0.
- Location: `~/workspace/ai/datasets/loan_data.csv`.
- The data is synthetic.
  It is based on two other Kaggle datasets: [Credit Risk dataset](https://www.kaggle.com/datasets/laotse/credit-risk-dataset) and [Financial Risk for Loan Approval](https://www.kaggle.com/datasets/lorenzozoppelletto/financial-risk-for-loan-approval).
  The author made extra rows with SMOTENC oversampling.
- The dataset page warns about problems carried over from the original data, such as ages over 100.
- No column has missing values.
- The classes are imbalanced: 35,000 rejected (77.8%) and 10,000 approved (22.2%).

Columns:

| Column | Type | Description |
|---|---|---|
| `person_age` | Numerical | Age of the person |
| `person_gender` | Categorical | Gender of the person |
| `person_education` | Categorical | Highest education level |
| `person_income` | Numerical | Annual income |
| `person_emp_exp` | Numerical | Years of employment experience |
| `person_home_ownership` | Categorical | Home ownership status: `RENT`, `OWN`, `MORTGAGE`, `OTHER` |
| `loan_amnt` | Numerical | Loan amount requested |
| `loan_intent` | Categorical | Purpose of the loan |
| `loan_int_rate` | Numerical | Loan interest rate |
| `loan_percent_income` | Numerical | Loan amount as a fraction of annual income |
| `cb_person_cred_hist_length` | Numerical | Length of credit history in years |
| `credit_score` | Numerical | Credit score of the person |
| `previous_loan_defaults_on_file` | Categorical | Whether the person has defaulted on a loan before: `Yes` or `No` |
| `loan_status` | Target | 1 = approved, 0 = rejected |

## Approach

1. Read `loan_data.csv` with pandas and check the column types and missing values. (`01_loan_approval_prediction.ipynb`, Step 1)
2. Check the class balance of `loan_status`. (`01_loan_approval_prediction.ipynb`, Step 2)
3. Separate the features `X` and the target `y`. Hold out 20% of the rows as a test set, stratified on `loan_status`, with random seed 42: 36,000 training rows and 9,000 test rows. (`01_loan_approval_prediction.ipynb`, Step 2)
4. Find the 5 categorical features and the 8 numerical features from the column types. (`01_loan_approval_prediction.ipynb`, Step 3.1)
5. Build a `ColumnTransformer`. It one-hot encodes the categorical features with `OneHotEncoder(drop='if_binary', handle_unknown='ignore')` and scales the numerical features with `StandardScaler`. Fit it on the training set only. The result has 25 feature columns. (`01_loan_approval_prediction.ipynb`, Step 3.2)
6. Try `OneHotEncoder` on its own on `person_home_ownership` to see what it outputs. (`scratch.ipynb`)
7. Train a logistic regression model. TODO: not started.
8. Evaluate on the test set. TODO: not started.

## Results (metric, MLflow experiment name)

- Metric: TODO. Accuracy alone is misleading here, because predicting "rejected" for every row already gives 77.8%. Report precision, recall, F1 and ROC AUC too.
- MLflow experiment name: none set yet. The notebook does not call MLflow. TODO: set to `003-logistic-regression-loan-approval`.

## Mistakes and what I learned

### The sign of a coefficient

The sign of a coefficient tells you which way that feature moves the prediction:

- Positive coefficient: as the feature increases, z increases, and σ(z) moves toward 1 (approved).
- Negative coefficient: as the feature increases, σ(z) moves toward 0 (rejected).

Caveats:

- This holds only when all the other features stay the same. If two features are correlated, a coefficient's sign can flip. `loan_amnt`, `person_income` and `loan_percent_income` could do this here.
- The numerical features are scaled with `StandardScaler`. So each numerical coefficient is the change in z when that feature goes up by one standard deviation. That makes their sizes comparable.
- A one-hot column's coefficient compares that category with the other categories of the same feature.

## Interview questions this case answers

TODO
