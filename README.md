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

## Purpose
This notebook analyses S&P 500 data to anticipate market conditions and plan investment strategies or budgeting decisions with greater confidence.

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
