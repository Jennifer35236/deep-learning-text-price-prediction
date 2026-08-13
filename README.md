# Deep Learning for Marvel Comics

## Predicting Comic Issue Prices and Ratings from Metadata

A Deep Learning and Generative AI project exploring whether Marvel Comics metadata and textual descriptions can be used to predict comic issue prices and reader ratings.

The project applies **Natural Language Processing (NLP)** and deep learning techniques to comic-book metadata, comparing different neural architectures and transformer-based approaches.

---

## Project Objectives

The project investigates three main questions:

- Can comic issue prices be predicted using metadata and textual descriptions?
- Can reader ratings be predicted from comic metadata?
- How useful are textual descriptions, creator information and publishing characteristics when modelling comic performance?

The wider project also explores the potential of generative AI for producing comic descriptions and promotional content.

---

## Dataset

The analysis uses:

`data/Marvel_Comics.csv`

The dataset contains Marvel comic issue metadata including information such as:

- comic and issue titles
- descriptions
- publication information
- price
- rating
- writer
- penciler
- cover artist

Text descriptions provide an important unstructured-data component that allows NLP and deep-learning techniques to be incorporated into the analysis.

---

## Project Workflow

The project follows the **CRISP-DM** methodology:

```text
Business Understanding
        ↓
Data Understanding
        ↓
Data Preparation
        ↓
Feature Engineering
        ↓
Deep Learning Modelling
        ↓
Model Evaluation
        ↓
Business Interpretation
```

---

## Data Preparation

The preprocessing workflow includes:

- text normalisation
- removal of encoding artefacts and special characters
- missing-value handling
- publication-date parsing
- categorical encoding
- creator-based feature engineering
- text tokenisation and representation
- train/test preparation

Temporal information was also derived from publication dates to allow publishing patterns to be incorporated into the analysis.

---

## Natural Language Processing

Comic descriptions contain narrative information that cannot be represented directly by conventional numerical models.

The project therefore explores NLP techniques for transforming comic descriptions into numerical representations suitable for deep-learning models.

Techniques explored include:

- text cleaning
- tokenisation
- embeddings
- sequential text modelling
- transformer-based representations
- Sentence-BERT embeddings

This allows semantic information from comic descriptions to contribute to predictive modelling.

---

## Deep Learning Models

### Multilayer Perceptron (MLP)

The MLP provides a feedforward neural-network baseline.

It can learn non-linear relationships between transformed input features and comic prices, but does not explicitly model the sequential structure of text.

### Long Short-Term Memory Network (LSTM)

LSTM networks are designed for sequential data and can retain contextual information across sequences.

This makes them particularly suitable for analysing comic descriptions where word order and contextual relationships may contain information relevant to price.

### BERT

BERT provides contextual transformer-based representations of text.

The project evaluates whether BERT's semantic representation capabilities improve price prediction compared with the MLP and LSTM approaches.

---

## Model Comparison

The original analysis compared MLP, LSTM and BERT across multiple regression evaluation measures.

The saved project results showed that **LSTM provided the strongest overall performance for the text-based comic price prediction task**.

The analysis found that LSTM achieved lower prediction errors than the other tested approaches and demonstrated more stable generalisation across the evaluated data.

MLP provided a useful baseline but showed signs of overfitting.

BERT demonstrated the potential of transformer-based representations, although it did not outperform LSTM in the implemented regression configuration.

---
## Model Evaluation Visualisations

The following visualisations are taken from the original project evaluation and illustrate the dataset characteristics and performance of the MLP, LSTM and BERT models.

### Comic Price Distribution

The target variable is strongly right-skewed, with most comic issues concentrated in the lower price range and relatively few high-priced observations.

![Comic Price Distribution](screenshots/price-distribution-report.png)

### Description Length vs Price

The relationship between description length and comic price is weak, indicating that the amount of text alone is not sufficient for predicting price.

![Text Length vs Price](screenshots/text-length-vs-price-report.png)

### MLP vs LSTM vs BERT Training

Training and validation MAE were monitored to compare learning behaviour across the three deep-learning approaches.

The LSTM demonstrated the strongest overall performance, while the MLP showed signs of overfitting and BERT did not outperform the LSTM in this implementation.

![Model Training MAE](screenshots/model-training-mae-report.png)

### Predicted vs Actual Comic Prices

The predicted-versus-actual comparison illustrates how the three models generalised to unseen comic issues.

The models performed more effectively within the common lower-price range, while rare high-priced comics remained more difficult to predict.

