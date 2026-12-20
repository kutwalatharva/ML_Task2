# Breast Cancer Classification – Model Comparison

## Project Overview

This project compares three machine learning algorithms on the Breast Cancer Wisconsin Diagnostic dataset.

The objective is to evaluate different classification algorithms using the same training and testing datasets.

## Dataset

- Dataset: Breast Cancer Wisconsin Diagnostic
- Total Records: 569
- Total Features: 30
- Target Classes: Malignant and Benign
- Dataset Source: Scikit-learn

## Machine Learning Algorithms

1. Logistic Regression
2. Decision Tree
3. Random Forest

## Methodology

1. Loaded the public dataset.
2. Split the dataset into 80% training and 20% testing.
3. Used the same train-test split for all three models.
4. Trained three classification algorithms.
5. Evaluated their performance using multiple metrics.
6. Compared the results in a single comparison table.

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

Recall is used as the primary evaluation metric because identifying malignant cases is particularly important.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

## How to Run

Install the required libraries:

```bash
pip install numpy pandas scikit-learn jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `model_comparison.ipynb` and run all cells sequentially.

## Conclusion

Three machine learning algorithms were trained and evaluated using identical training and testing datasets.

Their performance was compared using accuracy, precision, recall, F1-score and ROC-AUC to identify the most suitable model based on recall.
