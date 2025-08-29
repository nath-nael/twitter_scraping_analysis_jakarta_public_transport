# 🚇 Sentiment Analysis of Jakarta’s Public Transportation on Twitter  

This project focuses on analyzing public sentiment toward **Jakarta’s transportation services** using Twitter data, with a focus on three major modes:  
- **TransJakarta**  
- **JakLingko**  
- **KRL Commuter Line**  

We apply **machine learning techniques** to identify complaints, praises, and compare the performance of different sentiment classification models.  

---

## 🎯 Objectives  
1. **Identify major complaints/issues** for each transportation mode.  
2. **Compare machine learning models** for sentiment classification (positive/negative).  

---

## ⚙️ Workflow  

1. **Twitter Data Scraping**  
   Tweets were collected using [tweet-harvest](https://www.npmjs.com/package/tweet-harvest).  
2. **Sentiment Labeling**
Sentiment labels are assigned using IndoBERT
 (w11wo/indobert-large-p1-twitter-indonesia-sarcastic), which can also detect sarcasm in Indonesian tweets.
3. **Data Preprocessing**
  Case folding
  Stopword removal (Indonesian)
  Tokenization
  Text normalization (emoji, slang, abbreviations)
4. **Feature Extraction**
  TF-IDF
  Word2Vec
5. **Modeling & Evaluation**
  Machine learning models compared in this project:
  Ridge Classifier, Naive Bayes, SVM, Logistic Regression, XGBoost 
  Evaluation metrics include:
  - Accuracy
  - Precision
  - Recall
  - F1-score

## 📊 Expected Outcomes
  - Sentiment distribution (positive vs negative) for each transportation mode.
  - Key complaint topics (e.g., delays, comfort, pricing).
  - Comparative performance of machine learning models for sentiment classification.