![Predicted vs Actual Prices](screenshots/predicted-vs-actual-report.png)

## Price Prediction

Comic price prediction was formulated as a regression problem.

The broader predictive framework incorporated numerical, categorical and textual information.

The project report also evaluates a deep feedforward regression model using metadata and Sentence-BERT representations.

Reported test performance included:

| Metric | Test Result |
|---|---:|
| RMSE | 0.51 |
| MAE | 0.39 |
| R² | 0.84 |

The reported R² indicates that the metadata-based regression model captured a substantial proportion of the variation in comic issue prices.

---

## Rating Prediction

Reader-rating prediction was formulated as a multi-class classification problem using the comic rating scale.

The classification architecture used dense layers with a softmax output and categorical cross-entropy loss.

Class weighting was used to reduce the effect of rating imbalance.

Reported test performance included:

| Metric | Test Result |
|---|---:|
| Accuracy | ~82% |
| Precision | 0.79 |
| Recall | 0.78 |
| F1 Score | 0.79 |

The analysis found that most classification errors occurred between neighbouring rating categories.

---

## Key Findings

### LSTM performed strongly for text-based price prediction

The sequential architecture was effective at learning patterns from comic descriptions and produced the strongest overall performance among the MLP, LSTM and BERT experiments.

### Price distribution presented a modelling challenge

Comic prices were strongly right-skewed, with most observations concentrated at lower prices and relatively few high-value issues.

This made high-price comics more difficult for the models to predict accurately.

### Description length alone was not sufficient

The analysis did not identify a strong relationship between description length and comic price.

This suggests that the **meaning and context of the text** are more informative than simple text-length measurements.

### Transformer complexity did not guarantee better performance

Although BERT is a more sophisticated NLP architecture, it did not automatically outperform the LSTM model.

This demonstrates the importance of model configuration, fine-tuning, dataset size and task characteristics when selecting deep-learning architectures.

---

## Generative AI

The wider project also investigates the potential use of transformer-based generative models such as **GPT-2** for generating comic summaries and promotional descriptions from metadata.

Potential applications include:

- automated comic summaries
- marketing copy generation
- recommendation-system descriptions
- catalogue content generation

This extends the project beyond prediction into generative AI applications for digital publishing.

---

## Business Applications

The techniques explored in this project could support applications such as:

- automated comic price estimation
- digital catalogue analytics
- comic recommendation systems
- collector valuation tools
- customer-facing appraisal applications
- automated marketing descriptions
- publishing analytics

A future system could combine comic descriptions, structured metadata and cover images to create a multimodal valuation model.

---

## Technology Stack

- Python
- Pandas
- NumPy
- TensorFlow
- Keras
- PyTorch
- Scikit-learn
- Hugging Face Transformers
- Sentence-Transformers
- BERT
- LSTM
- NLTK
- Jupyter Notebook
- Google Colab

---

## Repository Structure

```text
deep-learning-text-price-prediction/
│
├── data/
│   ├── Marvel_Comics.csv
│   └── README.md
│
├── notebooks/
│   ├── marvel-comics-deep-learning.ipynb
│   └── README.md
│
├── screenshots/
│
├── .gitignore
├── README.md
└── requirements.txt
```

---

## Skills Demonstrated

This project demonstrates experience with:

- Deep Learning
- Natural Language Processing
- Neural Networks
- LSTM
- BERT
- Transformer Models
- Sentence Embeddings
- Regression
- Multi-Class Classification
- Model Evaluation
- Feature Engineering
- Text Preprocessing
- Generative AI
- CRISP-DM
- Data Visualisation
- Model Interpretation

---

## Academic Context

**Module:** Deep Learning and Generative AI  
**Programme:** MSc Data Analytics  
**Institution:** National College of Ireland  
**Year:** 2025

This project was originally completed as a **group academic project** and has been reorganised here into a portfolio-friendly repository.

---

## Future Improvements

Potential extensions include:

- incorporating comic cover images using CNNs or Vision Transformers
- improving BERT fine-tuning
- experimenting with RoBERTa and newer transformer architectures
- handling rare high-value comics more effectively
- incorporating character popularity and issue rarity
- combining textual and visual features in a multimodal model
- developing an interactive comic-price estimation application
- improving generative descriptions using newer language models

---

## Portfolio Note

This repository presents the original academic project in a cleaner portfolio format.

The notebook, dataset, methodologies and reported results originate from the project materials. The repository is intended to demonstrate practical experience applying deep learning and NLP techniques to a real-world-style predictive analytics problem.
