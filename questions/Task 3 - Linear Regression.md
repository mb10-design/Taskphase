# Task 3 – Question Bank: Linear Regression

**Instructions**
- All questions are practical coding tasks. Do not submit theory-only answers.
- Use Python, NumPy, Pandas and Matplotlib where appropriate.
- Unless a question explicitly permits a library implementation, implement the model yourself using NumPy. Do not use scikit-learn to train the model.
- Create the datasets directly in code using the values provided or a reproducible random generator.
- Show the required outputs, metrics and plots. Set a random seed wherever randomness is used.

## Easy

1. **Fit a line manually:** Create arrays `x = [1, 2, 3, 4, 5]` and `y = [3, 5, 7, 9, 11]`. Calculate the slope and intercept using the least-squares formulas, then predict `y` for `x = 6`.
2. **Simple Linear Regression:** Implement a function that calculates the slope and intercept from two NumPy arrays. Test it on at least two small datasets.
3. **Predictions and residuals:** Using a fitted line, predict values for a supplied `x` array. Calculate residuals, absolute errors and squared errors.
4. **MSE and RMSE:** Write separate functions to calculate MAE, MSE and RMSE for `y_true = [3, -0.5, 2, 7]` and `y_pred = [2.5, 0, 2, 8]`.
5. **R² score:** Implement the R² score from scratch. Test it on a perfect prediction, a reasonable prediction and a deliberately poor prediction.
6. **Train-test split:** Generate 100 samples following `y = 4x + 7 + noise`. Shuffle and split them into 80% training and 20% testing data without using scikit-learn.
7. **Plot the regression line:** Generate a dataset with one input feature, fit a linear regression model and plot the original points and fitted line on the same graph.
8. **Predict a practical value:** Create a small dataset of house areas and prices. Fit a simple linear regression model and predict the price of a house with an area not present in the dataset.

## Intermediate

1. **Multiple Linear Regression:** Create a dataset with house area, number of bedrooms and age of the house as input features, and price as the target. Implement multiple linear regression using the normal equation.
2. **Gradient Descent:** Implement linear regression using batch gradient descent. Display the cost after each epoch and plot the cost-versus-epoch curve.
3. **Compare learning rates:** Train the same model using learning rates 0.001, 0.01 and 0.1. Compare convergence, final loss and stability.
4. **Feature scaling:** Train a multiple linear regression model on features with very different scales. Compare gradient-descent convergence before and after standardisation.
5. **Polynomial Regression:** Generate data following a curved relationship. Build polynomial features of degree 2 and degree 3, fit a linear model on them and compare their test errors.
6. **Categorical feature encoding:** Create a house-price DataFrame containing a categorical location column. Encode the location using one-hot encoding and train a regression model using the encoded features.
7. **Missing values and outliers:** Create a dataset containing missing feature values and a few extreme target values. Handle missing values, identify outliers using an explicitly stated rule, and compare model performance before and after treatment.
8. **Residual analysis:** Fit a model and plot residuals against predicted values. Also plot a residual histogram. Identify any visible pattern in the plots and report the error metrics.

## Advanced

1. **Linear Regression from scratch – complete pipeline:** Implement a reusable model with `fit()`, `predict()` and `score()` methods. Support multiple features, an intercept, batch gradient descent and configurable learning rate/epochs.
2. **Normal Equation vs Gradient Descent:** Train both implementations on the same generated dataset. Compare learned coefficients, training time, predictions and MSE.
3. **Regularisation:** Implement Ridge Regression by adding an L2 penalty to the objective. Compare it with ordinary least squares for multiple values of the regularisation parameter.
4. **Lasso-style optimisation:** Implement L1-regularised linear regression using a suitable optimisation method such as subgradient descent or coordinate descent. Compare coefficient values with ordinary least squares.
5. **Multicollinearity experiment:** Create two strongly correlated input features. Fit a model, inspect its coefficients, remove or combine one feature, and compare coefficient stability and test performance.
6. **Learning curves:** Train models using progressively larger portions of a training dataset. Plot training and validation error against the number of training samples.
7. **K-fold cross-validation:** Implement K-fold cross-validation without scikit-learn. Evaluate a linear regression model across five folds and report the mean and standard deviation of the selected metric.
8. **Robustness to noisy data:** Generate datasets with different noise levels and different numbers of outliers. Measure how the fitted coefficients and test metrics change.

## Critical Thinking

1. **Overfitting investigation:** Generate a nonlinear dataset and fit polynomial models of degrees 1, 2, 5 and 10. Compare training and test errors and identify which model generalises best.
2. **Data leakage demonstration:** Build a preprocessing and regression pipeline. Deliberately scale the complete dataset before splitting, then compare it with scaling fitted only on the training data. Explain the practical effect using the measured results.
3. **A misleading metric:** Construct or generate a dataset where a model has a seemingly good R² score but still makes large errors for a particular range of target values. Use plots and subgroup metrics to demonstrate the issue.
4. **Extrapolation risk:** Fit a model using a restricted range of input values, then predict far outside that range. Compare extrapolated predictions with the known data-generating function and quantify the error.
5. **Choose the right model:** Create a dataset with nonlinear structure, correlated features and noise. Compare ordinary linear, polynomial and Ridge regression using a held-out test set. Justify the final choice using evidence.
6. **Feature usefulness:** Add several irrelevant and noisy features to a dataset. Measure how model performance and coefficient estimates change. Test whether regularisation improves generalisation.
7. **Non-constant variance:** Generate data whose noise increases with the input value. Plot residuals, compare errors across input ranges and test a transformation or weighted fitting approach.
8. **Design a fair evaluation:** Given a synthetic dataset with a time-ordered feature such as monthly demand, compare a random train-test split with a chronological split. Determine which evaluation better represents prediction on future observations and support the decision with results.
