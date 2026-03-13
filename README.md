# Naive Bayes, PCA and Feature Selection (From Scratch)

This project implements several classical machine learning techniques **from scratch** without using libraries such as scikit-learn.  
The goal was to better understand how these algorithms actually work internally rather than relying on built-in implementations.

The project was completed collaboratively as part of a machine learning assignment.

## Contributors

- Muhammed Khalid Hamid
- Abd allah 

## Datasets

Two datasets were used for experimentation:

**Wine Dataset**
- Contains chemical properties of different wines
- Used to experiment with dimensionality reduction using PCA and classification with Naive Bayes

**Car Evaluation Dataset**
- A categorical dataset used to evaluate car acceptability
- Used mainly to test Naive Bayes and feature selection

## Implemented Algorithms

### Naive Bayes Classifier
Implemented from scratch by computing:

- Prior probabilities of each class
- Likelihood of each feature given the class
- Posterior probabilities for prediction

The classifier predicts the class with the highest posterior probability.

### Principal Component Analysis (PCA)

PCA was implemented step by step:

1. Standardizing the data
2. Computing the covariance matrix
3. Calculating eigenvalues and eigenvectors
4. Sorting principal components by explained variance
5. Projecting the data into a lower dimensional space

This allows the dataset to be represented using fewer dimensions while preserving most of the variance.

### Feature Selection

Feature selection was applied to identify the most informative features for classification.  
Reducing the number of features can help simplify the model and sometimes improve performance.

## Experiments

We experimented with different approaches:

- Naive Bayes on the original dataset
- Naive Bayes after applying feature selection
- Naive Bayes after dimensionality reduction using PCA

The goal was to observe how dimensionality reduction and feature selection affect classification performance.

## Tools Used

- Python
- NumPy
- Google Colab

## Repository Structure

Naive-Bayes-PCA/
- SUP_ASS.ipynb
- README.md

## Purpose of the Project

This project focuses on understanding the mathematics and implementation details behind common machine learning algorithms by building them from scratch.
