# FIFA World Cup Match Prediction

A machine learning project built in Python to predict international football match outcomes using historical match data, team Elo ratings, and recent performance statistics.

## Overview

This project uses an **XGBoost multiclass classification model** to predict whether the home team wins, the match ends in a draw, or the away team wins. Data preprocessing, feature engineering, model training, and evaluation are performed in a Jupyter notebook.

## Features

- Processes historical international football match results using Pandas.
- Standardizes historical country names to their current names.
- Calculates match outcome labels: home win, draw, or away win.
- Uses team Elo ratings to estimate relative team strength.
- Engineers features from each team's previous five matches, including goals scored, goals conceded, and win percentage.
- Trains an XGBoost model for three-class match outcome prediction.

## Tech Stack

- Python
- Jupyter Notebook
- Pandas
- XGBoost
- Scikit-learn

## Goal

Explore how historical match results, team strength, and recent performance can be used to predict international football outcomes through machine learning.
