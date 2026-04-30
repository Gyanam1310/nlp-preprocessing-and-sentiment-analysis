# 🧠 NLP Text Preprocessing & Sentiment Analysis

This project demonstrates core **text preprocessing techniques** and a basic **sentiment analysis workflow** using Python.

---

## 📌 Overview

The notebooks show how raw text is transformed into a clean format for NLP tasks.

---

## 🛠️ Tech Stack

* Python
* NLTK
* NumPy
* Pandas

---

## 📂 Files

* `Text_Preprocessing.ipynb` → preprocessing steps
* `Sentiment Text Preprocessing.ipynb` → sentiment pipeline

---

## 🔍 Techniques Covered

* Tokenization
* Stopword Removal
* Stemming (PorterStemmer)
* Lemmatization
* Lowercasing

---

## ⚠️ Key Insight

Preprocessing depends on the task:

* Sentiment → keep punctuation
* NER → don’t lowercase
* Translation → minimal preprocessing
* IR → avoid lemmatization
* Topic Modeling → normalize + remove stopwords

---

## ▶️ Run

```bash
pip install nltk pandas numpy
jupyter notebook
```
