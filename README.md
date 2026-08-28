SMS Spam Classification Pipeline: A Comparative Study of Machine Learning Models Across Variable Dataset Scales

 Project Overview
This repository contains the official implementation of a Natural Language Processing (NLP) pipeline designed for automated binary classification of SMS messages into **Legitimate (Ham)** or **Spam**. 
# Comparative Analysis of Machine Learning Models for SMS Spam Detection

An end-to-end Natural Language Processing (NLP) pipeline that evaluates and compares traditional machine learning classifiers for SMS spam detection. This project demonstrates text preprocessing, feature extraction using TF-IDF, model training, and performance evaluation on scaled datasets.


## 📌 Executive Summary

Spam messaging poses security and privacy risks to mobile users. This project benchmarks two popular machine learning algorithms—**Multinomial Naive Bayes (NB)** and **Linear Support Vector Classification (LinearSVC)**—to determine the most effective approach for short-text classification.

* **Best Performing Model:** `LinearSVC`
* **Top Accuracy:** **97.85%** (on the full dataset)
* **High Recall for Spam:** **90.00%** (minimizing undetected spam messages)

---

## 📊 Performance Overview & Comparison

Both models were evaluated on the **SMS Spam Collection Dataset** ($N=5,572$) using an 80/20 train-test split. To analyze scalability and data efficiency, models were also tested on reduced dataset sizes (25%, 50%, and 75%).

### Final Model Comparison (100% Dataset)

| Metric | Multinomial Naive Bayes | Linear Support Vector Classifier (LinearSVC) |
| :--- | :---: | :---: |
| **Accuracy** | 97.67% | **97.85%** |
| **Precision (Spam)** | **100.00%** | 93.91% |
| **Recall (Spam)** | 82.67% | **90.00%** |
| **F1-Score (Spam)** | 90.51% | **91.91%** |

---

## 📈 Scalability Analysis (Data Scaling)

| Dataset Size | Model | Accuracy | Spam Precision | Spam Recall | Spam F1-Score |
| :---: | :--- | :---: | :---: | :---: | :---: |
| **25%** | Naive Bayes | 95.96% | 100.00% | 70.00% | 82.35% |
| | LinearSVC | 96.86% | 91.89% | 85.00% | 88.31% |
| **50%** | Naive Bayes | 97.31% | 100.00% | 80.00% | 88.89% |
| | LinearSVC | 97.31% | 94.44% | 85.00% | 89.47% |
| **75%** | Naive Bayes | 97.31% | 100.00% | 80.00% | 88.89% |
| | LinearSVC | 97.76% | 94.38% | 88.89% | 91.56% |
| **100%** | Naive Bayes | 97.67% | 100.00% | 82.67% | 90.51% |
| | **LinearSVC** | **97.85%** | **93.91%** | **90.00%** | **91.91%** |

---

## 🛠️ Pipeline Architecture

1. **Text Preprocessing:**
   - Lowercasing & noise removal (special characters, digits, punctuation via Regex).
   - Tokenization & English Stopwords removal using NLTK.
   - Word Stemming via `PorterStemmer`.

2. **Feature Extraction:**
   - Vectorization using `TfidfVectorizer` (max features tuned to 3,000).

3. **Classification & Evaluation:**
   - Model fitting (`MultinomialNB` vs `LinearSVC`).
   - Evaluation metrics: Accuracy, Precision, Recall, F1-Score, and Confusion Matrix.

---


 Author Information

Student Name: Leena Yaseen

Degree Program: B.Sc. Applied Artificial Intelligence

Institution: IU International University of Applied Sciences

Module: Project: Natural Language Processing
