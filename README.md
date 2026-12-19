# Churn Prediction using Iranian Telecom Dataset

The objective of this project is to predict customer who are likely to churn using Machine Learning.

Data Source: [Iranian Churn](https://archive.ics.uci.edu/dataset/563/iranian+churn+dataset)

## How to download the data
---
**Install the UCI ML Repo**
```
pip install ucimlrepo
```
**Import the dataset into your code**
```
from ucimlrepo import fetch_ucirepo 
  
# fetch dataset 
iranian_churn = fetch_ucirepo(id=563) 
  
# data (as pandas dataframes) 
X = iranian_churn.data.features 
y = iranian_churn.data.targets 