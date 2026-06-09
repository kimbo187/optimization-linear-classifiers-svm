# Optimization, Linear Classifiers and Support Vector Machines

This repository contains three applied machine learning notebooks focused on optimization methods for linear models and classifiers. The project demonstrates how optimization concepts such as least squares, gradient descent, the perceptron algorithm, constrained optimization, and support vector machines can be implemented and studied in Python.

The notebooks were originally developed as lab tasks and have been renamed and organized into a clean GitHub portfolio structure.

## Project Overview

This project covers three central topics in machine learning optimization:

1. **Least Squares and Gradient Descent**
   - Studies least squares regression as an optimization problem.
   - Compares closed-form solutions with iterative optimization.
   - Demonstrates how gradients can be used to minimize an objective function.

2. **Perceptron Linear Classifier**
   - Implements a linear classifier based on the perceptron learning rule.
   - Uses misclassified samples to update the decision boundary.
   - Connects geometric intuition with optimization-based learning.

3. **Support Vector Machine Optimization**
   - Studies maximum-margin classification.
   - Explores how SVMs can be formulated as constrained optimization problems.
   - Connects margin maximization, constraints, and classification performance.

## Repository Structure

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── least_squares_gradient_descent.ipynb
│   ├── perceptron_linear_classifier.ipynb
│   └── support_vector_machine_optimization.ipynb
└── docs/
    └── project_summary.md
```

## Notebook 1: Least Squares and Gradient Descent

File:

```text
notebooks/least_squares_gradient_descent.ipynb
```

This notebook focuses on least squares regression as an optimization problem. It demonstrates how a model can be fitted by minimizing a loss function and how gradient-based methods can be used when closed-form solutions are not the main focus.

Main concepts:

- Least squares regression
- Objective functions
- Loss minimization
- Gradient descent
- Closed-form vs iterative optimization
- Prediction error

## Notebook 2: Perceptron Linear Classifier

File:

```text
notebooks/perceptron_linear_classifier.ipynb
```

This notebook focuses on linear classification using the perceptron algorithm. The perceptron updates its weights based on misclassified samples and learns a separating hyperplane for binary classification.

Main concepts:

- Linear decision boundaries
- Hyperplanes
- Signed classification scores
- Misclassification-based updates
- Perceptron learning rule
- Binary classification

## Notebook 3: Support Vector Machine Optimization

File:

```text
notebooks/support_vector_machine_optimization.ipynb
```

This notebook focuses on Support Vector Machines and maximum-margin classification. It connects the geometric idea of a wide margin with the mathematical formulation of SVMs as constrained optimization problems.

Main concepts:

- Support Vector Machines
- Maximum-margin classifiers
- Hard-margin and soft-margin intuition
- Constrained optimization
- Quadratic programming intuition
- Classification boundaries

## Key Machine Learning Concepts

- Optimization in machine learning
- Objective functions
- Gradient descent
- Least squares regression
- Linear classifiers
- Perceptron algorithm
- Decision boundaries
- Hyperplanes
- Support Vector Machines
- Maximum-margin classification
- Constrained optimization
- Convex optimization intuition

## Technologies Used

- Python
- NumPy
- Matplotlib
- scikit-learn
- Jupyter Notebook

## Installation

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Then open the notebooks inside the `notebooks/` folder.

## Requirements

```text
numpy
matplotlib
scikit-learn
jupyter
```

## Example Workflow

```bash
git clone https://github.com/<your-username>/optimization-linear-classifiers-svm.git
cd optimization-linear-classifiers-svm

python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
jupyter notebook
```

## What This Project Demonstrates

This project demonstrates the ability to:

- formulate machine learning problems as optimization problems
- implement and analyze gradient-based learning
- understand the geometry of linear classifiers
- connect perceptron learning with decision boundaries
- explain how SVMs use margins and constraints
- organize machine learning lab work into a clean and reproducible GitHub portfolio project

## Notes

This repository is intended as a machine learning portfolio project. It focuses on understanding the optimization foundations behind common machine learning models rather than only using ready-made library functions.
