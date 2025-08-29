# 📱 SMS Spam Detector

## 🔹 Overview

The **SMS Spam Detector** is a machine learning-based project that classifies text messages into two categories:

* **Spam** – Unwanted promotional or fraudulent messages
* **Ham** – Legitimate messages

This project demonstrates how Natural Language Processing (NLP) techniques can be applied to real-world problems like filtering unwanted SMS messages.

---

## 🔹 Problem Statement

With the rapid increase of mobile communication, spam messages have become a major concern for users. Manual filtering is not feasible, so there is a need for an **automated system** that can accurately classify SMS messages as spam or ham.

---

## 🔹 Features

✅ Detects whether a given SMS is **Spam** or **Ham**
✅ Uses **NLP techniques** for text preprocessing
✅ Implements **Machine Learning models** for classification
✅ User-friendly interface (CLI / Web app if implemented with Flask/Streamlit)
✅ Easy to train with new datasets

---

## 🔹 Tech Stack

* **Programming Language**: Python
* **Libraries**:

  * `pandas`, `numpy` – Data handling
  * `scikit-learn` – Machine Learning models (Naive Bayes, Logistic Regression, etc.)
  * `nltk` – Text preprocessing (stopwords, stemming, tokenization)
  * `matplotlib`, `seaborn` – Data visualization (optional)
* **Dataset**: [SMS Spam Collection Dataset (UCI ML Repository)](https://archive.ics.uci.edu/ml/datasets/SMS+Spam+Collection)

---

## 🔹 Workflow

1. **Data Collection** → Import dataset containing SMS labeled as spam/ham.
2. **Data Preprocessing** → Clean text (remove stopwords, punctuation, stemming).
3. **Feature Extraction** → Convert text into numerical form using **Bag of Words / TF-IDF**.
4. **Model Training** → Train ML models (Naive Bayes, Logistic Regression, SVM, etc.).
5. **Evaluation** → Measure performance using accuracy, precision, recall, F1-score.
6. **Prediction** → Input a new SMS → Output: Spam or Ham.

---

## 🔹 Example

**Input:**

```
"Congratulations! You have won a free ticket to Bahamas. Call now!"
```

**Output:**

```
Spam
```

**Input:**

```
"Hey, are we meeting tomorrow for lunch?"
```

**Output:**

```
Ham
```

---

## 🔹 Future Enhancements

🚀 Deploy as a **web app** using Flask/Streamlit
🚀 Create a **mobile app** for real-time SMS filtering
🚀 Use **deep learning (LSTM/Transformer models)** for improved accuracy

---

## 🔹 How to Run

1. Clone the repository

   ```bash
   git clone https://github.com/your-username/sms-spam-detector.git
   cd sms-spam-detector
   ```

2. Install dependencies

   ```bash
   pip install -r requirements.txt
   ```

3. Run the Jupyter Notebook / Python file

   ```bash
   jupyter notebook sms_spam_detector.ipynb
   ```

4. Test with your own SMS input.

---

## 🔹 Output

* Classification result: **Spam / Ham**
* Model accuracy, confusion matrix, precision, recall, and F1-score

---

## 🔹 Applications

📌 Email/SMS filtering
📌 Fraud detection systems
📌 Secure communication apps

---
