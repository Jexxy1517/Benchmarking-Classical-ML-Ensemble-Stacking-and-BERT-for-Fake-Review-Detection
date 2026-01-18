# Implementation of BERT and Machine Learning to Classify Genuine and Fake Product Reviews

## 📌 Project Overview
Fake review detection is a critical area in e-commerce security. This project performs a comparative analysis of fake review detection by benchmarking classical Machine Learning algorithms against Deep Learning models. We utilized a dataset of **40,433 reviews** (2022-2023) to distinguish between genuine and deceptive testimonials.

The project compares **Support Vector Machine (SVM), Naïve Bayes, Random Forest, and Ensemble Stacking** against the **Bidirectional Encoder Representations from Transformers (BERT)** model. Additionally, **LIME (Local Interpretable Model-Agnostic Explanations)** is implemented to ensure the model's transparency.

## 👥 Authors
* **Ananda Christopher Gunawan**
* **Davin Christopher**
* **Ferdiyanto**
* **Jastin Afrian**
* **Richard Wijaya**

*(Faculty of Informatics Engineering, Multimedia Nusantara University)*

## 🛠️ Methodology & Pipeline

The project follows a structured pipeline as depicted below:

1.  **Data Gathering**: E-commerce reviews dataset from Kaggle (40,433 reviews).
2.  **Preprocessing**:
    * Data Cleaning & Case Folding
    * Tokenizing
    * Stopword Removal
    * Stemming
3.  **Feature Engineering**:
    * TF-IDF
    * TF-IDF + N-gram (Unigram & Bigram)
    * CountVectorizer
4.  **Modeling**:
    * **Classical ML**: SVM, Naïve Bayes, Random Forest.
    * **Ensemble**: Stacking (Logistic Regression as Meta-Learner).
    * **Deep Learning**: BERT (Contextual Embeddings).
5.  **Evaluation**: Accuracy, Precision, Recall, F1-Score.

## 📊 Benchmark Results

Based on our experiments, **BERT** significantly outperforms all classical models. Among the classical approaches, **SVM with N-gram features** proved to be the most effective.

| Model | Feature Engineering | Accuracy | Precision | Recall | F1-Score |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **BERT (Deep Learning)** | **Contextual Embeddings** | **97%** | **99%** | **96%** | **97%** |
| SVM | TF-IDF + N-gram | 91% | 91% | 91% | 91% |
| Random Forest | TF-IDF + N-gram | 91% | 87% | 91% | 89% |
| Ensemble Stacking | TF-IDF + N-gram | 89% | 91% | 91% | 89% |
| Naïve Bayes | TF-IDF + N-gram | 87% | 94% | 82% | 85% |

### Key Findings:
* **BERT Superiority**: Achieved **97% accuracy**, demonstrating the power of bidirectional context over statistical feature extraction.
* **N-gram Effectiveness**: Classical models like SVM improved significantly when using N-grams, as they capture local context better than unigrams.

## 📂 Repository Structure

```text
├── Kode Preprocessing/              # Scripts for cleaning and preparing text data
├── Kode Training/                   # Training scripts for BERT and Classical ML models
├── Kode Nyimpen Feature Extraction/ # Saved pickle files/vectors
└── README.md                        # Project documentation

## 🚀 Future Work
* Optimization using **DistilBERT** to reduce computational costs.
* Integration of behavioral metadata (timestamps, rating deviation).
* Detection of AI-generated reviews (LLMs like ChatGPT).
