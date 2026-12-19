# 002 Obesity prediction

## Problem

Predict whether a person is obese from their weight and height.
The label `is_obese` is 1 for obese and 0 for not obese.
This is a binary classification problem.

## Data (source, size, license)

This case uses two datasets.

Sample of 10 people, typed into `01_learn_step_by_step.ipynb`:

- Source: TODO
- Size: 10 rows. Columns: `weight_kg`, `height_cm`, `is_obese`. 5 people are obese and 5 are not.
- License: TODO
- The notebook changes the units before training. Weight goes into units of 100 kilograms. Height goes into metres.

Training file used by `02_with_clean_data.ipynb`:

- Source: TODO
- Size: the file `obesity_train_scaled.csv` has 800 rows and 3 columns. The columns are scaled weight, scaled height, and the `is_obese` label.
- License: TODO
- Location: `~/workspace/ai/datasets/obesity-prediction/obesity_train_scaled.csv`.

## Approach

1. Write the 10-person sample as a NumPy array, with weight in units of 100 kilograms and height in metres. (`01_learn_step_by_step.ipynb`)
2. Split the array into features (weight, height) and the label. (`01_learn_step_by_step.ipynb`)
3. Plot weight versus height as a scatter plot, colored by class. (`01_learn_step_by_step.ipynb`)
4. Set the weights `w1`, `w2` and the bias `b` with interactive sliders. Draw the decision boundary `w1 * weight + w2 * height + b = 0` and count the correct predictions. (`01_learn_step_by_step.ipynb`)
5. Read `obesity_train_scaled.csv` into a NumPy array. (`02_with_clean_data.ipynb`, Step 1)
6. Separate the features `X` and the target `y`. (`02_with_clean_data.ipynb`, Step 2)
7. Initialize the weights and bias to zero. Set the learning rate to 0.01 and the number of epochs to 1000. (`02_with_clean_data.ipynb`, Step 3)
8. Train with gradient descent: predict, calculate the error, and update the weights and bias. TODO: not finished. The training loop is commented out. (`02_with_clean_data.ipynb`, Step 4)
9. Plot the training data, weight versus height, colored by class. (`02_with_clean_data.ipynb`)

## Results (metric, MLflow experiment name)

- Metric: TODO
- MLflow experiment name: none set yet. The notebooks do not call MLflow. TODO: set to `002-linear-classification-obesity`.

## Mistakes and what I learned

TODO

## Interview questions this case answers

TODO
