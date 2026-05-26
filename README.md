# Financial Time Series Forecasting with Recurrent Neural Networks

## Overview

This repository contains my Bachelor's Thesis project on the application of recurrent neural networks to financial time series forecasting.

The project focuses on predicting the daily closing price of the **IBEX 35** index using different recurrent neural network architectures, including **LSTM**, **GRU** and **Simple RNN** models. The objective is to evaluate whether recurrent neural networks can capture temporal dependencies in financial data and generate accurate short-term forecasts.

The full thesis document is included in the repository, together with the experimental notebooks used to implement and compare the main models.

## Academic Context

This project was developed as my Bachelor's Thesis in Physics at the **University of Zaragoza**.

- **Title:** Redes neuronales aplicadas a un problema de economía
- **Author:** Juan Sebastián Galvis Chacón
- **University:** University of Zaragoza
- **Year:** 2025

## Data Source

The raw data is not stored directly in this repository. Instead, it is downloaded from **Yahoo Finance** using the `yfinance` Python library.

The original thesis uses historical IBEX 35 data covering the period from **2010-01-01 to 2025-01-31**. The notebooks reproduce the data loading process directly from the source.

## Methodology

The general workflow followed in the project is:

1. Download historical IBEX 35 data from Yahoo Finance.
2. Select the daily closing price as the target variable.
3. Clean and preprocess the time series.
4. Split the data into training, validation and test sets.
5. Normalize the data using MinMax scaling.
6. Generate fixed-length temporal sequences.
7. Train different recurrent neural network architectures.
8. Evaluate model performance using RMSE and MAPE.
9. Compare predictions across LSTM, GRU and Simple RNN models.

## Models Implemented

The repository includes notebooks for the following experiments:

- `lstm_baseline_n20.ipynb`: baseline LSTM model with two recurrent layers and a temporal window of `n_steps = 20`.
- `lstm_3layers.ipynb`: LSTM model with increased depth using three recurrent layers.
- `lstm_dropout_first_layer.ipynb`: LSTM model with dropout applied to the first recurrent layer.
- `lstm_dropout_both_layers.ipynb`: LSTM model with dropout applied to both recurrent layers.
- `simple_rnn.ipynb`: Simple RNN model with two layers used as a simpler recurrent baseline.
- `gru.ipynb`: GRU model with two layers used as a computationally efficient alternative to LSTM.

The baseline temporal window is set to `n_steps = 20`. This parameter can be modified to reproduce the additional window-size experiments described in the thesis.

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- pandas
- scikit-learn
- matplotlib
- yfinance
- Google Colab / Jupyter Notebook
- LaTeX

## Repository Structure

```text
rnn-financial-time-series-forecasting/
│
├── README.md
├── .gitignore
├── requirements.txt
│
├── docs/
│   └── TFG_Juan_Galvis_RNN_Financial_Forecasting.pdf
│
└── notebooks/
    ├── gru.ipynb
    ├── lstm_3layers.ipynb
    ├── lstm_baseline_n20.ipynb
    ├── lstm_dropout_both_layers.ipynb
    ├── lstm_dropout_first_layer.ipynb
    └── simple_rnn.ipynb
```

## Main Results

The results show that recurrent neural networks are able to capture the general dynamics of the IBEX 35 closing price series with high accuracy.

The LSTM architecture is used as the main reference model. However, both the GRU and Simple RNN models achieve similar performance, suggesting that for this specific forecasting problem, short-term temporal information plays a particularly important role.

The experiments also show that increasing model complexity does not necessarily improve predictive performance. In particular, adding dropout did not improve the results in this case, and increasing the depth of the LSTM model produced results similar to the baseline configuration.

## Limitations

This project is academic in nature and should not be interpreted as a financial investment system.

Some limitations of the work include:

- Only the IBEX 35 closing price is used as input.
- External macroeconomic indicators are not included.
- The prediction horizon is limited to one day ahead.
- Results may vary between executions due to the stochastic nature of neural network training.
- The conclusions are specific to the IBEX 35 and the selected historical period.

## Thesis Document

The full Bachelor's Thesis document is available at:

```text
docs/TFG_Juan_Galvis_RNN_Financial_Forecasting.pdf
```

The thesis includes the theoretical background, methodology, model comparison, results, conclusions and code appendix.

## Author

**Juan Sebastián Galvis Chacón**

Portfolio: [https://juansebas0729.github.io](https://juansebas0729.github.io)  
LinkedIn: [Juan Galvis](https://www.linkedin.com/in/juan-galvis-chacón-09b231336)

*Notes:

The thesis document and the original notebooks are written in **Spanish**, as this project was developed as part of a Spanish-taught Bachelor's Degree in Physics at the University of Zaragoza.

The project was originally developed and executed in **Google Colab**. A `requirements.txt` file is included to indicate the main Python dependencies needed to reproduce the notebooks in a local environment.