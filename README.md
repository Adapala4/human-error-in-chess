# Predicting Human Errors in Chess Using Machine Learning

## Overview

This project investigates how machine learning can be used to predict blunders in chess. It focuses on the relationship between player skill, time pressure, position evaluation, and previous mistakes.

The project was developed as part of the Machine Learning course at İzmir Bakırçay University.

## Dataset

The dataset was obtained from ChessDigits and contains 200,000 rated chess games played on Lichess in May 2019.

- Game categories: Bullet, Blitz, Rapid, and Classical
- Sample size: 10,000 games
- Processed dataset: 623,351 moves
- Model features: 18
- Problem type: Binary classification
- Target variable: Blunder

Dataset source: [ChessDigits](https://web.chessdigits.com/data)

## Research Questions

- To what extent can human errors in chess be predicted?
- Does making a blunder increase the likelihood of another blunder?
- How does player Elo rating relate to blunder frequency?
- How does positional advantage affect the likelihood of a blunder?
- Which contributes more to model performance: time or position-related features?
- How do different machine learning models perform in blunder prediction?

## Methodology

- Exploratory Data Analysis (EDA)
- Data preprocessing and feature engineering
- Game-based training, validation, and test splits
- Handling class imbalance
- Hyperparameter optimization with cross-validation
- Model evaluation and comparison
- Feature importance analysis
- Ablation study

## Machine Learning Models

- Logistic Regression
- Random Forest
- XGBoost

## Model Performance

The following results were obtained on the held-out test set after hyperparameter optimization.

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.7853 | 0.3046 | 0.4949 | 0.3771 | 0.7720 |
| Random Forest | 0.7892 | 0.3138 | 0.5101 | 0.3885 | 0.7812 |
| XGBoost | 0.7800 | 0.3093 | 0.5474 | 0.3953 | 0.7846 |

Random Forest was selected as the final model based on its validation F1-score, although XGBoost achieved a slightly higher F1-score on the test set.

## Key Findings

- Blunders occurred approximately 2.74 times more frequently after a previous blunder.
- Higher-rated players generally had lower blunder rates.
- Balanced positions had lower blunder rates than advantageous or disadvantageous positions.
- Players with less remaining time generally had higher blunder rates.
- The ablation study indicated that position-related features contributed more to the selected model's predictive performance than time-related features.

These findings represent observed relationships and do not necessarily imply causation.

## Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

## Getting Started

1. Download the dataset from ChessDigits.
2. Open `human_error_chess.ipynb` in Google Colab.
3. Update the dataset path according to your file location.
4. Run the notebook cells in order.

**Note:** The current notebook contains explanations and comments in Turkish.

## Future Work

- English version of the notebook
- Interactive Streamlit application for blunder probability prediction and data visualization

## Contributors

- Ada Pala
- Ahmet Alp Çolak
- Kemal Batın Kayabaşı

İzmir Bakırçay University  
Department of Computer Engineering
