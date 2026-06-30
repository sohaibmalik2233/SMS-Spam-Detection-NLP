# 📩 SMS Spam Detection using NLP

An end-to-end Natural Language Processing (NLP) pipeline built to automatically classify text messages as Spam or Clean (Ham). This project focuses on text preprocessing, feature extraction using TF-IDF, and evaluating the critical tradeoff between Precision and Recall in real-world filtering systems.

## 🚀 Project Overview

In content moderation and spam filtering, relying solely on model "accuracy" can be misleading. This project trains and compares two machine learning models—**Naive Bayes** and **Logistic Regression**—to understand how they handle false positives and missed spam. 

The repository includes a custom manual error analysis workflow and a real-time testing function that visualizes how the AI processes unseen text in the wild.

## 🛠️ Tech Stack & Libraries
* **Python** * **Pandas & NumPy:** Data manipulation and analysis
* **Scikit-Learn:** Model building (Multinomial Naive Bayes, Logistic Regression), TF-IDF Vectorization, and performance metrics
* **NLTK:** Natural language text processing (Stopwords removal)
* **Matplotlib:** Data visualization

## 🧠 Pipeline Architecture
1. **Data Preprocessing:** Lowercasing, punctuation removal, and NLTK stopword filtering.
2. **Vectorization:** Converting clean text into numerical features using `TfidfVectorizer`.
3. **Model Training:** Training baseline models to classify text.
4. **Evaluation:** Analyzing Accuracy, Precision, and Recall.
5. **Real-World Inference:** Passing new, unseen text through the pipeline for instant classification.

## 📊 Evaluation & Results

While Naive Bayes achieved a perfect Precision score (0 false alarms), Logistic Regression provided a different balance of metrics. 

* **Naive Bayes:** * Precision: 1.0000 
  * Recall: 0.7467
* **Logistic Regression:**
  * Precision: 0.9574
  * Recall: 0.6000

*A manual error analysis module is included in the notebook to manually review the exact text messages the models failed to classify correctly.*

## ⚙️ How to Run Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/sohaibmalik2233/SMS-Spam-Detection-NLP.git](https://github.com/sohaibmalik2233/SMS-Spam-Detection-NLP.git)