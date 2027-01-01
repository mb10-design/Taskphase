# Task 4 – Question Bank: Logistic Regression

## Easy

1. What is logistic regression? Why is it used for classification rather than ordinary numerical prediction?
2. Explain the difference between binary, multiclass and multilabel classification, with one example of each.
3. Write the sigmoid function and explain why its output is suitable for representing a probability.
4. What is a decision threshold in logistic regression? What happens when the threshold is increased or decreased?
5. Explain the terms true positive, true negative, false positive and false negative using a simple classification example.
6. Define accuracy, precision, recall and F1-score. What does each metric measure?
7. What is a decision boundary? How does logistic regression use it to separate classes?
8. What is the difference between a predicted probability and a predicted class label in logistic regression?

## Intermediate

1. Explain the mathematical model of logistic regression. Describe how input features, weights, bias, the sigmoid function and predicted probability are connected.
2. Explain binary cross-entropy (log loss). Why is it suitable as a loss function for logistic regression?
3. Describe how gradient descent trains logistic regression. Explain how the weights and bias are updated to reduce the loss.
4. Compare the confusion matrix, accuracy, precision, recall and F1-score. Give an example of a problem where accuracy would be misleading.
5. Explain the ROC curve and Area Under the Curve (AUC). What do the true-positive rate and false-positive rate represent?
6. Compare the ROC curve with the precision-recall curve. In what situations is the precision-recall curve more informative?
7. Explain how feature scaling affects the optimisation of logistic regression. Is scaling always mathematically necessary? Justify your answer.
8. Explain how categorical variables and missing values can be handled before training a logistic regression model. Discuss one-hot encoding and suitable imputation methods.

## Advanced

1. Derive the binary logistic regression hypothesis function and binary cross-entropy loss from the Bernoulli probability model.
2. Derive or explain the gradient of binary cross-entropy loss with respect to the weights and bias in logistic regression.
3. Explain multinomial logistic regression using the softmax function. Compare it with the One-vs-Rest approach for multiclass classification.
4. Explain L1 and L2 regularisation in logistic regression. Compare their effects on model complexity, coefficient values and feature selection.
5. Discuss class imbalance in classification. Explain why accuracy can be misleading and describe methods such as class weighting, resampling and threshold adjustment.
6. Explain the difference between batch, stochastic and mini-batch gradient descent. Compare their advantages and limitations when training logistic regression.
7. What is probability calibration? Explain why a classifier that ranks examples correctly may still produce unreliable probability estimates. Describe the Brier score and reliability diagram.
8. Explain the concepts of underfitting and overfitting in logistic regression. Discuss how regularisation, feature selection, data size and decision-boundary complexity affect generalisation.

## Critical Thinking

1. A medical screening classifier has high accuracy but misses many positive cases. Explain why this may be dangerous, identify the relevant metrics and propose a suitable threshold-selection strategy.
2. In a fraud-detection system, false positives inconvenience legitimate customers while false negatives allow fraud to go undetected. Explain how you would choose a decision threshold when the two error types have different costs.
3. A dataset has 99% negative examples and 1% positive examples. A model predicts every example as negative and achieves 99% accuracy. Evaluate the model and recommend a more meaningful evaluation approach.
4. A logistic regression model performs well on training data but poorly on test data. Discuss possible causes, including overfitting, data leakage, distribution differences and insufficient data. Propose a diagnostic plan.
5. A two-feature dataset forms two concentric circles. Explain why a standard logistic regression model with only the original features may fail, and discuss how feature engineering could make the classes separable.
6. A model has a high ROC-AUC but performs poorly at the threshold of 0.5. Explain how these results can coexist and how threshold selection should be approached.
7. A drone fault-detection model is trained under normal weather conditions but is deployed in strong wind and rain. Discuss how distribution shift may affect its predictions, how you would detect performance degradation and what actions could help.
8. You are designing a classifier for an autonomous drone that must detect a rare but dangerous motor fault. Discuss the trade-offs between recall, precision, false alarms and missed faults. Propose an evaluation and deployment strategy that prioritises safety.
