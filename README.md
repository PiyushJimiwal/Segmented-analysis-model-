# 🎬 Sentiment Analysis on IMDb Movie Reviews

## 📌 Project Overview
This project uses **Machine Learning** and **Natural Language Processing (NLP)** to classify IMDb movie reviews as **Positive** or **Negative**.

The dataset contains thousands of reviews from IMDb, and the goal is to train a model that can predict the sentiment of a review.

---

## 📂 Dataset
- **Source:** [IMDb Dataset on Kaggle](https://www.kaggle.com/)
- The dataset contains:
  - `review` — The movie review text.
  - `sentiment` — The label (`positive` or `negative`).

---

## 🛠️ Technologies Used
- Python 🐍
- Pandas, NumPy — Data handling
- Matplotlib, Seaborn — Data visualization
- Scikit-learn — Machine learning model building

---

## 📊 Data Exploration
- Checked dataset balance
- Visualized sentiment distribution with histograms
- Word frequency analysis for positive and negative reviews

---

## 🚀 Model Training
- Text preprocessing using **TF-IDF**
- Logistic Regression model trained
- Achieved **~89% accuracy** on the test data
