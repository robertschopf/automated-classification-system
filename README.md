# Vehicle Silhouette Classification (Supervised Learning)

This project builds and compares supervised classification models to distinguish between buses, vans and cars from 18 geometric silhouette features for Prospect Auto. The goal is to see how reliably structured silhouette features separate vehicle types in practice.

## Goal

* Explore feature distributions, correlations and class balance across the vehicle silhouette dataset.
* Prepare and scale numerical features, split the data into training and test sets, and train classification models.
* Compare model performance and identify which silhouette features and vehicle classes are easiest or hardest to separate.

## Approach

1. **Data exploration and preparation:** Inspected dataset structure, missing values, feature distributions and class balance in Python, then standardized numerical features and created a train/test split.
2. **Model training and evaluation:** Trained classification models (such as Random Forest, Support Vector Machines and Logistic Regression) using scikit-learn and evaluated them on test data via accuracy, precision, recall, F1 score and confusion matrices.
3. **Error and feature review:** Checked which features contributed most to separation and where misclassifications occurred.

## Key Findings

* Geometric silhouette features (such as compactness, circularity and elongatedness) separated buses clearly from vans and cars.
* Tree-based and margin-based models (such as Random Forest and SVM) handled the non-linear feature relationships well on unseen test data.
* Distinguishing between cars and vans involved more overlap than identifying buses, making class-level error inspection important before any operational use.

## Tools and Notebook

* **Tools:** Python (pandas, NumPy, scikit-learn, Matplotlib, Seaborn), Google Colab
* **Notebook:** [Google Colab Notebook](https://colab.research.google.com/drive/1A2FYZacpN4Ck65cxiW-7rqkyu40NLjad#scrollTo=4al3YbIhmm9K)
