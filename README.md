# Logistic Regression and ROC Curve

This repository contains a Jupyter Notebook demonstrating classification and model evaluation using the Breast Cancer Wisconsin dataset from scikit-learn.

## Project Overview

The notebook explores two classification algorithms:

- **K-Nearest Neighbors (KNN)**
- **Logistic Regression**

It also demonstrates how to evaluate classification models using a confusion matrix, classification report, ROC curve, and AUC score.

## Dataset

The project uses the built-in Breast Cancer dataset provided by `sklearn.datasets.load_breast_cancer()`.

The dataset contains numerical features extracted from breast cancer cell nuclei. The target classes are:

- Malignant
- Benign

## Notebook Workflow

1. Import the required Python libraries.
2. Load the Breast Cancer dataset.
3. Split the dataset into training and testing sets (80% / 20%).
4. Train a KNN classifier with 8 neighbors.
5. Evaluate KNN using a confusion matrix and classification report.
6. Train a Logistic Regression classifier.
7. Normalize and display the confusion matrix.
8. Calculate and plot the ROC curve.
9. Calculate the Area Under the Curve (AUC).
10. Plot the ROC curve for the KNN classifier.

## Evaluation Metrics

The notebook demonstrates:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- False Positive Rate (FPR)
- True Positive Rate (TPR)
- ROC Curve
- Area Under the Curve (AUC)

The notebook's existing Logistic Regression execution reports an AUC value of approximately 0.9977. Results may vary with different environments or library versions.

## Compatibility

The original notebook uses `sklearn.metrics.plot_roc_curve`, which was deprecated in scikit-learn 1.0 and removed in scikit-learn 1.2.

To preserve compatibility with the existing notebook without modifying its code, the requirements file pins scikit-learn to version 0.24.2.

## Installation

Use Python 3.7 and install the dependencies:

```bash
python -m pip install -r requirements.txt
```

## Run the Notebook

```bash
jupyter notebook
```

Open `Logestic Regression&ROC curve.ipynb` and execute the cells in order.

## Notes

- The original notebook is preserved without code modifications.
- Dependency versions are selected for compatibility with the APIs used in the notebook.
- The reported metrics are the notebook's existing execution outputs, not guaranteed results for every environment.

## Author

Amid Seyedhashemi — [@amidsh1988](https://github.com/amidsh1988)
