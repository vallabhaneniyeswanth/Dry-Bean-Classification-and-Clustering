Dry Bean Classification and Clustering

This project applies machine learning and data science techniques to classify and cluster the Dry Bean Dataset. The workflow covers the complete data pipeline — from preprocessing to model development, feature selection, and clustering analysis.

🔹 Dataset

The Dry Bean Dataset contains multiple physical features of bean seeds with the goal of classifying them into different categories.

🔹 Key Steps in the Project

Data Preprocessing

Handling missing values with median imputation

Removing duplicate rows

Handling outliers using Winsorization

Exploratory Data Analysis (EDA)

Distribution of target classes

Boxplots and scatterplots for feature relationships

Correlation heatmap for feature importance

Feature Engineering & Selection

One-hot encoding for categorical features

Feature scaling using StandardScaler

Sequential Forward Selection for best feature subset

Model Development

Decision Tree Classifier with hyperparameter tuning (GridSearchCV)

K-Nearest Neighbors (KNN) classifier with optimized hyperparameters

Performance evaluation using accuracy, precision, recall, F1-score

Clustering Analysis

K-Means clustering with silhouette score to find optimal clusters

Hierarchical clustering with dendrogram visualization

🔹 Tools & Libraries

Python (Pandas, NumPy, Matplotlib, Seaborn)

Scikit-learn (Decision Tree, KNN, GridSearchCV, clustering methods)

MLxtend (Sequential Feature Selection)

SciPy (Winsorization, hierarchical clustering)

🔹 Results

Achieved robust classification accuracy using Decision Tree and KNN.

Identified meaningful clusters in the dataset with K-Means and Hierarchical clustering.

Provided data insights through EDA and visualizations.

🔹 Learning Outcome

This project demonstrates end-to-end data science workflows, including data cleaning, feature selection, supervised learning (classification), and unsupervised learning (clustering). It showcases practical ML techniques for solving real-world classification problems.
