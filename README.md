SMS Spam Classification Pipeline: A Comparative Study of Machine Learning Models Across Variable Dataset Scales

 Project Overview
This repository contains the official implementation of a Natural Language Processing (NLP) pipeline designed for automated binary classification of SMS messages into **Legitimate (Ham)** or **Spam**. 

The study evaluates the impact of dataset scaling on baseline classifiers (**Multinomial Naive Bayes**, **Logistic Regression**, and **Linear Support Vector Classification**) using progressive dataset sizes (1,000, 3,000, and ~5,572 samples).

The project is submitted as part of the academic coursework for the Bachelor of Science in Applied Artificial Intelligence.

---

System Architecture & Methodology

The classification pipeline follows a modular sequence:
1. **Text Preprocessing**:
   - Lowercase normalization.
   - Regular expression (Regex) filtering to strip URLs (`https?://\S+|www\.\S+`) and numerical digits (`\d+`).
   - Removal of standard English punctuation marks.
   - Filtering of non-informative English stopwords (`nltk.corpus.stopwords`).
   - Stemming using the Porter Stemming algorithm (`nltk.stem.PorterStemmer`).
2. **Feature Extraction**:
   - Term Frequency-Inverse Document Frequency (TF-IDF) vectorization constrained to `max_features=3000`.
3. **Model Evaluation**:
   - Progressive evaluation using an 80/20 Train/Test split across three distinct scale subsets (1k, 3k, and Full).
4. **Inference Pipeline**:
   - Real-time custom classification engine (`predict_custom_message()`) utilizing the optimal trained model (`LinearSVC`).

---

Experimental Results & Comparative Performance

| Dataset Scale | Model | Accuracy (%) | Precision (%) | Recall (%) | F1-Score (%) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Small (1,000)** | Multinomial NB | 91.00 | 100.00 | 30.77 | 47.06 |
| **Small (1,000)** | Logistic Regression | 87.50 | 100.00 | 3.85 | 7.41 |
| **Small (1,000)** | **Linear SVM** | **95.00** | **100.00** | **61.54** | **76.19** |
| **Medium (3,000)**| Multinomial NB | 96.00 | 100.00 | 75.51 | 86.05 |
| **Medium (3,000)**| Logistic Regression | 91.83 | 96.23 | 52.04 | 67.55 |
| **Medium (3,000)**| **Linear SVM** | **97.17** | **100.00** | **82.65** | **90.50** |
| **Full (~5,572)** | Multinomial NB | 97.85 | 100.00 | 84.00 | 91.30 |
| **Full (~5,572)** | Logistic Regression | 95.25 | 97.09 | 66.67 | 79.05 |
| **Full (~5,572)** | **Linear SVM** | **98.12** | **98.50** | **87.33** | **92.58** |

Key Findings:
- **Optimal Classifier**: `LinearSVC` consistently outperformed probabilistic and logistic models across all metrics, achieving an overall **Accuracy of 98.12%** and an **F1-Score of 92.58%** on the full dataset.
- **Sensitivity to Dataset Size**: Logistic Regression exhibited high sensitivity to sample sparsity in smaller subsets (3.85% Recall at 1,000 samples), but demonstrated significant recovery as data volume scaled to full capacity.
- **Precision Optimization**: Multinomial Naive Bayes maintained zero False Positives across all scales (100.00% Precision), making it a conservative candidate for environments where False Positive suppression is prioritized over Recall.

---

 Repository Structure


```

.
├── SMS_Spam_Detection_NLP.ipynb   # Main Jupyter Notebook containing full pipeline & experiments
├── spam.csv                        # UCI SMS Spam Collection dataset
└── README.md                       # Academic project documentation

```

---

 Dependencies & Requirements

- **Language**: Python 3.x
- **Data Manipulation**: `pandas`, `numpy`
- **NLP Library**: `nltk`
- **Machine Learning**: `scikit-learn`

To install the necessary dependencies, run:
```bash
pip install pandas numpy nltk scikit-learn


 Author Information

Student Name: Leena Yaseen

Degree Program: B.Sc. Applied Artificial Intelligence

Institution: IU International University of Applied Sciences

Module: Project: Natural Language Processing
