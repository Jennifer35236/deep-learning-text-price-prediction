# Dataset

This directory contains the dataset used for the **Deep Learning for Marvel Comics** project.

## File

`Marvel_Comics.csv`

The dataset contains metadata describing Marvel comic issues and is used to investigate whether comic-book characteristics can be used to predict **issue price** and **reader ratings**.

## Analysis

The dataset supports several deep-learning and NLP experiments, including:

- comic issue price prediction
- issue rating prediction
- metadata preprocessing and feature engineering
- text representation and embeddings
- MLP modelling
- LSTM modelling
- BERT and transformer-based modelling
- comparison of model performance

## Project Context

The dataset is used as part of the project:

**Deep Learning for Marvel Comics: Predicting Issue Ratings and Price from Metadata**

The analysis explores how structured comic metadata and textual information can be transformed into features suitable for deep-learning models.

## Usage

The dataset can be loaded in Python using Pandas:

```python
import pandas as pd

df = pd.read_csv("data/Marvel_Comics.csv")

print(df.head())
print(df.shape)
