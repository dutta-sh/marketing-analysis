# Marketing Analysis

This repo contains the notebook that analyzes the [marketing analysis data](./data/bank-additional-full.csv) and attempts to determine the features that drive a car's price and hence what features are customers mostly interested in.


The notebook is present in this [github repo](./prompt_III.ipynb) as well as on [Google Colab](https://colab.research.google.com/drive/1McPGLzaaBCiUN2Iw1WEtMW9V4ZwvuyT1?usp=sharing).

## Problem Statement (as provided in the notebook prompt)

In this practical application, your goal is to compare the performance of the classifiers we encountered in this section, namely K Nearest Neighbor, Logistic Regression, Decision Trees, and Support Vector Machines. 
We will utilize a dataset related to marketing bank products over the telephone

## Technical Description

The goal is to:
- perform exploratory data analysis (EDA) to identify key features
- apply data preprocessing techniques to prepare the dataset
- and use statistical and machine learning models to quantify the impact of each feature

Between May 2008 and November 2010, a banking client in Portugal launched 17 marketing campaigns aimed at converting potential customers into actual clients. 
With an overall conversion rate of 8%, it became clear that certain factors significantly influenced the likelihood of a successful conversion. 
A correlation analysis showed that the strongest predictor of conversion was the amount of time a bank representative spent speaking with a prospect during a cold call. 
The second most influential factor was the month in which the call occurred.

## Steps

### Load and Preview the Data
- Let’s load the data and check the structure — including target variable (price) and potential predictors (e.g., year, mileage, make, model, condition, etc.).

### Business Understanding:

The client is a bank seeking to predict whether a customer will purchase a financial product based on their demographic profile and their engagement with marketing campaigns.

### Understanding the Data

There are 10 numerical and 10 categorical features. There is no missing data, but some fields are assigned to 'unknown', etc.

  <img src="./images/hist.png" alt="Histogram" width="500" height="300">


### Pair Plot
  <img src="./images/pair-plot.png" alt="Pair Plot" width="1000" height="500">

### Feature Engineering
Four features stand out being skewed: duration, campaign, pdays and previous. This could be potentially solved with QuantileTransformer
The skewed features can be seen raw in the above pair plot. 


StandardScaler transform:

  <img src="./images/standard.png" alt="Pair Plot" width="800" height="250">


QuantileTransformer transform:

  <img src="./images/quantile.png" alt="Pair Plot" width="800" height="250">


### Analyze correlation between features

  <img src="./images/heatmap-numeric.png" alt="Pair Plot" width="500" height="500">

In determining which model produced the most accurate results, each model was compared. 
Results showed Logistic Regression to be the winner.

| model_name             | train_time (s)  | train_acc  | test_acc  |
|------------------------|-----------------|------------|-----------|
| Dummy                  | 0.004693        | 0.887344   | 0.887351  |
| K-Nearest Neighbors    | 0.005613        | 0.916024   | 0.896698  |
| Logistic Regression    | 0.730419        | 0.909590   | 0.912600  |
| Decision Tree          | 0.428155        | 1.000      | 0.893542  |
| Support Vector Machine | 26.220433       | 0.917147   | 0.911386  |
