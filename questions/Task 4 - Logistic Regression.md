# Task 4 – Question Bank: Logistic Regression

**Instructions**
- All questions are practical coding tasks. Do not submit theory-only answers.
- Use Python, NumPy, Pandas and Matplotlib where appropriate.
- Unless a question explicitly permits a library implementation, implement logistic regression yourself using NumPy. Do not use scikit-learn to train the model.
- Create datasets directly in code using the values provided or a reproducible random generator.
- For binary classification, encode the target as 0 and 1. Show the required metrics and plots.

## Easy

1. **Sigmoid function:** Implement the sigmoid function using NumPy. Evaluate it for inputs `[-5, -2, 0, 2, 5]` and display the results.
2. **Binary predictions:** Given probabilities `[0.12, 0.48, 0.51, 0.76, 0.91]`, convert them into class predictions using a threshold of 0.5.
3. **Confusion matrix:** Given `y_true = [1, 0, 1, 1, 0, 0]` and `y_pred = [1, 0, 0, 1, 1, 0]`, calculate TP, TN, FP and FN without using a metrics library.
4. **Classification metrics:** Implement accuracy, precision, recall and F1-score from scratch. Test the functions using the arrays from Question 3.
5. **Binary cross-entropy:** Implement binary cross-entropy loss for a set of true labels and predicted probabilities. Clip probabilities safely to avoid taking the logarithm of zero.
6. **A first classifier:** Generate a two-feature binary dataset with clearly separated classes. Implement a basic logistic regression model and print predicted probabilities and classes.
7. **Visualise classification data:** Plot a two-feature dataset with points coloured by their class label. Use different markers or colours to distinguish the two classes.
8. **Decision boundary:** Train a logistic regression model on a two-feature dataset and plot its decision boundary over the data points.

## Intermediate

1. **Gradient descent from scratch:** Implement binary logistic regression using batch gradient descent. Update weights and bias using binary cross-entropy loss and display loss over epochs.
2. **Train-test evaluation:** Generate a dataset with at least three input features. Split it into training and test sets, train the model and report accuracy, precision, recall and F1-score on the test set.
3. **Feature scaling:** Train logistic regression on features with very different numerical ranges. Compare convergence before and after standardisation.
4. **Learning-rate comparison:** Train the same classifier using learning rates 0.001, 0.01 and 0.1. Plot the loss curves and compare convergence.
5. **Threshold tuning:** Evaluate a trained classifier using thresholds 0.2, 0.4, 0.5, 0.6 and 0.8. Report the confusion matrix, precision and recall for each threshold.
6. **ROC curve and AUC:** Implement the ROC curve by calculating true-positive and false-positive rates at multiple thresholds. Calculate AUC using the trapezoidal rule.
7. **Precision-recall curve:** Generate precision and recall values across multiple thresholds. Plot the precision-recall curve and identify a threshold that meets a stated precision or recall requirement.
8. **Categorical and missing data:** Create a Pandas DataFrame containing numeric features, one categorical feature and missing values. Impute missing values, encode the category and train a logistic regression classifier.

## Advanced

1. **Reusable classifier:** Implement a logistic regression class with `fit()`, `predict_proba()` and `predict()` methods. Support multiple features, configurable learning rate, epochs and decision threshold.
2. **Multiclass classification – One-vs-Rest:** Generate a three-class dataset and implement multiclass classification by training one binary classifier per class. Report a confusion matrix and per-class metrics.
3. **Multiclass classification – Softmax:** Implement the softmax function and train a multiclass logistic regression model using categorical cross-entropy. Compare its performance with the One-vs-Rest approach.
4. **L2 regularisation:** Add an L2 penalty to the binary logistic regression loss and gradient. Compare training and test performance for different regularisation strengths.
5. **Class imbalance:** Generate a dataset where the positive class is rare. Compare accuracy, precision, recall, F1-score and balanced accuracy. Implement class-weighted loss and compare the results.
6. **Optimisation comparison:** Implement batch gradient descent and mini-batch gradient descent. Compare their loss curves, convergence and runtime on the same dataset.
7. **Feature engineering:** Create nonlinear two-dimensional data that cannot be separated by a straight line. Add polynomial interaction features and evaluate whether logistic regression can classify it better.
8. **Calibration check:** Group predicted probabilities into bins and compare each bin's average predicted probability with its observed positive-class fraction. Plot a reliability diagram and calculate a Brier score.

## Critical Thinking

1. **Accuracy trap:** Create a highly imbalanced dataset and a classifier that predicts only the majority class. Calculate its metrics and demonstrate why accuracy alone is insufficient.
2. **Threshold under different costs:** Simulate a screening or fault-detection task where false negatives are more costly than false positives. Compare thresholds and select one using an explicitly defined cost function.
3. **False-positive vs false-negative trade-off:** Generate predicted probabilities for a classifier and build a table showing how TP, FP, TN and FN change as the threshold moves. Recommend a threshold for two different application requirements.
4. **Data leakage investigation:** Compare a workflow that scales and imputes the full dataset before splitting with one that learns preprocessing parameters from training data only. Measure the difference in test performance.
5. **Overfitting and regularisation:** Add many irrelevant features to a small dataset. Compare unregularised and L2-regularised logistic regression using a held-out test set and repeated splits.
6. **A deceptive decision boundary:** Generate two classes with overlapping distributions and outliers. Plot the learned boundary, inspect misclassified samples and test how removing or retaining outliers affects performance.
7. **Model comparison under drift:** Train a classifier on one generated data distribution and test it on a shifted distribution. Quantify the performance drop and test a simple retraining strategy.
8. **Build an end-to-end decision system:** Create a synthetic drone fault-detection dataset with sensor readings and a binary fault label. Build a complete pipeline covering cleaning, feature engineering, training, threshold selection, evaluation and interpretation of false alarms versus missed faults. Do not use YOLO or image data.
