# Summative-Lab

# Amazon Reviews (C09_M08.ipynb)

## Purpose
This notebook analyses Amazon reviews (mostly Nook e-readers and tablets) in two parts: NLP and a neural network.

## Files
- `C09_M08.ipynb`: the analysis notebook
- `amazon_reviews_lab.csv`: the dataset

## Contents
| Part | What it does |
|---|---|
| **1. NLP** | Cleans the text (lowercase, tokenize, remove stopwords, lemmatize) and counts common words and bigrams |
| **3. Neural network** | Predicts the star rating from the review text, using TF-IDF features and a small dense network. Includes a class-weights experiment |

## Notes
- The Parts are independent. Each reloads the CSV, so the parts can be run separately.
- The neural network results change slightly between runs. A random seed is set, but the exact numbers can vary by machine.
- The ratings are imbalanced (58% are 5-star), so rely on the classification report and confusion matrix more than on accuracy.


# S&P 500 (ftsa.ipynb)

## Data Description
This notebook analyses S&P 500 returns and volatility from 2013 - 2022. The dataset was sourced from Yahoo Finance daily closing prices. The dataset is categorised as follows:
1. Training set: 2013-2021
2. Testing set: 2022

The percentage of log of returns was used in this analysis.

Returns were used in modelling the data instead of prices since:
1. Investors and fund managers are concerned with returns from the index rather than prices
2. Prices can be naive and misleading. The models can exhibit overfitting leading to poor forecast.
3. Returns are stationary unlike prices which are non-stationary.

## Objectives
The main objective was to model and forecast returns and volatility of the S&P 500 data. The specific objectives were as follows:
1. Use classical econometric models i.e ARMA models for modeling returns and compare with machine learning models
2. Model volatility using GARCH and EGARCH model and compare the results

## Modeling
From the two specific objectives, four models were used in this study. 
1. **ARMA - GARCH.** ARMA model was chosen to model returns since they exhibited no signs of trend and seasonality from the plots. GARCH was selected here to model volatility
2. **ARMA - EGARCH.** The EGARCH model was selected since it captures asymmetric shock effects.
3. **LightGBM - GARCH.** The lightGBM model was selected as the machine learning algorithm to model returns since it trains fast and does not require a lot of data unlike deep learning models. The features selected to model returns were lags of 1-5 days, rolling average of 5 days(1 trading week) and 21 days (1 trading month), a rolling standard deviation of 5 and 21 days, and absolute values of lag of 1 day. The GARCH model was used to model volatility
4. **LightGBM -EGARCH** model

The AIC and BIC values were used to compare the four models. The model with the lowest AIC and BIC was preferred, but if its improvement was small, the simpler model was selected.

5. **Baseline model.** The baseline model assumed in this analysis that the returns forecasted would be zero for all the 2022 year.

The Root Mean Squared Error (RMSE) was used to compare the selected model with the baseline model.

## Results and Observation
The LightGBM-EGARCH model had the lowest AIC and BIC values of the four models. It also had a slightly lower RMSE of 1.53% compared with ARMA-EGARCH (1.57%). Since the improvement was small, the simpler model, ARMA-EGARCH, was selected. Furthermore, the ARMA - EGARCH gave the most accurate volatility forecast with the lowest volatility MSE of 13.71.

However, the ARMA-EGARCH model, with an RMSE of 1.56%, did not beat the baseline model's RMSE of 1.52%. This shows that predicting zero returns for 2022 was more accurate than using a complex model.


## Findings
1. Returns cannot be forecast. This finding is in line with Weak Form Efficient Market Hypothesis theory stating that historical data cannot be used to predict current stock prices.
2. Volatility can be forecast. All four models captured volatility clustering, and ARIMA-EGARCH gave the most accurate volatility forecast.
3. Machine learning algorithms did not improve the results. LightGBM fitted the training data better than ARMA, but this did not lead to better forecasts in 2022.

## Limitation
1. Only one testing year was used. 2022 was an unusual bearish year in the markets with high volatility, unlike the previous years where the markets were calmer and bullish. 
2. Only past returns were used. No news or additional macro economic indicators data were used in this analysis.
3. Two staged models. The returns and volatility were modeled separately.

## Possible improvements
1. Use a rolling evaluation test method instead of setting one year as the test set.
2. Add outside information such as economic data.






## Files
- `ftsa.ipynb`: the analysis notebook

## Contents
| Part | What it does |
|---|---|
| **1. NLP** | Cleans the text (lowercase, tokenize, remove stopwords, lemmatize) and counts common words and bigrams |
| **3. Neural network** | Predicts the star rating from the review text, using TF-IDF features and a small dense network. Includes a class-weights experiment |

# Members 
- Darius Mutahi 
- Doreen Wathimu
- John Paul
- Grace Njoroge
- Julie Njoroge
