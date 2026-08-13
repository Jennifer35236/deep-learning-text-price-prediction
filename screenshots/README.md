# Project Visuals

This directory contains visualisations from the **Deep Learning for Marvel Comics** project.

The visuals support the exploratory analysis and comparison of deep learning models used to predict comic book prices from textual descriptions and metadata.

## Visualisations

### 1. Comic Price Distribution

`price-distribution.png`

Shows the distribution of comic issue prices in the Marvel Comics dataset. The analysis highlights the strongly right-skewed nature of the target variable, with most comics concentrated in the lower price range.

### 2. Description Length vs Price

`text-length-vs-price.png`

Examines the relationship between the length of a comic issue description and its price.

The analysis suggests that description length alone does not provide a strong indication of comic price, supporting the use of NLP models that can capture semantic information from the text.

### 3. Model Comparison by MAE

`model-comparison-mae.png`

Compares the Mean Absolute Error (MAE) of the three deep learning approaches:

- Multilayer Perceptron (MLP)
- Long Short-Term Memory (LSTM)
- BERT

Lower MAE represents better predictive performance. The LSTM model achieved the lowest error among the compared models.

### 4. Model Comparison by R²

`model-comparison-r2.png`

Compares the R² scores of MLP, LSTM and BERT for the text-based price prediction experiment.

The visual provides another perspective on how effectively each model captured variation in comic prices.

## Model Metrics

`model-comparison-metrics.csv`

Contains the model evaluation metrics used for the comparison visualisations.

## Purpose

These visuals provide a concise summary of:

- the comic price distribution
- characteristics of the textual data
- differences in model performance
- the challenges associated with predicting rare, high-value comic issues

They complement the full modelling and evaluation workflow contained in the project notebook.
