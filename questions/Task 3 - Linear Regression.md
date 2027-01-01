# Task 3 – Question Bank: Linear Regression

## Easy

1. What is linear regression? Explain the purpose of the independent variable(s) and dependent variable.
2. Differentiate between simple linear regression and multiple linear regression with suitable examples.
3. Write the equation of a simple linear regression model and explain the meaning of the slope and intercept.
4. What do the terms training data, testing data, predicted value and actual value mean in a regression problem?
5. What is a residual in linear regression? How is it calculated, and what does its sign indicate?
6. Explain the least-squares principle. Why does linear regression minimise the sum of squared residuals?
7. What is the difference between interpolation and extrapolation in regression?
8. Explain the difference between a regression problem and a classification problem. Give two examples of each.

## Intermediate

1. Derive the formulas for the slope and intercept of a simple linear regression line using the least-squares method.
2. Explain the assumptions of linear regression, including linearity, independence, homoscedasticity, normality of residuals and absence of severe multicollinearity.
3. Explain how Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE) and the coefficient of determination (R²) evaluate a regression model. When would each be useful?
4. What does a negative R² score indicate? Can a model have a low MSE but a poor R² score? Explain with an example.
5. Explain the role of gradient descent in linear regression. Describe the effect of learning rate and number of iterations on convergence.
6. What is feature scaling? Compare normalisation and standardisation, and explain why scaling can help gradient descent.
7. Explain how categorical variables can be incorporated into a linear regression model. What is one-hot encoding, and why can the dummy variable trap occur?
8. What are underfitting and overfitting in regression? Explain how training error and testing error help identify them.

## Advanced

1. Derive the normal equation for multiple linear regression using matrix notation. Explain the role of the design matrix and why a pseudo-inverse may be used.
2. Compare the normal equation and gradient descent in terms of computational complexity, memory requirements, convergence and suitability for large datasets.
3. Explain multicollinearity, how it affects coefficient estimates, and how it can be detected using correlation analysis or the Variance Inflation Factor (VIF).
4. Explain Ridge and Lasso regression. Compare their penalty terms and describe how each affects coefficient values and feature selection.
5. What is polynomial regression? Explain why it is still considered a linear model in its parameters, even when polynomial features are used.
6. Explain the bias-variance trade-off in regression. How do model complexity, training data size and regularisation influence it?
7. What is K-fold cross-validation? Describe the procedure and explain why it can provide a more reliable estimate of generalisation performance than a single train-test split.
8. Explain heteroscedasticity and its consequences. Discuss possible ways to detect and address it, including residual plots, transformations and weighted least squares.

## Critical Thinking

1. A house-price model has a high R² score but consistently underestimates expensive houses. Explain how this can happen, what analysis would reveal it, and how you would improve the model.
2. A model performs extremely well on training data but poorly on unseen data. Analyse possible causes and propose a systematic approach to diagnose and resolve the problem.
3. A dataset contains two features that are almost perfectly correlated. Explain why the model may still make accurate predictions while producing unstable or difficult-to-interpret coefficients.
4. A researcher standardises the entire dataset before splitting it into training and testing sets. Evaluate whether this creates data leakage, explain why, and describe the correct procedure.
5. A linear model is used to predict drone battery life from payload weight, wind speed and flight speed. Discuss whether a linear relationship is reasonable, what interactions or nonlinear effects might exist, and how you would test the assumptions.
6. Two regression models have the following results: Model A has lower training MSE but higher testing MSE than Model B. Which model would you prefer for deployment, and what additional evidence would you examine before deciding?
7. A dataset contains several extreme observations. Discuss how outliers can affect least-squares regression, how to distinguish errors from valid rare observations, and when removing an outlier would be inappropriate.
8. You must predict future monthly sales using historical data that has a clear upward trend and seasonal patterns. Explain why a random train-test split may give an overly optimistic estimate and design a more appropriate evaluation strategy.
