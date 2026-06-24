# Iris Flower Classification

This project is a supervised machine learning classification project based on the Iris flower dataset. The goal is to predict the species of an Iris flower using its physical measurements.

The project compares three classification algorithms:

- K-Nearest Neighbours (KNN)
- Logistic Regression
- Gaussian Naive Bayes

After training and evaluating all three models, the best performing algorithm is selected based on classification performance.

## Problem Statement

A botanical research centre wants to automate the identification of Iris flower species. Currently, botanists manually classify flowers by measuring their sepal and petal dimensions, which can be time-consuming, error-prone, and difficult to scale.

This project builds machine learning models that classify Iris flowers into one of three species:

- Iris-setosa
- Iris-versicolor
- Iris-virginica

## Dataset Description

The dataset contains 150 samples of Iris flowers. Each flower has four numerical features and one target label.

| Feature | Description |
| --- | --- |
| SepalLengthCm | Length of sepal in centimeters |
| SepalWidthCm | Width of sepal in centimeters |
| PetalLengthCm | Length of petal in centimeters |
| PetalWidthCm | Width of petal in centimeters |
| Species | Target class/species of the Iris flower |

The dataset is small, clean, and balanced, with 50 samples for each species.

## Project Workflow

The project follows these main steps:

1. Import required libraries
2. Load the Iris dataset
3. Perform initial data exploration
4. Visualize feature relationships and possible outliers
5. Separate independent features and target variable
6. Train models using 50% of the dataset
7. Test models on the complete dataset
8. Evaluate models using confusion matrix and classification report
9. Compare model performance
10. Select the best performing model

## Exploratory Data Analysis

Basic data exploration was performed to understand the dataset structure, check missing values, and inspect feature statistics.

Visualizations used:

- Boxplot to observe feature distribution and possible outliers
- Pairplot to understand relationships between features and class separation

The pairplot showed that `PetalLengthCm` and `PetalWidthCm` provide the clearest separation between the three Iris species. `Iris-setosa` is clearly separated from the other two species, while `Iris-versicolor` and `Iris-virginica` show some overlap.

## Models Used

### K-Nearest Neighbours

KNN is a distance-based classification algorithm. It classifies a new data point based on the majority class among its nearest neighbours.

### Logistic Regression

Logistic Regression is a classification algorithm used to estimate the probability of a sample belonging to a class. In this project, it is used for multiclass classification.

### Gaussian Naive Bayes

Gaussian Naive Bayes is based on Bayes' theorem and assumes that numerical features follow a Gaussian distribution. It is suitable for this dataset because the input features are continuous numerical measurements.

## Feature Scaling

Feature scaling was applied using `StandardScaler`.

Scaling is especially important for KNN because it is distance-based. Logistic Regression also benefits from scaled features during training. A pipeline was used to combine scaling and model training in a clean workflow.

## Evaluation Metrics

The models were evaluated using:

- Confusion Matrix
- Precision
- Recall
- F1-score
- Accuracy

These metrics were generated using `classification_report` and `confusion_matrix` from scikit-learn.

## Results

| Model | Accuracy |
| --- | --- |
| K-Nearest Neighbours | 95% |
| Gaussian Naive Bayes | 95% |
| Logistic Regression | 96% |

Logistic Regression achieved the highest accuracy among the three models.

## Conclusion

All three models performed well on the Iris dataset. Logistic Regression achieved the best performance with an accuracy of 96%, followed by KNN and Gaussian Naive Bayes with 95% accuracy each.

The high performance is expected because the Iris dataset is small, clean, and well-balanced. The visualizations also showed that petal length and petal width provide strong separation between species, making the classification task easier.

Based on the results, Logistic Regression was selected as the best model for this classification task.

## Note

As required by the assignment, only 50% of the dataset was used for training, while the complete dataset was used for testing. This is different from a standard real-world machine learning evaluation setup because the test data includes training samples. In real-world projects, a separate unseen test set or cross-validation is usually preferred for more reliable evaluation.
