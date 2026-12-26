# Support Vector Regression (SVR) on 1D Dataset

This project implements a Support Vector Regressor (SVR) using `scikit-learn` to model the relationship between a single independent variable $x$ and a dependent variable $y$.

## Table of Contents
1. [Project Overview](#project-overview)
2. [Dataset Details](#dataset-details)
3. [Project Workflow](#project-workflow)
4. [Model Performance](#model-performance)

## Project Overview
The goal of this project is to build a regression model using Support Vector Machines to predict a continuous target variable $y$ based on input features $x$. The workflow includes data preprocessing, model fitting, and performance evaluation.

## Dataset Details
- **Source File**: `data.csv`
- **Shape**: 94 rows, 2 columns
- **Features**:
  - `x`: Independent numeric variable
  - `y`: Dependent target variable

## Project Workflow
1. **Data Loading**: Read the dataset using `pandas`.
2. **Feature Extraction**: Separate the feature matrix $X$ and the target vector $Y$.
3. **Data Splitting**: Split the dataset into 80% training data and 20% test data (`random_state=42`).
4. **Model Selection**: Initialize and train a Support Vector Regressor (`SVR()`) with default RBF kernel.
5. **Evaluation**: Predict on the test set and compute regression metrics.

## Model Performance
- **Root Mean Squared Error (RMSE)**: 1.64
- **R² Score**: ~91.85%
