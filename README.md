# Cross-Validation & GridSearchCV on Iris Dataset

## Overview

This project demonstrates the implementation of **Cross-Validation** and **GridSearchCV** using the Iris dataset and Scikit-learn.

The main objective is to understand how machine learning models can be evaluated more reliably using cross-validation and optimized through hyperparameter tuning.

## Objectives 

- Understand the concept of Cross-Validation.
- Implement K-Fold Cross-Validation.
- Evaluate model performance across multiple data splits.
- Perform hyperparameter tuning using GridSearchCV.
- Identify the best hyperparameter combination.
- Improve model evaluation and selection.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Dataset

The project uses the built-in **Iris dataset** from Scikit-learn.

The dataset contains 150 samples belonging to three flower species:

- Iris Setosa
- Iris Versicolor
- Iris Virginica

It includes four numerical features:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

## Concepts Implemented

### 1. Cross-Validation

Cross-Validation is a model evaluation technique that divides the dataset into multiple subsets (folds) to evaluate model performance across different training and validation splits.

This helps assess how well a model generalizes to unseen data.

### 2. K-Fold Cross-Validation

In K-Fold Cross-Validation, the dataset is divided into K equal-sized folds.

The model is trained K times, using K-1 folds for training and the remaining fold for validation in each iteration.

### 3. GridSearchCV

GridSearchCV is a hyperparameter tuning technique in Scikit-learn that systematically tests different combinations of specified hyperparameters using cross-validation.

It identifies the combination that achieves the best cross-validation performance according to the selected scoring metric.

## Project Workflow

1. Load the Iris dataset.
2. Explore and prepare the features and target variables.
3. Define the machine learning model.
4. Implement K-Fold Cross-Validation.
5. Evaluate model performance.
6. Define a hyperparameter grid.
7. Apply GridSearchCV.
8. Identify the best hyperparameters.
9. Evaluate the optimized model.

## Installation

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd YOUR_REPOSITORY_NAME
```

Install the required libraries:

```bash
pip install numpy pandas matplotlib scikit-learn
```

Run the notebook:

```bash
jupyter notebook
```

## Key Learnings

- Understanding model evaluation techniques.
- Reducing dependence on a single train-test split.
- Understanding K-Fold Cross-Validation.
- Learning the difference between model parameters and hyperparameters.
- Performing systematic hyperparameter optimization with GridSearchCV.
- Improving model selection and generalization assessment.

## Conclusion

This project provides practical experience with essential machine learning evaluation and optimization techniques using Scikit-learn.

Cross-Validation helps estimate model generalization performance, while GridSearchCV automates hyperparameter selection to find an effective model configuration.

---

**Skills:** Python | Machine Learning | Scikit-learn | Cross-Validation | K-Fold | GridSearchCV | Hyperparameter Tuning
