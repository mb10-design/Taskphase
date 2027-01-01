# Task 5 – K-Means Clustering: Question Bank

## Easy

1. What is clustering, and how does it differ from classification?
2. What is K-Means clustering, and why is it called an unsupervised learning algorithm?
3. What does the value of K represent in K-Means?
4. What is a centroid in K-Means clustering?
5. What is the purpose of the assignment step in the K-Means algorithm?
6. What is the purpose of the centroid update step?
7. Why is a distance metric required in K-Means? Name two commonly used distance metrics.
8. What is meant by a cluster, and what does it mean for a data point to belong to a particular cluster?

## Intermediate

1. Explain the complete working of the K-Means algorithm, from centroid initialisation to convergence.
2. How does the choice of initial centroids affect the final clusters?
3. What is the K-Means++ initialisation method, and how does it improve upon random initialisation?
4. Why is feature scaling important before applying K-Means clustering?
5. What is the within-cluster sum of squares (WCSS), and how is it used to evaluate clustering?
6. Explain the elbow method for selecting an appropriate value of K. What are its limitations?
7. What are the main stopping conditions used by the K-Means algorithm?
8. Why can K-Means produce different results when run multiple times on the same dataset?

## Advanced

1. Derive the objective function minimised by K-Means and explain how the assignment and update steps reduce this objective.
2. Why does K-Means generally work best for compact, approximately spherical clusters? Explain its limitations with non-convex cluster shapes.
3. Compare Euclidean distance and Manhattan distance in the context of clustering. How can the choice of distance metric affect the results?
4. What is the silhouette score? Explain how it measures cluster cohesion and separation.
5. Explain the difference between hard clustering and soft clustering. Where does K-Means fit in this distinction?
6. How do outliers affect the position of centroids and the final clustering result?
7. Compare K-Means with hierarchical clustering and DBSCAN in terms of assumptions, strengths, and limitations.
8. Discuss the computational complexity of K-Means and explain how the number of data points, features, clusters, and iterations affect its runtime.

## Critical Thinking

1. A dataset contains customer records with two features: annual income and spending score. If income values are much larger in scale, how could this affect K-Means results? Explain how you would address the issue.
2. You apply the elbow method to a dataset, but the WCSS curve does not show a clear elbow. How would you decide the number of clusters?
3. A dataset contains three clusters shaped like concentric circles. Would K-Means be a suitable choice? Justify your answer and suggest a more appropriate alternative.
4. Two runs of K-Means on the same dataset produce noticeably different clusters. What could explain this, and how would you improve the reliability of the results?
5. A dataset contains several extreme outliers. Predict how they might influence the centroids and propose ways to make the clustering process more robust.
6. A company wants to segment its customers using age, income, purchase frequency, and spending score. What preprocessing and feature-selection decisions should be considered before applying K-Means?
7. A drone monitoring system groups flight patterns using speed, altitude, and battery consumption. How could K-Means help identify common flight behaviours, and what limitations should be considered before interpreting the clusters?
8. Suppose increasing K always reduces WCSS. Why is choosing the K with the lowest WCSS not necessarily a good decision? Discuss how you would balance cluster compactness, interpretability, and usefulness.
