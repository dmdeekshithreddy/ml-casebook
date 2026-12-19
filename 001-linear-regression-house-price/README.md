# 001 House price prediction

## Problem

Predict the price of a house from five features.
The features are area in square feet, number of bedrooms, number of bathrooms, age in years, and distance in kilometres.
The target is the price in lakhs.
This is a regression problem.

## Data (source, size, license)

- Source: TODO
- Size: the training file `house_train_scaled.csv` has 800 rows. It has 5 feature columns and 1 target column.
- License: TODO
- Columns: `area_sqft`, `bedrooms`, `bathrooms`, `age_years`, `distance_km` (features) and `price_lakhs` (target).
- The feature columns are already scaled. The target is in lakhs.
- Location: `~/workspace/ai/datasets/house_train_scaled.csv`.
- A test file, `house_test_scaled.csv`, stays untouched until the final evaluation.

## Approach

1. Connect to the MLflow tracking server and set the experiment. (`01_with_clean_data.ipynb`)
2. Read the training data from `house_train_scaled.csv` with pandas. (`01_with_clean_data.ipynb`, Step 1)
3. Separate the feature matrix `X` and the target vector `y`, as float64 NumPy arrays. (`01_with_clean_data.ipynb`, Step 2)
4. Hold out 20% of the rows as a validation set: 640 training rows and 160 validation rows, with random seed 42. (`01_with_clean_data.ipynb`, Step 2)
5. Initialize the weights and bias to zero, and set the learning rate to 0.01. (`01_with_clean_data.ipynb`, Step 3)
6. Train with batch gradient descent for 1000 epochs. Each epoch computes predictions, training and validation root mean squared error, gradients, and the weight and bias update. (`01_with_clean_data.ipynb`, Step 4)
7. Log the parameters once and the metrics, weights and bias every epoch to MLflow. (`01_with_clean_data.ipynb`, Step 4)
8. Plot predicted price versus actual price on the validation set at four epochs. (`01_with_clean_data.ipynb`, Step 5, Plot 1)
9. Plot training and validation root mean squared error per epoch, and each weight per epoch. (`01_with_clean_data.ipynb`, Step 5, Plot 2)
10. Plot training root mean squared error versus each weight. (`01_with_clean_data.ipynb`, Step 5, Plot 3)

## Results (metric, MLflow experiment name)

- Metric: TODO
- MLflow experiment name: `001-house-price-linreg`. TODO: rename to `001-linear-regression-house-price`.

## Mistakes and what I learned

TODO

## Interview questions this case answers

TODO
