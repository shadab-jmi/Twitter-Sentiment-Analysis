# Twitter Sentiment Analysis using NLP and Machine Learning

## Overview

This project builds a binary sentiment classification system using the Sentiment140 dataset containing 1.6 million labeled tweets. The objective is to classify tweets as positive or negative using Natural Language Processing (NLP) techniques and machine learning models.

The project includes data preprocessing, feature engineering using TF-IDF vectorization, model training, evaluation, and visualization of sentiment patterns.

---

## Dataset

**Dataset:** Sentiment140

**Size:** 1,600,000 tweets

**Classes:**

* 0 → Negative Sentiment
* 1 → Positive Sentiment

**Features Used:**

* Tweet Text
* Sentiment Label

---

## Project Pipeline

### 1. Data Preprocessing

The following preprocessing steps were applied:

* Lowercasing text
* URL removal
* User mention removal
* Special character removal
* Stopword filtering
* Lemmatization
* Negation preservation (e.g., "not", "no")

### 2. Feature Engineering

Text data was transformed into numerical features using:

* TF-IDF Vectorization
* Unigrams and Bigrams
* 100,000 maximum features

### 3. Model Training

The following machine learning models were trained and evaluated:

* Multinomial Naive Bayes
* Logistic Regression

---

## Results

### Logistic Regression (Best Model)

| Metric    | Score  |
| --------- | ------ |
| Accuracy  | 80.07% |
| Precision | 79.10% |
| Recall    | 81.72% |
| F1-Score  | 80.39% |

### Naive Bayes

| Metric    | Score  |
| --------- | ------ |
| Accuracy  | 78.20% |
| Precision | 78.40% |
| Recall    | 77.86% |
| F1-Score  | 78.13% |

---

## Evaluation

Model performance was evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix
* Classification Report

### Confusion Matrix (Logistic Regression)

| Actual / Predicted | Negative | Positive |
| ------------------ | -------- | -------- |
| Negative           | 124,800+ | 35,000+  |
| Positive           | 29,000+  | 130,000+ |

---

## Visualizations

The project includes:

* Sentiment Distribution
* Positive Word Frequency Analysis
* Negative Word Frequency Analysis
* Word Clouds
* Model Performance Comparison

---

## Technologies Used

* Python
* Pandas
* NumPy
* NLTK
* Scikit-learn
* Matplotlib
* Seaborn
* WordCloud

---

## Future Improvements

* Linear SVM-based Sentiment Classification
* Deep Learning with LSTM/GRU Networks
* BERT-based Transformer Models
* Real-Time Twitter Stream Analysis
* Multi-Class Emotion Classification

---

## Conclusion

This project demonstrates a complete NLP workflow for large-scale sentiment analysis. By combining text preprocessing, TF-IDF feature engineering, and machine learning models, the final Logistic Regression classifier achieved approximately 80% accuracy on 1.6 million tweets from the Sentiment140 dataset.

