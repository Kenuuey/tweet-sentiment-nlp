# Tweet Sentiment Analysis 🐦💬

## 📌 Project Overview
This project introduces **Natural Language Processing (NLP)** and applies it to **sentiment analysis of tweets**.  
You will learn text preprocessing, vectorization, similarity analysis, and building machine learning models to classify tweets as positive, negative, or neutral.

---

## 📂 Contents
1. **Text Preprocessing** – cleaning, stemming, lemmatization, stop-words  
2. **Vectorization** – Bag-of-Words, TF-IDF, n-grams, Word2Vec  
3. **Similarity Analysis** – cosine similarity between tweets  
4. **Machine Learning** – classification models for sentiment analysis  
5. **Evaluation** – accuracy and model performance metrics  

---

## 🎯 Goals
- Preprocess textual data for ML tasks  
- Transform text into numeric feature vectors  
- Analyze similarity between tweets  
- Train and evaluate ML models for sentiment classification  

---

## ⚙️ Instructions
- Use **Python 3**  
- Jupyter Notebook recommended for experiments  
- Organize notebooks and save datasets in a `data/` subfolder  
- Split dataset into **train/test (80/20%)** with stratification  
- Use libraries like `NLTK`, `scikit-learn`, or `gensim`  

---

## 📝 Tasks

### Data Preparation
- Load the dataset of tweets (positive, negative, neutral)  
- Clean and preprocess the text (lowercasing, removing noise, punctuation)  
- Apply stemming and lemmatization  
- Encode text using Bag-of-Words, TF-IDF, or Word2Vec  
- Optionally, create n-grams to capture word combinations  

### Similarity Analysis
- Compute **cosine similarity** between tweet vectors  
- Identify top 10 most similar pairs for each preprocessing method  

### Machine Learning
- Train classifiers (e.g., Logistic Regression, Random Forest, SVM)  
- Evaluate using accuracy and other relevant metrics  
- Compare results for different preprocessing and vectorization methods  

---

## 🎁 Bonus Tasks
- Use **Word2Vec** embeddings to improve vector representation  
- Experiment with advanced models to improve accuracy  
- Achieve higher test set accuracy (target: 0.851–0.873)  