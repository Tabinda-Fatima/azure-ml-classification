# Azure ML Binary Classification

A no-code machine learning project built with **Azure Machine Learning Designer** to compare two binary classification models on the same dataset.

The project evaluates a **Two-Class Boosted Decision Tree** and a **Two-Class Logistic Regression** pipeline to determine which model provides better classification performance.

---

## Project Overview

This repository contains two machine learning pipelines created entirely in Azure Machine Learning Designer.

Both models were trained and evaluated using the same dataset, allowing their performance to be compared fairly.

The project focuses on:

- Building classification pipelines without writing code
- Preparing and splitting data inside Azure ML Designer
- Training multiple classification models
- Evaluating model performance
- Comparing results using accuracy and other evaluation metrics

---

## Models Included

### Two-Class Boosted Decision Tree

The Boosted Decision Tree model was trained as the first classification approach.

It achieved moderate performance, with accuracy of approximately **60%**, but the results were less reliable compared with the Logistic Regression model.

### Two-Class Logistic Regression

The Logistic Regression model produced significantly stronger results.

It achieved accuracy above **90%**, making it the better-performing model for this dataset.

---

## Model Comparison

| Model | Approximate Accuracy | Result |
|---|---:|---|
| Two-Class Boosted Decision Tree | 60% | Moderate performance |
| Two-Class Logistic Regression | 90%+ | Best-performing model |

Based on the evaluation results, **Two-Class Logistic Regression** was the more suitable model for this binary classification task.

---

## Workflow Process

Both pipelines follow a similar machine learning process:

```text
Dataset
   ↓
Data Preparation
   ↓
Split Data
   ↓
Train Model
   ↓
Score Model
   ↓
Evaluate Model
```

---

## Tech Stack

- Azure Machine Learning
- Azure ML Designer
- Two-Class Boosted Decision Tree
- Two-Class Logistic Regression
- Binary Classification
- No-code Machine Learning

---

## Repository Structure

```text
azure-ml-classification/
│
├── README.md
├── model_boosted_decision_tree/
└── model_logistic_regression/
```

Each model folder contains screenshots of the pipeline structure and evaluation results.

---

## Screenshots

### Boosted Decision Tree Pipeline

Add the screenshot from the `model_boosted_decision_tree` folder here.

```md
![Boosted Decision Tree Pipeline](model_boosted_decision_tree/your-image-name.png)
```

### Boosted Decision Tree Evaluation

```md
![Boosted Decision Tree Evaluation](model_boosted_decision_tree/your-evaluation-image.png)
```

### Logistic Regression Pipeline

Add the screenshot from the `model_logistic_regression` folder here.

```md
![Logistic Regression Pipeline](model_logistic_regression/your-image-name.png)
```

### Logistic Regression Evaluation

```md
![Logistic Regression Evaluation](model_logistic_regression/your-evaluation-image.png)
```

Replace the placeholder image names with the exact filenames stored inside each folder.

---

## Key Findings

- Both models were trained on the same dataset.
- Logistic Regression significantly outperformed the Boosted Decision Tree model.
- The Logistic Regression model achieved accuracy above 90%.
- The Boosted Decision Tree model achieved approximately 60% accuracy.
- Azure ML Designer made it possible to build and compare both pipelines without writing code.

---

## Use Cases

This project demonstrates how Azure Machine Learning Designer can be used for:

- Binary classification problems
- No-code model development
- Model performance comparison
- Educational machine learning projects
- Rapid experimentation with multiple algorithms

---

## Conclusion

The comparison showed that **Two-Class Logistic Regression** was the stronger model for this dataset.

Its higher accuracy and more reliable performance made it the preferred choice over the Boosted Decision Tree model.

---

## Author

**Tabinda Fatima**

AI Automation & Workflow Developer
